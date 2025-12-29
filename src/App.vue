<script setup lang="ts">
import { ref, nextTick } from 'vue'
import { Send, Bot, User, Hospital } from 'lucide-vue-next'

interface Message {
  role: 'user' | 'assistant'
  content: string
}

const messages = ref<Message[]>([
  {
    role: 'assistant',
    content:
      'Selamat datang di Asisten Virtual Rumah Sakit. Bagaimana saya dapat membantu Anda hari ini?',
  },
])

const question = ref('')
const loading = ref(false)
const chatContainer = ref<HTMLElement | null>(null)

const scrollToBottom = () => {
  nextTick(() => {
    if (chatContainer.value) {
      chatContainer.value.scrollTop = chatContainer.value.scrollHeight
    }
  })
}

const ask = async () => {
  if (!question.value.trim()) return

  const userMessage = question.value
  messages.value.push({ role: 'user', content: userMessage })
  question.value = ''
  loading.value = true
  scrollToBottom()

  try {
    const res = await fetch(`${import.meta.env.VITE_API_URL}/ask`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ question: userMessage }),
    })

    const data = await res.json()
    messages.value.push({ role: 'assistant', content: data.answer })
  } catch {
    messages.value.push({
      role: 'assistant',
      content: 'Maaf, terjadi kesalahan. Silakan coba lagi.',
    })
  } finally {
    loading.value = false
    scrollToBottom()
  }
}

const handleKeyPress = (e: KeyboardEvent) => {
  if (e.key === 'Enter' && !e.shiftKey) {
    e.preventDefault()
    ask()
  }
}
</script>

<template>
  <div
    class="min-h-screen flex items-center justify-center bg-gradient-to-br from-sky-100 to-cyan-100 p-4"
  >
    <div
      class="w-full max-w-5xl h-[85vh] bg-white rounded-2xl shadow-2xl flex flex-col overflow-hidden"
    >
      <!-- Header -->
      <div
        className="bg-gradient-to-r from-blue-600 to-cyan-600 text-white p-6 flex items-center gap-3"
      >
        <div>
          <Hospital :size="48" className="w-8 h-8" />
        </div>
        <div>
          <h1 className="text-2xl font-bold">Asisten Virtual Rumah Sakit</h1>
          <p className="text-blue-100 text-sm">Siap membantu Anda 24/7</p>
        </div>
      </div>

      <!-- Chat -->
      <div ref="chatContainer" class="flex-1 overflow-y-auto p-6 space-y-4 bg-gray-50">
        <div
          v-for="(msg, idx) in messages"
          :key="idx"
          class="flex gap-3 animate-fade-in"
          :class="msg.role === 'user' ? 'flex-row-reverse' : 'flex-row'"
        >
          <!-- Avatar -->
          <div
            class="w-10 h-10 rounded-full flex items-center justify-center shrink-0"
            :class="
              msg.role === 'user'
                ? 'bg-blue-600 text-white'
                : 'border-2 border-cyan-500 text-cyan-500 bg-white'
            "
          >
            <User v-if="msg.role === 'user'" class="w-5 h-5" />
            <Bot v-else class="w-5 h-5" />
          </div>

          <!-- Bubble -->
          <div
            class="max-w-[75%] rounded-2xl px-4 py-3 text-sm leading-relaxed whitespace-pre-wrap"
            :class="
              msg.role === 'user'
                ? 'bg-blue-600 text-white rounded-tr-sm'
                : 'bg-white text-gray-800 shadow rounded-tl-sm'
            "
          >
            {{ msg.content }}
          </div>
        </div>

        <!-- Loading -->
        <div v-if="loading" class="flex gap-3">
          <div
            class="w-10 h-10 rounded-full border-2 border-cyan-500 text-cyan-500 flex items-center justify-center"
          >
            <Bot class="w-5 h-5" />
          </div>
          <div class="bg-white shadow rounded-2xl px-4 py-5 flex gap-2">
            <!-- <span class="w-2 h-2 bg-cyan-500 rounded-full animate-bounce" />
            <span class="w-2 h-2 bg-cyan-500 rounded-full animate-bounce delay-150" />
            <span class="w-2 h-2 bg-cyan-500 rounded-full animate-bounce delay-300" /> -->
            <span
              v-for="i in 5"
              :key="i"
              class="w-2 h-2 bg-cyan-500 rounded-full dot"
              :style="{ animationDelay: `${(i - 1) * 0.15}s` }"
            ></span>
          </div>
        </div>
      </div>

      <!-- Input -->
      <div className="p-4 bg-white border-t border-gray-200">
        <div className="flex gap-3 items-end">
          <textarea
            v-model="question"
            @keypress="handleKeyPress"
            rows="1"
            :disabled="loading"
            placeholder="Ketik pertanyaan Anda di sini..."
            class="flex-1 resize-none border-2 rounded-xl p-3 text-sm focus:outline-none focus:border-blue-600 disabled:bg-gray-100"
          />
          <button
            @click="ask"
            :disabled="loading || !question.trim()"
            className="bg-gradient-to-r from-blue-600 to-cyan-600 text-white p-3 rounded-xl hover:from-blue-700 hover:to-cyan-700 disabled:opacity-50 disabled:cursor-not-allowed transition-all duration-200 flex items-center justify-center w-12 h-12"
          >
            <Send :size="20" className="w-5 h-5" />
          </button>
        </div>
        <p className="text-xs text-gray-500 mt-2 text-center">
          Tekan Enter untuk mengirim, Shift+Enter untuk baris baru
        </p>
      </div>
    </div>
  </div>
</template>
<style scoped>
@keyframes dotWave {
  0%,
  100% {
    transform: scale(0.6);
    opacity: 0.4;
  }
  50% {
    transform: scale(1.4);
    opacity: 1;
  }
}

.dot {
  animation: dotWave 1.2s ease-in-out infinite;
}
</style>
