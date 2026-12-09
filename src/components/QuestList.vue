<template>
  <h3>{{ title }}</h3>

  <!-- Formular: neue Quest anlegen -->
  <div class="quest-form">
    <input v-model="newTitle" placeholder="Titel der Quest" type="text" />
    <input v-model="newModule" placeholder="Modul" type="text" />
    <select v-model="newStatus">
      <option value="TODO">TODO</option>
      <option value="IN_PROGRESS">IN_PROGRESS</option>
      <option value="DONE">DONE</option>
    </select>
    <input v-model.number="newXp" placeholder="XP" type="number" />
    <input v-model="newCreatedBy" placeholder="Erstellt von" type="text" />
    <button type="button" @click="saveQuest()">Quest anlegen</button>
  </div>

  <table>
    <thead>
      <tr>
        <th>Quest</th>
        <th>Modul</th>
        <th>Status</th>
        <th>XP</th>
        <th>Erstellt von</th>
      </tr>
    </thead>
    <tbody>
      <tr v-if="quests.length === 0">
        <td colspan="5">Noch keine Quests vorhanden</td>
      </tr>
      <tr v-for="quest in quests" :key="quest.id">
        <td>{{ quest.title }}</td>
        <td>{{ quest.module }}</td>
        <td>{{ quest.status }}</td>
        <td>{{ quest.xp }}</td>
        <td>{{ quest.createdBy }}</td>
      </tr>
    </tbody>
  </table>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import type { Ref } from 'vue'
import axios from 'axios'
import type { Quest } from '@/types'

defineProps<{
  title: string
}>()

const baseUrl = import.meta.env.VITE_BACKEND_BASE_URL

const quests: Ref<Quest[]> = ref([])

// Felder des Formulars
const newTitle = ref('')
const newModule = ref('')
const newStatus: Ref<Quest['status']> = ref('TODO')
const newXp = ref(10)
const newCreatedBy = ref('')

async function loadQuests() {
  try {
    const response = await axios.get<Quest[]>(baseUrl + '/quests')
    quests.value = response.data
  } catch (error) {
    console.error('Quests konnten nicht geladen werden:', error)
  }
}

async function saveQuest() {
  const quest: Quest = {
    title: newTitle.value,
    module: newModule.value,
    status: newStatus.value,
    xp: newXp.value,
    createdBy: newCreatedBy.value,
  }
  try {
    await axios.post<Quest>(baseUrl + '/quests', quest)
    // Liste neu laden, damit die neue Quest sofort in der Tabelle erscheint
    await loadQuests()
  } catch (error) {
    console.error('Quest konnte nicht gespeichert werden:', error)
  }
}

onMounted(() => {
  loadQuests()
})
</script>

<style scoped>
h3 {
  text-align: center;
}
.quest-form {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  justify-content: center;
  margin-bottom: 1.5rem;
}
table {
  margin-left: auto;
  margin-right: auto;
}
th,
td {
  padding: 0.3rem 0.8rem;
}
</style>
