<script setup>
import { ref, computed } from 'vue';

// Definindo os estados reativos (nossas variáveis que o Vue vai "vigiar")
const estado = ref({
  numero1: 0,
  numero2: 0,
  operacao: 'soma'
});

// Computed realiza o cálculo automaticamente sempre que num1, num2 ou operacao mudarem
const resultado = computed(() => {
  const n1 = parseFloat(estado.value.numero1) || 0;
  const n2 = parseFloat(estado.value.numero2) || 0;

  switch (estado.value.operacao) {
    case 'soma':
      return n1 + n2;
    case 'subtracao':
      return n1 - n2;
    case 'multiplicacao':
      return n1 * n2;
    case 'divisao':
      return n2 !== 0 ? n1 / n2 : 'Erro: Divisão por 0';
    default:
      return 0;
  }
});
</script>

<template>
  <div class="container">
    <h1>Calculadora Aritmética</h1>
    
    <div class="calculadora">
      <input type="number" v-model="estado.numero1" placeholder="Insira o 1º número" />

      <select v-model="estado.operacao">
        <option value="soma">Somar (+)</option>
        <option value="subtracao">Subtrair (-)</option>
        <option value="multiplicacao">Multiplicar (*)</option>
        <option value="divisao">Dividir (/)</option>
      </select>

      <input type="number" v-model="estado.numero2" placeholder="Insira o 2º número" />
    </div>

    <div class="resultado">
      <h2>Resultado: {{ resultado }}</h2>
    </div>
  </div>
</template>

<style scoped>
/* Estilização básica e limpa */
.container {
  max-width: 400px;
  margin: 50px auto;
  text-align: center;
  font-family: sans-serif;
  background-color: #f8f9fa;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
}

.calculadora {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin: 20px 0;
}

input, select {
  padding: 12px;
  font-size: 1rem;
  border: 1px solid #ccc;
  border-radius: 6px;
  outline: none;
}

input:focus, select:focus {
  border-color: #42b883; /* Verde padrão do Vue */
}

.resultado {
  background-color: #42b883;
  color: white;
  padding: 15px;
  border-radius: 6px;
  margin-top: 20px;
}
</style>