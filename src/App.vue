<script setup>
import { ref, computed } from 'vue'

const numero1 = ref('')
const numero2 = ref('')
const operacao = ref('soma')

const resultado = computed(() => {
  const n1 = parseFloat(numero1.value) || 0
  const n2 = parseFloat(numero2.value) || 0

  switch (operacao.value) {
    case 'soma':
      return n1 + n2
    case 'subtracao':
      return n1 - n2
    case 'multiplicacao':
      return n1 * n2
    case 'divisao':
      return n2 !== 0 ? n1 / n2 : 'Erro: divisão por zero'
    default:
      return 0
  }
})
</script>

<template>
  <div>
    <h1>Calculadora</h1>

    <input type="number" v-model="numero1" placeholder="Digite o primeiro número" />
    <input type="number" v-model="numero2" placeholder="Digite o segundo número" />

    <select v-model="operacao">
      <option value="soma">Somar</option>
      <option value="subtracao">Subtrair</option>
      <option value="multiplicacao">Multiplicar</option>
      <option value="divisao">Dividir</option>
    </select>

    <h2>Resultado: {{ resultado }}</h2>
  </div>
</template>

<style scoped>
div {
  display: flex;
  flex-direction: column;
  gap: 10px;
  max-width: 300px;
  margin: 30px auto;
  font-family: sans-serif;
}

input, select {
  padding: 8px;
  font-size: 1rem;
}

h2 {
  color: #2c3e50;
}
</style>
