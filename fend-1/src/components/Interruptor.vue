<script setup>
const emit = defineEmits(['alternar'])
</script>

<template>
  <div style="margin-top: 15px;">
    <button @click="emit('alternar')">
      Liga/Desliga
    </button>
  </div>
</template>