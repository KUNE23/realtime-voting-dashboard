<script setup>
import { Bar } from 'vue-chartjs'
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  BarElement,
  CategoryScale,
  LinearScale
} from 'chart.js'
import { computed } from 'vue'

ChartJS.register(
  Title,
  Tooltip,
  Legend,
  BarElement,
  CategoryScale,
  LinearScale
)

const props = defineProps({
  kandidat1: Number,
  kandidat2: Number
})

const chartData = computed(() => ({
  labels: ['Kandidat 01 - Abdul Ghofur Algifari', 'Kandidat 02 - Muhammad Bisri Musthofa'],
  datasets: [
    {
      label: 'Jumlah Voting',
      data: [props.kandidat1, props.kandidat2],
      backgroundColor: '#140075'
    }
  ]
}))

const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: {
      labels: {
        color: '#ffffff',
        font: { size: 18 }
      }
    }
  },
  scales: {
    y: {
      ticks: {
        color: '#ffffff',
        font: { size: 18 }
      },
      grid: { color: 'rgba(255,255,255,0.2)' }
    },
    x: {
      ticks: {
        color: '#ffffff',
        font: { size: 22, weight: 'bold' }
      },
      grid: { display: false }
    }
  }
}
</script>

<template>
  <div style="height:400px">
    <Bar :data="chartData" :options="chartOptions" />
  </div>
</template>