<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, ref, useId, watch } from 'vue'

const props = defineProps({
  modelValue: {
    type: [String, Number],
    default: '',
  },
  options: {
    type: Array,
    default: () => [],
  },
  placeholder: {
    type: String,
    default: 'Pilih...',
  },
  ariaLabel: {
    type: String,
    default: '',
  },
})

const emit = defineEmits(['update:modelValue'])
const componentId = useId()
const root = ref(null)
const input = ref(null)
const dropdown = ref(null)
const isOpen = ref(false)
const query = ref('')
const activeIndex = ref(-1)
const dropdownStyle = ref({})

const selectedOption = computed(() =>
  props.options.find((option) => String(option.value) === String(props.modelValue)),
)
const filteredOptions = computed(() => {
  const search = query.value.trim().toLocaleLowerCase()
  if (!search) return props.options
  return props.options.filter((option) =>
    String(option.label).toLocaleLowerCase().includes(search),
  )
})

watch(filteredOptions, (options) => {
  activeIndex.value = options.length ? 0 : -1
})

function updateDropdownPosition() {
  const element = root.value
  if (!element || !isOpen.value) return

  const bounds = element.getBoundingClientRect()
  const below = window.innerHeight - bounds.bottom
  const above = bounds.top
  const openAbove = below < 200 && above > below
  const availableSpace = Math.max(80, Math.min(240, (openAbove ? above : below) - 8))
  const top = openAbove
    ? Math.max(4, bounds.top - availableSpace - 4)
    : Math.min(bounds.bottom + 4, window.innerHeight - availableSpace - 4)

  dropdownStyle.value = {
    left: `${bounds.left}px`,
    top: `${top}px`,
    width: `${bounds.width}px`,
    maxHeight: `${availableSpace}px`,
  }
}

function openDropdown() {
  if (isOpen.value) return
  isOpen.value = true
  query.value = ''
  activeIndex.value = Math.max(
    0,
    props.options.findIndex((option) => String(option.value) === String(props.modelValue)),
  )
  nextTick(updateDropdownPosition)
}

function closeDropdown() {
  isOpen.value = false
  query.value = ''
  activeIndex.value = -1
}

function toggleDropdown() {
  if (isOpen.value) closeDropdown()
  else openDropdown()
}

function selectOption(option) {
  emit('update:modelValue', option.value)
  closeDropdown()
  input.value?.focus()
}

function onInput(event) {
  if (!isOpen.value) openDropdown()
  query.value = event.target.value
  activeIndex.value = filteredOptions.value.length ? 0 : -1
}

function onKeydown(event) {
  if (event.key === 'ArrowDown' || event.key === 'ArrowUp') {
    event.preventDefault()
    if (!isOpen.value) openDropdown()
    else if (filteredOptions.value.length) {
      const direction = event.key === 'ArrowDown' ? 1 : -1
      const count = filteredOptions.value.length
      activeIndex.value = (activeIndex.value + direction + count) % count
    }
    return
  }

  if (event.key === 'Enter' && isOpen.value && activeIndex.value >= 0) {
    event.preventDefault()
    selectOption(filteredOptions.value[activeIndex.value])
  } else if (event.key === 'Escape') {
    closeDropdown()
  } else if (event.key === 'Tab') {
    closeDropdown()
  }
}

function onDocumentPointerDown(event) {
  if (root.value?.contains(event.target) || dropdown.value?.contains(event.target)) return
  closeDropdown()
}

onMounted(() => {
  document.addEventListener('pointerdown', onDocumentPointerDown)
  window.addEventListener('resize', updateDropdownPosition)
  window.addEventListener('scroll', updateDropdownPosition, true)
})

onBeforeUnmount(() => {
  document.removeEventListener('pointerdown', onDocumentPointerDown)
  window.removeEventListener('resize', updateDropdownPosition)
  window.removeEventListener('scroll', updateDropdownPosition, true)
})
</script>

