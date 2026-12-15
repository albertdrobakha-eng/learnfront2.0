<script setup>
import { onMounted } from 'vue';

onMounted(() => {
    const canvas = document.getElementById("canvas");
    /** @type {CanvasRenderingContext2D} */
    const ctx = canvas.getContext("2d");

ctx.fillStyle = "green";
ctx.fillRect(10, 10, 150, 100);

ctx.beginPath();
ctx.arc(100, 200, 40, 0, 2 * Math.PI);
ctx.stroke();
});


</script>

<template>
    <canvas id="canvas" width="1400px" height="600"></canvas>
</template>
<style scoped>  
    canvas {
        border: 1px black solid;

    }
</style>