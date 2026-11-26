<template>
  <!-- Show Login if no user is logged in -->
  <Login v-if="!user" @login-success="handleLoginSuccess" />

  <!-- Show App if logged in -->
  <div v-else class="min-h-screen bg-gray-50">
    <!-- Navigation Bar -->
        <nav class="bg-asaas-blue text-white p-4 shadow-md">
      <div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center gap-4">
        
        <!-- Logo and Title Group -->
        <div class="flex items-center gap-3">
          <!-- The Logo -->
          <img :src="'/logo.jpg'" alt="Al-Asaas Logo" class="h-12 w-auto bg-white p-1 rounded-md shadow-sm" />
          <!-- The Title -->
          <h1 class="text-xl font-bold">Al-Asaas KPI <span class="text-asaas-gold text-sm font-normal">({{ userRole }})</span></h1>
        </div>
        
        <!-- Role-Based Navigation Buttons (Keep your existing buttons here) -->
        <div class="flex flex-wrap gap-2">
          <!-- ... your existing buttons ... -->
        </div>

        <button @click="handleLogout" class="bg-red-500 hover:bg-red-600 text-white px-4 py-2 rounded-md text-sm font-semibold transition">
          Logout
        </button>
      </div>
    </nav>
        <!-- Main Content Area -->
    <main class="max-w-7xl mx-auto p-4">
      <TeacherDashboard v-if="currentView === 'dashboard' && userRole === 'teacher'" />
      <AdminDashboard v-if="currentView === 'dashboard' && (userRole === 'evaluator' || userRole === 'super_admin')" />
      <UploadNotes v-if="currentView === 'upload'" />
      <EvaluateTeacher v-if="currentView === 'evaluate'" />
    </main>
  </div>
</template>

<script setup lang="ts">

import { ref, onMounted } from 'vue'
import { supabase } from './lib/supabase'
import Login from './components/Login.vue'
import TeacherDashboard from './components/TeacherDashboard.vue'
import UploadNotes from './components/UploadNotes.vue'
import EvaluateTeacher from './components/EvaluateTeacher.vue'
import AdminDashboard from './components/AdminDashboard.vue'

const user = ref<any>(null)
const userRole = ref('')
const currentView = ref('dashboard')

onMounted(async () => {
  const { data: { session } } = await supabase.auth.getSession()
  if (session?.user) {
    user.value = session.user
    await fetchUserRole(session.user.id)
  }
})

const handleLoginSuccess = async (loggedInUser: any) => {
  user.value = loggedInUser
  currentView.value = 'dashboard' // Reset to dashboard on login
  await fetchUserRole(loggedInUser.id)
}

const fetchUserRole = async (userId: string) => {
  const { data, error } = await supabase
    .from('profiles')
    .select('role')
    .eq('id', userId)
    .single()
    
  if (data) userRole.value = data.role
}

const handleLogout = async () => {
  await supabase.auth.signOut()
  user.value = null
  userRole.value = ''
  currentView.value = 'dashboard'
}
</script>