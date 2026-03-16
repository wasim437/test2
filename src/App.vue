<script setup>
import { ref, onMounted } from 'vue'

const tasks = ref([])
const newTitle = ref('')
const loading = ref(false)
const error = ref('')

const apiBase = import.meta.env.VITE_API_URL || 'http://localhost:3000'

async function loadTasks() {
  loading.value = true
  error.value = ''
  try {
    const res = await fetch(`${apiBase}/api/tasks`)
    tasks.value = await res.json()
  } catch (e) {
    console.error(e)
    error.value = 'Failed to load tasks'
  } finally {
    loading.value = false
  }
}

async function addTask() {
  if (!newTitle.value.trim()) return
  loading.value = true
  error.value = ''
  try {
    const res = await fetch(`${apiBase}/api/tasks`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ title: newTitle.value }),
    })
    if (!res.ok) throw new Error()
    const created = await res.json()
    tasks.value.push(created)
    newTitle.value = ''
  } catch (e) {
    console.error(e)
    error.value = 'Failed to add task'
  } finally {
    loading.value = false
  }
}

onMounted(loadTasks)
</script>

<template>
  <main style="min-height: 100vh; display:flex; align-items:center; justify-content:center; background:#0f172a; color:white; font-family:system-ui;">
    <div style="width:100%; max-width:480px; background:#020617; padding:2rem; border-radius:1rem; box-shadow:0 20px 40px rgba(0,0,0,0.7);">
      <h1 style="font-size:1.8rem; margin-bottom:1rem;">Task App (Vue + Next)</h1>

      <form @submit.prevent="addTask" style="display:flex; gap:0.5rem; margin-bottom:1rem;">
        <input
          v-model="newTitle"
          placeholder="New task title..."
          style="flex:1; padding:0.5rem 0.75rem; border-radius:0.5rem; border:1px solid #1f2937; background:#020617; color:white;"
        />
        <button
          type="submit"
          :disabled="loading || !newTitle.trim()"
          style="padding:0.5rem 1rem; border-radius:0.5rem; border:none; background:#4ade80; color:#022c22; font-weight:600; cursor:pointer;"
        >
          Add
        </button>
      </form>

      <p v-if="error" style="color:#f97373; margin-bottom:0.5rem;">{{ error }}</p>
      <p v-if="loading" style="opacity:0.7; margin-bottom:0.5rem;">Loading...</p>

      <ul v-if="tasks.length" style="list-style:none; padding:0; margin:0;">
        <li
          v-for="task in tasks"
          :key="task.id"
          style="padding:0.5rem 0.75rem; margin-bottom:0.25rem; border-radius:0.5rem; background:#020617; border:1px solid #1f2937;"
        >
          {{ task.title }}
        </li>
      </ul>
      <p v-else style="opacity:0.7;">No tasks yet. Add one!</p>
    </div>
  </main>
</template>

