<script setup>
defineProps({
  nome: {
    type: String,
    required: true
  }
})
</script>

<template>
  <div>
    <h1>Hello {{ nome }}! Welcome.</h1>
  </div>
</template>