<script setup>
import { reactive } from 'vue'
import DateInput from '../DateInput.vue'
import SearchableSelect from '../SearchableSelect.vue'
import NumericInput from '../NumericInput.vue'

const props = defineProps({
  memberOptions: { type: Array, default: () => [] },
  defaultMemberNo: { type: String, default: '' },
  initialDate: { type: String, default: '' },
})

const emit = defineEmits(['save'])

const form = reactive({
  anggota: props.defaultMemberNo || (props.memberOptions[0]?.value ?? ''),
  jenis: 'Sukarela',
  tanggal: props.initialDate,
  jumlah: '',
  ket: '',
})

function handleSave() {
  emit('save', { ...form })
}
</script>

<template>
  <div class="compact-form">
    <label class="f full">
      <span>Anggota</span>
      <SearchableSelect v-model="form.anggota" :options="memberOptions" placeholder="Cari nomor atau nama anggota..." />
    </label>
    <label class="f">
      <span>Jenis setoran</span>
      <select v-model="form.jenis" class="inp">
        <option value="Pokok">Pokok</option>
        <option value="Wajib">Wajib</option>
        <option value="Sukarela">Sukarela</option>
      </select>
    </label>
    <label class="f">
      <span>Tanggal</span>
      <DateInput v-model="form.tanggal" class="inp" />
    </label>
    <label class="f full">
      <span>Jumlah (Rp)</span>
      <NumericInput v-model="form.jumlah" class="inp" placeholder="0" />
    </label>
    <label class="f full">
      <span>Keterangan</span>
      <input v-model="form.ket" class="inp" type="text" placeholder="Keterangan transaksi (opsional)" />
    </label>
    <div class="form-actions full">
      <button class="btn btn-primary" type="button" @click="handleSave">Simpan Setoran</button>
    </div>
  </div>
</template>

<style scoped>
.compact-form {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  padding: 16px;
}
.f {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.f.full {
  grid-column: span 2;
}
.f span {
  font-size: 12px;
  font-weight: 500;
  color: #374151;
}
.inp {
  padding: 8px 12px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-size: 14px;
  outline: none;
  transition: border-color 0.2s;
  background-color: white;
}
.inp:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 2px rgba(59, 130, 246, 0.15);
}
.form-actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 8px;
}
.btn {
  padding: 8px 16px;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  border: none;
}
.btn-primary {
  background-color: #3b82f6;
  color: white;
}
.btn-primary:hover {
  background-color: #2563eb;
}
</style>
