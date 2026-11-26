<template>
  <div class="min-h-screen flex items-center justify-center bg-asaas-blue p-4">
    <div class="bg-white p-8 rounded-xl shadow-2xl w-full max-w-md">
      <div class="text-center mb-8">
        <h1 class="text-3xl font-bold text-asaas-blue">Al-Asaas Schools</h1>
        <p class="text-asaas-grey mt-2 text-sm">مدرسة الأساس | KPI Portal</p>
      </div>

      <form @submit.prevent="handleLogin" class="space-y-6">
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-1">Email Address</label>
          <input 
            v-model="email" 
            type="email" 
            required 
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-asaas-blue focus:border-transparent outline-none"
            placeholder="teacher@alasaas.com"
          />
        </div>

        <div>
          <label class="block text-sm font-medium text-gray-700 mb-1">Password</label>
          <input 
            v-model="password" 
            type="password" 
            required 
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-asaas-blue focus:border-transparent outline-none"
            placeholder="••••••••"
          />
        </div>

        <p v-if="error" class="text-red-500 text-sm text-center bg-red-50 p-2 rounded">{{ error }}</p>

        <button 
          type="submit" 
          :disabled="loading"
          class="w-full bg-asaas-gold text-asaas-blue font-bold py-3 rounded-lg hover:bg-yellow-400 transition disabled:opacity-50">
          {{ loading ? 'Signing in...' : 'Sign In' }}
        </button>
      </form>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { supabase } from '../lib/supabase'

const email = ref('')
const password = ref('')
const error = ref('')
const loading = ref(false)

const emit = defineEmits(['login-success'])

const handleLogin = async () => {
  loading.value = true
  error.value = ''

  const { data, error: authError } = await supabase.auth.signInWithPassword({
    email: email.value,
    password: password.value,
  })

  if (authError) {
    error.value = authError.message
  } else if (data.user) {
    emit('login-success', data.user)
  }

  loading.value = false
}
</script>