<script setup lang="ts">
import { ref, nextTick } from 'vue'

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
  } catch (error) {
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
  <div class="app-container">
    <div class="chatbot-wrapper">
      <!-- Header -->
      <div class="header">
        <svg
          class="icon-hospital"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
        >
          <path d="M12 2L2 7v10c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V7l-10-5z" />
          <path d="M9 11h6M12 8v6" />
        </svg>
        <div>
          <h1>Asisten Virtual Rumah Sakit</h1>
          <p>Siap membantu Anda 24/7</p>
        </div>
      </div>

      <!-- Chat Messages -->
      <div ref="chatContainer" class="chat-container">
        <div
          v-for="(msg, idx) in messages"
          :key="idx"
          :class="['message-wrapper', msg.role === 'user' ? 'user-message' : 'bot-message']"
        >
          <div class="avatar">
            <svg
              v-if="msg.role === 'user'"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
            >
              <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2" />
              <circle cx="12" cy="7" r="4" />
            </svg>
            <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <rect x="3" y="11" width="18" height="10" rx="2" />
              <circle cx="12" cy="5" r="2" />
              <path d="M12 7v4" />
              <line x1="8" y1="16" x2="8" y2="16" />
              <line x1="16" y1="16" x2="16" y2="16" />
            </svg>
          </div>

          <div class="message-bubble">
            <p>{{ msg.content }}</p>
          </div>
        </div>

        <div v-if="loading" class="message-wrapper bot-message">
          <div class="avatar">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <rect x="3" y="11" width="18" height="10" rx="2" />
              <circle cx="12" cy="5" r="2" />
              <path d="M12 7v4" />
              <line x1="8" y1="16" x2="8" y2="16" />
              <line x1="16" y1="16" x2="16" y2="16" />
            </svg>
          </div>
          <div class="message-bubble">
            <div class="loading-dots">
              <span></span>
              <span></span>
              <span></span>
            </div>
          </div>
        </div>
      </div>

      <!-- Input Area -->
      <div class="input-area">
        <div class="input-wrapper">
          <textarea
            v-model="question"
            @keypress="handleKeyPress"
            placeholder="Ketik pertanyaan Anda di sini..."
            :disabled="loading"
            rows="1"
          ></textarea>
          <button @click="ask" :disabled="loading || !question.trim()" class="send-button">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="22" y1="2" x2="11" y2="13" />
              <polygon points="22 2 15 22 11 13 2 9 22 2" />
            </svg>
          </button>
        </div>
        <p class="input-hint">Tekan Enter untuk mengirim, Shift+Enter untuk baris baru</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.app-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #e0f2fe 0%, #cffafe 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1rem;
  font-family:
    -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

.chatbot-wrapper {
  width: 100%;
  max-width: 1000px;
  height: 85vh;
  background: white;
  border-radius: 1rem;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

/* Header */
.header {
  background: linear-gradient(135deg, #2563eb 0%, #06b6d4 100%);
  color: white;
  padding: 1.5rem;
  display: flex;
  align-items: center;
  gap: 1rem;
}

.icon-hospital {
  width: 2rem;
  height: 2rem;
  flex-shrink: 0;
}

.header h1 {
  margin: 0;
  font-size: 1.5rem;
  font-weight: 700;
}

.header p {
  margin: 0.25rem 0 0 0;
  font-size: 0.875rem;
  opacity: 0.9;
}

/* Chat Container */
.chat-container {
  flex: 1;
  overflow-y: auto;
  padding: 1.5rem;
  background: #f9fafb;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.message-wrapper {
  display: flex;
  gap: 0.75rem;
  animation: fadeIn 0.3s ease-in;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.user-message {
  flex-direction: row-reverse;
}

.bot-message {
  flex-direction: row;
}

.avatar {
  width: 2.5rem;
  height: 2.5rem;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.user-message .avatar {
  background: #2563eb;
  color: white;
}

.bot-message .avatar {
  background: white;
  border: 2px solid #06b6d4;
  color: #06b6d4;
}

.avatar svg {
  width: 1.25rem;
  height: 1.25rem;
}

.message-bubble {
  max-width: 75%;
  border-radius: 1rem;
  padding: 1rem;
  word-wrap: break-word;
}

.user-message .message-bubble {
  background: #2563eb;
  color: white;
  border-top-right-radius: 0.25rem;
}

.bot-message .message-bubble {
  background: white;
  color: #1f2937;
  border-top-left-radius: 0.25rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.message-bubble p {
  margin: 0;
  font-size: 0.875rem;
  line-height: 1.6;
  white-space: pre-wrap;
}

/* Loading Dots */
.loading-dots {
  display: flex;
  gap: 0.375rem;
  padding: 0.5rem 0;
}

.loading-dots span {
  width: 0.5rem;
  height: 0.5rem;
  border-radius: 50%;
  background: #06b6d4;
  animation: bounce 1.4s infinite ease-in-out both;
}

.loading-dots span:nth-child(1) {
  animation-delay: -0.32s;
}

.loading-dots span:nth-child(2) {
  animation-delay: -0.16s;
}

@keyframes bounce {
  0%,
  80%,
  100% {
    transform: scale(0);
  }
  40% {
    transform: scale(1);
  }
}

/* Input Area */
.input-area {
  padding: 1rem;
  background: white;
  border-top: 1px solid #e5e7eb;
}

.input-wrapper {
  display: flex;
  gap: 0.75rem;
  align-items: flex-end;
}

textarea {
  flex: 1;
  resize: none;
  border: 2px solid #d1d5db;
  border-radius: 0.75rem;
  padding: 0.75rem;
  font-size: 0.875rem;
  font-family: inherit;
  min-height: 50px;
  max-height: 120px;
  transition: border-color 0.2s;
}

textarea:focus {
  outline: none;
  border-color: #2563eb;
}

textarea:disabled {
  background: #f3f4f6;
  cursor: not-allowed;
}

.send-button {
  width: 3rem;
  height: 3rem;
  border: none;
  border-radius: 0.75rem;
  background: linear-gradient(135deg, #2563eb 0%, #06b6d4 100%);
  color: white;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  flex-shrink: 0;
}

.send-button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(37, 99, 235, 0.4);
}

.send-button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.send-button svg {
  width: 1.25rem;
  height: 1.25rem;
}

.input-hint {
  margin: 0.5rem 0 0 0;
  font-size: 0.75rem;
  color: #6b7280;
  text-align: center;
}

/* Scrollbar */
.chat-container::-webkit-scrollbar {
  width: 0.5rem;
}

.chat-container::-webkit-scrollbar-track {
  background: #f3f4f6;
}

.chat-container::-webkit-scrollbar-thumb {
  background: #d1d5db;
  border-radius: 0.25rem;
}

.chat-container::-webkit-scrollbar-thumb:hover {
  background: #9ca3af;
}
</style>
