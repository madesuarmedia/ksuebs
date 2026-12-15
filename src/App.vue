<script setup>
import { reactive, ref, watch } from 'vue'
import KoperasiMdi from './KoperasiMdi.vue'
import LoginView from './components/LoginView.vue'

const isLoggedIn = ref(false)
const userName = ref('Admin Kasir')
const cooperative = reactive({
  name: 'KSU Eka Bhuana Sari',
  legalNumber: 'DUMMY-0000/DEMO',
})

watch(
  () => [cooperative.name, cooperative.legalNumber],
  ([name, legalNumber]) => {
    document.title = `${name} — No. Badan Hukum: ${legalNumber}`
  },
  { immediate: true },
)

function handleLogin(username) {
  userName.value = username
  isLoggedIn.value = true
}

function handleLogout() {
  userName.value = 'Admin Kasir'
  isLoggedIn.value = false
}

function updateCooperative(configuration) {
  cooperative.name = configuration.name
  cooperative.legalNumber = configuration.legalNumber
}
</script>

<template>
  <LoginView
    v-if="!isLoggedIn"
    :cooperative-name="cooperative.name"
    :legal-number="cooperative.legalNumber"
    @login="handleLogin"
  />
  <KoperasiMdi
    v-else
    :user-name="userName"
    :cooperative-name="cooperative.name"
    :legal-number="cooperative.legalNumber"
    @logout="handleLogout"
    @update:cooperative="updateCooperative"
  />
</template>
