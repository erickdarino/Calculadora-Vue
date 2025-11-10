<script setup>
import { ref, computed } from 'vue'
const numero1 = ref('')
const numero2 = ref('')
const operacao = ref('+')

const resultado = computed(() => {
    const num1 = Number(numero1.value);
    const num2 = Number(numero2.value);

    if (isNaN(num1) || isNaN(num2)) return 'Preencha ambos os números';

    switch (operacao.value) {
        case '+':
            return num1 + num2
        case '-':
            return num1 - num2
        case '*':
            return num1 * num2
        case '/':
            if (num2 === 0) return 'Erro: Divisão por zero';
            return num1 / num2;
        default:
            return 0
    }
});
</script>
<template>
    <div class="container">
        <form class="d-flex justify-content-center align-items-center my-3">
            <div class="col col-lg-2  mb-3 text-center">
                <label for="numero1" class="form-label fw-bold text-light">Primeiro Número</label>
                <input v-model="numero1" placeholder="Digite um numero" type="number" class="form-control"
                    id="numero1" />
            </div>
            <div class="col col-lg-1  mt-3 mx-4">
                <select v-model="operacao" class="form-select bg-warning-subtle">
                    <option value="+">+ somar</option>
                    <option value="-">- subtrair</option>
                    <option value="*">* multiplicar</option>
                    <option value="/">/ dividir</option>
                </select>
            </div>
            <div class="col col-lg-2  mb-3 text-center">
                <label for="numero2" class="form-label fw-bold text-light"> Segundo Número</label>
                <input v-model="numero2" placeholder="Digite outro numero" type="number" class="form-control"
                    id="numero2" />
            </div>
            <p class="mt-3 mx-4 fs-1 fw-bolder text-warning"> = </p>
            <div class="col col-lg-2 mb-3 text-center">
                <label for="resultado" class="form-label fw-bold text-light">Resultado</label>
                <input :value="resultado" placeholder="Resultado" type="text" class="form-control bg-info-subtle"
                    id="resultado" disabled />
            </div>
        </form>
    </div>
</template>