<script setup>
import { ref, reactive, computed, onMounted, nextTick, watch } from 'vue'
import DateInput from './components/DateInput.vue'
import NumericInput from './components/NumericInput.vue'
import SearchableSelect from './components/SearchableSelect.vue'
import KonfigurasiDialog from './components/dialogs/KonfigurasiDialog.vue'
import AnggotaBaruDialog from './components/dialogs/AnggotaBaruDialog.vue'
import AnggotaEditDialog from './components/dialogs/AnggotaEditDialog.vue'
import SetoranDialog from './components/dialogs/SetoranDialog.vue'
import PenarikanDialog from './components/dialogs/PenarikanDialog.vue'
import AngsuranDialog from './components/dialogs/AngsuranDialog.vue'
import { toNativeDate } from './utils/date.js'

const props = defineProps({
  userName: {
    type: String,
    default: 'Admin Kasir',
  },
  cooperativeName: {
    type: String,
    default: 'KSU Eka Bhuana Sari',
  },
  legalNumber: {
    type: String,
    default: 'DUMMY-0000/DEMO',
  },
})
const emit = defineEmits(['logout', 'update:cooperative'])
const accountMenuOpen = ref(false)
const accountButton = ref(null)
const accountName = computed(() => props.userName.trim() || 'Admin Kasir')
const accountInitials = computed(() => {
  const words = accountName.value.split(/[\s._-]+/).filter(Boolean)
  if (words.length > 1) return `${words[0][0]}${words.at(-1)[0]}`.toUpperCase()
  return accountName.value.slice(0, 2).toUpperCase()
})

function closeAccountMenu(restoreFocus = false) {
  accountMenuOpen.value = false
  if (restoreFocus) nextTick(() => accountButton.value?.focus())
}

function logout() {
  closeAccountMenu()
  emit('logout')
}

/* =====================================================================
   Induk MDI — Aplikasi KSU Eka Bhuana Sari
   Satu komponen induk (ribbon + area kerja + daftar jendela + status)
   yang mengelola jendela anak: buka, fokus, seret, ubah ukuran,
   minimalkan, maksimalkan, tutup, cascade, dan tile.
   ===================================================================== */

/* ---------- Definisi jendela anak ---------- */
// key -> tipe isi + ukuran awal. Tambah form baru cukup di sini
// (lalu render di <template> pada blok "isi jendela").
const WINDOW_DEFS = {
  anggota: { type: 'anggota', title: 'Daftar Anggota', w: 700, h: 400 },
  anggotaBaru: { type: 'baru', title: 'Anggota Baru', w: 540, h: 685 },
  anggotaEdit: { type: 'anggotaEdit', title: 'Edit Data Anggota', w: 540, h: 685 },
  setoran: { type: 'transaksi', mode: 'setoran', title: 'Setoran Simpanan', w: 520, h: 570 },
  penarikan: { type: 'transaksi', mode: 'penarikan', title: 'Penarikan Simpanan', w: 520, h: 570 },
  pinjaman: { type: 'pinjaman', title: 'Daftar Pinjaman', w: 720, h: 380 },
  periodePengurus: { type: 'periodePengurus', title: 'Periode Kepengurusan', w: 700, h: 400 },
  angsuran: { type: 'angsuran', title: 'Pembayaran Angsuran', w: 540, h: 630 },
  konfigurasi: { type: 'konfigurasi', title: 'Konfigurasi Koperasi', w: 560, h: 560 },
}
const FORM_WINDOW_KEYS = ['anggotaBaru', 'anggotaEdit', 'setoran', 'penarikan', 'angsuran', 'konfigurasi']

/* ---------- State ---------- */
const tab = ref('beranda')
const collapsed = ref(false)
const msg = ref('Siap')
const wins = ref([])
const activeId = ref(0)
let nextId = 1
let zTop = 0
let ribbonCollapsedForForm = false

function toggleRibbon() {
  collapsed.value = !collapsed.value
  ribbonCollapsedForForm = false
}

function restoreRibbonAfterForm() {
  if (!ribbonCollapsedForForm) return
  collapsed.value = false
  ribbonCollapsedForForm = false
}

/* ---------- Kelola jendela ---------- */
function openWindow(key) {
  const existing = wins.value.find((w) => w.key === key)
  if (existing) return raise(existing.id)
  if (key === 'konfigurasi') {
    formKonfigurasi.nama = props.cooperativeName
    formKonfigurasi.nomorBadanHukum = props.legalNumber
  }
  const def = WINDOW_DEFS[key]
  const mdi = document.querySelector('.mdi')
  const mdiHeight = mdi?.clientHeight
  const mdiWidth = mdi?.clientWidth
  if (FORM_WINDOW_KEYS.includes(key) && mdiHeight !== undefined && mdiHeight < def.h && !collapsed.value) {
    collapsed.value = true
    ribbonCollapsedForForm = true
  }
  const winWidth = mdiWidth ? Math.min(def.w, mdiWidth) : def.w
  const winHeight = mdiHeight ? Math.min(def.h, mdiHeight) : def.h
  const x = mdiWidth !== undefined ? Math.max(0, (mdiWidth - winWidth) / 2) : 0
  const y = mdiHeight !== undefined ? Math.max(0, (mdiHeight - winHeight) / 2) : 0
  const win = {
    id: nextId++,
    key,
    type: def.type,
    mode: def.mode || '',
    title: def.title,
    x,
    y,
    w: winWidth,
    h: winHeight,
    z: ++zTop,
    min: false,
    max: key === 'anggota',
    tile: null, // { l, t, w, h } dalam persen saat disusun Tile
  }
  wins.value.push(win)
  activeId.value = win.id
  msg.value = 'Siap'

  if (FORM_WINDOW_KEYS.includes(key) && ribbonCollapsedForForm) {
    nextTick(() => {
      const workspace = document.querySelector('.mdi')
      const currentWindow = wins.value.find((item) => item.id === win.id)
      if (!workspace || !currentWindow) return

      currentWindow.w = Math.min(def.w, workspace.clientWidth)
      currentWindow.h = Math.min(def.h, workspace.clientHeight)
      currentWindow.x = Math.max(0, (workspace.clientWidth - currentWindow.w) / 2)
      currentWindow.y = Math.max(0, (workspace.clientHeight - currentWindow.h) / 2)
    })
  }
}

function raise(id) {
  const w = wins.value.find((x) => x.id === id)
  if (!w) return
  w.z = ++zTop
  w.min = false
  activeId.value = id
}

function topVisibleId() {
  let best = null
  for (const w of wins.value) if (!w.min && (!best || w.z > best.z)) best = w
  return best ? best.id : 0
}

function minimize(id) {
  const w = wins.value.find((x) => x.id === id)
  if (!w) return
  w.min = true
  activeId.value = topVisibleId()
}

function toggleMax(id) {
  const w = wins.value.find((x) => x.id === id)
  if (!w) return
  w.max = !w.max
  w.tile = null
  raise(id)
}

function closeWindow(id) {
  const closing = wins.value.find((w) => w.id === id)
  wins.value = wins.value.filter((w) => w.id !== id)
  if (closing && ribbonCollapsedForForm && !wins.value.some((w) => FORM_WINDOW_KEYS.includes(w.key))) {
    restoreRibbonAfterForm()
  }
  activeId.value = topVisibleId()
}

function cascade() {
  wins.value.forEach((w, i) => {
    w.x = 24 + (i % 8) * 28
    w.y = 20 + (i % 8) * 28
    w.max = false
    w.min = false
    w.tile = null
  })
  msg.value = 'Jendela disusun bertingkat'
}

function tile() {
  const vis = wins.value.filter((w) => !w.min)
  const n = vis.length
  if (!n) return
  const cols = Math.ceil(Math.sqrt(n))
  const rows = Math.ceil(n / cols)
  vis.forEach((w, i) => {
    const c = i % cols
    const r = Math.floor(i / cols)
    w.max = false
    w.tile = { l: (c * 100) / cols, t: (r * 100) / rows, w: 100 / cols, h: 100 / rows }
  })
  msg.value = 'Jendela disusun berdampingan'
}

function minimizeAll() {
  wins.value.forEach((w) => { w.min = true })
  activeId.value = 0
  msg.value = 'Semua jendela diminimalkan'
}

function closeAll() {
  wins.value = []
  restoreRibbonAfterForm()
  activeId.value = 0
  msg.value = 'Semua jendela ditutup'
}

function taskClick(w) {
  if (w.min || w.id !== activeId.value) raise(w.id)
  else minimize(w.id)
}

/* ---------- Seret & ubah ukuran ---------- */
let drag = null

function geometry(w) {
  if (w.max) return { left: '0', top: '0', width: '100%', height: '100%' }
  if (w.tile) return { left: w.tile.l + '%', top: w.tile.t + '%', width: w.tile.w + '%', height: w.tile.h + '%' }
  return { left: w.x + 'px', top: w.y + 'px', width: w.w + 'px', height: w.h + 'px' }
}

