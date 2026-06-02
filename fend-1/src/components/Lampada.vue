<script setup>
defineProps({
  ligada: {
    type: Boolean,
    required: true
  }
})
</script>

<template>
  <div style="margin-top: 15px; padding: 10px; border: 1px solid #ccc; width: 200px;">
    <p>Status da Luz:</p>
    <h3 v-if="ligada" style="color: gold; font-weight: bold;"> LIGADA</h3>
    <h3 v-else style="color: gray;">DESLIGADA</h3>
  </div>
</template>