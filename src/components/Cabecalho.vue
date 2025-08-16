<script setup>
    const props = defineProps(["operacaoAtual"])
</script>

<template>
    <header class="p-5 mb-4 mt-4 bg-light rounded-3">
      <h1>Calculadora Aritmética</h1>
      <p>Operação selecionada: {{ props.operacaoAtual }}</p>
    </header>
</template>
