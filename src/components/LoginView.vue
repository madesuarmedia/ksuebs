<script setup>
import { ref } from 'vue'

defineProps({
  cooperativeName: {
    type: String,
    default: 'KSU Eka Bhuana Sari',
  },
  legalNumber: {
    type: String,
    default: 'DUMMY-0000/DEMO',
  },
})

const emit = defineEmits(['login'])
const username = ref('')
const password = ref('')
const passwordVisible = ref(false)

function submitLogin() {
  if (!username.value.trim() || !password.value) return
  emit('login', username.value.trim())
}
</script>

<template>
  <main class="login-page">
    <section class="login-card" :aria-label="`Login ${cooperativeName}`">
      <aside class="brand-panel">
        <div class="brand-orb brand-orb-top"></div>
        <div class="brand-orb brand-orb-bottom"></div>

        <div class="brand-content">
          <div class="brand-name">
            <span class="brand-logo">
              <img src="/logo-koperasi-indonesia.gif" alt="Logo Gerakan Koperasi Indonesia" />
            </span>
            <span>
              <strong>{{ cooperativeName.toUpperCase() }}</strong>
              <small>No. Badan Hukum: {{ legalNumber }}</small>
            </span>
          </div>

          <div class="brand-message">
            <span class="eyebrow">LAYANAN KOPERASI DIGITAL</span>
            <h1>Kelola koperasi dengan lebih mudah.</h1>
            <p>
              Satu ruang kerja untuk mengelola anggota, simpanan, pinjaman, dan
              aktivitas koperasi.
            </p>
          </div>

          <div class="feature-list" aria-label="Fitur aplikasi">
            <div class="feature-item">
              <span class="feature-check" aria-hidden="true">✓</span>
              <span>Data anggota terorganisasi</span>
            </div>
            <div class="feature-item">
              <span class="feature-check" aria-hidden="true">✓</span>
              <span>Transaksi tercatat dengan rapi</span>
            </div>
            <div class="feature-item">
              <span class="feature-check" aria-hidden="true">✓</span>
              <span>Informasi dalam satu dashboard</span>
            </div>
          </div>
        </div>

        <div class="brand-footer">
          <span class="status-dot"></span>
          <span>Portal operasional koperasi</span>
          <span class="footer-divider">•</span>
          <span>Versi demo</span>
        </div>
      </aside>

      <div class="form-panel">
        <div class="form-heading">
          <span class="form-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24">
              <path d="M20 21a8 8 0 0 0-16 0M12 13a5 5 0 1 0 0-10 5 5 0 0 0 0 10Z" />
            </svg>
          </span>
          <span class="form-eyebrow">PORTAL PETUGAS</span>
        </div>

        <h2>Selamat datang</h2>
        <p class="form-description">Masuk untuk melanjutkan ke sistem koperasi.</p>

        <form class="login-form" @submit.prevent="submitLogin">
          <label class="login-field">
            <span>Username</span>
            <span class="input-wrap">
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <circle cx="12" cy="8" r="4" />
                <path d="M4 21a8 8 0 0 1 16 0" />
              </svg>
              <input
                v-model="username"
                type="text"
                name="username"
                autocomplete="username"
                placeholder="Masukkan username"
                required
              />
            </span>
          </label>

          <label class="login-field">
            <span>Kata sandi</span>
            <span class="input-wrap">
              <svg viewBox="0 0 24 24" aria-hidden="true">
                <rect x="4" y="10" width="16" height="11" rx="2" />
                <path d="M8 10V7a4 4 0 1 1 8 0v3M12 14v3" />
              </svg>
              <input
                v-model="password"
                :type="passwordVisible ? 'text' : 'password'"
                name="password"
                aria-label="Kata sandi"
                autocomplete="current-password"
                placeholder="Masukkan kata sandi"
                required
              />
              <button
                class="password-toggle"
                type="button"
                :aria-label="passwordVisible ? 'Sembunyikan kata sandi' : 'Tampilkan kata sandi'"
                @click="passwordVisible = !passwordVisible"
              >
                <svg v-if="!passwordVisible" viewBox="0 0 24 24" aria-hidden="true">
                  <path d="M2 12s3.6-7 10-7 10 7 10 7-3.6 7-10 7S2 12 2 12Z" />
                  <circle cx="12" cy="12" r="3" />
                </svg>
                <svg v-else viewBox="0 0 24 24" aria-hidden="true">
                  <path d="m3 3 18 18M10.6 10.6a2 2 0 0 0 2.8 2.8" />
                  <path d="M9.9 5.2A10.7 10.7 0 0 1 12 5c6.4 0 10 7 10 7a14 14 0 0 1-3.1 3.8M6.2 6.2C3.5 8 2 12 2 12s3.6 7 10 7c1.3 0 2.5-.3 3.5-.8" />
                </svg>
              </button>
            </span>
          </label>

          <button class="login-button" type="submit">
            <span>Masuk ke aplikasi</span>
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <path d="M5 12h14M13 6l6 6-6 6" />
            </svg>
          </button>
        </form>

        <div class="demo-notice" role="note">
          <span class="notice-icon" aria-hidden="true">i</span>
          <p>
            <strong>Mode mockup.</strong> Autentikasi belum terhubung; isian apa
            pun akan membuka aplikasi.
          </p>
        </div>

        <p class="form-footer">© 2026 {{ cooperativeName }}</p>
      </div>
    </section>
  </main>
