<script setup>
import { computed, nextTick, onBeforeUnmount, ref, watch } from 'vue'
import { CalendarClock, CheckCircle2, ClipboardCheck, RefreshCw, Send, X } from '@lucide/vue'
import api from '../../services/api'
import { useAuthStore } from '../../stores/auth'
import LoadingState from '../ui/LoadingState.vue'
import EmptyState from '../ui/EmptyState.vue'
import StatusBadge from '../ui/StatusBadge.vue'

const props = defineProps({ session: { type: Object, default: null } })
const emit = defineEmits(['close', 'completed'])
const auth = useAuthStore()
const dialog = ref(null)
const schedule = ref(null)
const questions = ref([])
const form = ref({})
const baseline = ref('{}')
const loading = ref(false)
const saving = ref(false)
const editable = ref(false)
const loadError = ref('')
const submitError = ref('')
const fieldErrors = ref({})
const confirmDiscard = ref(false)
let request = 0
let disposed = false
let returnFocus = null
const completed = computed(() => String(schedule.value?.status || props.session?.status || '').toLowerCase() === 'completed')
const readOnly = computed(() => Boolean(schedule.value) && !editable.value)
const canComplete = computed(() => auth.hasPermission('supervision.complete-own') && editable.value)
const dirty = computed(() => editable.value && JSON.stringify(form.value) !== baseline.value)
const answeredCount = computed(() => questions.value.filter(question => String(form.value[question.id] || '').trim()).length)
const answerGroups = computed(() => {
  const groups = new Map()
  for (const answer of schedule.value?.answers || []) {
    const id = String(answer.supervision_question_id)
    if (!groups.has(id)) groups.set(id, { id, answers: [] })
    groups.get(id).answers.push(answer)
  }
  return [...groups.values()]
})
const formatDate = value => {
  if (!value) return 'Not recorded'
  const date = new Date(`${String(value).slice(0, 10)}T12:00:00Z`)
  return Number.isNaN(date.getTime()) ? value : date.toLocaleDateString('en-GB', { day: '2-digit', month: 'short', year: 'numeric', timeZone: 'UTC' })
}
const optionsFor = question => ['a', 'b', 'd', 'e'].map(key => ({ key, text: question[`option_${key}`] })).filter(option => String(option.text || '').trim())

function restoreFocus() {
  const target = returnFocus
  returnFocus = null
  nextTick(() => { if (target?.isConnected) target.focus() })
}
function close() {
  if (saving.value) return
  ++request
  dialog.value?.close()
  schedule.value = null
  questions.value = []
  form.value = {}
  baseline.value = '{}'
  editable.value = false
  confirmDiscard.value = false
  restoreFocus()
  emit('close')
}
function requestClose() {
  if (saving.value) return
  if (dirty.value) { confirmDiscard.value = true; return }
  close()
}

async function loadSession(id, current = ++request) {
  loading.value = true
  loadError.value = ''
  submitError.value = ''
  fieldErrors.value = {}
  schedule.value = null
  editable.value = false
  questions.value = []
  form.value = {}
  baseline.value = '{}'
  try {
    const { data } = await api.get(`/staff/supervisions/${id}`)
    if (disposed || current !== request) return
    if (!data.data || String(data.data.id) !== String(id)) throw new Error('This supervision session could not be identified.')
    schedule.value = data.data
    editable.value = data.editable !== false && String(schedule.value.status || '').toLowerCase() === 'active'
    questions.value = editable.value && Array.isArray(data.questions) ? data.questions : []
    const saved = new Map()
    for (const answer of schedule.value.answers || []) saved.set(String(answer.supervision_question_id), String(answer.answer ?? ''))
    form.value = Object.fromEntries(questions.value.map(question => [question.id, saved.get(String(question.id)) || '']))
    baseline.value = JSON.stringify(form.value)
  } catch (requestError) {
    if (disposed || current !== request) return
    loadError.value = requestError.response?.status === 404 ? 'This supervision session could not be found.' : (requestError.response?.data?.message || requestError.message || 'The session could not be loaded.')
  } finally {
    if (!disposed && current === request) loading.value = false
  }
}

