<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'
import * as THREE from 'three'

const container = ref<HTMLDivElement | null>(null)

// Ship drifts at sea (START) and berths alongside the quay (BERTH).
const START = new THREE.Vector3(-3.5, 0, 3.2)
const BERTH = new THREE.Vector3(1.6, 0, -1.2)
const START_YAW = -Math.PI / 5
const BERTH_YAW = 0
const DEFAULT_DOCK_MS = 1200
const SINK_MS = 1850

let renderer: THREE.WebGLRenderer | null = null
let resizeObserver: ResizeObserver | null = null
let frame = 0
let dockStart: number | null = null
let dockDuration = DEFAULT_DOCK_MS
let sinkStart: number | null = null
let dockResolve: (() => void) | null = null
let cargoDebris: Array<{ mesh: THREE.Mesh; velocity: THREE.Vector3; spin: THREE.Vector3 }> = []
let crack: THREE.Mesh | null = null
let scene: THREE.Scene | null = null
let ship: THREE.Group | null = null
const cargoMeshes: THREE.Mesh[] = []
const cargoOriginals = new Map<THREE.Mesh, { position: THREE.Vector3; rotation: THREE.Euler }>()

const box = (w: number, h: number, d: number, color: number) =>
  new THREE.Mesh(
    new THREE.BoxGeometry(w, h, d),
    new THREE.MeshStandardMaterial({ color, roughness: 0.7, metalness: 0.1 }),
  )

function buildShip(cargo: THREE.Mesh[]): THREE.Group {
  const ship = new THREE.Group()

  // Hull: extruded side profile with a pointed bow (+x).
  const profile = new THREE.Shape()
  profile.moveTo(-3, 0)
  profile.lineTo(2.6, 0)
  profile.quadraticCurveTo(3.6, 0.5, 3.6, 1)
  profile.lineTo(-3.2, 1)
  profile.lineTo(-3, 0)
  const hullGeo = new THREE.ExtrudeGeometry(profile, { depth: 1.6, bevelEnabled: false })
  hullGeo.translate(0, -0.45, -0.8)
  const hull = new THREE.Mesh(
    hullGeo,
    new THREE.MeshStandardMaterial({ color: 0x1e3a8a, roughness: 0.6 }),
  )
  ship.add(hull)

  const waterline = box(6.6, 0.12, 1.62, 0xb91c1c)
  waterline.position.set(0.2, -0.38, 0)
  ship.add(waterline)

  const deck = box(6.6, 0.06, 1.5, 0xe2e8f0)
  deck.position.set(0.2, 0.56, 0)
  ship.add(deck)

  // Bridge / superstructure at the stern.
  const bridge = box(1, 1.1, 1.3, 0xf8fafc)
  bridge.position.set(-2.4, 1.1, 0)
  ship.add(bridge)
  const windows = box(1.02, 0.18, 1.32, 0x0f172a)
  windows.position.set(-2.4, 1.45, 0)
  ship.add(windows)
  const funnel = box(0.4, 0.6, 0.4, 0xf59e0b)
  funnel.position.set(-2.6, 1.95, 0)
  ship.add(funnel)

  // Container stacks.
  const colors = [0xef4444, 0x22c55e, 0x3b82f6, 0xf97316, 0x14b8a6, 0xeab308]
  for (let x = 0; x < 6; x++) {
    for (let z = 0; z < 2; z++) {
      for (let y = 0; y < 1 + ((x + z) % 3); y++) {
        const c = box(0.62, 0.32, 0.6, colors[(x * 3 + z + y) % colors.length] ?? 0xef4444)
        c.position.set(-1.5 + x * 0.68, 0.76 + y * 0.34, -0.33 + z * 0.66)
        ship.add(c)
        cargo.push(c)
      }
    }
  }
  return ship
}

function buildQuay(): THREE.Group {
  const quay = new THREE.Group()
  const pier = box(14, 0.8, 3, 0x94a3b8)
  pier.position.set(1, 0.1, -3.6)
  quay.add(pier)
  const edge = box(14, 0.12, 0.2, 0xfacc15)
  edge.position.set(1, 0.56, -2.15)
  quay.add(edge)
  for (let i = 0; i < 6; i++) {
    const bollard = new THREE.Mesh(
      new THREE.CylinderGeometry(0.1, 0.12, 0.25, 12),
      new THREE.MeshStandardMaterial({ color: 0x1f2937 }),
    )
    bollard.position.set(-4.5 + i * 2, 0.62, -2.4)
    quay.add(bollard)
  }
  // Quay crane.
  const crane = new THREE.Group()
  const legA = box(0.15, 3, 0.15, 0xdc2626)
  legA.position.set(0, 2, -2.6)
  const legB = legA.clone()
  legB.position.z = -4.2
  const boom = box(0.18, 0.18, 5, 0xdc2626)
  boom.position.set(0, 3.5, -1.8)
  crane.add(legA, legB, boom)
  crane.position.x = 3
  quay.add(crane)
  return quay
}

