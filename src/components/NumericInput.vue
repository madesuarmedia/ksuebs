<script setup>
import { nextTick, ref } from 'vue'

const props = defineProps({
  modelValue: {
    type: String,
    default: '',
  },
  placeholder: {
    type: String,
    default: '0',
  },
})

const emit = defineEmits(['update:modelValue'])
const textInput = ref(null)

function formatNumber(value) {
  const [integerPart, ...decimalParts] = value.split(',')
  const integerDigits = integerPart.replace(/\D/g, '')
  const decimalDigits = decimalParts.join('').replace(/\D/g, '').slice(0, 2)
  const groupedInteger = integerDigits.replace(/\B(?=(\d{3})+(?!\d))/g, '.')

  if (!decimalParts.length) return groupedInteger
  return `${groupedInteger || '0'},${decimalDigits}`
}

function countValueCharacters(value) {
  return (value.match(/[\d,]/g) || []).length
}

function getCursorPosition(value, characterCount) {
  if (!characterCount) return 0

  let seen = 0
  for (let index = 0; index < value.length; index += 1) {
    if (/[\d,]/.test(value[index])) seen += 1
    if (seen === characterCount) return index + 1
  }
  return value.length
}

function onInput(event) {
  const input = event.target
  const rawValue = input.value
  const cursor = input.selectionStart ?? rawValue.length
  const charactersBeforeCursor = countValueCharacters(rawValue.slice(0, cursor))
  const formatted = formatNumber(rawValue)
  input.value = formatted
  emit('update:modelValue', formatted)

  nextTick(() => {
    const position = getCursorPosition(formatted, charactersBeforeCursor)
    textInput.value?.setSelectionRange(position, position)
  })
}
</script>

<template>
  <div class="numeric-input">
    <input
      ref="textInput"
      class="numeric-text"
      type="text"
      :value="props.modelValue"
      inputmode="decimal"
      autocomplete="off"
      :placeholder="props.placeholder"
      @input="onInput"
    />
  </div>
</template>

<style scoped>
.numeric-input {
  display: flex;
  align-items: center;
  width: 100%;
}

.numeric-text {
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
  text-align: right;
}

.numeric-text::placeholder {
  color: #78847e;
  opacity: 1;
}
</style>
