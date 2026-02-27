<script setup>
import { ref, onMounted } from "vue"
import axios from "axios"
import ChartVote from "./components/ChartVote.vue"

const kandidat1 = ref(0)
const kandidat2 = ref(0)

const fetchVoting = async () => {
  try {
   const res = await axios.get(
  "https://script.google.com/macros/s/AKfycbzc_LrYdUIGskMBVSaxHMDHcdBEfIzUIkLFbsJLOrBHe9WTJfGlvzOqBbDd14HjRu1V/exec?nocache=" + new Date().getTime()
)

    kandidat1.value = res.data.kandidat1
    kandidat2.value = res.data.kandidat2
  } catch (error) {
    console.error(error)
  }
}

onMounted(() => {
  fetchVoting()

  setInterval(fetchVoting, 1000)
})
</script>

<template>
  <div class="main-wrapper">
    <div class="header-container">
    <div class="logo-box">
  <div class="logo-wrapper">
    <img src="/logo-1.png" class="logo-item" alt="Logo 1">
  </div>
  <div class="logo-wrapper">
    <img src="/logo-2.png" class="logo-item" alt="Logo 2">
  </div>
  <div class="logo-wrapper">
    <img src="/resize.png" class="logo-item logo-kpkmi" alt="Logo 3">
  </div>
</div>
      
      <h1 class="main-title">
        KOMISI PEMILIHAN KETUA MAHASISWA<br>
        INFORMATIKA 2025/2026
      </h1>
    </div>

    <div class="chart-container">
      <ChartVote
      :kandidat1="kandidat1"
      :kandidat2="kandidat2"
    />
    </div>
  </div>
</template>

<style scoped>
 .logo-box {
  background-color: rgba(255, 255, 255, 0.95);
  padding: 10px 40px;
  border-radius: 0 0 25px 25px;

  display: flex;
  justify-content: center;
  gap: 30px;

  width: fit-content;      
  margin: 0 auto;         
  
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.25);
}

  .logo-wrapper {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 80px;   
    height: 80px;  
  }

  .logo-item {
    max-width: 100%;
    max-height: 100%;
    object-fit: contain;
    filter: drop-shadow(0px 4px 4px rgba(0,0,0,0.2));
    transition: transform 0.3s ease;
  }
 
.logo-item:hover {
  transform: scale(1.1);
}

 
</style>