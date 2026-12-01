<script setup>
import { computed } from 'vue';
let current = 1;
const props = defineProps(['pages']);
let links = computed(() => {
    let links = [];
    for(let i = 1; i<=3; i++) {
        links[i] = i;
    }
    if(current > 1) {
        links.push('...');
    }
    for(let i = current-2; i<=current+2 && i <= props.pages; i++) {
        links[i] = i;
    }
    if(current < props.pages-2){
        links.push('...');
    }
    for(let i = props.pages-2; i<=props.pages; i++) {
        links[i] = i;
    }
    return links.filter(l => l);
});
console.log(links.value);
</script>
<template>
    <nav class="pagination is-centered" role="navigation" aria-label="pagination">
        <button @click="$emit('prev')" class="pagination-previous">Previous</button>
        <button @click="$emit('next')" class="pagination-next">Next page</button>
        <ul class="pagination-list">
            <li v-for="i in links">
                <a href="#" class="pagination-link" aria-label="Goto page 1">{{ i }}</a>
            </li>
            
            
            <!-- <li><span class="pagination-ellipsis">…</span></li>
            <li><a href="#" class="pagination-link" aria-label="Goto page 45">45</a></li>
            <li>
                <a class="pagination-link is-current" aria-label="Page 46" aria-current="page">46</a>
            </li>
            <li><a href="#" class="pagination-link" aria-label="Goto page 47">47</a></li>
            <li><span class="pagination-ellipsis">…</span></li>
            <li><a href="#" class="pagination-link" aria-label="Goto page 86">86</a></li> -->
        </ul>
    </nav>
</template>