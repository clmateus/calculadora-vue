<script setup>
const props = defineProps(["num1", "num2", "resultado", "operacao", "calcular"])
</script>

<template>
  <section>
    <div class="row">
      <div class="col-md-3">
        <input
          :value="props.num1"
          type="number"
          class="form-control"
          @input="props.calcular($event.target.value, props.num2, props.operacao)"
        />
      </div>
      <div class="col-md-3">
        <select
          :value="props.operacao"
          class="form-control"
          @change="props.calcular(props.num1, props.num2, $event.target.value)"
        >
          <option value="soma">+</option>
          <option value="subtracao">-</option>
          <option value="multiplicacao">x</option>
          <option value="divisão">/</option>
        </select>
      </div>
      <div class="col-md-3">
        <input
          :value="props.num2"
          type="number"
          class="form-control"
          @input="props.calcular(props.num1, $event.target.value, props.operacao)"
        />
      </div>
    </div>
    <h3 class="mt-4">Resultado: {{ props.resultado }}</h3>
  </section>
</template>