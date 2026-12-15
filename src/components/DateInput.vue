<script setup>
import { computed, nextTick, ref, watch } from 'vue'
import { toNativeDate } from '../utils/date.js'

const props = defineProps({
  modelValue: {
    type: String,
    default: '',
  },
})

const emit = defineEmits(['update:modelValue'])
const textInput = ref(null)
const pickerInput = ref(null)
const acceptedValue = ref(props.modelValue)
const pickerValue = computed(() => toNativeDate(props.modelValue))
const dateError = computed(() => getDateError(props.modelValue))

watch(() => props.modelValue, (value) => {
  acceptedValue.value = value
})

function getDateError(value) {
  if (!value) return ''
  if (!/^\d{2}\/\d{2}\/\d{4}$/.test(value)) return 'Masukkan tanggal lengkap dengan format dd/mm/yyyy.'
  if (!toNativeDate(value)) return 'Tanggal tidak valid.'
  return ''
}

function canBeDatePrefix(value) {
  const digits = value.replace(/\D/g, '').slice(0, 8)
  if (digits.length >= 1 && Number(digits[0]) > 3) return false

  const day = Number(digits.slice(0, 2))
  if (digits.length >= 2 && (day < 1 || day > 31)) return false
  if (digits.length >= 3 && Number(digits[2]) > 1) return false

  const month = Number(digits.slice(2, 4))
  if (digits.length >= 4 && (month < 1 || month > 12)) return false

  if (digits.length >= 4) {
    const daysInMonth = [31, 29, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]
    if (day > daysInMonth[month - 1]) return false
  }

  return digits.length < 8 || Boolean(toNativeDate(formatDigits(digits)))
}

function formatDigits(value) {
  const digits = value.replace(/\D/g, '').slice(0, 8)
  if (digits.length > 4) return `${digits.slice(0, 2)}/${digits.slice(2, 4)}/${digits.slice(4)}`
  if (digits.length > 2) return `${digits.slice(0, 2)}/${digits.slice(2)}`
  return digits
}

function onBeforeInput(event) {
  if (!event.inputType.startsWith('insert') || event.data === null) return

  const input = event.target
  const start = input.selectionStart ?? input.value.length
  const end = input.selectionEnd ?? start
  const currentDigits = input.value.replace(/\D/g, '')
  const digitsBeforeStart = input.value.slice(0, start).replace(/\D/g, '').length
  const digitsBeforeEnd = input.value.slice(0, end).replace(/\D/g, '').length
  const insertedDigits = event.data.replace(/\D/g, '')
  const candidate = currentDigits.slice(0, digitsBeforeStart)
    + insertedDigits
    + currentDigits.slice(digitsBeforeEnd)

  if (!canBeDatePrefix(candidate)) event.preventDefault()
}

function onTextInput(event) {
  const input = event.target
  const rawValue = input.value
  const cursor = input.selectionStart ?? rawValue.length
  const digitsBeforeCursor = rawValue.slice(0, cursor).replace(/\D/g, '').length
  const formatted = formatDigits(rawValue)
  if (!canBeDatePrefix(formatted)) {
    input.value = acceptedValue.value
    input.setSelectionRange(input.value.length, input.value.length)
    return
  }

  input.value = formatted
  acceptedValue.value = formatted
  input.setCustomValidity(getDateError(formatted))
  emit('update:modelValue', formatted)

  nextTick(() => {
    let position = 0
    let digitsSeen = 0
    while (position < formatted.length && digitsSeen < digitsBeforeCursor) {
      if (/\d/.test(formatted[position])) digitsSeen += 1
      position += 1
    }
    if (formatted[position] === '/') position += 1
    textInput.value?.setSelectionRange(position, position)
  })
}

function onPickerChange(event) {
  const [year, month, day] = event.target.value.split('-')
  const formatted = event.target.value ? `${day}/${month}/${year}` : ''
  acceptedValue.value = formatted
  textInput.value?.setCustomValidity('')
  emit('update:modelValue', formatted)
}

function showDatePicker() {
  const picker = pickerInput.value
  if (!picker) return

  if (typeof picker.showPicker === 'function') picker.showPicker()
  else {
    picker.focus()
    picker.click()
  }
}

</script>

<template>
  <div class="date-input">
    <input
      ref="textInput"
      class="date-text"
      type="text"
      :value="modelValue"
      placeholder="dd/mm/yyyy"
      inputmode="numeric"
      maxlength="10"
      autocomplete="off"
      :aria-invalid="Boolean(dateError)"
      :title="dateError"
      @beforeinput="onBeforeInput"
      @input="onTextInput"
    />
    <button
      class="date-trigger"
      type="button"
      title="Pilih tanggal"
      aria-label="Pilih tanggal"
      @click="showDatePicker"
    >
      <svg viewBox="0 0 24 24">
        <path d="M7 3v3 M17 3v3 M4 8h16 M5 5h14a1 1 0 0 1 1 1v13H4V6a1 1 0 0 1 1-1z" />
      </svg>
    </button>
    <input
      ref="pickerInput"
      class="date-picker"
      type="date"
      :value="pickerValue"
      aria-label="Pilih tanggal"
      aria-hidden="true"
      tabindex="-1"
      @change="onPickerChange"
    />
  </div>
</template>

<style scoped>
.date-input {
  position: relative;
  display: flex;
  align-items: center;
  width: 100%;
}

.date-text {
  flex: 1;
  width: 0;
  height: 100%;
  min-width: 0;
  border: 0;
  padding: 0;
  outline: 0;
  background: transparent;
  color: inherit;
  font: inherit;
}

.date-text::placeholder {
  color: #78847e;
  opacity: 1;
}

.date-trigger {
  flex: none;
  display: grid;
  place-items: center;
  width: 28px;
  height: 100%;
  margin-right: -8px;
  padding: 0;
  border: 0;
  border-radius: 4px;
  background: transparent;
  color: #47665a;
  cursor: pointer;
}

.date-trigger:hover {
  background: #e8f1ed;
}

.date-trigger:focus-visible {
  outline: 2px solid var(--aksen);
  outline-offset: -2px;
}

.date-trigger svg {
  width: 18px;
  height: 18px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.7;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.date-picker {
  position: absolute;
  top: 50%;
  right: 4px;
  width: 1px;
  height: 1px;
  padding: 0;
  border: 0;
  opacity: 0;
  pointer-events: none;
  clip-path: inset(50%);
  transform: translateY(-50%);
}

.date-input:focus-within {
  border-color: var(--aksen);
  box-shadow: 0 0 0 3px rgba(15, 128, 106, 0.12);
}

.date-input:has(.date-text[aria-invalid="true"]) {
  border-color: #c43d3d;
}
</style>
