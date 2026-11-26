<template>
  <div class="p-4 md:p-6 bg-gray-50 min-h-screen">
    <h1 class="text-2xl md:text-3xl font-bold text-asaas-blue mb-1">My KPI Dashboard</h1>
    <p class="text-asaas-grey mb-6 text-sm">لوحة مؤشرات الأداء الرئيسية</p>

    <!-- Top Score Cards -->
    <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6">
      <div class="bg-white p-5 rounded-xl shadow-sm border-l-4 border-asaas-gold">
        <h3 class="text-xs text-gray-500 uppercase tracking-wide">This Week (الأسبوع)</h3>
        <p class="text-3xl font-bold text-asaas-blue mt-1">{{ weeklyScore }}%</p>
      </div>
      <div class="bg-white p-5 rounded-xl shadow-sm border-l-4 border-asaas-blue">
        <h3 class="text-xs text-gray-500 uppercase tracking-wide">Monthly (الشهر)</h3>
        <p class="text-3xl font-bold text-asaas-blue mt-1">{{ monthlyScore }}%</p>
      </div>
      <div class="bg-white p-5 rounded-xl shadow-sm border-l-4 border-green-500">
        <h3 class="text-xs text-gray-500 uppercase tracking-wide">Termly (الفصل)</h3>
        <p class="text-3xl font-bold text-asaas-blue mt-1">{{ termScore }}%</p>
      </div>
    </div>

    <!-- Chart Section -->
    <div class="bg-white p-5 rounded-xl shadow-sm mb-6">
      <h2 class="text-lg font-semibold text-asaas-blue mb-4">Performance Trend (اتجاه الأداء)</h2>
      <div class="h-64">
        <Line :data="chartData" :options="chartOptions" />
      </div>
    </div>

    <!-- Criteria Breakdown -->
    <div class="bg-white p-5 rounded-xl shadow-sm">
      <h2 class="text-lg font-semibold text-asaas-blue mb-4">Criteria Breakdown (تفاصيل المعايير)</h2>
      <div v-for="item in criteria" :key="item.id" class="mb-4">
        <div class="flex justify-between mb-1">
          <span class="text-sm font-medium text-gray-700">{{ item.en }} <span class="text-xs text-gray-400">({{ item.ar }})</span></span>
          <span class="text-sm font-bold text-asaas-blue">{{ item.score }}%</span>
        </div>
        <div class="w-full bg-gray-200 rounded-full h-2">
          <div class="bg-asaas-gold h-2 rounded-full transition-all duration-500" :style="{ width: item.score + '%' }"></div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { Line } from 'vue-chartjs'
import { Chart as ChartJS, CategoryScale, LinearScale, PointElement, LineElement, Title, Tooltip, Legend } from 'chart.js'
import { supabase } from '../lib/supabase'

ChartJS.register(CategoryScale, LinearScale, PointElement, LineElement, Title, Tooltip, Legend)

const weeklyScore = ref(0)
const monthlyScore = ref(0)
const termScore = ref(0)

const criteria = ref([
  { id: 1, en: 'Professionalism & Work Ethics', ar: 'الاحترافية وأخلاقيات العمل', score: 0, weight: 15 },
  { id: 2, en: 'Attendance & Punctuality', ar: 'الحضور والالتزام بالمواعيد', score: 0, weight: 10 },
  { id: 3, en: 'Lesson Preparation & Quality', ar: 'تحضير الدروس وجودة التدريس', score: 0, weight: 20 },
  { id: 4, en: 'Classroom Management', ar: 'إدارة الفصل ومشاركة التلاميذ', score: 0, weight: 15 },
  { id: 5, en: 'Assessment & Feedback', ar: 'التقييم والتصحيح والملاحظات', score: 0, weight: 10 },
  { id: 6, en: 'Pupil Progress', ar: 'تقدم التلاميذ والتدخل', score: 0, weight: 10 },
  { id: 7, en: 'Communication & Teamwork', ar: 'التواصل والعمل الجماعي', score: 0, weight: 10 },
  { id: 8, en: 'Islamic Character & Values', ar: 'الخلق الإسلامي والقيم المدرسية', score: 0, weight: 10 },
])

const chartData = ref({
  labels: ['Week 1', 'Week 2', 'Week 3', 'Week 4'],
  datasets: [{
    label: 'Weekly Score (%)',
    backgroundColor: '#f59e0b',
    borderColor: '#1e3a8a',
    data: [75, 82, 78, 85] // Placeholder data for MVP
  }]
})

const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: { legend: { display: false } }
}

onMounted(async () => {
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return

  // Fetch from our new SQL views
  const { data: weekly } = await supabase.from('v_weekly_scores').select('*').eq('teacher_id', user.id).single()
  const { data: monthly } = await supabase.from('v_monthly_scores').select('*').eq('teacher_id', user.id).single()
  const { data: termly } = await supabase.from('v_termly_scores').select('*').eq('teacher_id', user.id).single()

  if (weekly) {
    // Calculate weighted total for the week
    const total = (weekly.attendance_score * 0.10) + (weekly.notes_score * 0.20) + (weekly.observation_score * 0.70)
    weeklyScore.value = Math.round(total)
    
    // Map raw scores to criteria for the progress bars
    criteria.value[1].score = Math.round(weekly.attendance_score)
    criteria.value[2].score = Math.round(weekly.notes_score)
    // Distribute observation score across the 6 observation criteria for visual balance
    const obsScore = Math.round(weekly.observation_score)
    criteria.value[0].score = obsScore
    criteria.value[3].score = obsScore
    criteria.value[4].score = obsScore
    criteria.value[5].score = obsScore
    criteria.value[6].score = obsScore
    criteria.value[7].score = obsScore
  }

  if (monthly) monthlyScore.value = Math.round(monthly.monthly_score || 0)
  if (termly) termScore.value = Math.round(termly.termly_score || 0)
})
</script>