const easeInOut = (t: number) => (t < 0.5 ? 2 * t * t : 1 - (-2 * t + 2) ** 2 / 2)

function reset() {
  if (scene && ship) {
    for (const debris of cargoDebris) {
      scene.remove(debris.mesh)
      ship.add(debris.mesh)
      const original = cargoOriginals.get(debris.mesh)
      if (original) {
        debris.mesh.position.copy(original.position)
        debris.mesh.rotation.copy(original.rotation)
      }
    }
    cargoDebris = []
    ship.position.copy(START)
    ship.rotation.set(0, START_YAW, 0)
    ship.scale.set(1, 1, 1)
    if (crack) (crack.material as THREE.MeshBasicMaterial).opacity = 0
  }
  sinkStart = null
  dockStart = null
}

/** Animates the ship into its berth; resolves when docked. */
function berth(durationMs = DEFAULT_DOCK_MS): Promise<void> {
  const el = container.value
  const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  // Panel hidden (mobile) or no WebGL: nothing to watch, don't delay navigation.
  if (!renderer || !el || el.offsetParent === null || reduced) return Promise.resolve()
  reset()
  return new Promise((resolve) => {
    dockStart = performance.now()
    sinkStart = null
    dockDuration = Math.max(350, durationMs)
    dockResolve = resolve
  })
}

/** Sinks the ship after a rejected login. */
function sink(): Promise<void> {
  if (!renderer || !container.value || container.value.offsetParent === null || !scene || !ship) return Promise.resolve()
  const activeScene = scene
  const activeShip = ship
  return new Promise((resolve) => {
    dockStart = null
    sinkStart = performance.now()
    // Tear the containers loose so each one flies off, tumbles, and splashes down separately.
    activeShip.updateMatrixWorld(true)
    for (const debris of cargoDebris) activeScene.remove(debris.mesh)
    cargoDebris = cargoMeshes.map((mesh, index) => {
      const position = mesh.getWorldPosition(new THREE.Vector3())
      activeScene.attach(mesh)
      mesh.position.copy(position)
      const side = index % 2 === 0 ? 1 : -1
      return {
        mesh,
        velocity: new THREE.Vector3(side * (0.9 + (index % 3) * 0.4), 2.2 + (index % 4) * 0.3, (index % 3 - 1) * 1.2),
        spin: new THREE.Vector3(2 + (index % 4), 1 + (index % 3), side * (2 + (index % 5))),
      }
    })
    dockResolve = resolve
  })
}

defineExpose({ berth, sink, reset })

