<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import * as THREE from 'three'
import { FontLoader } from 'three/addons/loaders/FontLoader.js'
import { TextGeometry } from 'three/addons/geometries/TextGeometry.js'
import fontData from '../assets/helvetiker_bold.typeface.json'

const container = ref(null)
let renderer, scene, camera, number, frameId, resizeObserver

onMounted(() => {
  const el = container.value

  // Scène en camera
  scene = new THREE.Scene()
  camera = new THREE.PerspectiveCamera(45, el.clientWidth / el.clientHeight, 0.1, 100)
  camera.position.set(0, 0, 8)

  // Renderer
  renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  renderer.setSize(el.clientWidth, el.clientHeight)
  el.appendChild(renderer.domElement)

  // De 3D-negen
  const font = new FontLoader().parse(fontData)
  const geometry = new TextGeometry('9', {
    font,
    size: 3,
    depth: 0.6,
    bevelEnabled: true,
    bevelThickness: 0.08,
    bevelSize: 0.05,
    bevelSegments: 4,
  })
  geometry.center()
  const material = new THREE.MeshStandardMaterial({
    color: 0xc8102e, // rood van de Rode Duivels
    metalness: 0.4,
    roughness: 0.35,
  })
  number = new THREE.Mesh(geometry, material)
  scene.add(number)

  // Licht: goud en rood
  scene.add(new THREE.AmbientLight(0xffffff, 0.4))
  const goldLight = new THREE.DirectionalLight(0xfdda24, 2.5)
  goldLight.position.set(4, 3, 5)
  scene.add(goldLight)
  const redLight = new THREE.DirectionalLight(0xef3340, 1.5)
  redLight.position.set(-4, -2, 4)
  scene.add(redLight)

  // Animatie (staat stil als iemand minder beweging wil)
  const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  const clock = new THREE.Clock()
  const animate = () => {
    const t = clock.getElapsedTime()
    if (!reduceMotion) {
      number.rotation.y = t * 0.5
      number.position.y = Math.sin(t) * 0.15
    }
    renderer.render(scene, camera)
    frameId = requestAnimationFrame(animate)
  }
  animate()

  // Meeschalen als het venster groter of kleiner wordt
  resizeObserver = new ResizeObserver(() => {
    camera.aspect = el.clientWidth / el.clientHeight
    camera.updateProjectionMatrix()
    renderer.setSize(el.clientWidth, el.clientHeight)
  })
  resizeObserver.observe(el)
})

// Opruimen als de component verdwijnt (goed voor performance)
onBeforeUnmount(() => {
  cancelAnimationFrame(frameId)
  resizeObserver?.disconnect()
  number?.geometry.dispose()
  number?.material.dispose()
  renderer?.dispose()
})
</script>

<template>
  <section class="hero" aria-label="Intro: THE NUMBER 9">
    <div ref="container" class="canvas" aria-hidden="true"></div>
    <p class="subtitle">Romelu Lukaku · Rode Duivels</p>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  width: 100%;
  height: 70vh;
  min-height: 400px;
}
.canvas {
  position: absolute;
  inset: 0;
}
.canvas :deep(canvas) {
  display: block;
}
.subtitle {
  position: absolute;
  bottom: 1.5rem;
  width: 100%;
  text-align: center;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: #fdda24;
}
</style>