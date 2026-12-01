<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'
import { CalendarClock, CheckCircle2, ChevronLeft, ChevronRight, ClipboardCheck, Eye, PencilLine, RefreshCw } from '@lucide/vue'
import api from '../services/api'
import PageHeader from '../components/ui/PageHeader.vue'
import StatusBadge from '../components/ui/StatusBadge.vue'
import LoadingState from '../components/ui/LoadingState.vue'
import EmptyState from '../components/ui/EmptyState.vue'
import ErrorBanner from '../components/ui/ErrorBanner.vue'
import StaffSupervisionSessionDialog from '../components/supervision/StaffSupervisionSessionDialog.vue'

const items = ref([])
const loading = ref(true)
const error = ref('')
const failed = ref(false)
const success = ref('')
const page = ref(1)
const lastPage = ref(1)
const total = ref(0)
const selectedSession = ref(null)
let request = 0
const isActive = item => String(item.status || '').toLowerCase() === 'active'
const formatDate = value => {
  if (!value) return 'Not recorded'
  const date = new Date(`${String(value).slice(0, 10)}T12:00:00Z`)
  return Number.isNaN(date.getTime()) ? value : date.toLocaleDateString('en-GB', { day: '2-digit', month: 'short', year: 'numeric', timeZone: 'UTC' })
}

async function loadSessions(targetPage = page.value) {
  const current = ++request
  loading.value = true
  failed.value = false
  error.value = ''
  try {
    const { data } = await api.get('/staff/supervisions', { params: { page: targetPage } })
    if (current !== request) return
    items.value = data.data || []
    page.value = data.current_page || 1
    lastPage.value = data.last_page || 1
    total.value = data.total ?? items.value.length
  } catch (requestError) {
    if (current !== request) return
    failed.value = true
    error.value = requestError.response?.data?.message || 'Your supervision sessions could not be loaded.'
  } finally {
    if (current === request) loading.value = false
  }
}

function completedSession() {
  success.value = 'Your supervision responses have been submitted. You can review them using View answers.'
  loadSessions()
}
onMounted(() => loadSessions(1))
onBeforeUnmount(() => { ++request })
</script>

<template>
  <div>
    <PageHeader title="My supervision" description="Open an assigned session to complete your questions or review your submitted responses.">
      <template #actions><button type="button" :disabled="loading" class="inline-flex items-center gap-2 rounded-xl border border-slate-200 bg-white px-4 py-2.5 text-sm font-extrabold text-brand-blue disabled:opacity-50" @click="loadSessions(1)"><RefreshCw :size="17" /> Refresh sessions</button></template>
    </PageHeader>
    <ErrorBanner :message="error" @dismiss="error = ''" />
    <p v-if="success" role="status" class="mb-5 rounded-2xl border border-emerald-200 bg-emerald-50 px-4 py-3 text-sm font-semibold text-emerald-700">{{ success }}</p>
    <LoadingState v-if="loading" />
    <div v-else-if="failed" class="card p-6"><button type="button" class="rounded-xl bg-brand-blue px-4 py-2.5 text-sm font-extrabold text-white" @click="loadSessions()">Try again</button></div>
    <EmptyState v-else-if="!items.length" title="No supervision sessions" message="Your scheduled sessions will appear here once an administrator generates a supervision for you." :icon="ClipboardCheck" />
    <template v-else>
      <p class="mb-4 text-sm text-slate-500">{{ total }} {{ total === 1 ? 'session' : 'sessions' }} · Most recent scheduled dates first</p>
      <div class="grid gap-4 md:grid-cols-2 xl:grid-cols-3">
        <article v-for="item in items" :key="item.id" class="card flex flex-col p-5">
          <div class="flex items-start justify-between gap-3"><span class="grid h-12 w-12 place-items-center rounded-2xl bg-brand-sky text-brand-blue"><ClipboardCheck :size="23" /></span><StatusBadge :status="item.status" /></div>
          <p class="mt-5 text-xs font-extrabold uppercase tracking-wider text-slate-400">Scheduled date</p>
          <p class="mt-2 flex items-center gap-2 font-black text-brand-navy"><CalendarClock :size="18" class="text-brand-orange" /> {{ formatDate(item.next_supervision_date) }}</p>
          <div class="mb-5 mt-5 flex items-center justify-between border-t border-slate-100 pt-4 text-sm"><span class="font-semibold text-slate-500">Answers recorded</span><span class="flex items-center gap-1.5 font-extrabold text-brand-blue"><CheckCircle2 :size="16" /> {{ item.answers_count || 0 }}</span></div>
          <button type="button" class="mt-auto inline-flex items-center justify-center gap-2 rounded-xl bg-brand-blue px-4 py-3 text-sm font-extrabold text-white hover:bg-brand-blue-dark" @click="selectedSession = item"><component :is="isActive(item) ? PencilLine : Eye" :size="17" />{{ isActive(item) ? (item.answers_count ? 'Continue supervision' : 'Start supervision') : 'View answers' }}</button>
        </article>
      </div>
      <nav v-if="lastPage > 1" aria-label="Supervision history pages" class="mt-6 flex flex-wrap items-center justify-between gap-3 rounded-2xl bg-white p-4">
        <button type="button" :disabled="page <= 1" class="inline-flex items-center gap-1 rounded-xl px-3 py-2 text-sm font-bold text-brand-blue disabled:opacity-40" @click="loadSessions(page - 1)"><ChevronLeft :size="17" /> Previous</button>
        <span class="text-sm font-bold text-slate-500">Page {{ page }} of {{ lastPage }}</span>
        <button type="button" :disabled="page >= lastPage" class="inline-flex items-center gap-1 rounded-xl px-3 py-2 text-sm font-bold text-brand-blue disabled:opacity-40" @click="loadSessions(page + 1)">Next <ChevronRight :size="17" /></button>
      </nav>
    </template>
    <StaffSupervisionSessionDialog :session="selectedSession" @close="selectedSession = null" @completed="completedSession" />
  </div>
</template>
