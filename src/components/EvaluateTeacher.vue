<template>
  <div class="p-6 bg-gray-50 min-h-screen">
    <h1 class="text-2xl font-bold text-blue-900 mb-2">Teacher Evaluation</h1>
    <p class="text-gray-500 mb-6">تقييم المعلم الأسبوعي</p>

    <div class="bg-white p-6 rounded-lg shadow max-w-3xl">
      <div class="mb-6">
        <label class="block text-sm font-medium text-gray-700 mb-2">Select Teacher</label>
        <select v-model="selectedTeacherId" class="w-full border-gray-300 rounded-md shadow-sm p-2 border">
          <option value="" disabled>Select a teacher...</option>
          <option v-for="teacher in teachers" :key="teacher.id" :value="teacher.id">
            {{ teacher.full_name }}
          </option>
        </select>
      </div>

      <div v-for="criterion in observationCriteria" :key="criterion.id" class="mb-6 border-b pb-4">
        <h3 class="font-semibold text-blue-900 mb-2">{{ criterion.name_en }}</h3>
        <p class="text-xs text-gray-500 mb-3">{{ criterion.name_ar }}</p>
        
        <div class="flex space-x-4">
          <button v-for="score in [1, 2, 3, 4, 5]" :key="score" 
            @click="criterion.selectedScore = score"
            :class="criterion.selectedScore === score ? 'bg-yellow-500 text-white' : 'bg-gray-200 text-gray-700'"
            class="w-10 h-10 rounded-full font-bold transition">
            {{ score }}
          </button>
        </div>
        <textarea v-model="criterion.comments" placeholder="Comments (optional)" class="w-full mt-2 border-gray-300 rounded-md shadow-sm p-2 border text-sm"></textarea>
      </div>

      <button @click="saveEvaluation" :disabled="isSaving || !selectedTeacherId" 
        class="w-full bg-blue-900 text-white py-3 rounded-md hover:bg-blue-800 transition font-semibold disabled:opacity-50">
        {{ isSaving ? 'Saving...' : 'Save Evaluation' }}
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

const teachers = ref<any[]>([])
const selectedTeacherId = ref('')
const isSaving = ref(false)
const message = ref('')
const messageType = ref('success')

const observationCriteria = ref([
  { id: 1, name_en: 'Professionalism & Work Ethics', name_ar: 'الاحترافية وأخلاقيات العمل', selectedScore: null as number | null, comments: '' },
  { id: 4, name_en: 'Classroom Management & Pupil Engagement', name_ar: 'إدارة الفصل ومشاركة التلاميذ', selectedScore: null as number | null, comments: '' },
  { id: 5, name_en: 'Assessment, Marking & Feedback', name_ar: 'التقييم والتصحيح والملاحظات', selectedScore: null as number | null, comments: '' },
  { id: 6, name_en: 'Pupil Progress & Intervention', name_ar: 'تقدم التلاميذ والتدخل', selectedScore: null as number | null, comments: '' },
  { id: 7, name_en: 'Communication & Teamwork', name_ar: 'التواصل والعمل الجماعي', selectedScore: null as number | null, comments: '' },
  { id: 8, name_en: 'Islamic Character, Safeguarding & School Values', name_ar: 'الخلق الإسلامي والقيم المدرسية', selectedScore: null as number | null, comments: '' },
])

onMounted(async () => {
  // Fetch all teachers
  const { data } = await supabase
    .from('profiles')
    .select('id, full_name')
    .eq('role', 'teacher')
  
  if (data) teachers.value = data
})

const saveEvaluation = async () => {
  if (!selectedTeacherId.value) return
  isSaving.value = true
  message.value = ''

  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return

  // Prepare rows for bulk insert
  const rowsToInsert = observationCriteria.value
    .filter(c => c.selectedScore !== null)
    .map(c => ({
      evaluator_id: user.id,
      teacher_id: selectedTeacherId.value,
      week_start_date: new Date().toISOString().split('T')[0], // Simplified for MVP
      criterion_id: c.id,
      score_1_to_5: c.selectedScore,
      comments: c.comments
    }))

  if (rowsToInsert.length === 0) {
    message.value = 'Please select at least one score.'
    messageType.value = 'error'
    isSaving.value = false
    return
  }

  const { error } = await supabase
    .from('observations')
    .upsert(rowsToInsert, { onConflict: 'evaluator_id,teacher_id,week_start_date,criterion_id' })

  if (error) {
    message.value = 'Error saving: ' + error.message
    messageType.value = 'error'
  } else {
    message.value = 'Evaluation saved successfully!'
    messageType.value = 'success'
    // Reset scores
    observationCriteria.value.forEach(c => { c.selectedScore = null; c.comments = '' })
  }

  isSaving.value = false
}
</script>