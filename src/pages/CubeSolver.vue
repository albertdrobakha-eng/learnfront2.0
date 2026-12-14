<script setup>
import axios from 'axios';
import { ref } from 'vue';
import CubeSolutionCard from '../components/CubeSolutionCard.vue';

const scramble = ref("R U R' U' F2 D");
const course = ref('3x3');
const result = ref(null);
const loading = ref(false);
const error = ref('');

const courses = [
    { value: '3x3', label: '3×3 kuubik' },
    { value: '2x2', label: '2×2 õppimisjuhend' },
    { value: '4x4', label: '4×4 õppimisjuhend' },
    { value: 'pyramid', label: 'Püramiid õppimisjuhend' },
    { value: 'skewb', label: 'Skewb õppimisjuhend' },
];

async function solveCube() {
    loading.value = true;
    error.value = '';
    result.value = null;
    try {
        const response = await axios.get('https://cubeyay.com/api/solve', {
            params: { scramble: scramble.value.trim(), course: course.value },
        });
        result.value = response.data;
    } catch (err) {
        error.value = err.response?.data?.error?.message || 'Kuubiku lahendamine ebaõnnestus. Kontrolli segadust või proovi hiljem uuesti.';
    } finally {
        loading.value = false;
    }
}
</script>

<template>
    <section>
        <h1 class="title">Rubiku kuubiku lahendaja</h1>
        <p class="subtitle">Sisesta 3×3 kuubiku käigud ja vaata lahendust sammhaaval.</p>

        <form class="box" @submit.prevent="solveCube">
            <div class="field">
                <label class="label" for="scramble">Kuubiku segadus</label>
                <div class="control">
                    <input id="scramble" v-model="scramble" class="input" type="text" placeholder="R U R' U' F2 D" maxlength="1000" required>
                </div>
                <p class="help">Kasuta käike U, R, F, D, L, B; käigu järel võib olla 2 või apostroof ('). Eralda käigud tühikuga.</p>
            </div>

            <div class="field">
                <label class="label" for="course">Õppimisjuhend</label>
                <div class="control">
                    <div class="select">
                        <select id="course" v-model="course">
                            <option v-for="item in courses" :key="item.value" :value="item.value">{{ item.label }}</option>
                        </select>
                    </div>
                </div>
                <p class="help">API lahendab 3×3 kuubiku; valik muudab kuvatavat algaja juhendit.</p>
            </div>

            <button class="button is-primary" type="submit" :class="{ 'is-loading': loading }" :disabled="loading">
                Lahenda kuubik
            </button>
        </form>

        <div v-if="error" class="notification is-danger is-light" role="alert">{{ error }}</div>

        <CubeSolutionCard v-if="result" :solution="result" />
    </section>
</template>
