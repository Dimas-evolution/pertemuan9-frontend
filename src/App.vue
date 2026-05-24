<script setup>
import { ref, onMounted } from 'vue'

// State management dasar aplikasi
const message = ref('Menghubungkan ke API Backend...')
const dataList = ref([])
const isLoading = ref(true)
const isError = ref(false)

// Fungsi untuk mengambil data dari backend
const fetchData = async () => {
  try {
    isLoading.value = true
    isError.value = false
    
    // Jalur simulasi data backend
    setTimeout(() => {
      message.value = 'Berhasil tersinkronisasi dengan sistem database API'
      dataList.value = [
        { id: 1, name: 'Item Dashboard Utama', status: 'Aktif' },
        { id: 2, name: 'Modul Integrasi Database', status: 'Pending' },
        { id: 3, name: 'Gerbang Pembayaran E-Wallet', status: 'Nonaktif' }
      ]
      isLoading.value = false
    }, 1200)

  } catch (error) {
    console.error("Gagal memuat data:", error)
    message.value = 'Koneksi ke backend gagal!'
    isError.value = true
    isLoading.value = false
  }
}

onMounted(() => {
  fetchData()
})
</script>

<template>
  <div class="app-container">
    <header class="app-header">
      <div class="logo-vue">V</div>
      <h1>Vue.js Production Environment</h1>
      <p class="sub-text">Multi-Root Workspace Frontend Architecture</p>
    </header>

    <main class="app-content">
      <div class="status-card" :class="{ 'card-success': !isError && !isLoading, 'card-error': isError }">
        <h3>Status Sistem:</h3>
        <p class="status-msg">{{ message }}</p>
      </div>

      <div class="data-section">
        <div class="section-header">
          <h2>Daftar Data API</h2>
          <button @click="fetchData" class="btn-refresh" :disabled="isLoading">
            {{ isLoading ? 'Memuat...' : 'Refresh Data' }}
          </button>
        </div>

        <div v-if="isLoading" class="skeleton-loader">
          Memproses sinkronisasi data internal...
        </div>

        <ul v-else class="item-list">
          <li v-for="item in dataList" :key="item.id" class="item-card">
            <span class="item-id">#{{ item.id }}</span>
            <span class="item-name">{{ item.name }}</span>
            <span class="status-badge" :class="item.status.toLowerCase()">{{ item.status }}</span>
          </li>
        </ul>
      </div>
    </main>
  </div>
</template>

<style scoped>
.app-container { max-width: 700px; margin: 40px auto; padding: 20px; font-family: sans-serif; }
.app-header { text-align: center; margin-bottom: 30px; }
.logo-vue { width: 50px; height: 50px; background-color: #42b883; color: #35495e; font-weight: bold; font-size: 24pt; line-height: 50px; border-radius: 10px; margin: 0 auto 15px auto; text-align: center; }
.sub-text { color: #7f8c8d; font-size: 10pt; margin: 0; }
.status-card { background-color: #fff; border-radius: 8px; padding: 15px 20px; margin-bottom: 25px; border-left: 5px solid #f39c12; box-shadow: 0 2px 5px rgba(0,0,0,0.05); }
.card-success { border-left-color: #2ecc71; background-color: #e8f8f5; }
.card-error { border-left-color: #e74c3c; background-color: #fdb9b9; }
.status-msg { font-family: monospace; font-size: 10pt; margin: 5px 0 0 0; }
.section-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; }
.btn-refresh { background-color: #35495e; color: white; border: none; padding: 8px 16px; border-radius: 4px; cursor: pointer; font-size: 9pt; }
.btn-refresh:hover { background-color: #42b883; }
.item-list { list-style: none; padding: 0; margin: 0; }
.item-card { background: white; padding: 15px; margin-bottom: 10px; border-radius: 6px; border: 1px solid #e2e8f0; display: flex; justify-content: space-between; align-items: center; }
.item-id { font-weight: bold; color: #42b883; }
.item-name { color: #2c3e50; font-weight: 500; flex-grow: 1; margin-left: 15px; }
.status-badge { padding: 3px 8px; border-radius: 4px; font-size: 8.5pt; font-weight: bold; }
.status-badge.aktif { background-color: #e8f5e9; color: #2e7d32; }
.status-badge.pending { background-color: #fff3e0; color: #ef6c00; }
.status-badge.nonaktif { background-color: #ffebee; color: #c62828; }
.skeleton-loader { text-align: center; color: #7f8c8d; padding: 30px; font-style: italic; }
</style>