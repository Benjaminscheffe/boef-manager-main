<script setup lang="ts">
defineProps<{
  options: string[]
  selected: string
  text: string
}>()

const emit = defineEmits<{
  (e: 'update:selected', value: string): void
}>()

</script>

<template>
  <label>
    {{ text }}
    <select :value="selected" @input="emit('update:selected', ($event.target as HTMLSelectElement).value)">
      <option value="all">All</option>
      <option v-for="option in options" :key="option" :value="option">{{ option }}</option>
    </select>
  </label>
</template>