async function submitAnswers() {
  if (saving.value || !canComplete.value || !questions.value.length) return
  const errors = {}
  for (const question of questions.value) {
    const value = String(form.value[question.id] ?? '')
    if (!value.trim()) errors[question.id] = 'Enter a response to this question.'
    else if (value.length > 10000) errors[question.id] = 'Keep this response within 10,000 characters.'
  }
  fieldErrors.value = errors
  submitError.value = ''
  if (Object.keys(errors).length) {
    submitError.value = 'Please answer every question before completing your supervision.'
    await nextTick()
    dialog.value?.querySelector('[aria-invalid="true"]')?.focus()
    return
  }
  const current = request
  saving.value = true
  try {
    const { data } = await api.post(`/staff/supervisions/${schedule.value.id}/answers`, { answers: questions.value.map(question => ({ supervision_question_id: Number(question.id), answer: String(form.value[question.id]) })) })
    if (disposed || current !== request) return
    if (!data.data || String(data.data.id) !== String(schedule.value.id)) throw new Error('The submitted session could not be confirmed. Refresh your session list to check its status.')
    schedule.value = data.data
    editable.value = false
    questions.value = []
    form.value = {}
    baseline.value = '{}'
    confirmDiscard.value = false
    emit('completed', data.data)
  } catch (requestError) {
    if (disposed || current !== request) return
    const validation = requestError.response?.data?.errors || {}
    for (const [key, messages] of Object.entries(validation)) {
      const match = key.match(/^answers\.(\d+)\.answer$/)
      const question = match && questions.value[Number(match[1])]
      if (question) fieldErrors.value[question.id] = Array.isArray(messages) ? messages[0] : messages
    }
    submitError.value = Object.values(validation).flat()[0] || requestError.response?.data?.message || requestError.message || 'Your responses could not be submitted. Your typed answers are still here.'
  } finally {
    if (!disposed && current === request) saving.value = false
  }
}

watch(() => props.session?.id, async id => {
  const current = ++request
  confirmDiscard.value = false
  saving.value = false
  if (id == null) { dialog.value?.close(); restoreFocus(); return }
  if (!dialog.value?.open && !returnFocus) returnFocus = document.activeElement
  await nextTick()
  if (disposed || current !== request) return
  if (!dialog.value?.open) dialog.value?.showModal()
  await loadSession(id, current)
}, { immediate: true, flush: 'post' })
onBeforeUnmount(() => {
  disposed = true
  ++request
  dialog.value?.close()
  restoreFocus()
})
</script>

