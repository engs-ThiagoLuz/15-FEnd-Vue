<script setup>
import { ref } from 'vue'
import Saudacao from './components/Saudacao.vue'
import Contador from './components/Contador.vue'
import Interruptor from './components/Interruptor.vue'
import Lampada from './components/Lampada.vue'

// Contador
const lidarComLimite = (valor) => {
  alert(`O contador atingiu ${valor}!`)
}

// Lampada
const lampadaEstaLigada = ref(false)

const alternarStatusLampada = () => {
  lampadaEstaLigada.value = !lampadaEstaLigada.value
}
</script>

<template>
  <div id="app">
    <Saudacao nome="Irineu" />

    <Contador @limiteAtingido="lidarComLimite" />
    
    <Interruptor @alternar="alternarStatusLampada" />
    
    <Lampada :ligada="lampadaEstaLigada" />
  </div>
</template>