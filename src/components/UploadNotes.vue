<template>
  <div class="p-6 bg-gray-50 min-h-screen">
    <h1 class="text-2xl font-bold text-blue-900 mb-6">Upload Lesson Notes</h1>
    
    <div class="bg-white p-6 rounded-lg shadow max-w-2xl">
      <div class="mb-4">
        <label class="block text-sm font-medium text-gray-700 mb-2">Select Class & Subject</label>
        <select v-model="selectedAssignmentId" class="w-full border-gray-300 rounded-md shadow-sm p-2 border">
          <option value="" disabled>Select an assignment...</option>
          <option v-for="assignment in assignments" :key="assignment.id" :value="assignment.id">
            {{ assignment.class_name }} - {{ assignment.subject }}
          </option>
        </select>
      </div>

      <div class="mb-6">
        <label class="block text-sm font-medium text-gray-700 mb-2">Upload Photo (JPG/PNG, Max 10MB)</label>
        <div class="border-2 border-dashed border-yellow-500 rounded-lg p-8 text-center cursor-pointer hover:bg-yellow-50" @click="($refs.fileInput as HTMLInputElement).click()">
          <p class="text-gray-500">{{ fileName || 'Click to upload or drag and drop' }}</p>
          <input ref="fileInput" type="file" accept="image/jpeg, image/png" class="hidden" @change="handleFileSelect" />
        </div>
        <p class="text-xs text-gray-500 mt-2">Deadline: Friday 4:00 PM. Late submissions accepted with grace period.</p>
      </div>

      <button @click="submitNote" :disabled="isUploading || !selectedFile || !selectedAssignmentId" 
        class="w-full bg-blue-900 text-white py-2 rounded-md hover:bg-blue-800 transition disabled:opacity-50">
        {{ isUploading ? 'Uploading...' : 'Submit for Review' }}
      </button>
      
      <p v-if="message" :class="messageType === 'success' ? 'text-green-600' : 'text-red-600'" class="mt-4 text-center text-sm">
        {{ message }}
      </p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { supabase } from '../lib/supabase'

const assignments = ref<any[]>([])
const selectedAssignmentId = ref('')
const selectedFile = ref<File | null>(null)
const fileName = ref('')
const isUploading = ref(false)
const message = ref('')
const messageType = ref('success')

// Fetch teacher's assignments on load
// Fetch teacher's assignments on load
onMounted(async () => {
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) {
    console.log("No user logged in!")
    return
  }
  
  console.log("Checking assignments for user:", user.id)

  // 1. Fetch assignments
  const { data: assignmentsData, error: assignError } = await supabase
    .from('teaching_assignments')
    .select('id, subject, class_id')
    .eq('teacher_id', user.id)

  if (assignError) {
    console.error("Error fetching assignments:", assignError)
    return
  }

  console.log("Raw assignments found:", assignmentsData)

  // 2. Fetch classes to map the names
  if (assignmentsData && assignmentsData.length > 0) {
    const classIds = assignmentsData.map(a => a.class_id)
    const { data: classesData } = await supabase
      .from('classes')
      .select('id, name')
      .in('id', classIds)

    // 3. Combine them manually
    if (classesData) {
      assignments.value = assignmentsData.map(a => {
        const matchedClass = classesData.find(c => c.id === a.class_id)
        return {
          id: a.id,
          subject: a.subject,
          class_name: matchedClass ? matchedClass.name : 'Unknown Class'
        }
      })
      console.log("Final mapped assignments:", assignments.value)
    }
  } else {
    console.log("No assignments found for this teacher. Check teaching_assignments table!")
  }
})

const handleFileSelect = (event: Event) => {
  const file = (event.target as HTMLInputElement).files?.[0]
  if (file) {
    if (file.size > 10 * 1024 * 1024) {
      message.value = 'File is too large. Max 10MB.'
      messageType.value = 'error'
      return
    }
    selectedFile.value = file
    fileName.value = file.name
    message.value = ''
  }
}

const submitNote = async () => {
  if (!selectedFile.value || !selectedAssignmentId.value) return
  
  isUploading.value = true
  message.value = ''
  
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return

  // 1. Upload file to Storage
  const fileExt = selectedFile.value.name.split('.').pop()
  const filePath = `${user.id}/${selectedAssignmentId.value}/${Date.now()}.${fileExt}`
  
  const { error: uploadError } = await supabase.storage
    .from('lesson-notes')
    .upload(filePath, selectedFile.value)

  if (uploadError) {
    message.value = 'Upload failed: ' + uploadError.message
    messageType.value = 'error'
    isUploading.value = false
    return
  }

  // 2. Get public URL
  const { data: { publicUrl } } = supabase.storage.from('lesson-notes').getPublicUrl(filePath)

  // 3. Save record to Database (The trigger will auto-calculate the score!)
  const { error: dbError } = await supabase
    .from('note_submissions')
    .insert({
      teacher_id: user.id,
      assignment_id: selectedAssignmentId.value,
      week_start_date: new Date().toISOString().split('T')[0], // Simplified for MVP
      file_url: publicUrl,
      submitted_at: new Date().toISOString()
    })

  if (dbError) {
    message.value = 'Database error: ' + dbError.message
    messageType.value = 'error'
  } else {
    message.value = 'Note submitted successfully! Score auto-calculated.'
    messageType.value = 'success'
    selectedFile.value = null
    fileName.value = ''
  }
  
  isUploading.value = false
}
</script>