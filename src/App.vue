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
        
        <!-- DEBUG MODE: All buttons are visible so you can test them! -->
        <div class="flex flex-wrap gap-2">
          <button 
            @click="currentView = 'dashboard'" 
            :class="currentView === 'dashboard' ? 'bg-asaas-gold text-asaas-blue' : 'bg-blue-900 hover:bg-blue-800'"
            class="px-4 py-2 rounded-md text-sm font-semibold transition">
            Dashboard
          </button>
          <button 
            @click="currentView = 'upload'" 
            :class="currentView === 'upload' ? 'bg-asaas-gold text-asaas-blue' : 'bg-blue-900 hover:bg-blue-800'"
            class="px-4 py-2 rounded-md text-sm font-semibold transition">
            Upload Notes
          </button>
          <button 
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

    <!-- Main Content Area (Also updated to always show the selected view) -->
    <main class="max-w-7xl mx-auto p-4">
      <!-- We use a simple switch now so you can see all pages -->
      <div v-if="currentView === 'dashboard'">
        <!-- Show Admin dashboard for admins, Teacher dashboard for everyone else for now -->
        <AdminDashboard v-if="userRole === 'evaluator' || userRole === 'super_admin'" />
        <TeacherDashboard v-else />
      </div>
      <UploadNotes v-if="currentView === 'upload'" />
      <EvaluateTeacher v-if="currentView === 'evaluate'" />
    </main>
  </div>
</template>