onMounted(() => {
  const el = container.value
  if (!el) return
  try {
    renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true })
  } catch {
    return // WebGL unavailable: leave panel without the scene.
  }
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  el.appendChild(renderer.domElement)

  const activeScene = new THREE.Scene()
  scene = activeScene
  activeScene.fog = new THREE.Fog(0x1e40af, 14, 30)
  const camera = new THREE.PerspectiveCamera(40, 1, 0.1, 100)
  camera.position.set(3, 7, 13)
  camera.lookAt(0, 0, 0)

  activeScene.add(new THREE.HemisphereLight(0xdbeafe, 0x0c4a6e, 1.4))
  const sun = new THREE.DirectionalLight(0xffffff, 1.6)
  sun.position.set(5, 10, 6)
  activeScene.add(sun)

  const water = new THREE.Mesh(
    new THREE.PlaneGeometry(60, 60, 60, 60),
    new THREE.MeshStandardMaterial({
      color: 0x0ea5e9,
      transparent: true,
      opacity: 0.85,
      roughness: 0.3,
      flatShading: true,
    }),
  )
  water.rotation.x = -Math.PI / 2
  water.position.y = -0.2
  activeScene.add(water)
  const waterPos = water.geometry.attributes.position as THREE.BufferAttribute

  activeScene.add(buildQuay())
  cargoMeshes.length = 0
  cargoOriginals.clear()
  const activeShip = buildShip(cargoMeshes)
  for (const mesh of cargoMeshes) {
    cargoOriginals.set(mesh, { position: mesh.position.clone(), rotation: mesh.rotation.clone() })
  }
  ship = activeShip
  activeShip.position.copy(START)
  activeShip.rotation.y = START_YAW
  activeScene.add(activeShip)
  // A bright jagged seam flashes across the deck as the hull gives way.
  const crackPoints = [
    new THREE.Vector3(-0.12, 0.605, -0.72),
    new THREE.Vector3(0.06, 0.61, -0.42),
    new THREE.Vector3(-0.08, 0.615, -0.12),
    new THREE.Vector3(0.12, 0.62, 0.16),
    new THREE.Vector3(-0.04, 0.625, 0.42),
    new THREE.Vector3(0.1, 0.63, 0.72),
  ]
  crack = new THREE.Mesh(
    new THREE.TubeGeometry(new THREE.CatmullRomCurve3(crackPoints), 24, 0.025, 6, false),
    new THREE.MeshBasicMaterial({ color: 0xff7a18, transparent: true, opacity: 0 }),
  )
  activeShip.add(crack)

  const resize = () => {
    const { clientWidth: w, clientHeight: h } = el
    if (!w || !h || !renderer) return
    renderer.setSize(w, h)
    camera.aspect = w / h
    camera.updateProjectionMatrix()
  }
  resizeObserver = new ResizeObserver(resize)
  resizeObserver.observe(el)
  resize()

  const loop = (now: number) => {
    frame = requestAnimationFrame(loop)
    const t = now / 1000

    for (let i = 0; i < waterPos.count; i++) {
      const x = waterPos.getX(i)
      const y = waterPos.getY(i)
      waterPos.setZ(i, Math.sin(x * 0.6 + t * 1.5) * 0.08 + Math.cos(y * 0.5 + t) * 0.08)
    }
    waterPos.needsUpdate = true

    // 0 = at sea, 1 = berthed.
    let p = 0
    if (dockStart !== null) {
      const raw = Math.min((now - dockStart) / dockDuration, 1)
      p = easeInOut(raw)
      if (raw >= 1 && dockResolve) {
        dockResolve()
        dockResolve = null
      }
    }
    activeShip.position.lerpVectors(START, BERTH, p)
    activeShip.rotation.y = START_YAW + (BERTH_YAW - START_YAW) * p
    let sinking = 0
    if (sinkStart !== null) {
      const sinkElapsed = now - sinkStart
      sinking = easeInOut(Math.min(sinkElapsed / SINK_MS, 1))
      const fracture = Math.min(sinkElapsed / 380, 1)
      activeShip.rotation.y = START_YAW + Math.sin(sinkElapsed * 0.04) * 0.08 * (1 - fracture)
      activeShip.scale.x = 1 - fracture * 0.18
      if (crack) (crack.material as THREE.MeshBasicMaterial).opacity = Math.min(sinkElapsed / 180, 1) * (1 - sinking)
      const seconds = sinkElapsed / 1000
      for (const debris of cargoDebris) {
        debris.velocity.y -= 4.8 / 60
        debris.mesh.position.addScaledVector(debris.velocity, 1 / 60)
        debris.mesh.rotation.x += debris.spin.x / 60
        debris.mesh.rotation.y += debris.spin.y / 60
        debris.mesh.rotation.z += debris.spin.z / 60
        if (debris.mesh.position.y < -0.1) {
          debris.mesh.position.y = -0.1
          debris.velocity.set(0, 0, 0)
          debris.mesh.rotation.x *= 0.92
          debris.mesh.rotation.z *= 0.92
        }
      }
      // Add a brief hull shudder before the whole wreck rolls under.
      if (sinking >= 1 && dockResolve) {
        dockResolve()
        dockResolve = null
        sinkStart = null
      }
    }
    // Bobbing calms down as the ship comes alongside.
    const swell = 1 - p * 0.7
    activeShip.position.y = Math.sin(t * 1.6) * 0.08 * swell - sinking * 2.5
    activeShip.rotation.z = Math.sin(t * 1.2) * 0.04 * swell + sinking * 0.8
    activeShip.rotation.x = Math.cos(t * 1.4) * 0.03 * swell +
      (sinkStart !== null ? Math.sin((now - sinkStart) * 0.034) * 0.012 : 0)

    renderer?.render(activeScene, camera)
  }
  frame = requestAnimationFrame(loop)
})

onBeforeUnmount(() => {
  cancelAnimationFrame(frame)
  resizeObserver?.disconnect()
  dockResolve?.()
  renderer?.dispose()
  renderer?.domElement.remove()
  renderer = null
})
</script>

<template>
  <div ref="container" class="h-full w-full" aria-hidden="true" />
</template>