function startDrag(e, w, mode) {
  if (e.target.closest('button')) return
  if (e.button !== undefined && e.button !== 0) return
  const el = e.currentTarget.closest('.win')
  if (!el) return
  if (w.max) return raise(w.id)
  // ambil ukuran nyata (bisa berasal dari Tile berbasis persen)
  w.x = el.offsetLeft
  w.y = el.offsetTop
  w.w = el.offsetWidth
  w.h = el.offsetHeight
  w.tile = null
  drag = { id: w.id, mode, sx: e.clientX, sy: e.clientY, x: w.x, y: w.y, w: w.w, h: w.h }
  e.currentTarget.setPointerCapture?.(e.pointerId)
  raise(w.id)
}

function onMove(e) {
  if (!drag) return
  const w = wins.value.find((x) => x.id === drag.id)
  if (!w) return
  const dx = e.clientX - drag.sx
  const dy = e.clientY - drag.sy
  if (drag.mode === 'move') {
    w.x = drag.x + dx
    w.y = Math.max(0, drag.y + dy)
  } else {
    w.w = Math.max(320, drag.w + dx)
    w.h = Math.max(180, drag.h + dy)
  }
}

function endDrag() {
  drag = null
}

function focusIfNeeded(e, w) {
  if (e.target.closest('.wt')) return // title bar mengurus fokusnya sendiri
  if (w.id !== activeId.value) raise(w.id)
}

/* ---------- Pita (ribbon) ---------- */
const ICON = {
  plus: 'M12 5v14 M5 12h14',
  trash: 'M5 7h14 M9 7V4h6v3 M7 7l1 13h8l1-13',
  edit: 'M4 20h4L19 9l-4-4L4 16z',
  userPlus: 'M9 11a4 4 0 1 0 0-8 4 4 0 0 0 0 8z M2 21c0-4 3-6 7-6s7 2 7 6 M19 8v6 M16 11h6',
  users: 'M9 11a3.5 3.5 0 1 0 0-7 3.5 3.5 0 0 0 0 7z M2 20c0-3.5 3-5.5 7-5.5s7 2 7 5.5 M17 5a3 3 0 0 1 0 6 M19 14c2 .8 3 2.5 3 5',
  print: 'M7 9V3h10v6 M6 17H4v-7h16v7h-2 M7 14h10v7H7z',
  upload: 'M12 16V4 M7 9l5-5 5 5 M4 20h16',
  download: 'M12 4v12 M7 11l5 5 5-5 M4 20h16',
  wallet: 'M3 7h16v12H3z M3 7l12-3v3 M16 13h3',
  arrowDown: 'M12 4v14 M6 12l6 6 6-6',
  arrowUp: 'M12 20V6 M6 12l6-6 6 6',
  list: 'M8 6h12 M8 12h12 M8 18h12 M4 6h.01 M4 12h.01 M4 18h.01',
  calendar: 'M4 6h16v14H4z M4 10h16 M8 3v4 M16 3v4',
  chart: 'M4 20V4 M4 20h16 M8 16v-5 M12 16V8 M16 16v-8',
  file: 'M6 3h8l4 4v14H6z M14 3v4h4',
  filter: 'M4 5h16l-6 8v6l-4-2v-4z',
  check: 'M5 12l4 4 10-10',
  save: 'M5 4h12l2 2v14H5z M8 4v5h7V4 M8 20v-6h8v6',
  lock: 'M6 11h12v9H6z M8 11V8a4 4 0 0 1 8 0v3',
  sort: 'M7 4v16 M3 16l4 4 4-4 M17 20V4 M13 8l4-4 4 4',
  card: 'M3 6h18v12H3z M3 10h18 M7 15h4',
  refresh: 'M4 12a8 8 0 0 1 14-5l2 2 M20 4v5h-5 M20 12a8 8 0 0 1-14 5l-2-2 M4 20v-5h5',
  calc: 'M6 3h12v18H6z M9 7h6 M9 12h.01 M12 12h.01 M15 12h.01 M9 16h.01 M12 16h.01 M15 16h.01',
  percent: 'M6 18L18 6 M7.5 7.5h.01 M16.5 16.5h.01',
  cascade: 'M4 8h12v12H4z M8 4h12v12',
  tile: 'M4 4h7v7H4z M13 4h7v7h-7z M4 13h7v7H4z M13 13h7v7h-7z',
  closeall: 'M6 6l12 12 M18 6L6 18',
  minall: 'M5 19h14',
}

// item: [ikon, label, ukuran (b = besar, s = kecil), aksi]
const RIBBON = {
  beranda: [
    { n: 'Pintasan Transaksi', i: [['userPlus', 'Anggota Baru', 'b', 'open:anggotaBaru'], ['arrowDown', 'Setoran', 'b', 'open:setoran'], ['arrowUp', 'Penarikan', 'b', 'open:penarikan'], ['wallet', 'Bayar Angsuran', 'b', 'open:angsuran']] },
    { n: 'Daftar', i: [['users', 'Daftar Anggota', 'b', 'open:anggota'], ['list', 'Daftar Pinjaman', 'b', 'open:pinjaman']] },
    { n: 'Jendela', i: [['cascade', 'Cascade', 's', 'win:cascade'], ['tile', 'Tile', 's', 'win:tile'], ['closeall', 'Tutup Semua', 's', 'win:closeall']] },
  ],
  anggota: [
    { n: 'Keanggotaan', i: [['userPlus', 'Anggota Baru', 'b', 'open:anggotaBaru'], ['users', 'Daftar Anggota', 'b', 'open:anggota'], ['edit', 'Ubah Data', 's'], ['lock', 'Nonaktifkan', 's'], ['trash', 'Hapus', 's']] },
    { n: 'Kartu & Cetak', i: [['card', 'Cetak Kartu', 'b'], ['print', 'Cetak Daftar', 's']] },
    { n: 'Data', i: [['upload', 'Impor Excel', 's'], ['download', 'Ekspor', 's']] },
  ],
  simpanan: [
    { n: 'Transaksi', i: [['arrowDown', 'Setoran', 'b', 'open:setoran'], ['arrowUp', 'Penarikan', 'b', 'open:penarikan'], ['edit', 'Koreksi', 's']] },
    { n: 'Jenis Simpanan', i: [['wallet', 'Simpanan Pokok', 's'], ['wallet', 'Simpanan Wajib', 's'], ['wallet', 'Simpanan Sukarela', 's']] },
    { n: 'Rekening', i: [['list', 'Mutasi', 's'], ['print', 'Cetak Buku', 's']] },
  ],
  pinjaman: [
    { n: 'Pengajuan', i: [['plus', 'Ajukan Pinjaman', 'b'], ['calc', 'Simulasi Angsuran', 's'], ['file', 'Berkas Survei', 's']] },
    { n: 'Angsuran', i: [['wallet', 'Bayar Angsuran', 'b', 'open:angsuran'], ['percent', 'Hitung Denda', 's']] },
    { n: 'Portofolio', i: [['list', 'Daftar Pinjaman', 'b', 'open:pinjaman'], ['chart', 'Kolektibilitas', 's'], ['refresh', 'Restrukturisasi', 's']] },
  ],
  laporan: [
    { n: 'Keuangan', i: [['chart', 'Neraca', 'b'], ['chart', 'Laba Rugi', 'b'], ['list', 'Arus Kas', 's']] },
    { n: 'Koperasi', i: [['users', 'SHU Anggota', 'b'], ['calendar', 'Buku Kas Harian', 's'], ['list', 'Rekap Bulanan', 's']] },
    { n: 'Keluaran', i: [['print', 'Cetak', 'b'], ['file', 'Ekspor PDF', 's']] },
  ],
  data: [
    { n: 'Impor & Ekspor', i: [['upload', 'Impor', 'b'], ['download', 'Ekspor', 'b']] },
    { n: 'Cadangan', i: [['save', 'Cadangkan', 'b'], ['refresh', 'Pulihkan', 's']] },
    { n: 'Alat Data', i: [['filter', 'Filter', 's'], ['sort', 'Urutkan', 's'], ['check', 'Validasi', 's']] },
  ],
  pengurus: [
    { n: 'Pengurus', i: [['users', 'Data Pengurus', 'b'], ['userPlus', 'Tambah Pengurus', 'b'], ['calendar', 'Periode Kepengurusan', 'b', 'open:periodePengurus'], ['plus', 'Tambah Periode', 's', 'periode:tambah'], ['edit', 'Edit Periode', 's', 'periode:edit'], ['trash', 'Delete Periode', 's', 'periode:delete']] },
  ],
  konfigurasi: [
    { n: 'Identitas Koperasi', i: [['edit', 'Identitas Koperasi', 'b', 'open:konfigurasi']] },
    { n: 'Hak Akses', i: [['lock', 'Hak Akses', 'b']] },
  ],
  jendela: [
    { n: 'Susun Jendela', i: [['cascade', 'Cascade', 'b', 'win:cascade'], ['tile', 'Tile', 'b', 'win:tile']] },
    { n: 'Kelola', i: [['minall', 'Minimalkan Semua', 's', 'win:minall'], ['closeall', 'Tutup Semua', 's', 'win:closeall']] },
  ],
}

