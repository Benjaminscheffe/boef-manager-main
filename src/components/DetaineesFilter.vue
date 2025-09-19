<script setup lang="ts">
import { ref, onMounted, computed } from 'vue'
import axios from 'axios'
import DetaineeItem from '@/components/DetaineeItem.vue'
import SelectFilter from '@/components/SelectFilter.vue'

const detainees = ref([])
const error = ref(null)
const loading = ref(true)

const fetchData = async () => {
  try {
    const response = await axios.get('http://localhost:3001/detainees')
    detainees.value = response.data

  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

// selected values for the options set to "all"
const selectedLevel = ref("all")
const selectedCrime = ref("all")

// for resetting the filters to value "all"
const resetFilters = () => {
  selectedLevel.value = "all"
  selectedCrime.value = "all"
}

// the array of filtered criminals which will show in the frontend
const filteredCriminals = computed(() => {
  return detainees.value.filter(c => {
    const levelMatch = selectedLevel.value === "all" || c.criminalLevel === Number(selectedLevel.value)
    const crimeMatch = selectedCrime.value === "all" || c.crimes.some(crime => crime === selectedCrime.value)
    return levelMatch && crimeMatch
  })
})

// get all possible criminal level values for the select input
const criminalLevelOptions = computed(() => {
  const levels = new Set(detainees.value.map(c => c.criminalLevel))
  return Array.from(levels).sort((a, b) => a - b)  // optional: sort ascending
})

// get all the crime values for the select input
const crimesOptions = computed(() =>
  [...new Set(detainees.value.flatMap(c => c.crimes))]
)


onMounted(fetchData)
</script>

<template>
<section class="main">
  <div class="container small">

    <div class="intro-block">
      <h1>Filter deze beruchte gevangen</h1>
      <p>Maak gebruik van de filters om de lijst op misdaadniveau en gepleegde misdrijven te filteren.</p>
    </div>

    <div class="flex-box align-items-top justify-content-flex-start gap-5">
      <div class="flex-30">

        <div class="filter-wrapper">
          <div class="filters">
            <SelectFilter :options="criminalLevelOptions" v-model:selected="selectedLevel" text="Level" />
            <SelectFilter :options="crimesOptions" v-model:selected="selectedCrime" text="Gepleegde misdaden" />
          </div>

          <button class="btn" @click="resetFilters" :disabled="selectedLevel === 'all' && selectedCrime === 'all'">Reset de filter</button>

        </div>
      </div>

      <div class="flex-65">
        <div v-if="loading">Laden...</div>
        <div v-else-if="error">
          <p>Er is wat misgegaan bij het ophalen van de data! <a href="/filter">Probeer de data opnieuw op te halen.</a></p>
        </div>
        <div v-else>
          <div v-if="filteredCriminals.length > 0">
            <ul>
              <li v-for="detainee in filteredCriminals" :key="detainee.id" class="detainee-block">
                <DetaineeItem :detainee="detainee" />
              </li>
            </ul>
          </div>
          <div v-else>De huidige filter stand levert geen data op!</div>
        </div>
      </div>
    </div>
  </div>
</section>
</template>

<style scoped>

.intro-block {
  margin-bottom: 2rem;

  border-bottom: 1px solid #ccc;
}

.filter-wrapper {
  .filters {
    margin-bottom: 1rem;
  }
  margin-bottom: 2rem;
}
.detainee-block {
  background: #fff;
  padding: 1rem;
  border-radius: 0px;
  box-shadow: 0px 0px 5px #20202080;
  flex: 0 0 400px;
  margin: 0 0 1rem;
}
</style>
