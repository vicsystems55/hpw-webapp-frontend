<script setup>
import { computed, nextTick, onBeforeUnmount, ref, watch } from 'vue'
import { CalendarPlus, X } from '@lucide/vue'
import api from '../../services/api'

const props = defineProps({
  open: { type: Boolean, default: false },
  staffId: { type: [String, Number], required: true },
  staffName: { type: String, default: '' },
})
const emit = defineEmits(['close', 'generated'])
const dialog = ref(null)
const month = ref('')
const saving = ref(false)
const error = ref('')
const monthLabel = computed(() => /^\d{4}-\d{2}$/.test(month.value)
  ? new Date(`${month.value}-01T12:00:00Z`).toLocaleDateString('en-GB', { month: 'long', year: 'numeric', timeZone: 'UTC' }) : 'the selected month')
let request = 0
let disposed = false
let returnFocus = null

function currentMonth() {
  const parts = new Intl.DateTimeFormat('en-GB', { timeZone: 'Europe/London', year: 'numeric', month: '2-digit' }).formatToParts(new Date())
  return `${parts.find(part => part.type === 'year').value}-${parts.find(part => part.type === 'month').value}`
}

function restoreFocus() {
  const target = returnFocus
  returnFocus = null
  nextTick(() => { if (target?.isConnected) target.focus() })
}

function close() {
  if (saving.value) return
  ++request
  dialog.value?.close()
  restoreFocus()
  emit('close')
}

async function generate() {
  if (saving.value || !props.open || !/^\d{4}-(0[1-9]|1[0-2])$/.test(month.value)) return
  const current = ++request
  const staffId = props.staffId
  saving.value = true
  error.value = ''
  try {
    const { data } = await api.post(`/admin/staff-records/${staffId}/supervisions`, { month: month.value })
    if (disposed || current !== request) return
    saving.value = false
    emit('generated', data)
  } catch (requestError) {
    if (disposed || current !== request) return
    const errors = requestError.response?.data?.errors
    error.value = (errors ? Object.values(errors).flat()[0] : requestError.response?.data?.message) || 'The supervision could not be generated. Please try again.'
  } finally {
    if (!disposed && current === request) saving.value = false
  }
}

watch(() => [props.open, props.staffId], async ([open]) => {
  const current = ++request
  error.value = ''
  saving.value = false
  if (!open) {
    dialog.value?.close()
    restoreFocus()
    return
  }
  month.value = currentMonth()
  if (!dialog.value?.open && !returnFocus) returnFocus = document.activeElement
  await nextTick()
  if (!disposed && current === request && !dialog.value?.open) dialog.value?.showModal()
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
    <dialog ref="dialog" class="generate-supervision-dialog m-auto max-h-[90dvh] w-[calc(100%_-_2rem)] max-w-lg overflow-y-auto rounded-3xl bg-white p-5 text-brand-navy shadow-2xl sm:p-7" aria-labelledby="generate-supervision-title" @cancel.prevent="close" @click="event => event.target === dialog && close()">
      <header class="flex items-start justify-between gap-4">
        <div><p class="text-xs font-extrabold uppercase tracking-widest text-brand-orange">Staff development</p><h2 id="generate-supervision-title" class="mt-1 text-xl font-black">Generate supervision</h2><p class="mt-2 text-sm font-bold text-brand-blue">{{ staffName }}</p></div>
        <button type="button" aria-label="Close generate supervision" :disabled="saving" class="rounded-xl p-2 text-slate-400 hover:bg-slate-100 disabled:opacity-40" @click="close"><X :size="21" /></button>
      </header>
      <form class="mt-5" @submit.prevent="generate">
        <label class="block text-sm font-extrabold">Supervision month<input v-model="month" type="month" required :disabled="saving" class="mt-2 block w-full rounded-xl border border-slate-200 bg-white px-4 py-3 text-sm outline-none focus:border-brand-blue disabled:opacity-60" /></label>
        <p class="mt-4 rounded-xl bg-brand-sky p-4 text-sm leading-6 text-slate-600">Create a session for {{ monthLabel }} using the supervision question bank. This staff member can open and complete it from <strong>My supervision</strong>.</p>
        <p class="mt-3 text-xs leading-6 text-slate-500">If a session already exists for this month, it will be kept with its existing answers and completion status.</p>
        <p v-if="error" role="alert" class="mt-4 rounded-xl bg-red-50 p-3 text-sm font-semibold text-red-700">{{ error }}</p>
        <footer class="mt-6 flex flex-wrap justify-end gap-3 border-t border-slate-100 pt-4">
          <button type="button" :disabled="saving" class="rounded-xl px-4 py-2.5 text-sm font-extrabold text-slate-500 hover:bg-slate-100 disabled:opacity-40" @click="close">Cancel</button>
          <button type="submit" :disabled="saving || !month" class="inline-flex items-center gap-2 rounded-xl bg-brand-blue px-4 py-2.5 text-sm font-extrabold text-white disabled:opacity-50"><CalendarPlus :size="18" />{{ saving ? 'Generating…' : 'Generate supervision' }}</button>
        </footer>
      </form>
    </dialog>
  </Teleport>
</template>

<style>
.generate-supervision-dialog { border: 0; }
.generate-supervision-dialog::backdrop { background: rgb(16 42 67 / 65%); backdrop-filter: blur(4px); }
</style>
