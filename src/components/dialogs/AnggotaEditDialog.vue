<script setup>
import { reactive, watch } from 'vue'
import DateInput from '../DateInput.vue'
import SearchableSelect from '../SearchableSelect.vue'

const props = defineProps({
  memberData: { type: Object, default: () => ({}) },
  memberOptions: { type: Array, default: () => [] },
})

const emit = defineEmits(['save'])

const form = reactive({
  no: props.memberData.no || '',
  tanggalGabung: props.memberData.tanggalGabung || '',
  nik: props.memberData.nik || '',
  nama: props.memberData.nama || '',
  tempat: props.memberData.tempat || '',
  lahir: props.memberData.tanggalLahir || '',
  alamat: props.memberData.alamat || '',
  hp: props.memberData.hp || '',
  pekerjaan: props.memberData.pekerjaan || '',
  pokok: String(props.memberData.pokok || ''),
  wajib: String(props.memberData.wajib || ''),
})

watch(() => props.memberData, (val) => {
  if (!val) return
  form.no = val.no || ''
  form.tanggalGabung = val.tanggalGabung || ''
  form.nik = val.nik || ''
  form.nama = val.nama || ''
  form.tempat = val.tempat || ''
  form.lahir = val.tanggalLahir || ''
  form.alamat = val.alamat || ''
  form.hp = val.hp || ''
  form.pekerjaan = val.pekerjaan || ''
  form.pokok = String(val.pokok || '')
  form.wajib = String(val.wajib || '')
}, { deep: true })

function handleSave() {
  emit('save', { ...form })
}
</script>

<template>
  <div class="compact-form">
    <label class="f">
      <span>Pilih Anggota</span>
      <SearchableSelect v-model="form.no" :options="memberOptions" placeholder="Cari nama / nomor anggota..." />
    </label>
    <label class="f">
      <span>Nomor Anggota</span>
      <input v-model="form.no" class="inp" type="text" readonly disabled />
    </label>
    <label class="f">
      <span>Tanggal Gabung</span>
      <DateInput v-model="form.tanggalGabung" class="inp" />
    </label>
    <label class="f">
      <span>NIK (KTP)</span>
      <input v-model="form.nik" class="inp" type="text" maxlength="16" />
    </label>
    <label class="f full">
      <span>Nama Lengkap</span>
      <input v-model="form.nama" class="inp" type="text" />
    </label>
    <label class="f">
      <span>Tempat Lahir</span>
      <input v-model="form.tempat" class="inp" type="text" />
    </label>
    <label class="f">
      <span>Tanggal Lahir</span>
      <DateInput v-model="form.lahir" class="inp" />
    </label>
    <label class="f full">
      <span>Alamat</span>
      <input v-model="form.alamat" class="inp" type="text" />
    </label>
    <label class="f">
      <span>No. HP</span>
      <input v-model="form.hp" class="inp" type="text" />
    </label>
    <label class="f">
      <span>Pekerjaan</span>
      <input v-model="form.pekerjaan" class="inp" type="text" />
    </label>
    <label class="f">
      <span>Simpanan Pokok (Rp)</span>
      <input v-model="form.pokok" class="inp" type="text" />
    </label>
    <label class="f">
      <span>Simpanan Wajib (Rp)</span>
      <input v-model="form.wajib" class="inp" type="text" />
    </label>
    <div class="form-actions full">
      <button class="btn btn-primary" type="button" @click="handleSave">Simpan Perubahan</button>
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