<template>
  <div ref="root" class="searchable-select">
    <input
      ref="input"
      class="searchable-input"
      type="text"
      role="combobox"
      :value="isOpen ? query : selectedOption?.label ?? ''"
      :placeholder="isOpen ? 'Cari...' : placeholder"
      :aria-label="ariaLabel || undefined"
      aria-autocomplete="list"
      aria-haspopup="listbox"
      :aria-expanded="isOpen"
      :aria-controls="`${componentId}-listbox`"
      :aria-activedescendant="isOpen && activeIndex >= 0 ? `${componentId}-option-${activeIndex}` : undefined"
      autocomplete="off"
      @focus="openDropdown"
      @input="onInput"
      @keydown="onKeydown"
    />
    <button
      type="button"
      class="select-chevron"
      :aria-label="`Tampilkan pilihan${ariaLabel ? ` ${ariaLabel}` : ''}`"
      :aria-expanded="isOpen"
      :aria-controls="`${componentId}-listbox`"
      @pointerdown.prevent
      @click="toggleDropdown"
    >
      <svg viewBox="0 0 20 20"><path d="m5 7 5 5 5-5" /></svg>
    </button>

    <Teleport to="body">
      <div
        v-if="isOpen"
        :id="`${componentId}-listbox`"
        ref="dropdown"
        class="searchable-options"
        role="listbox"
        :style="dropdownStyle"
      >
        <button
          v-for="(option, index) in filteredOptions"
          :id="`${componentId}-option-${index}`"
          :key="String(option.value)"
          class="searchable-option"
          :class="{
            active: index === activeIndex,
            selected: String(option.value) === String(modelValue),
          }"
          type="button"
          role="option"
          :aria-selected="String(option.value) === String(modelValue)"
          @pointerdown.prevent
          @mouseenter="activeIndex = index"
          @click="selectOption(option)"
        >
          {{ option.label }}
        </button>
        <div v-if="!filteredOptions.length" class="searchable-empty">Tidak ada hasil</div>
      </div>
    </Teleport>
  </div>
</template>

<style scoped>
.searchable-select {
  position: relative;
  display: flex;
  align-items: center;
  width: 100%;
  min-width: 0;
}

.searchable-input {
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

.searchable-input::placeholder {
  color: #78847e;
  opacity: 1;
}

.searchable-select:focus-within {
  border-color: var(--aksen);
  box-shadow: 0 0 0 3px rgba(47, 133, 105, 0.14);
}

.select-chevron {
  flex: none;
  display: grid;
  place-items: center;
  width: 18px;
  height: 100%;
  margin-left: 6px;
  padding: 0;
  border: 0;
  background: transparent;
  color: #47665a;
  cursor: pointer;
}

.select-chevron:hover {
  color: var(--ksu-primary-dark);
}

.select-chevron svg {
  width: 16px;
  height: 16px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.8;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.searchable-options {
  position: fixed;
  z-index: 99999;
  overflow: auto;
  padding: 4px;
  border: 1px solid var(--ksu-border);
  border-radius: 6px;
  background: #fff;
  box-shadow: 0 8px 24px rgba(20, 39, 31, 0.2);
}

.searchable-option {
  display: block;
  width: 100%;
  min-height: 34px;
  padding: 7px 10px;
  border: 0;
  border-right: 0;
  border-bottom: 1px solid var(--ksu-border);
  border-radius: 0;
  background: transparent;
  color: #1f2623;
  font: inherit;
  text-align: left;
  cursor: pointer;
}

.searchable-option:last-of-type {
  border-bottom: 0;
}

.searchable-option:hover,
.searchable-option.active {
  background: var(--ksu-accent-soft);
}

.searchable-option.selected {
  color: var(--ksu-primary-dark);
  font-weight: 600;
}

.searchable-empty {
  padding: 10px;
  color: #6b7771;
  text-align: center;
}
</style>
