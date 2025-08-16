<script setup>
import { reactive } from 'vue';
import Cabecalho from './components/Cabecalho.vue';
import Calculadora from './components/Calculadora.vue';

const estado = reactive({
  operacao: "soma",
  num1: 0,
  num2: 0,
  resultado: 0
});

function calcular(num1, num2, operacao) {
  estado.num1 = Number(num1);
  estado.num2 = Number(num2);
  estado.operacao = operacao;

  switch (operacao) {
    case "soma":
      estado.resultado = estado.num1 + estado.num2;
      break;
    case "subtracao":
      estado.resultado = estado.num1 - estado.num2;
      break;
    case "multiplicacao":
      estado.resultado = estado.num1 * estado.num2;
      break;
    case "divisão":
      estado.resultado = estado.num2 !== 0 ? estado.num1 / estado.num2 : "Não é possível dividir por zero";
      break;
    default:
      estado.resultado = 0;
      break;
  }
}
</script>

<template>
  <div class="container">
    <Cabecalho :operacao-atual="estado.operacao"/>
    <Calculadora
      :calcular="calcular"
      :num1="estado.num1"
      :num2="estado.num2"
      :resultado="estado.resultado"
      :operacao="estado.operacao"
    />
  </div>
</template>