const TABS = [
  ['beranda', 'Beranda'], ['anggota', 'Anggota'], ['simpanan', 'Simpanan'],
  ['pinjaman', 'Pinjaman'], ['laporan', 'Laporan'], ['data', 'Data'], ['pengurus', 'Pengurus'], ['konfigurasi', 'Konfigurasi'],
  ['jendela', 'Jendela'],
]

const ribbonGroups = computed(() => RIBBON[tab.value] || [])

// Tombol Tambah/Edit/Delete Periode hanya aktif bila jendela Periode
// Kepengurusan tampil aktif: terbuka, tidak diminimalkan, dan fokus (activeId).
const periodeWindowActive = computed(() =>
  wins.value.some((w) => w.key === 'periodePengurus' && w.id === activeId.value && !w.min),
)
function isRibbonButtonDisabled(item) {
  return item[3]?.startsWith('periode:') && !periodeWindowActive.value
}

function pickTab(id) {
  tab.value = id
  collapsed.value = false
}

function runAction(item) {
  if (isRibbonButtonDisabled(item)) return
  const [, label, , action] = item
  if (action?.startsWith('open:')) openWindow(action.slice(5))
  else if (action === 'win:cascade') cascade()
  else if (action === 'win:tile') tile()
  else if (action === 'win:minall') minimizeAll()
  else if (action === 'win:closeall') closeAll()
  else msg.value = `${label}: belum dihubungkan`
}

/* ---------- Data contoh (ganti dengan API / Pinia store) ---------- */
const fmt = (n) => new Intl.NumberFormat('id-ID', { maximumFractionDigits: 2 }).format(n)
const CHIP = { Aktif: 'sok', Berhenti: 'berhenti', Lancar: 'sok', Lunas: 'sok', DPK: 'swa', 'Kurang Lancar': 'sbad', Selesai: 'smu' }
const formatNomorAnggota = (sequence, tanggalGabung) => {
  const [, , month, year] = /^(\d{2})\/(\d{2})\/(\d{4})$/.exec(tanggalGabung ?? '') ?? []
  const today = new Date()
  return `EBS-${String(sequence).padStart(5, '0')}.${month ?? String(today.getMonth() + 1).padStart(2, '0')}.${year ?? today.getFullYear()}`
}

const anggota = reactive([
  ['A-0001', 'Siti Rahmawati', 'Aktif', 500000, 100000, '12/03/2021', 'Jl. Raya Sesetan No. 18, Denpasar', '07/08/1988', 'Guru', '0812-7345-1082', '—', '9999990000000001'],
  ['A-0002', 'Budi Santoso', 'Aktif', 500000, 100000, '24/06/2021', 'Jl. Tukad Yeh Aya No. 7, Denpasar', '19/02/1985', 'Wiraswasta', '0813-6251-4970', '—', '9999990000000002'],
  ['A-0003', 'Dewi Lestari', 'Aktif', 500000, 50000, '15/01/2022', 'Jl. Pulau Kawe No. 25, Denpasar', '03/11/1991', 'Pegawai swasta', '0857-2194-6831', '—', '9999990000000003'],
  ['A-0004', 'Agus Prasetyo', 'Aktif', 500000, 75000, '08/09/2022', 'Jl. Sesetan Gang Melati No. 4, Denpasar', '22/05/1982', 'Sopir', '0819-4602-7538', '—', '9999990000000004'],
  ['A-0005', 'Maria Goretti', 'Aktif', 500000, 50000, '17/02/2023', 'Jl. Raya Kuta No. 31, Badung', '14/09/1990', 'Perawat', '0821-5738-2046', '—', '9999990000000005'],
  ['A-0006', 'Yusuf Hidayat', 'Berhenti', 500000, 0, '05/04/2020', 'Jl. Gunung Agung No. 12, Denpasar', '28/12/1979', 'Pedagang', '0812-8963-4107', '30/11/2024', '9999990000000006'],
  ['A-0007', 'Ratna Wulandari', 'Aktif', 500000, 100000, '21/07/2023', 'Jl. Tukad Barito No. 9, Denpasar', '11/06/1987', 'Bidan', '0852-4071-9635', '—', '9999990000000007'],
  ['A-0008', 'Hendra Kurniawan', 'Aktif', 500000, 50000, '13/10/2023', 'Jl. Raya Padang Sambian No. 16, Denpasar', '26/03/1984', 'Teknisi', '0813-9582-1476', '—', '9999990000000008'],
  ['A-0009', 'Lilis Suryani', 'Aktif', 500000, 75000, '09/01/2024', 'Jl. Pulau Misol No. 22, Denpasar', '05/07/1993', 'Penjahit', '0878-3261-5409', '—', '9999990000000009'],
  ['A-0010', 'Made Arta', 'Aktif', 500000, 100000, '18/03/2024', 'Jl. Raya Kerobokan No. 40, Badung', '17/01/1981', 'Petani', '0817-5029-8364', '—', '9999990000000010'],
  ['A-0011', 'Nur Aini', 'Aktif', 500000, 50000, '27/05/2024', 'Jl. Kerta Dalem No. 5, Denpasar', '30/10/1995', 'Kasir', '0822-6481-3057', '—', '9999990000000011'],
  ['A-0012', 'Fajar Nugroho', 'Aktif', 500000, 100000, '06/08/2024', 'Jl. Mahendradatta No. 28, Denpasar', '09/04/1989', 'Desainer', '0856-7310-4928', '—', '9999990000000012'],
].map(([no, nama, status, pokok, wajib, tanggalGabung, alamat, tanggalLahir, pekerjaan, hp, tanggalBerhenti, nik]) => ({
  no: formatNomorAnggota(Number(no.slice(2)), tanggalGabung),
  nama, status, pokok, wajib, tanggalGabung, alamat, tanggalLahir, pekerjaan, hp, tanggalBerhenti, nik,
})))

const pinjaman = [
  // [no, nama, plafon, tenor, terbayar, bunga %/thn, kolektibilitas]
  ['P-0001', 'Siti Rahmawati', 10000000, 12, 12, 12, 'Lunas'],
  ['P-0002', 'Budi Santoso', 25000000, 24, 12, 10, 'Lancar'],
  ['P-0003', 'Dewi Lestari', 5000000, 12, 6, 12, 'Lancar'],
  ['P-0004', 'Agus Prasetyo', 15000000, 18, 12, 9, 'DPK'],
  ['P-0005', 'Maria Goretti', 8000000, 12, 4, 12, 'Lancar'],
  ['P-0006', 'Ratna Wulandari', 30000000, 36, 14, 12, 'Lancar'],
  ['P-0007', 'Hendra Kurniawan', 12000000, 12, 8, 12, 'Kurang Lancar'],
  ['P-0008', 'Lilis Suryani', 20000000, 24, 3, 12, 'Lancar'],
  ['P-0009', 'Made Arta', 50000000, 36, 20, 12, 'Lancar'],
  ['P-0010', 'Fajar Nugroho', 7500000, 12, 2, 12, 'DPK'],
].map(([no, nama, plafon, tenor, terbayar, bunga, kol]) => ({
  no, nama, plafon, tenor, kol,
  // angsuran bunga flat = (plafon + bunga) / tenor
  angsuran: Math.round((plafon * (1 + ((bunga / 100) * tenor) / 12)) / tenor),
  sisa: Math.round(plafon - (plafon / tenor) * terbayar),
}))

const periodePengurus = [
  // [periode, tanggalMulai, tanggalSelesai, status]
  ['2015 - 2017', '01/01/2015', '31/12/2017', 'Selesai'],
  ['2018 - 2020', '01/01/2018', '31/12/2020', 'Selesai'],
  ['2021 - 2023', '01/01/2021', '31/12/2023', 'Selesai'],
  ['2024 - 2026', '01/01/2024', '31/12/2026', 'Aktif'],
].map(([periode, tanggalMulai, tanggalSelesai, status]) => ({ periode, tanggalMulai, tanggalSelesai, status }))