<template>
  <Teleport to="body">
    <dialog ref="dialog" class="staff-supervision-dialog m-auto max-h-[92dvh] w-[calc(100%_-_2rem)] max-w-3xl overflow-y-auto rounded-3xl bg-white p-5 text-brand-navy shadow-2xl sm:p-7" aria-labelledby="staff-supervision-title" @cancel.prevent="requestClose" @click="event => event.target === dialog && requestClose()">
      <header class="flex items-start justify-between gap-4"><div><p class="text-xs font-extrabold uppercase tracking-widest text-brand-orange">My supervision</p><h2 id="staff-supervision-title" class="mt-1 text-xl font-black">{{ readOnly || completed ? 'Your saved responses' : 'Complete your supervision' }}</h2><p class="mt-2 flex items-center gap-2 text-sm text-slate-500"><CalendarClock :size="16" /> Scheduled {{ formatDate(schedule?.next_supervision_date || session?.next_supervision_date) }}</p></div><button type="button" :disabled="saving" autofocus aria-label="Close supervision" class="shrink-0 rounded-xl p-2 text-slate-400 hover:bg-slate-100 disabled:opacity-40" @click="requestClose"><X :size="21" /></button></header>
      <div v-if="confirmDiscard" role="alert" class="my-5 rounded-2xl border border-amber-200 bg-amber-50 p-4"><h3 class="text-sm font-extrabold text-amber-900">Discard your unsent answers?</h3><p class="mt-1 text-sm text-amber-800">Your answers are saved only when you complete the supervision.</p><div class="mt-3 flex flex-wrap gap-3"><button type="button" :disabled="saving" class="rounded-xl bg-white px-3 py-2 text-sm font-extrabold text-brand-blue disabled:opacity-40" @click="confirmDiscard = false">Continue editing</button><button type="button" :disabled="saving" class="rounded-xl px-3 py-2 text-sm font-extrabold text-red-700 disabled:opacity-40" @click="close">Discard and close</button></div></div>
      <LoadingState v-if="loading" class="mt-5" />
      <div v-else-if="loadError" class="mt-5 rounded-2xl bg-red-50 p-4"><p role="alert" class="text-sm font-semibold text-red-700">{{ loadError }}</p><button type="button" class="mt-3 inline-flex items-center gap-2 rounded-xl bg-white px-3 py-2 text-sm font-extrabold text-brand-blue" @click="loadSession(session.id)"><RefreshCw :size="16" /> Try again</button></div>
      <template v-else-if="schedule">
        <div class="mt-4 flex flex-wrap items-center gap-3 text-xs text-slate-500"><StatusBadge :status="schedule.status" /><span>Session #{{ schedule.id }}</span><span v-if="!readOnly">{{ answeredCount }} of {{ questions.length }} questions answered</span></div>
        <template v-if="readOnly">
          <p role="status" class="mt-5 flex items-start gap-2 rounded-xl bg-emerald-50 p-4 text-sm font-semibold text-emerald-700"><CheckCircle2 :size="19" class="shrink-0" /> {{ completed ? 'This supervision is completed. Your saved responses are read-only.' : 'This supervision is closed for submissions. Your saved responses are read-only.' }}</p>
          <p v-if="answerGroups.length" class="mt-3 text-xs leading-6 text-slate-500">Question wording is shown from the available question bank and may have changed since submission. The scheduled date is not a verified completion date.</p>
          <EmptyState v-if="!answerGroups.length" class="mt-5" title="No saved responses available" message="No saved responses are available for this closed session. Contact your administrator if you need help locating the record." :icon="ClipboardCheck" />
          <section v-for="(group, index) in answerGroups" :key="group.id" class="mt-6 border-t border-slate-100 pt-5"><p class="text-[10px] font-extrabold uppercase tracking-wider text-brand-blue">Question {{ index + 1 }}</p><div v-for="(answer, answerIndex) in group.answers" :key="answer.id" class="mt-3"><h3 class="whitespace-pre-wrap break-words text-sm font-extrabold leading-6">{{ answer.questions?.question || 'Original question wording unavailable' }}</h3><div class="mt-2 rounded-xl border-l-4 border-sky-100 bg-slate-50 px-4 py-3"><p v-if="group.answers.length > 1" class="mb-2 text-xs font-extrabold text-amber-700">Saved response {{ answerIndex + 1 }} of {{ group.answers.length }}</p><p class="whitespace-pre-wrap break-words text-sm leading-7 text-slate-700">{{ answer.answer == null || answer.answer === '' ? 'No response text recorded.' : answer.answer }}</p><p class="mt-3 text-[10px] leading-5 text-slate-400">Saved {{ answer.created_at || 'date not recorded' }}</p></div></div></section>
        </template>
        <template v-else>
          <EmptyState v-if="!questions.length" class="mt-5" title="No questions available" message="Your administrator needs to add supervision questions before you can complete this session." :icon="ClipboardCheck" />
          <form v-else class="mt-5" @submit.prevent="submitAnswers">
            <p class="rounded-xl bg-brand-sky p-4 text-sm leading-6 text-slate-600">Answer every question, then choose Complete supervision to submit your responses. Submitted responses become read-only. Answers are not saved while you type.</p>
            <p v-if="!canComplete" class="mt-3 rounded-xl bg-amber-50 p-4 text-sm font-semibold text-amber-800">Your account does not have permission to submit this supervision. Contact your administrator.</p>
            <div v-for="(question, index) in questions" :key="question.id" class="mt-6 border-t border-slate-100 pt-5"><label :for="`supervision-question-${question.id}`" class="block whitespace-pre-wrap break-words text-sm font-extrabold leading-6"><span class="mb-1 block text-[10px] uppercase tracking-wider text-brand-blue">Question {{ index + 1 }} of {{ questions.length }}</span>{{ question.question }} <span class="text-brand-orange">*</span></label><ul v-if="optionsFor(question).length" class="my-3 space-y-1 text-xs leading-5 text-slate-500"><li v-for="option in optionsFor(question)" :key="option.key">{{ option.key.toUpperCase() }}. {{ option.text }}</li></ul><textarea :id="`supervision-question-${question.id}`" v-model="form[question.id]" :disabled="saving || !canComplete" required maxlength="10000" rows="4" :aria-invalid="Boolean(fieldErrors[question.id])" :aria-describedby="`supervision-help-${question.id}`" class="mt-3 block w-full rounded-xl border bg-white px-3 py-3 text-sm leading-6 text-slate-700 outline-none focus:border-brand-blue disabled:bg-slate-50" :class="fieldErrors[question.id] ? 'border-red-400' : 'border-slate-200'" /><p :id="`supervision-help-${question.id}`" class="mt-2 text-xs" :class="fieldErrors[question.id] ? 'font-semibold text-red-700' : 'text-slate-400'">{{ fieldErrors[question.id] || `${String(form[question.id] || '').length.toLocaleString()} / 10,000 characters` }}</p></div>
            <p v-if="submitError" role="alert" class="mt-5 rounded-xl bg-red-50 p-4 text-sm font-semibold text-red-700">{{ submitError }}</p>
            <div class="mt-6 flex flex-wrap justify-end gap-3 border-t border-slate-100 pt-5"><button type="button" :disabled="saving" class="rounded-xl px-4 py-3 text-sm font-extrabold text-slate-500 disabled:opacity-40" @click="requestClose">Close</button><button v-if="canComplete" type="submit" :disabled="saving" class="inline-flex items-center gap-2 rounded-xl bg-brand-blue px-4 py-3 text-sm font-extrabold text-white disabled:opacity-50"><Send :size="17" />{{ saving ? 'Submitting…' : 'Complete supervision' }}</button></div>
          </form>
        </template>
        <footer v-if="readOnly || !questions.length" class="mt-6 flex justify-end border-t border-slate-100 pt-4"><button type="button" class="rounded-xl bg-brand-blue px-4 py-2.5 text-sm font-extrabold text-white" @click="requestClose">Close session</button></footer>
      </template>
    </dialog>
  </Teleport>
</template>

<style>
.staff-supervision-dialog { border: 0; }
.staff-supervision-dialog::backdrop { background: rgb(16 42 67 / 65%); backdrop-filter: blur(4px); }
</style>
