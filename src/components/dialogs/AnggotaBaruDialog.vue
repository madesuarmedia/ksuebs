<script setup>
import { reactive } from 'vue'
import DateInput from '../DateInput.vue'

const props = defineProps({
  initialNik: { type: String, default: '' },
  initialTanggalGabung: { type: String, default: '' },
})

const emit = defineEmits(['save'])

const form = reactive({
  tanggalGabung: props.initialTanggalGabung,
  nik: props.initialNik,
  nama: '',
  tempat: '',
  lahir: '',
  alamat: '',
  hp: '',
  pekerjaan: '',
  pokok: '500000',
  wajib: '100000',
})

function handleSave() {
  emit('save', { ...form })
}
</script>

<template>
  <div class="compact-form">
    <label class="f">
      <span>Tanggal gabung</span>
      <DateInput v-model="form.tanggalGabung" class="inp" />
    </label>
    <label class="f">
      <span>NIK (KTP)</span>
      <input v-model="form.nik" class="inp" type="text" placeholder="16 digit NIK" maxlength="16" />
    </label>
    <label class="f full">
      <span>Nama lengkap</span>
      <input v-model="form.nama" class="inp" type="text" placeholder="Nama lengkap sesuai KTP" />
    </label>
    <label class="f">
      <span>Tempat lahir</span>
      <input v-model="form.tempat" class="inp" type="text" placeholder="Tempat lahir" />
    </label>
    <label class="f">
      <span>Tanggal lahir</span>
      <DateInput v-model="form.lahir" class="inp" />
    </label>
    <label class="f full">
      <span>Alamat</span>
      <input v-model="form.alamat" class="inp" type="text" placeholder="Jalan, nomor, kelurahan" />
    </label>
    <label class="f">
      <span>No. HP / WhatsApp</span>
      <input v-model="form.hp" class="inp" type="text" placeholder="08xx xxxx xxxx" />
    </label>
    <label class="f">
      <span>Pekerjaan</span>
      <input v-model="form.pekerjaan" class="inp" type="text" placeholder="Pekerjaan anggota" />
    </label>
    <label class="f">
      <span>Simpanan pokok (Rp)</span>
      <input v-model="form.pokok" class="inp" type="text" />
    </label>
    <label class="f">
      <span>Simpanan wajib (Rp)</span>
      <input v-model="form.wajib" class="inp" type="text" />
    </label>
    <div class="form-actions full">
      <button class="btn btn-primary" type="button" @click="handleSave">Simpan Anggota Baru</button>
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
