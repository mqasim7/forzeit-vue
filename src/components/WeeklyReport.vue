<template>
  <div class="min-h-screen bg-gray-900 flex items-center justify-center p-6">
    <div class="bg-gray-800 rounded-3xl p-12 max-w-5xl w-full text-white relative shadow-2xl">
      <!-- Header -->
      <div class="flex items-center gap-6 mb-16">
        <div class="w-20 h-20 bg-gradient-to-br from-emerald-400 to-teal-400 rounded-2xl flex items-center justify-center">
          <!-- Triangle logo -->
          <svg viewBox="0 0 100 100" class="w-12 h-12 text-gray-800 fill-current">
            <polygon points="50,20 20,75 80,75" fill="currentColor"/>
            <polygon points="50,30 30,65 70,65" fill="#10b981"/>
          </svg>
        </div>
        <div>
          <h1 class="text-3xl font-bold tracking-widest mb-2">AVA'S WEEKLY REPORT</h1>
          <p class="text-emerald-300 text-xl font-medium">Let's take a moment to consider how your week went.</p>
        </div>
      </div>

      <!-- Screen 1: Execution Rate -->
      <div v-if="currentScreen === 1">
        <div class="mb-16">
          <h2 class="text-3xl font-bold mb-4 tracking-wide">EXECUTION RATE</h2>
          <p class="text-gray-300 mb-12 text-xl">You executed at a better rate than the previous week. Well done!</p>
          
          <div class="flex items-center gap-20 mb-16">
            <!-- Main percentage circle -->
            <div class="relative">
              <svg class="w-40 h-40 transform -rotate-90" viewBox="0 0 160 160">
                <!-- Background circle -->
                <circle cx="80" cy="80" r="70" fill="none" stroke="#374151" stroke-width="8"/>
                <!-- Progress circle -->
                <circle cx="80" cy="80" r="70" fill="none" stroke="#10b981" stroke-width="12" 
                        stroke-dasharray="440" stroke-dashoffset="189" stroke-linecap="round"/>
              </svg>
              <div class="absolute inset-0 flex items-center justify-center">
                <span class="text-5xl font-bold text-white">57%</span>
              </div>
            </div>
            
            <!-- Up arrow and percentage -->
            <div class="flex items-center gap-6">
              <div class="w-20 h-20 rounded-full border-4 border-emerald-400 flex items-center justify-center bg-transparent">
                <svg class="w-10 h-10 text-emerald-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="4" d="M5 15l7-7 7 7"/>
                </svg>
              </div>
              <div>
                <div class="text-3xl font-bold">UP <span class="text-emerald-300">30%</span></div>
                <div class="text-lg text-gray-400 tracking-wider font-medium">FROM LAST WEEK</div>
              </div>
            </div>
          </div>

          <!-- Stats breakdown - First row -->
          <div class="grid grid-cols-4 gap-8 mb-6">
            <div v-for="stat in executionStats" :key="stat.label" class="flex flex-col items-start">
              <div class="text-sm text-gray-400 mb-2 uppercase tracking-widest font-medium">{{ stat.label }}</div>
              <div class="text-2xl font-bold mb-3 text-white">{{ stat.value }}</div>
              <div class="w-8 h-8 rounded-full border-2 flex items-center justify-center"
                   :class="stat.direction === 'up' ? 'border-emerald-500 bg-gray-700' : 'border-orange-500 bg-gray-700'">
                <svg class="w-5 h-5" :class="stat.direction === 'up' ? 'text-emerald-500' : 'text-orange-500'" 
                     fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" 
                        :d="stat.direction === 'up' ? 'M5 15l7-7 7 7' : 'M19 9l-7 7-7-7'"/>
                </svg>
              </div>
            </div>
          </div>
          
          <!-- Stats breakdown - Second row -->
          <div class="grid grid-cols-4 gap-8">
            <div v-for="stat in executionStats" :key="'dup-' + stat.label" class="flex flex-col items-start">
              <div class="text-sm text-gray-400 mb-2 uppercase tracking-widest font-medium">{{ stat.label }}</div>
              <div class="text-2xl font-bold mb-3 text-white">{{ stat.value }}</div>
              <div class="w-8 h-8 rounded-full border-2 flex items-center justify-center"
                   :class="stat.direction === 'up' ? 'border-emerald-500 bg-gray-700' : 'border-orange-500 bg-gray-700'">
                <svg class="w-5 h-5" :class="stat.direction === 'up' ? 'text-emerald-500' : 'text-orange-500'" 
                     fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" 
                        :d="stat.direction === 'up' ? 'M5 15l7-7 7 7' : 'M19 9l-7 7-7-7'"/>
                </svg>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Screen 2: Goals -->
      <div v-if="currentScreen === 2">
        <div class="mb-16">
          <h2 class="text-3xl font-bold mb-4 tracking-wide">GOALS</h2>
          <p class="text-gray-300 mb-12 text-xl">You completed the majority of your goals. What a week...</p>
          
          <div class="grid grid-cols-2 gap-6">
            <div v-for="goal in goals" :key="goal.text" 
                 class="bg-gray-700 rounded-2xl p-6 flex items-center justify-between">
              <div class="flex items-center gap-4">
                <div class="w-8 h-8 rounded-full flex items-center justify-center"
                     :class="goal.completed ? 'bg-emerald-400 text-gray-900' : 'bg-orange-500 text-white'">
                  <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
                    <path v-if="goal.completed" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"/>
                    <path v-else d="M4.293 4.293a1 1 0 011.414 0L10 8.586l4.293-4.293a1 1 0 111.414 1.414L11.414 10l4.293 4.293a1 1 0 01-1.414 1.414L10 11.414l-4.293 4.293a1 1 0 01-1.414-1.414L8.586 10 4.293 5.707a1 1 0 010-1.414z"/>
                  </svg>
                </div>
                <span class="text-lg font-medium">{{ goal.text }}</span>
              </div>
              <button class="text-emerald-400 hover:text-emerald-300">
                <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 20 20">
                  <path d="M4.293 4.293a1 1 0 011.414 0L10 8.586l4.293-4.293a1 1 0 111.414 1.414L11.414 10l4.293 4.293a1 1 0 01-1.414 1.414L10 11.414l-4.293 4.293a1 1 0 01-1.414-1.414L8.586 10 4.293 5.707a1 1 0 010-1.414z"/>
                </svg>
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Screen 3: Categories -->
      <div v-if="currentScreen === 3">
        <div class="mb-16">
          <h2 class="text-3xl font-bold mb-4 tracking-wide">CATEGORIES</h2>
          <p class="text-gray-300 mb-20 text-xl">Now let's look at how that looks broken down by category</p>
          
          <div class="flex justify-around items-center py-16">
            <div v-for="category in categories" :key="category.emoji" class="text-center">
              <div class="text-7xl mb-8">{{ category.emoji }}</div>
              <div class="text-4xl font-bold">{{ category.percentage }}%</div>
            </div>
          </div>
        </div>
      </div>

      <!-- Screen 4: Tasks -->
      <div v-if="currentScreen === 4">
        <div class="mb-16">
          <h2 class="text-3xl font-bold mb-4 tracking-wide">TASKS</h2>
          <p class="text-gray-300 mb-12 text-xl">Here are some of the tasks you weren't successful with this time round.<br>Pause and ask why.</p>
          
          <div class="grid grid-cols-2 gap-6">
            <div v-for="task in tasks" :key="task.id" 
                 class="bg-white text-gray-800 rounded-full px-6 py-4 flex items-center justify-between">
              <div class="flex items-center gap-3">
                <span class="text-xl">{{ task.emoji }}</span>
                <span class="font-semibold text-base">{{ task.text }}</span>
              </div>
              <button class="text-gray-600 hover:text-gray-800 w-8 h-8 rounded-full bg-gray-100 flex items-center justify-center">
                <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
                  <path d="M10 5a1 1 0 011 1v3h3a1 1 0 110 2h-3v3a1 1 0 11-2 0v-3H6a1 1 0 110-2h3V6a1 1 0 011-1z"/>
                </svg>
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Screen 5: Combined Full Report -->
      <div v-if="currentScreen === 5">
        <!-- Execution Rate Section -->
        <div class="mb-12">
          <h2 class="text-2xl font-bold mb-3 tracking-wide">EXECUTION RATE</h2>
          <p class="text-gray-300 mb-8 text-lg">You executed at a better rate than the previous week. Well done!</p>
          
          <div class="flex items-center gap-16 mb-10">
            <!-- Main percentage circle -->
            <div class="relative">
              <svg class="w-32 h-32 transform -rotate-90" viewBox="0 0 160 160">
                <!-- Background circle -->
                <circle cx="80" cy="80" r="60" fill="none" stroke="#374151" stroke-width="6"/>
                <!-- Progress circle -->
                <circle cx="80" cy="80" r="60" fill="none" stroke="#10b981" stroke-width="8" 
                        stroke-dasharray="377" stroke-dashoffset="162" stroke-linecap="round"/>
              </svg>
              <div class="absolute inset-0 flex items-center justify-center">
                <span class="text-3xl font-bold text-white">57%</span>
              </div>
            </div>
            
            <!-- Up arrow and percentage -->
            <div class="flex items-center gap-4">
              <div class="w-16 h-16 rounded-full border-3 border-emerald-400 flex items-center justify-center bg-transparent">
                <svg class="w-8 h-8 text-emerald-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M5 15l7-7 7 7"/>
                </svg>
              </div>
              <div>
                <div class="text-2xl font-bold">UP <span class="text-emerald-300">30%</span></div>
                <div class="text-sm text-gray-400 tracking-wider font-medium">FROM LAST WEEK</div>
              </div>
            </div>
          </div>

          <!-- Stats breakdown - First row -->
          <div class="grid grid-cols-4 gap-6 mb-4">
            <div v-for="stat in executionStats" :key="stat.label" class="flex flex-col items-start">
              <div class="text-xs text-gray-400 mb-1 uppercase tracking-widest font-medium">{{ stat.label }}</div>
              <div class="text-lg font-bold mb-2 text-white">{{ stat.value }}</div>
              <div class="w-6 h-6 rounded-full border-2 flex items-center justify-center"
                   :class="stat.direction === 'up' ? 'border-emerald-500 bg-gray-700' : 'border-orange-500 bg-gray-700'">
                <svg class="w-4 h-4" :class="stat.direction === 'up' ? 'text-emerald-500' : 'text-orange-500'" 
                     fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" 
                        :d="stat.direction === 'up' ? 'M5 15l7-7 7 7' : 'M19 9l-7 7-7-7'"/>
                </svg>
              </div>
            </div>
          </div>
          
          <!-- Stats breakdown - Second row -->
          <div class="grid grid-cols-4 gap-6">
            <div v-for="stat in executionStats" :key="'dup-' + stat.label" class="flex flex-col items-start">
              <div class="text-xs text-gray-400 mb-1 uppercase tracking-widest font-medium">{{ stat.label }}</div>
              <div class="text-lg font-bold mb-2 text-white">{{ stat.value }}</div>
              <div class="w-6 h-6 rounded-full border-2 flex items-center justify-center"
                   :class="stat.direction === 'up' ? 'border-emerald-500 bg-gray-700' : 'border-orange-500 bg-gray-700'">
                <svg class="w-4 h-4" :class="stat.direction === 'up' ? 'text-emerald-500' : 'text-orange-500'" 
                     fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" 
                        :d="stat.direction === 'up' ? 'M5 15l7-7 7 7' : 'M19 9l-7 7-7-7'"/>
                </svg>
              </div>
            </div>
          </div>
        </div>

        <!-- Goals Section -->
        <div class="mb-8">
          <h2 class="text-xl font-bold mb-2 tracking-wide">GOALS</h2>
          <p class="text-gray-300 mb-4 text-sm">You completed the majority of your goals. What a week...</p>
          
          <div class="grid grid-cols-2 gap-3">
            <div v-for="goal in goals" :key="goal.text" 
                 class="bg-gray-700 rounded-xl p-3 flex items-center justify-between border border-gray-600">
              <div class="flex items-center gap-2">
                <div class="w-5 h-5 rounded-full flex items-center justify-center"
                     :class="goal.completed ? 'bg-emerald-400 text-gray-900' : 'bg-orange-500 text-white'">
                  <svg class="w-3 h-3" fill="currentColor" viewBox="0 0 20 20">
                    <path v-if="goal.completed" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z"/>
                    <path v-else d="M4.293 4.293a1 1 0 011.414 0L10 8.586l4.293-4.293a1 1 0 111.414 1.414L11.414 10l4.293 4.293a1 1 0 01-1.414 1.414L10 11.414l-4.293 4.293a1 1 0 01-1.414-1.414L8.586 10 4.293 5.707a1 1 0 010-1.414z"/>
                  </svg>
                </div>
                <span class="text-xs font-medium">{{ goal.text }}</span>
              </div>
              <button class="text-emerald-400 hover:text-emerald-300">
                <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
                  <path d="M4.293 4.293a1 1 0 011.414 0L10 8.586l4.293-4.293a1 1 0 111.414 1.414L11.414 10l4.293 4.293a1 1 0 01-1.414 1.414L10 11.414l-4.293 4.293a1 1 0 01-1.414-1.414L8.586 10 4.293 5.707a1 1 0 010-1.414z"/>
                </svg>
              </button>
            </div>
          </div>
        </div>

        <!-- Categories Section -->
        <div class="mb-8">
          <h2 class="text-xl font-bold mb-2 tracking-wide">CATEGORIES</h2>
          <p class="text-gray-300 mb-4 text-sm">Now let's look at how that looks broken down by category</p>
          
          <div class="flex justify-around items-center py-6">
            <div v-for="category in categories" :key="category.emoji" class="text-center">
              <div class="text-3xl mb-2">{{ category.emoji }}</div>
              <div class="text-xl font-bold">{{ category.percentage }}%</div>
            </div>
          </div>
        </div>

        <!-- Tasks Section -->
        <div class="mb-8">
          <h2 class="text-xl font-bold mb-2 tracking-wide">TASKS</h2>
          <p class="text-gray-300 mb-4 text-sm">Here are some of the tasks you weren't successful with this time round.<br>Pause and ask why.</p>
          
          <div class="grid grid-cols-2 gap-3">
            <div v-for="task in tasks.slice(0, 4)" :key="task.id" 
                 class="bg-white text-gray-800 rounded-full px-4 py-2 flex items-center justify-between text-xs">
              <div class="flex items-center gap-2">
                <span class="text-sm">{{ task.emoji }}</span>
                <span class="font-medium">{{ task.text }}</span>
              </div>
              <button class="text-gray-600 hover:text-gray-800 w-5 h-5 rounded-full bg-gray-100 flex items-center justify-center">
                <svg class="w-3 h-3" fill="currentColor" viewBox="0 0 20 20">
                  <path d="M10 5a1 1 0 011 1v3h3a1 1 0 110 2h-3v3a1 1 0 11-2 0v-3H6a1 1 0 110-2h3V6a1 1 0 011-1z"/>
                </svg>
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Navigation -->
      <div class="flex justify-center gap-6 mt-20">
        <button v-if="currentScreen > 1" 
                @click="previousScreen"
                class="bg-slate-600 hover:bg-slate-500 px-16 py-5 rounded-full font-bold text-xl tracking-wide transition-colors">
          PREVIOUS
        </button>
        <button v-if="currentScreen < 4" 
                @click="nextScreen"
                class="bg-gradient-to-r from-emerald-400 to-teal-400 hover:from-emerald-300 hover:to-teal-300 text-gray-900 px-16 py-5 rounded-full font-bold text-xl tracking-wide transition-all">
          NEXT
        </button>
        <button v-if="currentScreen === 4" 
                @click="showFullReport"
                class="bg-gradient-to-r from-emerald-400 to-teal-400 hover:from-emerald-300 hover:to-teal-300 text-gray-900 px-16 py-5 rounded-full font-bold text-xl tracking-wide transition-all">
          FULL REPORT
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const currentScreen = ref(1)

