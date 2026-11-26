<template>
  <!-- Show Login if no user is logged in -->
  <Login v-if="!user" @login-success="handleLoginSuccess" />

  <!-- Show App if logged in -->
  <div v-else class="min-h-screen bg-gray-50">
    <nav class="bg-asaas-blue text-white p-4 shadow-md">
      <div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center gap-4">
        
        <!-- Logo and Title Group -->
        <div class="flex items-center gap-3">
          <img :src="'/logo.jpg'" alt="Al-Asaas Logo" class="h-12 w-auto bg-white p-1 rounded-md shadow-sm" />
          <h1 class="text-xl font-bold">Al-Asaas KPI <span class="text-asaas-gold text-sm font-normal">({{ userRole || 'Loading...' }})</span></h1>
        </div>
        
        <!-- FINAL VERSION: Buttons are now restricted by role! -->
        <div class="flex flex-wrap gap-2">
          <!-- Everyone sees Dashboard -->
          <button 
            @click="currentView = 'dashboard'" 
            :class="currentView === 'dashboard' ? 'bg-asaas-gold text-asaas-blue' : 'bg-blue-900 hover:bg-blue-800'"
            class="px-4 py-2 rounded-md text-sm font-semibold transition">
            Dashboard
          </button>

          <!-- ONLY Teachers see Upload Notes -->
          <button v-if="userRole === 'teacher'"
            @click="currentView = 'upload'" 
            :class="currentView === 'upload' ? 'bg-asaas-gold text-asaas-blue' : 'bg-blue-900 hover:bg-blue-800'"
            class="px-4 py-2 rounded-md text-sm font-semibold transition">
            Upload Notes
          </button>

          <!-- ONLY Evaluators/Admins see Evaluate Teacher -->
          <button v-if="userRole === 'evaluator' || userRole === 'super_admin'"
            @click="currentView = 'evaluate'" 
            :class="currentView === 'evaluate' ? 'bg-asaas-gold text-asaas-blue' : 'bg-blue-900 hover:bg-blue-800'"
            class="px-4 py-2 rounded-md text-sm font-semibold transition">
            Evaluate Teacher
          </button>
        </div>

        <button @click="handleLogout" class="bg-red-500 hover:bg-red-600 text-white px-4 py-2 rounded-md text-sm font-semibold transition">
          Logout
        </button>
      </div>
    </nav>

    <!-- Main Content Area -->
    <main class="max-w-7xl mx-auto p-4">
      <div v-if="currentView === 'dashboard'">
        <AdminDashboard v-if="userRole === 'evaluator' || userRole === 'super_admin'" />
        <TeacherDashboard v-else />
      </div>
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
  currentView.value = 'dashboard'
  await fetchUserRole(loggedInUser.id)
}

const fetchUserRole = async (userId: string) => {
  const { data } = await supabase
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