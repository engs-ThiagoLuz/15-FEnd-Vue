<script setup>
import { ref } from 'vue'

const LIMITE = 5

const numero = ref(0)

const emit = defineEmits(['limiteAtingido'])

const incrementar = () => {
  numero.value++
  
  if (numero.value === LIMITE) {
    emit('limiteAtingido', numero.value)
  }
}
</script>

<template>
  <div style="margin-top: 20px;">
    <h2>Contador: {{ numero }}</h2>
    <button @click="incrementar">Incrementar</button>
    <p v-if="numero >= LIMITE" style="color: red;">
      Limite de {{ LIMITE }} atingido!
    </p>
  </div>
</template>