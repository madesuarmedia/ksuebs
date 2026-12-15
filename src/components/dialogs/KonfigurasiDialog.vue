<script setup>
import { reactive, watch } from 'vue'

const props = defineProps({
  cooperativeName: { type: String, default: '' },
  legalNumber: { type: String, default: '' },
  alamat: { type: String, default: '' },
  desa: { type: String, default: '' },
  kecamatan: { type: String, default: '' },
  kabupaten: { type: String, default: '' },
  provinsi: { type: String, default: '' },
})

const emit = defineEmits(['save', 'close'])

const form = reactive({
  nama: props.cooperativeName,
  nomorBadanHukum: props.legalNumber,
  alamat: props.alamat,
  desa: props.desa,
  kecamatan: props.kecamatan,
  kabupaten: props.kabupaten,
  provinsi: props.provinsi,
})

watch(() => [props.cooperativeName, props.legalNumber, props.alamat, props.desa, props.kecamatan, props.kabupaten, props.provinsi], ([name, legalNumber, alamat, desa, kecamatan, kabupaten, provinsi]) => {
  form.nama = name
  form.nomorBadanHukum = legalNumber
  form.alamat = alamat
  form.desa = desa
  form.kecamatan = kecamatan
  form.kabupaten = kabupaten
  form.provinsi = provinsi
})

function handleSave() {
  const name = form.nama.trim()
  const legalNumber = form.nomorBadanHukum.trim()
  if (!name || !legalNumber) {
    return
  }
  emit('save', {
    name,
    legalNumber,
    alamat: form.alamat.trim(),
    desa: form.desa.trim(),
    kecamatan: form.kecamatan.trim(),
    kabupaten: form.kabupaten.trim(),
    provinsi: form.provinsi.trim(),
  })
}
</script>

<template>
  <div class="fgrid compact-form">
    <label class="f full">
      <span>Nama koperasi</span>
      <input v-model="form.nama" class="inp" type="text" maxlength="100" placeholder="Masukkan nama koperasi" />
    </label>
    <label class="f full">
      <span>Nomor badan hukum</span>
      <input v-model="form.nomorBadanHukum" class="inp" type="text" maxlength="100" placeholder="Masukkan nomor badan hukum" />
    </label>
    <label class="f full">
      <span>Alamat</span>
      <input v-model="form.alamat" class="inp" type="text" maxlength="200" placeholder="Masukkan alamat jalan / gedung" />
    </label>
    <label class="f">
      <span>Desa / Kelurahan</span>
      <input v-model="form.desa" class="inp" type="text" maxlength="100" placeholder="Masukkan desa/kelurahan" />
    </label>
    <label class="f">
      <span>Kecamatan</span>
      <input v-model="form.kecamatan" class="inp" type="text" maxlength="100" placeholder="Masukkan kecamatan" />
    </label>
    <label class="f">
      <span>Kabupaten / Kota</span>
      <input v-model="form.kabupaten" class="inp" type="text" maxlength="100" placeholder="Masukkan kabupaten/kota" />
    </label>
    <label class="f">
      <span>Provinsi</span>
      <input v-model="form.provinsi" class="inp" type="text" maxlength="100" placeholder="Masukkan provinsi" />
    </label>
    <p class="config-hint">Nilai konfigurasi ini akan disimpan dan memperbarui identitas koperasi pada sistem.</p>
    <div class="form-actions">
      <button class="btn btn-primary" type="button" @click="handleSave">Simpan Konfigurasi</button>
    </div>
  </div>
</template>

<style scoped>
.compact-form {
  display: flex;
  flex-direction: column;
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
.config-hint {
  font-size: 12px;
  color: #6b7280;
  margin-top: 4px;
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
