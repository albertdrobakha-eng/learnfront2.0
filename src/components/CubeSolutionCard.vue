<script setup>
defineProps({
    solution: {
        type: Object,
        required: true,
    },
});
</script>

<template>
    <article class="card">
        <header class="card-header">
            <p class="card-header-title">Lahendus · {{ solution.length }} käiku</p>
        </header>
        <div class="card-content">
            <p class="has-text-weight-semibold mb-2">Käikude jada</p>
            <p class="is-family-monospace is-size-5 mb-4">{{ solution.solution || 'Kuubik on juba lahendatud!' }}</p>
            <p class="mb-4">{{ solution.hold }}</p>

            <h2 class="title is-5">Juhised käikude kaupa</h2>
            <ol>
                <li v-for="(move, index) in solution.moves" :key="`${move.move}-${index}`" class="mb-2">
                    <strong>{{ move.move }}</strong> — {{ move.meaning }}
                </li>
            </ol>

            <div v-if="solution.learn?.steps?.length" class="mt-5">
                <h2 class="title is-5">Algaja juhend</h2>
                <div v-for="step in solution.learn.steps" :key="step.step" class="box">
                    <p class="has-text-weight-semibold">{{ step.step }}. {{ step.title }}</p>
                    <p>{{ step.goal }}</p>
                    <p v-if="step.algorithm" class="is-family-monospace">{{ step.algorithm }}</p>
                </div>
            </div>

            <a class="button is-link is-light mt-3" :href="solution.replayUrl" target="_blank" rel="noopener noreferrer">
                Vaata 3D-lahendust
            </a>
        </div>
    </article>
</template>