const anggotaOptions = anggota.map((m) => ({ value: m.no, label: `${m.no} · ${m.nama}` }))
const pinjamanOptions = pinjaman.map((p) => ({
  value: p.no,
  label: `${p.no} · ${p.nama} · Rp ${fmt(p.plafon)}`,
}))
const jenisSimpananOptions = ['Sukarela', 'Wajib', 'Pokok'].map((value) => ({ value, label: value }))
const statusFilterOptions = ['Semua status', 'Aktif', 'Berhenti'].map((value) => ({ value, label: value }))
const kolektibilitasFilterOptions = ['Semua kolektibilitas', 'Lancar', 'DPK', 'Kurang Lancar']
  .map((value) => ({ value, label: value }))

const selectedAnggota = ref(anggota[2].no)
const selectedPinjaman = ref('P-0007')
const selectedPeriode = ref('2024 - 2026')
const filterStatus = ref('Semua status')
const filterKolektibilitas = ref('Semua kolektibilitas')

/* ---------- Form (v-model) ---------- */
const formTransaksi = reactive({ anggota: anggota[2].no, jenis: 'Sukarela', tanggal: '', jumlah: '', ket: '' })
const formAnggota = reactive({ tanggalGabung: '', nik: '', nama: '', tempat: '', lahir: '', alamat: '', hp: '', pekerjaan: '', pokok: '', wajib: '' })
const formAnggotaEdit = reactive({
  no: '',
  tanggalGabung: '',
  nik: '',
  nama: '',
  tempat: '',
  lahir: '',
  alamat: '',
  hp: '',
  pekerjaan: '',
  pokok: '',
  wajib: '',
})
const editingMemberNo = ref('')
const nomorAnggotaBaru = computed(() => {
  const sequence = Math.max(...anggota.map((member) => Number(member.no.slice(4, 9)))) + 1
  return formatNomorAnggota(sequence, formAnggota.tanggalGabung)
})
const formAngsuran = reactive({ pinjaman: 'P-0007', tanggal: '', jumlah: '' })
const formKonfigurasi = reactive({
  nama: props.cooperativeName,
  nomorBadanHukum: props.legalNumber,
  alamat: '',
  desa: '',
  kecamatan: '',
  kabupaten: '',
  provinsi: '',
})

function editAnggota(member) {
  selectedAnggota.value = member.no
  editingMemberNo.value = member.no
  Object.assign(formAnggotaEdit, {
    no: member.no,
    tanggalGabung: member.tanggalGabung,
    nik: member.nik,
    nama: member.nama,
    tempat: member.tempat ?? '',
    lahir: member.tanggalLahir,
    alamat: member.alamat,
    hp: member.hp,
    pekerjaan: member.pekerjaan,
    pokok: String(member.pokok),
    wajib: String(member.wajib),
  })
  openWindow('anggotaEdit')
}

function simpanAnggotaEdit(w) {
  const dateValues = [
    formAnggotaEdit.tanggalGabung,
    formAnggotaEdit.lahir,
  ]
  if (dateValues.some((value) => value && !toNativeDate(value))) {
    msg.value = 'Tanggal tidak valid. Periksa kembali format dd/mm/yyyy.'
    return
  }

  const member = anggota.find((item) => item.no === editingMemberNo.value)
  if (!member) {
    msg.value = 'Data anggota yang akan diedit tidak ditemukan.'
    return
  }

  const parseAmount = (value) => {
    const amount = Number(String(value).replace(/\./g, '').replace(',', '.'))
    return Number.isFinite(amount) ? amount : 0
  }
  Object.assign(member, {
    tanggalGabung: formAnggotaEdit.tanggalGabung,
    nik: formAnggotaEdit.nik,
    nama: formAnggotaEdit.nama,
    tempat: formAnggotaEdit.tempat,
    tanggalLahir: formAnggotaEdit.lahir,
    alamat: formAnggotaEdit.alamat,
    hp: formAnggotaEdit.hp,
    pekerjaan: formAnggotaEdit.pekerjaan,
    pokok: parseAmount(formAnggotaEdit.pokok),
    wajib: parseAmount(formAnggotaEdit.wajib),
  })
  msg.value = `Data anggota ${member.no} berhasil diperbarui.`
  closeWindow(w.id)
}

watch(
  () => [props.cooperativeName, props.legalNumber],
  ([nama, nomorBadanHukum]) => {
    formKonfigurasi.nama = nama
    formKonfigurasi.nomorBadanHukum = nomorBadanHukum
  },
)

function simpan(w) {
  const dateValues = {
    setoran: [formTransaksi.tanggal],
    penarikan: [formTransaksi.tanggal],
    anggotaBaru: [formAnggota.tanggalGabung, formAnggota.lahir],
    angsuran: [formAngsuran.tanggal],
  }[w.key] ?? []

  if (dateValues.some((value) => value && !toNativeDate(value))) {
    msg.value = 'Tanggal tidak valid. Periksa kembali format dd/mm/yyyy.'
    return
  }

  msg.value = `${w.title}: tersimpan (contoh, belum terhubung ke data)`
}

function simpanKonfigurasi() {
  const name = formKonfigurasi.nama.trim()
  const legalNumber = formKonfigurasi.nomorBadanHukum.trim()
  const alamat = formKonfigurasi.alamat.trim()
  const desa = formKonfigurasi.desa.trim()
  const kecamatan = formKonfigurasi.kecamatan.trim()
  const kabupaten = formKonfigurasi.kabupaten.trim()
  const provinsi = formKonfigurasi.provinsi.trim()

  if (!name || !legalNumber) {
    msg.value = 'Nama koperasi dan nomor badan hukum wajib diisi.'
    return
  }

  emit('update:cooperative', { name, legalNumber, alamat, desa, kecamatan, kabupaten, provinsi })
  msg.value = 'Konfigurasi koperasi berhasil disimpan.'
}

const taskItems = computed(() =>
  wins.value.map((w) => ({ id: w.id, w, title: w.title, on: w.id === activeId.value && !w.min, min: w.min })),
)

function fitWindowsToWorkspace(workspace) {
  wins.value.forEach((w) => {
    const def = WINDOW_DEFS[w.key]
    w.w = Math.min(def.w, workspace.clientWidth)
    w.h = Math.min(def.h, workspace.clientHeight)
    w.x = Math.max(0, Math.min(w.x, workspace.clientWidth - w.w))
    w.y = Math.max(0, Math.min(w.y, workspace.clientHeight - w.h))
  })
}

onMounted(() => {
  const mdi = document.querySelector('.mdi')
  if (!mdi) return

  const needsRibbonCollapse = !collapsed.value && wins.value.some((w) =>
    FORM_WINDOW_KEYS.includes(w.key) && mdi.clientHeight < WINDOW_DEFS[w.key].h,
  )

  if (needsRibbonCollapse) {
    collapsed.value = true
    ribbonCollapsedForForm = true
    nextTick(() => {
      const workspace = document.querySelector('.mdi')
      if (workspace) fitWindowsToWorkspace(workspace)
    })
    return
  }

  fitWindowsToWorkspace(mdi)
})
</script>