const executionStats = [
  { 
    label: 'PARTIALLY COMPLETE', 
    value: '38%', 
    direction: 'up'
  },
  { 
    label: 'RAN OUT OF TIME', 
    value: '15%', 
    direction: 'up'
  },
  { 
    label: 'INCORRECTLY SET', 
    value: '17%', 
    direction: 'up'
  },
  { 
    label: "DIDN'T WANT TO", 
    value: '6%', 
    direction: 'down'
  }
]

const categories = [
  { emoji: '💪', percentage: 57 },
  { emoji: '🚀', percentage: 33 },
  { emoji: '🏠', percentage: 90 },
  { emoji: '😤', percentage: 10 },
  { emoji: '🐶', percentage: 50 }
]

const goals = [
  { text: 'Meditate every morning', completed: true },
  { text: 'Buy new desk', completed: true },
  { text: 'Launch new website', completed: true },
  { text: 'Sort travel to Bangkok', completed: false },
  { text: 'Make 3 sales', completed: true }
]

const tasks = [
  { id: 1, emoji: '🛠️', text: 'Update Forzeit packages with ones in client base' },
  { id: 2, emoji: '😊', text: 'Wake up and 10 minute meditation' },
  { id: 3, emoji: '🛠️', text: 'Update Forzeit packages with ones in client base' },
  { id: 4, emoji: '😊', text: 'Wake up and 10 minute meditation' },
  { id: 5, emoji: '🛠️', text: 'Update Forzeit packages with ones in client base' },
  { id: 6, emoji: '🛠️', text: 'Update Forzeit packages with ones in client base' }
]

const nextScreen = () => {
  if (currentScreen.value < 5) {
    currentScreen.value++
  }
}

const previousScreen = () => {
  if (currentScreen.value > 1) {
    currentScreen.value--
  }
}

const showFullReport = () => {
  currentScreen.value = 5
}
</script>

<style>
@import './WeeklyReport.css';
</style>
