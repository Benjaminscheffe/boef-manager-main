<script setup lang="ts">
defineProps<{
  detainee: Object
}>()
</script>

<template>
  <div class="flex-box">
    <div class="flex-30">

      <img :src="detainee.photo !== '' ? detainee.photo : 'https://placehold.co/266x400?text=No+Photo'" />
    </div>
    <div class="flex-60">
      <h3>{{ detainee.name }}</h3>
      <ul>
        <li>Gevangenistijd: {{ detainee.jailtime }} jaar</li>
        <li>Crimineel niveau: {{ detainee.criminalLevel }}</li>
        <li>
          <p>Gepleegde misdaden:</p>
          <ul class="">
            <li v-for="(crime, idx) in detainee.crimes" :key="idx">
              {{ crime }}

            </li>
          </ul>
        </li>
      </ul>
    </div>
  </div>
</template>

<style scoped>

</style>
