<script setup>
import { ref, onMounted } from "vue"
import axios from "axios"
import ChartVote from "./ChartVote.vue"

const kandidat1 = ref(0)
const kandidat2 = ref(0)

const fetchVoting = async () => {
  try {
    const res = await axios.get("https://script.google.com/macros/s/AKfycbzB-peUelcI7j30Gc2U91VwSfE3uH25DNEdwtRDalqr-KE1avWtIcDcBPTQ-E9b3RG2/exec")
    kandidat1.value = res.data.kandidat1
    kandidat2.value = res.data.kandidat2
  } catch (err) {
    console.error(err)
  }
}

onMounted(() => {
  fetchVoting()
  setInterval(fetchVoting, 2000)
})
</script>

<template>
  <div>
    <ChartVote
      :kandidat1="kandidat1"
      :kandidat2="kandidat2"
    />
  </div>
</template>