</template>

<style scoped>
.login-page {
  display: grid;
  place-items: center;
  box-sizing: border-box;
  min-height: 100svh;
  padding: 36px 24px;
  background: var(--ksu-canvas);
  color: #1e2b25;
  font-family: Inter, "Segoe UI", Arial, sans-serif;
  text-align: left;
}

.login-card {
  display: grid;
  grid-template-columns: minmax(0, 0.92fr) minmax(420px, 1.08fr);
  width: min(1060px, 100%);
  min-height: 640px;
  overflow: hidden;
  border: 1px solid var(--ksu-border);
  border-radius: 20px;
  background: var(--ksu-surface);
  box-shadow: 0 28px 80px rgba(27, 55, 42, 0.16);
}

.brand-panel {
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-width: 0;
  overflow: hidden;
  padding: 42px 44px 30px;
  background: linear-gradient(150deg, var(--ksu-primary-dark) 0%, var(--ksu-primary) 58%, var(--ksu-accent) 100%);
  color: #fff;
}

.brand-orb {
  position: absolute;
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 50%;
  pointer-events: none;
}

.brand-orb-top {
  top: -118px;
  right: -120px;
  width: 340px;
  height: 340px;
  box-shadow:
    0 0 0 28px rgba(255, 255, 255, 0.025),
    0 0 0 64px rgba(255, 255, 255, 0.02);
}

.brand-orb-bottom {
  right: -96px;
  bottom: 76px;
  width: 210px;
  height: 210px;
  background: rgba(255, 255, 255, 0.035);
}

.brand-content,
.brand-footer {
  position: relative;
  z-index: 1;
}

.brand-name {
  display: flex;
  align-items: center;
  gap: 12px;
}

.brand-logo {
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  box-sizing: border-box;
  padding: 3px;
  border: 1px solid rgba(255, 255, 255, 0.35);
  border-radius: 13px;
  background: #fff;
}

.brand-logo img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.brand-name strong,
.brand-name small {
  display: block;
}

.brand-name strong {
  font-size: 13px;
  letter-spacing: 0.1em;
}

.brand-name small {
  margin-top: 4px;
  color: rgba(255, 255, 255, 0.68);
  font-size: 9px;
  font-weight: 600;
  letter-spacing: 0.13em;
}

.brand-message {
  max-width: 390px;
  margin-top: 105px;
}

.eyebrow,
.form-eyebrow {
  color: #9de3cf;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.14em;
}

.brand-message h1 {
  margin: 18px 0 16px;
  color: #fff;
  font-size: clamp(32px, 3.2vw, 42px);
  font-weight: 650;
  letter-spacing: -0.035em;
  line-height: 1.14;
}

.brand-message p {
  max-width: 345px;
  color: rgba(255, 255, 255, 0.78);
  font-size: 15px;
  line-height: 1.7;
}

.feature-list {
  display: grid;
  gap: 15px;
  margin-top: 36px;
}

.feature-item {
  display: flex;
  align-items: center;
  gap: 11px;
  color: rgba(255, 255, 255, 0.9);
  font-size: 13px;
}

.feature-check {
  display: grid;
  place-items: center;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  background: rgba(157, 227, 207, 0.17);
  color: #a4ead6;
  font-size: 12px;
  font-weight: 700;
}

.brand-footer {
  display: flex;
  align-items: center;
  gap: 8px;
  padding-top: 25px;
  border-top: 1px solid rgba(255, 255, 255, 0.16);
  color: rgba(255, 255, 255, 0.7);
  font-size: 11px;
}

.status-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #a5e9d4;
  box-shadow: 0 0 0 4px rgba(165, 233, 212, 0.12);
}

.footer-divider {
  color: rgba(255, 255, 255, 0.45);
}

.form-panel {
  display: flex;
  flex-direction: column;
  justify-content: center;
  box-sizing: border-box;
  width: 100%;
  max-width: 540px;
  margin: 0 auto;
  padding: 58px 60px 42px;
}

.form-heading {
  display: flex;
  align-items: center;
  gap: 11px;
  margin-bottom: 25px;
}

.form-icon {
  display: grid;
  place-items: center;
  width: 38px;
  height: 38px;
  border-radius: 11px;
  background: var(--ksu-accent-soft);
  color: var(--ksu-accent);
}

