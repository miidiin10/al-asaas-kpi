<template>
  <div class="p-4 md:p-6 bg-gray-50 min-h-screen">
    <h1 class="text-2xl md:text-3xl font-bold text-asaas-blue mb-1">School Overview</h1>
    <p class="text-asaas-grey mb-6 text-sm">نظرة عامة على أداء المعلمين</p>

    <div class="bg-white rounded-xl shadow-sm overflow-hidden">
      <div class="p-4 border-b border-gray-200 bg-asaas-blue text-white">
        <h2 class="font-semibold">Teacher Performance (أداء المعلمين)</h2>
      </div>
      
      <div class="overflow-x-auto">
        <table class="w-full text-left text-sm">
          <thead class="bg-gray-50 text-gray-600 uppercase text-xs">
            <tr>
              <th class="p-4">Teacher (المعلم)</th>
              <th class="p-4">Weekly (أسبوعي)</th>
              <th class="p-4">Monthly (شهري)</th>
              <th class="p-4">Status</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-gray-200">
            <tr v-for="teacher in teachers" :key="teacher.id" class="hover:bg-gray-50">
              <td class="p-4 font-medium text-gray-900">{{ teacher.full_name }}</td>
              <td class="p-4">
                <span :class="getScoreColor(teacher.weekly_score)">
                  {{ teacher.weekly_score }}%
                </span>
              </td>
              <td class="p-4 text-gray-600">{{ teacher.monthly_score }}%</td>
              <td class="p-4">
                <span v-if="teacher.weekly_score >= 80" class="px-2 py-1 bg-green-100 text-green-800 rounded-full text-xs">Excellent</span>
                <span v-else-if="teacher.weekly_score >= 60" class="px-2 py-1 bg-yellow-100 text-yellow-800 rounded-full text-xs">Good</span>
                <span v-else class="px-2 py-1 bg-red-100 text-red-800 rounded-full text-xs">Needs Improvement</span>
              </td>
            </tr>
            <tr v-if="teachers.length === 0">
              <td colspan="4" class="p-8 text-center text-gray-500">No data available yet. Evaluators need to submit observations.</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { supabase } from '../lib/supabase'

const teachers = ref<any[]>([])

const getScoreColor = (score: number) => {
  if (score >= 80) return 'text-green-600 font-bold'
  if (score >= 60) return 'text-yellow-600 font-bold'
  return 'text-red-600 font-bold'
}

onMounted(async () => {
  // Fetch all teachers and their latest scores
  const { data: weeklyData } = await supabase.from('v_weekly_scores').select('*')
  const { data: monthlyData } = await supabase.from('v_monthly_scores').select('teacher_id, monthly_score')

  if (weeklyData) {
    teachers.value = weeklyData.map(w => {
      const monthly = monthlyData?.find(m => m.teacher_id === w.teacher_id)
      const total = (w.attendance_score * 0.10) + (w.notes_score * 0.20) + (w.observation_score * 0.70)
      return {
        id: w.teacher_id,
        full_name: w.full_name,
        weekly_score: Math.round(total),
        monthly_score: Math.round(monthly?.monthly_score || 0)
      }
    })
  }
})
</script>