<template>
  <div class="app" @click="closeAccountMenu()">
    <!-- Title bar -->
    <header class="titlebar">
      <div class="titlebar-brand">
        <img class="titlebar-logo" src="/logo-koperasi-indonesia.gif" alt="Logo Koperasi Indonesia" />
        <div class="doc-title">{{ cooperativeName }} — No. Badan Hukum: {{ legalNumber }} · Tersimpan di cloud</div>
      </div>
      <div class="account-menu" @click.stop @keydown.esc.stop="closeAccountMenu(true)">
        <button
          ref="accountButton"
          class="account-trigger"
          type="button"
          aria-label="Menu akun pengguna"
          aria-haspopup="menu"
          :aria-expanded="accountMenuOpen"
          aria-controls="account-menu"
          @click="accountMenuOpen = !accountMenuOpen"
        >
          <span class="avatar">{{ accountInitials }}</span>
          <span class="account-name-label">{{ accountName }}</span>
          <svg class="account-chevron" viewBox="0 0 20 20" aria-hidden="true"><path d="m5 7 5 5 5-5" /></svg>
        </button>
        <div v-if="accountMenuOpen" id="account-menu" class="account-popover" role="menu">
          <div class="account-summary">
            <span class="account-summary-label">Sedang masuk sebagai</span>
            <strong>{{ accountName }}</strong>
            <span class="account-role">Petugas koperasi · Mode demo</span>
          </div>
          <div class="account-divider"></div>
          <button class="logout-button" type="button" role="menuitem" @click="logout">
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <path d="M10 17l5-5-5-5M15 12H3M12 3h7a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2h-7" />
            </svg>
            <span>Logout</span>
          </button>
        </div>
      </div>
    </header>

    <!-- Tab pita -->
    <nav class="tabbar">
      <div class="tabs">
        <button
          v-for="[id, label] in TABS"
          :key="id"
          type="button"
          class="tab"
          :class="{ on: id === tab, file: id === 'file' }"
          @click="pickTab(id)"
        >{{ label }}</button>
      </div>
      <button type="button" class="tb-ic" aria-label="Ciutkan atau tampilkan pita" @click="toggleRibbon">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path :d="collapsed ? 'M6 9l6 6 6-6' : 'M6 15l6-6 6 6'" /></svg>
      </button>
    </nav>

    <!-- Pita -->
    <section v-if="!collapsed" class="ribbon">
      <div v-for="g in ribbonGroups" :key="g.n" class="grp">
        <div class="gb">
          <button
            v-for="item in g.i"
            :key="item[1]"
            type="button"
            class="rb"
            :class="item[2]"
            :title="item[1]"
            :disabled="isRibbonButtonDisabled(item)"
            @click="runAction(item)"
          >
            <svg viewBox="0 0 24 24" aria-hidden="true"><path :d="ICON[item[0]]" /></svg>
            <span>{{ item[1] }}</span>
          </button>
        </div>
        <div class="gl">{{ g.n }}</div>
      </div>
    </section>

    <!-- Area kerja MDI -->
    <main class="mdi" @pointermove="onMove" @pointerup="endDrag" @pointercancel="endDrag">
      <div v-if="wins.length === 0" class="mdi-empty-state">
        <div class="mdi-empty-emblem">
          <img src="/logo-koperasi-indonesia.gif" alt="" />
        </div>
        <strong class="mdi-empty-title">{{ cooperativeName }}</strong>
        <span class="mdi-empty-hint">Pilih menu di atas untuk memulai.</span>
      </div>

      <section
        v-for="w in wins"
        :key="w.id"
        class="win"
        :class="{ act: w.id === activeId && !w.min, min: w.min }"
        :style="{ ...geometry(w), zIndex: w.z }"
        @pointerdown="focusIfNeeded($event, w)"
      >
        <div class="wt" @pointerdown="startDrag($event, w, 'move')" @dblclick="toggleMax(w.id)">
          <span class="wtt">{{ w.title }}</span>
          <button type="button" class="wbtn" aria-label="Minimalkan" @click="minimize(w.id)">
            <svg viewBox="0 0 12 12" aria-hidden="true"><path d="M2 9h8" /></svg>
          </button>
          <button type="button" class="wbtn" :aria-label="w.max ? 'Pulihkan' : 'Maksimalkan'" @click="toggleMax(w.id)">
            <svg viewBox="0 0 12 12" aria-hidden="true"><path :d="w.max ? 'M3.5 4.5h5v5h-5z M4.5 2.5h5v5' : 'M2.5 2.5h7v7h-7z'" /></svg>
          </button>
          <button type="button" class="wbtn x" aria-label="Tutup" @click="closeWindow(w.id)">
            <svg viewBox="0 0 12 12" aria-hidden="true"><path d="M2.5 2.5l7 7 M9.5 2.5l-7 7" /></svg>
          </button>
        </div>

        <!-- ===== isi jendela ===== -->
        <div class="wbody">
          <!-- Daftar Anggota -->
          <template v-if="w.type === 'anggota'">
            <div class="wtool">
              <label class="lbl" for="cari-anggota">Cari</label>
              <input id="cari-anggota" class="inp grow" type="text" placeholder="Nama atau nomor anggota" />
              <SearchableSelect
                v-model="filterStatus"
                class="inp filter-select"
                aria-label="Filter status"
                :options="statusFilterOptions"
              />
            </div>
            <div class="tblwrap">
              <table class="tbl">
                <thead>
                  <tr>
                    <th>No.</th>
                    <th>No. Anggota</th>
                    <th>Tgl. Gabung</th>
                    <th>NIK/KTP</th>
                    <th>Nama Lengkap</th>
                    <th>Alamat</th>
                    <th>Tgl. Lahir</th>
                    <th>Pekerjaan</th>
                    <th>Hp</th>
                    <th>Status</th>
                    <th>Tgl. Berhenti</th>
                    <th>Aksi</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="(m, index) in anggota" :key="m.no" :class="{ sel: m.no === selectedAnggota, stopped: m.status === 'Berhenti' }" @click="selectedAnggota = m.no">
                    <td>{{ index + 1 }}</td>
                    <td>{{ m.no }}</td>
                    <td>{{ m.tanggalGabung }}</td>
                    <td>{{ m.nik }}</td>
                    <td class="member-name">{{ m.nama }}</td>
                    <td class="member-address">{{ m.alamat }}</td>
                    <td>{{ m.tanggalLahir }}</td>
                    <td class="member-job">{{ m.pekerjaan }}</td>
                    <td>{{ m.hp }}</td>
                    <td><span class="chip" :class="CHIP[m.status]">{{ m.status }}</span></td>
                    <td>{{ m.tanggalBerhenti }}</td>
                    <td>
                      <div class="member-actions">
                        <button v-if="m.status !== 'Berhenti'" type="button" class="table-action" :aria-label="`Edit ${m.nama}`" title="Edit" @click.stop="editAnggota(m)">
                          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 20h4L19 9l-4-4L4 16z M13.5 6.5l4 4" /></svg>
                        </button>
                        <button v-if="m.status !== 'Berhenti'" type="button" class="table-action delete" :aria-label="`Hapus ${m.nama}`" title="Berhenti" @click.stop="msg = 'Hapus anggota belum dihubungkan'">
                          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 7h16 M10 11v6 M14 11v6 M6 7l1 14h10l1-14 M9 7V4h6v3" /></svg>
                        </button>
                      </div>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
            <div class="wfoot"><span>{{ anggota.length }} anggota</span><span>Terpilih: {{ selectedAnggota }}</span></div>
          </template>

          <!-- Daftar Pinjaman -->
          <template v-else-if="w.type === 'pinjaman'">
            <div class="wtool">
              <label class="lbl" for="cari-pinjaman">Cari</label>
              <input id="cari-pinjaman" class="inp grow" type="text" placeholder="Nomor pinjaman atau nama anggota" />
              <SearchableSelect
                v-model="filterKolektibilitas"
                class="inp filter-select"
                aria-label="Filter kolektibilitas"
                :options="kolektibilitasFilterOptions"
              />
            </div>
            <div class="tblwrap">
              <table class="tbl">
                <thead>
                  <tr><th>No. Pinjaman</th><th>Anggota</th><th class="num">Plafon (Rp)</th><th class="num">Tenor</th><th class="num">Angsuran/Bln (Rp)</th><th class="num">Sisa Pokok (Rp)</th><th>Kolektibilitas</th></tr>
                </thead>
                <tbody>
                  <tr v-for="p in pinjaman" :key="p.no" :class="{ sel: p.no === selectedPinjaman }" @click="selectedPinjaman = p.no">
                    <td>{{ p.no }}</td>
                    <td>{{ p.nama }}</td>
                    <td class="num">{{ fmt(p.plafon) }}</td>
                    <td class="num">{{ p.tenor }} bln</td>
                    <td class="num">{{ fmt(p.angsuran) }}</td>
                    <td class="num">{{ fmt(p.sisa) }}</td>
                    <td><span class="chip" :class="CHIP[p.kol]">{{ p.kol }}</span></td>
                  </tr>
                </tbody>
              </table>
            </div>
            <div class="wfoot"><span>{{ pinjaman.length }} pinjaman</span><span>Terpilih: {{ selectedPinjaman }}</span></div>
          </template>

          <!-- Periode Kepengurusan -->
          <template v-else-if="w.type === 'periodePengurus'">
            <div class="tblwrap">
              <table class="tbl">
                <thead>
                  <tr><th>No.</th><th>Periode</th><th>Tanggal Mulai</th><th>Tanggal Selesai</th><th>Status</th></tr>
                </thead>
                <tbody>
                  <tr v-for="(pp, index) in periodePengurus" :key="pp.periode" :class="{ sel: pp.periode === selectedPeriode }" @click="selectedPeriode = pp.periode">
                    <td>{{ index + 1 }}</td>
                    <td>{{ pp.periode }}</td>
                    <td>{{ pp.tanggalMulai }}</td>
                    <td>{{ pp.tanggalSelesai }}</td>
                    <td><span class="chip" :class="CHIP[pp.status]">{{ pp.status }}</span></td>
                  </tr>
                </tbody>
              </table>
            </div>
            <div class="wfoot"><span>{{ periodePengurus.length }} periode kepengurusan</span><span>Terpilih: {{ selectedPeriode }}</span></div>
          </template>

          <!-- Setoran / Penarikan -->
          <template v-else-if="w.type === 'transaksi'">
            <div class="pad">
              <div class="fgrid compact-form">
                <label class="f full"><span>Anggota</span>
                  <SearchableSelect
                    v-model="formTransaksi.anggota"
                    class="inp"
                    placeholder="Pilih anggota"
                    :options="anggotaOptions"
                  />
                </label>
                <label class="f"><span>Jenis simpanan</span>
                  <SearchableSelect
                    v-model="formTransaksi.jenis"
                    class="inp"
                    placeholder="Pilih jenis simpanan"
                    :options="jenisSimpananOptions"
                  />
                </label>
                <label class="f"><span>Tanggal</span><DateInput v-model="formTransaksi.tanggal" class="inp" /></label>
                <label class="f full"><span>Jumlah (Rp)</span><NumericInput v-model="formTransaksi.jumlah" class="inp" placeholder="0" /></label>
                <label class="f full"><span>Keterangan</span><input v-model="formTransaksi.ket" class="inp" type="text" placeholder="Contoh: setoran tunai di loket" /></label>
                <div class="f full"><div class="sum"><span>Saldo saat ini</span><b>Rp 5.100.000</b></div></div>
              </div>
            </div>
            <div class="btns">
              <button type="button" class="btn" @click="closeWindow(w.id)">Batal</button>
              <button type="button" class="btn pri" @click="simpan(w)">{{ w.mode === 'penarikan' ? 'Simpan Penarikan' : 'Simpan Setoran' }}</button>
            </div>
          </template>

          <!-- Pembayaran Angsuran -->
          <template v-else-if="w.type === 'angsuran'">
            <div class="pad">
              <div class="fgrid compact-form">
                <label class="f full"><span>Pinjaman</span>
                  <SearchableSelect
                    v-model="formAngsuran.pinjaman"
                    class="inp"
                    placeholder="Pilih pinjaman"
                    :options="pinjamanOptions"
                  />
                </label>
                <div class="f full">
                  <table class="tbl" aria-label="Tunggakan angsuran">
                    <thead><tr><th>Angsuran ke</th><th>Jatuh tempo</th><th class="num">Pokok</th><th class="num">Bunga</th></tr></thead>
                    <tbody>
                      <tr><td>9</td><td>25/10/2026</td><td class="num">1.000.000</td><td class="num">120.000</td></tr>
                      <tr><td>10</td><td>25/11/2026</td><td class="num">1.000.000</td><td class="num">120.000</td></tr>
                    </tbody>
                  </table>
                </div>
                <label class="f"><span>Denda (Rp)</span><input class="inp right" type="text" readonly value="24.000" /></label>
                <label class="f"><span>Tanggal bayar</span><DateInput v-model="formAngsuran.tanggal" class="inp" /></label>
                <label class="f full"><span>Jumlah dibayar (Rp)</span><NumericInput v-model="formAngsuran.jumlah" class="inp" placeholder="0" /></label>
                <div class="f full"><div class="sum"><span>Total tunggakan + denda</span><b>Rp 2.264.000</b></div></div>
              </div>
            </div>
            <div class="btns">
              <button type="button" class="btn" @click="closeWindow(w.id)">Tutup</button>
              <button type="button" class="btn pri" @click="simpan(w)">Bayar Angsuran</button>
            </div>
          </template>

          <!-- Edit Anggota -->
          <template v-else-if="w.type === 'anggotaEdit'">
            <div class="pad anggota-pad">
              <div class="fgrid anggota-form">
                <label class="member-number-row"><span>No.</span><div class="inp member-number-input" role="status" aria-label="Nomor anggota">{{ formAnggotaEdit.no }}</div></label>
                <label class="f"><span>Tanggal gabung</span><DateInput v-model="formAnggotaEdit.tanggalGabung" class="inp" /></label>
                <label class="f"><span>NIK / No. KTP</span><input v-model="formAnggotaEdit.nik" class="inp" type="text" inputmode="numeric" maxlength="16" placeholder="16 digit NIK" autocomplete="off" /></label>
                <label class="f full"><span>Nama lengkap</span><input v-model="formAnggotaEdit.nama" class="inp" type="text" placeholder="Sesuai kartu identitas" /></label>
                <label class="f"><span>Tempat lahir</span><input v-model="formAnggotaEdit.tempat" class="inp" type="text" placeholder="Tempat lahir sesuai KTP" /></label>
                <label class="f"><span>Tanggal lahir</span><DateInput v-model="formAnggotaEdit.lahir" class="inp" /></label>
                <label class="f full"><span>Alamat</span><input v-model="formAnggotaEdit.alamat" class="inp" type="text" placeholder="Jalan, nomor, kelurahan" /></label>
                <label class="f"><span>No. HP</span><input v-model="formAnggotaEdit.hp" class="inp" type="text" placeholder="08xx xxxx xxxx" /></label>
                <label class="f"><span>Pekerjaan</span><input v-model="formAnggotaEdit.pekerjaan" class="inp" type="text" placeholder="Contoh: pedagang" /></label>
                <label class="f"><span>Simpanan pokok (Rp)</span><input class="inp right" type="text" readonly :value="fmt(formAnggotaEdit.pokok)" /></label>
                <label class="f"><span>Simpanan wajib/bln (Rp)</span><input class="inp right" type="text" readonly :value="fmt(formAnggotaEdit.wajib)" /></label>
              </div>
            </div>
            <div class="btns">
              <button type="button" class="btn" @click="closeWindow(w.id)">Batal</button>
              <button type="button" class="btn pri" @click="simpanAnggotaEdit(w)">Simpan Perubahan</button>
            </div>
          </template>

          <!-- Anggota Baru -->
          <template v-else-if="w.type === 'baru'">
            <div class="pad anggota-pad">
              <div class="fgrid anggota-form">
                <label class="member-number-row"><span>No.</span><div class="inp member-number-input" role="status" aria-label="Nomor anggota">{{ nomorAnggotaBaru }}</div></label>
                <label class="f"><span>Tanggal gabung</span><DateInput v-model="formAnggota.tanggalGabung" class="inp" /></label>
                <label class="f"><span>NIK / No. KTP</span><input v-model="formAnggota.nik" class="inp" type="text" inputmode="numeric" maxlength="16" placeholder="16 digit NIK" autocomplete="off" /></label>
                <label class="f full"><span>Nama lengkap</span><input v-model="formAnggota.nama" class="inp" type="text" placeholder="Sesuai kartu identitas" /></label>
                <label class="f"><span>Tempat lahir</span><input v-model="formAnggota.tempat" class="inp" type="text" placeholder="Tempat lahir sesuai KTP" /></label>
                <label class="f"><span>Tanggal lahir</span><DateInput v-model="formAnggota.lahir" class="inp" /></label>
                <label class="f full"><span>Alamat</span><input v-model="formAnggota.alamat" class="inp" type="text" placeholder="Jalan, nomor, kelurahan" /></label>
                <label class="f"><span>No. HP</span><input v-model="formAnggota.hp" class="inp" type="text" placeholder="08xx xxxx xxxx" /></label>
                <label class="f"><span>Pekerjaan</span><input v-model="formAnggota.pekerjaan" class="inp" type="text" placeholder="Contoh: pedagang" /></label>
                <label class="f"><span>Simpanan pokok (Rp)</span><NumericInput v-model="formAnggota.pokok" class="inp" placeholder="500.000" /></label>
                <label class="f"><span>Simpanan wajib/bln (Rp)</span><NumericInput v-model="formAnggota.wajib" class="inp" placeholder="50.000" /></label>
              </div>
            </div>
            <div class="btns">
              <button type="button" class="btn" @click="closeWindow(w.id)">Batal</button>
              <button type="button" class="btn pri" @click="simpan(w)">Simpan Anggota</button>
            </div>
          </template>

          <template v-else-if="w.type === 'konfigurasi'">
            <div class="pad">
              <div class="config-intro">
                Atur identitas koperasi yang ditampilkan pada halaman login dan header aplikasi.
              </div>
              <div class="fgrid compact-form">
                <label class="f full">
                  <span>Nama koperasi</span>
                  <input
                    v-model="formKonfigurasi.nama"
                    class="inp"
                    type="text"
                    maxlength="100"
                    placeholder="Masukkan nama koperasi"
                  />
                </label>
                <label class="f full">
                  <span>Nomor badan hukum</span>
                  <input
                    v-model="formKonfigurasi.nomorBadanHukum"
                    class="inp"
                    type="text"
                    maxlength="100"
                    placeholder="Masukkan nomor badan hukum"
                  />
                </label>
                <label class="f full">
                  <span>Alamat</span>
                  <input
                    v-model="formKonfigurasi.alamat"
                    class="inp"
                    type="text"
                    maxlength="200"
                    placeholder="Masukkan alamat jalan / gedung"
                  />
                </label>
                <label class="f">
                  <span>Desa / Kelurahan</span>
                  <input
                    v-model="formKonfigurasi.desa"
                    class="inp"
                    type="text"
                    maxlength="100"
                    placeholder="Masukkan desa/kelurahan"
                  />
                </label>
                <label class="f">
                  <span>Kecamatan</span>
                  <input
                    v-model="formKonfigurasi.kecamatan"
                    class="inp"
                    type="text"
                    maxlength="100"
                    placeholder="Masukkan kecamatan"
                  />
                </label>
                <label class="f">
                  <span>Kabupaten / Kota</span>
                  <input
                    v-model="formKonfigurasi.kabupaten"
                    class="inp"
                    type="text"
                    maxlength="100"
                    placeholder="Masukkan kabupaten/kota"
                  />
                </label>
                <label class="f">
                  <span>Provinsi</span>
                  <input
                    v-model="formKonfigurasi.provinsi"
                    class="inp"
                    type="text"
                    maxlength="100"
                    placeholder="Masukkan provinsi"
                  />
                </label>
                <p class="config-hint">Nilai awal nomor badan hukum adalah data dummy dan dapat diganti sesuai dokumen resmi.</p>
              </div>
            </div>
            <div class="btns">
              <button type="button" class="btn" @click="closeWindow(w.id)">Batal</button>
              <button type="button" class="btn pri" @click="simpanKonfigurasi">Simpan Konfigurasi</button>
            </div>
          </template>
        </div>

        <div v-if="!w.max && !w.tile" class="rs" @pointerdown="startDrag($event, w, 'resize')"></div>
      </section>
    </main>

    <!-- Daftar jendela (seperti taskbar) -->
    <footer class="wlist">
      <button
        v-for="k in taskItems"
        :key="k.id"
        type="button"
        class="tk"
        :class="{ on: k.on, mn: k.min }"
        @click="taskClick(k.w)"
      >{{ k.title }}</button>
    </footer>

    <!-- Status bar -->
    <div class="status">
      <span class="status-msg">{{ msg }}</span>
      <span class="status-count">{{ wins.length }} jendela terbuka</span>
      <span class="status-user">Teller: {{ accountName }} · 26 Nov 2026</span>
    </div>
  </div>