.form-icon svg {
  width: 21px;
  height: 21px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.6;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.form-eyebrow {
  color: var(--ksu-accent);
}

.form-panel h2 {
  margin: 0;
  color: #1e2b25;
  font-size: 30px;
  font-weight: 650;
  letter-spacing: -0.035em;
  line-height: 1.2;
}

.form-description {
  margin-top: 9px;
  color: #748079;
  font-size: 14px;
  line-height: 1.6;
}

.login-form {
  display: grid;
  gap: 19px;
  margin-top: 34px;
}

.login-field {
  display: grid;
  gap: 8px;
  color: #34423a;
  font-size: 13px;
  font-weight: 600;
}

.input-wrap {
  display: flex;
  align-items: center;
  height: 49px;
  box-sizing: border-box;
  gap: 11px;
  padding: 0 14px;
  border: 1px solid #d5ded8;
  border-radius: 8px;
  background: #fff;
  transition: border-color 0.15s ease, box-shadow 0.15s ease;
}

.input-wrap:focus-within {
  border-color: var(--ksu-accent);
  box-shadow: 0 0 0 3px rgba(47, 133, 105, 0.14);
}

.input-wrap > svg {
  flex: none;
  width: 18px;
  height: 18px;
  fill: none;
  stroke: #84928a;
  stroke-width: 1.6;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.input-wrap input {
  flex: 1;
  width: 0;
  height: 100%;
  min-width: 0;
  border: 0;
  outline: 0;
  background: transparent;
  color: #24332b;
  font: inherit;
  font-size: 14px;
}

.input-wrap input::placeholder {
  color: #a1aba5;
  font-weight: 400;
}

.password-toggle {
  display: grid;
  flex: none;
  place-items: center;
  width: 30px;
  height: 34px;
  border: 0;
  border-radius: 5px;
  background: transparent;
  color: #7e8d84;
  cursor: pointer;
}

.password-toggle:hover {
  background: var(--ksu-accent-soft);
  color: var(--ksu-accent);
}

.password-toggle svg {
  width: 18px;
  height: 18px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.6;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.login-button {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 50px;
  gap: 10px;
  margin-top: 5px;
  border: 0;
  border-radius: 8px;
  background: linear-gradient(100deg, var(--ksu-primary), var(--ksu-accent));
  box-shadow: 0 7px 16px rgba(23, 98, 79, 0.18);
  color: #fff;
  font: inherit;
  font-size: 14px;
  font-weight: 650;
  cursor: pointer;
  transition: transform 0.15s ease, box-shadow 0.15s ease, background 0.15s ease;
}

.login-button:hover {
  transform: translateY(-1px);
  background: linear-gradient(100deg, var(--ksu-primary-dark), var(--ksu-primary));
  box-shadow: 0 9px 20px rgba(23, 98, 79, 0.24);
}

.login-button:focus-visible,
.password-toggle:focus-visible {
  outline: 3px solid rgba(47, 133, 105, 0.3);
  outline-offset: 2px;
}

.login-button svg {
  width: 18px;
  height: 18px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.8;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.demo-notice {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin-top: 24px;
  padding: 12px 13px;
  border: 1px solid #e8e4cf;
  border-radius: 8px;
  background: #fbfaf4;
  color: #716b52;
}

.notice-icon {
  display: grid;
  flex: none;
  place-items: center;
  width: 17px;
  height: 17px;
  border: 1px solid #a69b6b;
  border-radius: 50%;
  font-size: 11px;
  font-weight: 700;
  line-height: 1;
}

.demo-notice p {
  font-size: 11px;
  line-height: 1.55;
}

.demo-notice strong {
  color: #625a3c;
}

.form-footer {
  margin-top: 32px;
  color: #9aa49e;
  font-size: 11px;
  text-align: center;
}

@media (max-width: 820px) {
  .login-page {
    padding: 24px 18px;
  }

  .login-card {
    grid-template-columns: minmax(0, 0.85fr) minmax(360px, 1.15fr);
    min-height: 590px;
  }

  .brand-panel {
    padding: 34px 30px 25px;
  }

  .brand-message {
    margin-top: 82px;
  }

  .form-panel {
    padding-inline: 38px;
  }
}

@media (max-width: 640px) {
  .login-page {
    display: block;
    padding: 0;
    background: #fff;
  }

  .login-card {
    display: flex;
    flex-direction: column;
    min-height: 100svh;
    border: 0;
    border-radius: 0;
    box-shadow: none;
  }

  .brand-panel {
    min-height: 206px;
    padding: 25px 24px 22px;
  }

  .brand-name {
    gap: 10px;
  }

  .brand-logo {
    width: 38px;
    height: 38px;
    border-radius: 11px;
  }

  .brand-message {
    margin-top: 30px;
  }

  .brand-message h1 {
    max-width: 340px;
    margin: 11px 0 8px;
    font-size: 27px;
  }

  .brand-message p,
  .feature-list,
  .brand-footer {
    display: none;
  }

  .form-panel {
    max-width: none;
    padding: 34px 24px 28px;
  }

  .form-heading {
    margin-bottom: 19px;
  }

  .form-panel h2 {
    font-size: 27px;
  }

  .login-form {
    margin-top: 27px;
  }
}

@media (max-height: 720px) and (min-width: 641px) {
  .login-page {
    padding-block: 18px;
  }

  .login-card {
    min-height: 590px;
  }

  .brand-message {
    margin-top: 70px;
  }

  .form-panel {
    padding-block: 36px;
  }

  .login-form {
    gap: 15px;
    margin-top: 25px;
  }

  .form-footer {
    margin-top: 20px;
  }
}
</style>
