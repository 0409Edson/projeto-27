<script setup lang="ts">
import { reactive, computed } from 'vue';

const state = reactive({
  number1: 0,
  number2: 0,
  operation: 'add'
});

const result = computed(() => {
  const n1 = Number(state.number1);
  const n2 = Number(state.number2);
  
  switch (state.operation) {
    case 'add':
      return n1 + n2;
    case 'subtract':
      return n1 - n2;
    case 'multiply':
      return n1 * n2;
    case 'divide':
      return n2 !== 0 ? n1 / n2 : 'Erro: Divisão por zero';
    default:
      return 0;
  }
});
</script>

<template>
  <div class="container">
    <header class="header">
      <h1>Calculadora Aritmética</h1>
      <p>Insira os números e escolha a operação para ver o resultado instantâneo.</p>
    </header>

    <main class="calculator">
      <div class="input-group">
        <label for="num1">Número 1</label>
        <input id="num1" v-model="state.number1" type="number" placeholder="Digite um número" />
      </div>

      <div class="input-group">
        <label for="operation">Operação</label>
        <select id="operation" v-model="state.operation">
          <option value="add">Soma (+)</option>
          <option value="subtract">Subtração (-)</option>
          <option value="multiply">Multiplicação (*)</option>
          <option value="divide">Divisão (/)</option>
        </select>
      </div>

      <div class="input-group">
        <label for="num2">Número 2</label>
        <input id="num2" v-model="state.number2" type="number" placeholder="Digite um número" />
      </div>

      <div class="result-box">
        <h2>Resultado</h2>
        <div class="result-value">{{ result }}</div>
      </div>
    </main>
  </div>
</template>

<style scoped>
.container {
  max-width: 600px;
  margin: 0 auto;
  padding: 2rem;
  text-align: center;
}

.header h1 {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
  background: linear-gradient(135deg, #646cff, #42b883);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.header p {
  color: #888;
  margin-bottom: 2rem;
}

.calculator {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 20px;
  padding: 2rem;
  box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.37);
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.input-group {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 0.5rem;
}

.input-group label {
  font-weight: 600;
  color: #646cff;
}

input, select {
  width: 100%;
  padding: 12px;
  border-radius: 10px;
  border: 1px solid #333;
  background: #1a1a1a;
  color: #fff;
  font-size: 1rem;
  transition: border-color 0.3s, box-shadow 0.3s;
}

input:focus, select:focus {
  outline: none;
  border-color: #646cff;
  box-shadow: 0 0 0 2px rgba(100, 108, 255, 0.2);
}

.result-box {
  margin-top: 1rem;
  padding: 1.5rem;
  background: linear-gradient(135deg, rgba(100, 108, 255, 0.1), rgba(66, 184, 131, 0.1));
  border-radius: 15px;
}

.result-box h2 {
  font-size: 1.2rem;
  margin-bottom: 0.5rem;
  color: #42b883;
}

.result-value {
  font-size: 2rem;
  font-weight: bold;
}
</style>
