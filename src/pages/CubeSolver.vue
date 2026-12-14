<script setup>
import axios from 'axios';
import { ref } from 'vue';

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

        <article v-if="result" class="card">
            <header class="card-header">
                <p class="card-header-title">Lahendus · {{ result.length }} käiku</p>
            </header>
            <div class="card-content">
                <p class="has-text-weight-semibold mb-2">Käikude jada</p>
                <p class="is-family-monospace is-size-5 mb-4">{{ result.solution || 'Kuubik on juba lahendatud!' }}</p>
                <p class="mb-4">{{ result.hold }}</p>

                <h2 class="title is-5">Juhised käikude kaupa</h2>
                <ol>
                    <li v-for="(move, index) in result.moves" :key="`${move.move}-${index}`" class="mb-2">
                        <strong>{{ move.move }}</strong> — {{ move.meaning }}
                    </li>
                </ol>

                <div v-if="result.learn?.steps?.length" class="mt-5">
                    <h2 class="title is-5">Algaja juhend</h2>
                    <div v-for="step in result.learn.steps" :key="step.step" class="box">
                        <p class="has-text-weight-semibold">{{ step.step }}. {{ step.title }}</p>
                        <p>{{ step.goal }}</p>
                        <p v-if="step.algorithm" class="is-family-monospace">{{ step.algorithm }}</p>
                    </div>
                </div>

                <a class="button is-link is-light mt-3" :href="result.replayUrl" target="_blank" rel="noopener noreferrer">
                    Vaata 3D-lahendust
                </a>
            </div>
        </article>
    </section>
</template>