</template>

<style scoped>
.app {
  --hijau: var(--ksu-primary);
  --hijau-tua: var(--ksu-primary-dark);
  --aksen: var(--ksu-accent);
  --pita: var(--ksu-surface-muted);
  --garis: var(--ksu-border);
  width: 100%;
  height: 100vh;
  min-height: 600px;
  display: flex;
  flex-direction: column;
  background: var(--ksu-surface);
  overflow: hidden;
  font-family: Inter, 'Segoe UI', system-ui, sans-serif;
  font-size: 15px;
  color: var(--ksu-text);
}
button { font: inherit; color: inherit; background: none; border: 0; padding: 0; margin: 0; cursor: pointer; }
button:focus-visible, input:focus-visible, select:focus-visible { outline: 3px solid rgba(47, 133, 105, 0.28); outline-offset: 1px; }
svg { fill: none; stroke: currentColor; stroke-width: 1.7; stroke-linecap: round; stroke-linejoin: round; }

/* Title bar & tab */
.titlebar { position: relative; display: flex; justify-content: flex-end; align-items: center; gap: 10px; flex: none; height: 46px; padding: 0 14px; background: var(--hijau); color: #fff; }
.tb-ic { width: 34px; height: 34px; display: grid; place-items: center; border-radius: 6px; color: #fff; transition: background 0.15s ease; }
.tb-ic:hover { background: rgba(255, 255, 255, 0.16); }
.tb-ic svg { width: 19px; height: 19px; }
.titlebar-brand { position: absolute; left: 50%; display: flex; align-items: center; gap: 9px; width: max-content; max-width: calc(100% - 280px); min-width: 0; transform: translateX(-50%); }
.doc-title { min-width: 0; font-size: 15px; font-weight: 500; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.titlebar-logo { display: block; width: 34px; height: 34px; box-sizing: border-box; padding: 2px; border: 1px solid rgba(255, 255, 255, 0.35); border-radius: 7px; background: #fff; object-fit: contain; }
.account-menu { position: relative; flex: none; }
.account-trigger { display: flex; align-items: center; gap: 8px; padding: 4px 7px; border-radius: 7px; color: #fff; white-space: nowrap; transition: background 0.15s ease; }
.account-trigger:hover,
.account-trigger[aria-expanded="true"] { background: rgba(255, 255, 255, 0.14); }
.account-name-label { max-width: 150px; overflow: hidden; text-overflow: ellipsis; }
.account-chevron { width: 14px; height: 14px; opacity: 0.8; }
.avatar { width: 30px; height: 30px; border-radius: 50%; background: #dcece4; color: var(--hijau-tua); display: grid; place-items: center; font-size: 13px; font-weight: 700; }
.account-popover { position: absolute; top: calc(100% + 8px); right: 0; z-index: 2000; box-sizing: border-box; width: 250px; padding: 8px; border: 1px solid #dce4df; border-radius: 10px; background: #fff; color: #1f2c25; box-shadow: 0 12px 32px rgba(20, 39, 31, 0.2); }
.account-summary { display: flex; flex-direction: column; gap: 4px; padding: 10px; }
.account-summary-label { color: #77837c; font-size: 11px; }
.account-summary strong { overflow: hidden; color: #1d2b24; font-size: 14px; text-overflow: ellipsis; }
.account-role { color: #748079; font-size: 11px; }
.account-divider { height: 1px; margin: 4px 0; background: #e8edea; }
.logout-button { display: flex; align-items: center; width: 100%; gap: 10px; padding: 10px; border-radius: 6px; color: #a63e3e; font-size: 13px; text-align: left; }
.logout-button:hover { background: #fff1f0; }
.logout-button svg { width: 17px; height: 17px; }
.tabbar { display: flex; align-items: flex-end; flex: none; gap: 4px; padding: 5px 14px 0; background: var(--hijau); }
.tabs { display: flex; align-items: flex-end; gap: 2px; flex: 1; min-width: 0; overflow-x: auto; }
.tabbar > .tb-ic { margin-bottom: 3px; }
.tab { height: 38px; padding: 0 17px; color: #e6f2ee; font-size: 15px; white-space: nowrap; border-radius: 6px 6px 0 0; flex: none; }
.tab:hover { background: rgba(255, 255, 255, 0.12); }
.tab.on { background: var(--pita); color: var(--hijau-tua); font-weight: 600; }
.tab.file { background: #0a4a3f; color: #fff; font-weight: 600; }

/* Pita */
.ribbon { display: flex; flex: none; overflow-x: auto; background: #e4ede8; border-bottom: 2px solid #a8bdb0; box-shadow: 0 2px 4px rgba(20, 60, 45, 0.08); }
.grp { display: flex; flex-direction: column; padding: 8px 10px 0; border-right: 1px solid #aabdb1; flex: none; }
.gb { display: grid; grid-template-rows: repeat(3, 30px); grid-auto-flow: column; gap: 0 3px; align-content: start; }
.gl { margin: 0 -10px; padding: 3px 10px 4px; background: #dbe7e0; color: #344c40; font-size: 13px; text-align: center; white-space: nowrap; }
.rb { display: flex; align-items: center; gap: 8px; padding: 0 10px; border: 1px solid transparent; border-radius: 6px; white-space: nowrap; font-size: 14px; transition: background 0.15s ease, border-color 0.15s ease; }
.rb svg { width: 18px; height: 18px; flex: none; color: var(--hijau); }
.rb:hover { background: #dce9e2; border-color: #79a28b; box-shadow: 0 1px 2px rgba(16, 75, 61, 0.12); }
.rb.b { grid-row: span 3; flex-direction: column; justify-content: center; gap: 6px; padding: 0 12px; min-width: 64px; }
.rb.b svg { width: 32px; height: 32px; }
.rb.b span { white-space: normal; text-align: center; line-height: 1.2; max-width: 86px; }
.rb:disabled { opacity: 0.45; cursor: not-allowed; }
.rb:disabled:hover { background: transparent; border-color: transparent; box-shadow: none; }

/* Area kerja MDI */
.mdi { flex: 1; min-height: 0; position: relative; overflow: hidden; background: var(--ksu-canvas); }
.mdi-empty-state { position: absolute; inset: 0; display: flex; flex-direction: column; justify-content: center; align-items: center; gap: 12px; padding: 24px; text-align: center; pointer-events: none; user-select: none; }
.mdi-empty-emblem { display: grid; place-items: center; width: 132px; height: 132px; box-sizing: border-box; padding: 10px; border: 1px solid var(--ksu-border); border-radius: 26px; background: var(--ksu-surface); box-shadow: 0 10px 24px rgba(34, 75, 56, 0.08); }
.mdi-empty-emblem img { display: block; width: 100%; height: 100%; object-fit: contain; }
.mdi-empty-title { color: var(--ksu-primary-dark); font-size: 30px; font-weight: 650; letter-spacing: 0.01em; }
.mdi-empty-hint { color: var(--ksu-muted); font-size: 14px; }
.win { position: absolute; box-sizing: border-box; display: flex; flex-direction: column; min-width: 320px; min-height: 180px; background: var(--ksu-surface); border: 1px solid #d5e0d9; border-radius: 7px; box-shadow: 0 10px 28px rgba(20, 39, 31, 0.18); overflow: hidden; }
.win.min { display: none; }
.wt { display: flex; align-items: center; gap: 8px; flex: none; height: 36px; padding: 0 6px 0 14px; background: #73847b; color: #fff; cursor: default; user-select: none; touch-action: none; }
.win.act .wt { background: var(--hijau); }
.wtt { flex: 1; min-width: 0; font-size: 15px; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.wbtn { width: 32px; height: 28px; display: grid; place-items: center; border-radius: 5px; color: #fff; }
.wbtn:hover { background: rgba(255, 255, 255, 0.22); }
.wbtn.x:hover { background: #c0392b; }
.wbtn svg { width: 15px; height: 15px; stroke-width: 1.6; }
.wbody { flex: 1; min-height: 0; display: flex; flex-direction: column; overflow: hidden; background: #fff; }
.rs { position: absolute; right: 0; bottom: 0; width: 16px; height: 16px; cursor: nwse-resize; touch-action: none; }
.rs::after { content: ''; position: absolute; right: 3px; bottom: 3px; width: 7px; height: 7px; border-right: 2px solid #8a9690; border-bottom: 2px solid #8a9690; }

/* Isi jendela */
.wtool { display: flex; align-items: center; gap: 10px; flex: none; padding: 12px 14px; background: var(--pita); border-bottom: 1px solid var(--garis); }
.tblwrap { flex: 1; min-height: 0; overflow: auto; }
.tbl { border-collapse: collapse; width: 100%; font-size: 14px; }
.tbl th { position: sticky; top: 0; background: var(--ksu-accent-soft); color: var(--hijau-tua); text-align: left; font-weight: 600; padding: 10px 12px; border-bottom: 2px solid var(--hijau); white-space: nowrap; }
.tbl td { padding: 9px 12px; border-bottom: 1px solid #e5ebe7; white-space: nowrap; cursor: default; }
.tbl tbody tr:hover td { background: #f4f8f5; }
.tbl tr.sel td { background: #e2efe8; }
.tbl tr.stopped td { color: #b42318; background: #fff4cc; }
.tbl .num { text-align: right; font-variant-numeric: tabular-nums; }
.tbl .member-name { text-align: left; }
.tbl .member-address { text-align: left; }
.tbl .member-job { text-align: left; }
.member-actions { display: flex; align-items: center; gap: 6px; }
.table-action { display: inline-grid; place-items: center; width: 30px; height: 30px; padding: 5px; border: 1px solid var(--garis); border-radius: 6px; color: var(--hijau); background: #fff; cursor: pointer; }
.table-action:hover { background: var(--ksu-accent-soft); border-color: var(--hijau); }
.table-action.delete { color: #a33b36; }
.table-action.delete:hover { background: #fff0ef; border-color: #c76b65; }
.table-action svg { width: 16px; height: 16px; fill: none; stroke: currentColor; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }
.chip { display: inline-block; padding: 3px 10px; border-radius: 999px; font-weight: 600; font-size: 13px; }
.chip.sok { background: #d9f0e3; color: #0b5a38; }
.chip.swa { background: #fdf0c9; color: #7a5200; }
.chip.sbad { background: #fbdad6; color: #8f1d12; }
.chip.smu { background: #eceeed; color: #4b514e; }
.chip.berhenti { background: #fee4e2; color: #b42318; }
.wfoot { flex: none; display: flex; gap: 18px; padding: 9px 14px; background: var(--pita); border-top: 1px solid var(--garis); color: #3a423f; font-size: 14px; }
.pad { flex: 1; min-height: 0; overflow: auto; padding: 18px 20px; }
.config-intro { margin-bottom: 18px; color: #647169; font-size: 13px; line-height: 1.5; }
.fgrid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px 16px; }
.member-number-row { grid-column: 1 / -1; display: flex; align-items: center; justify-content: flex-end; gap: 8px; color: #3a423f; font-size: 14px; font-weight: 500; }
.inp.member-number-input { display: flex; align-items: center; justify-content: center; flex: none; width: 190px; text-align: center; background: var(--hijau); border-color: var(--hijau); color: #fff; font-weight: 600; }
.config-hint { grid-column: 1 / -1; margin: 0; color: #7a857e; font-size: 12px; line-height: 1.5; }
.f { display: flex; flex-direction: column; gap: 6px; min-width: 0; font-size: 14px; font-weight: 500; color: #3a423f; text-align: left; }
.f.full { grid-column: 1 / -1; }
.inp { height: 38px; box-sizing: border-box; min-width: 0; border: 1px solid #b7c4bd; border-radius: 6px; padding: 0 12px; font: inherit; color: #1f2623; background: #fff; transition: border-color 0.15s ease, box-shadow 0.15s ease; }
.inp:hover { border-color: #83988c; }
.inp:focus { border-color: var(--aksen); box-shadow: 0 0 0 3px rgba(47, 133, 105, 0.14); outline: none; }
.inp.grow { flex: 1; }
.inp.right { text-align: right; }
.inp[readonly] { background: #eef1ee; color: #4a524e; }
.wtool .filter-select { flex: 0 0 180px; }
.sum { display: flex; justify-content: space-between; gap: 12px; padding: 12px 14px; border-radius: 6px; background: var(--ksu-accent-soft); border: 1px solid #cfe1d7; font-variant-numeric: tabular-nums; }
.sum b { font-weight: 700; color: var(--hijau-tua); }
.btns { flex: none; display: flex; justify-content: flex-end; gap: 10px; padding: 12px 18px; background: var(--pita); border-top: 1px solid var(--garis); }
.btn { height: 40px; padding: 0 20px; border: 1px solid #b7c4bd; border-radius: 6px; background: #fff; font-weight: 500; transition: background 0.15s ease, border-color 0.15s ease; }
.btn:hover { background: #eef1ee; }
.btn.pri { background: var(--hijau); border-color: var(--hijau); color: #fff; font-weight: 600; }
.btn.pri:hover { background: var(--hijau-tua); }

/* Daftar jendela & status */
.wlist { display: flex; align-items: flex-start; flex: none; height: 42px; padding: 0 12px; gap: 4px; overflow-x: auto; background: var(--hijau); }
.lbl { color: #53615a; font-size: 14px; margin-right: 4px; white-space: nowrap; }
.tk { height: 32px; max-width: 220px; padding: 0 14px; border: 1px solid rgba(255, 255, 255, 0.28); border-top: 0; border-radius: 0 0 6px 6px; background: rgba(255, 255, 255, 0.12); color: rgba(255, 255, 255, 0.9); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; flex: none; }
.tk:hover { background: rgba(255, 255, 255, 0.22); }
.tk.on { background: var(--ksu-canvas); border-color: var(--ksu-border); border-top: 0; box-shadow: inset 0 -3px 0 var(--aksen); font-weight: 600; color: var(--hijau-tua); }
.tk.mn { font-style: italic; }
.status { display: flex; align-items: center; flex: none; gap: 18px; height: 32px; padding: 0 14px; background: var(--hijau); border-top: 1px solid rgba(255, 255, 255, 0.16); font-size: 14px; color: rgba(255, 255, 255, 0.9); white-space: nowrap; overflow: hidden; }
.status-msg { font-weight: 600; color: #fff; }
.status-count { flex: 1; min-width: 0; text-align: right; overflow: hidden; text-overflow: ellipsis; }
.status-user { color: rgba(255, 255, 255, 0.78); }

@media (max-width: 760px) {
  .titlebar { gap: 8px; padding: 0 10px; }
  .titlebar-brand { max-width: calc(100% - 100px); }
  .account-name-label { display: none; }
  .tabbar { padding-inline: 8px; }
  .tab { padding-inline: 12px; }
  .grp { padding-inline: 7px; }
  .wtool .filter-select { flex-basis: 145px; }
  .status { gap: 10px; padding-inline: 10px; }
  .status-user { display: none; }
}

@media (max-height: 900px) {
  .anggota-pad { padding-block: 10px; }
  .anggota-form { gap: 4px 16px; }
  .anggota-form .f { gap: 2px; }
  .anggota-form .inp { height: 32px; }
}

@media (max-height: 800px) {
  .anggota-pad { padding-block: 6px; }
  .anggota-form { gap: 2px 12px; }
  .anggota-form .f { gap: 1px; }
  .anggota-form .inp { height: 30px; }
}

@media (max-height: 700px) {
  .compact-form { gap: 4px 16px; }
  .compact-form .f { gap: 2px; }
  .compact-form .inp { height: 32px; }
  .compact-form .tbl th,
  .compact-form .tbl td { padding-block: 5px; }
  .compact-form .sum { padding-block: 8px; }
}
</style>
