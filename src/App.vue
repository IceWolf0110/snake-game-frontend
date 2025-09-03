<script setup lang="ts">
import SnakeCanvas from '@/components/SnakeCanvas.vue'
import { ref } from 'vue'
import SnakeValueInput from '@/components/SnakeValueInput.vue'

document.title = 'Snake Game'

const cellSize = ref(40)
const boardSize = ref(20)
const speed = ref(10)
const scores = ref(0)
const isPlaying = ref(false)

function start () {
  isPlaying.value = true
  scores.value = 0
}

function stop () {
  isPlaying.value = false
}

function addScores (score: number) {
  scores.value += score
}
</script>

<template>
  <div class="min-h-screen flex bg-slate-50 dark:bg-slate-900 transition-colors">
    <!-- Sidebar -->
    <aside class="w-72 bg-white dark:bg-slate-800 shadow-lg p-6 flex flex-col justify-between">
      <div>
        <h1 class="text-2xl font-bold text-purple-600 dark:text-purple-400 mb-6">
          🐍 Snake Game
        </h1>

        <div class="space-y-4">
          <SnakeValueInput title="Speed" v-model="speed" :min="5" :max="20" />
        </div>
      </div>

      <!-- Bottom: Score + Start/Stop -->
      <div class="mt-8 space-y-4">
        <div class="text-lg font-semibold text-slate-800 dark:text-slate-200">
          Score: {{ scores }}
        </div>

        <button
          @click="isPlaying ? stop() : start()"
          class="w-full px-4 py-2 rounded-lg font-medium text-white bg-purple-600
                 hover:bg-purple-700 dark:bg-purple-500 dark:hover:bg-purple-600
                 shadow transition"
        >
          {{ isPlaying ? 'Stop' : 'Start' }}
        </button>
      </div>
    </aside>

    <!-- Main Board -->
    <main class="flex-1 flex items-center justify-center p-6">
      <SnakeCanvas
        :cellSize="cellSize"
        :boardSize="boardSize"
        :speed="speed"
        :isPlaying="isPlaying"
        :scores="scores"
        :stop="stop"
        :addScores="addScores"
      />
    </main>
  </div>
</template>

