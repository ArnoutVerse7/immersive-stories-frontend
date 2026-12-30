<script setup>
import { ref, onMounted } from 'vue'
import HeroScene from './components/HeroScene.vue'
const API_URL = import.meta.env.VITE_API_URL
const moments = ref([])
const loading = ref(true)
const error = ref('')

onMounted(async () => {
  try {
    const res = await fetch(`${API_URL}/api/moments`)
    if (!res.ok) throw new Error()
    moments.value = await res.json()
  } catch {
      error.value = 'Kon de momenten niet laden'
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <main>
    <HeroScene />
    <h1>THE NUMBER 9</h1>

    <p v-if="loading">Momenten laden...</p>
    <p v-else-if="error">{{ error }}</p>

    <ul v-else>
      <li v-for="moment in moments" :key="moment._id">
        <strong>{{ moment.year }}</strong> – {{ moment.title }}
        <p>{{ moment.description }}</p>
      </li>
    </ul>
  </main>
</template>