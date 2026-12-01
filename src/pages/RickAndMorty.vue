<script setup>
import axios from 'axios';
import { ref } from 'vue';
import CharacterCard from '../components/CharacterCard.vue';
import Pagination from '../components/Pagination.vue';
let canMakeRequest = ref(true);
let info = ref({
   next: null,
   prev: null,
   count: 0,
   pages: 0, 
});
let characters = ref([]);

await getCharacters('https://rickandmortyapi.com/api/character');

async function next(){
    await getCharacters(info.value.next);
}
async function prev(){
    await getCharacters(info.value.prev);
}

async function getCharacters(url) {
    if(canMakeRequest.value) {
        let res = await axios.get(url);
        characters.value = res.data.results;
        info.value = res.data.info;
        canMakeRequest.value = false;
        setTimeout(() => canMakeRequest.value = true, 10_000);
    }
}

</script>
<template>
    <Pagination @next="next" @prev="prev" :pages="info.pages"></Pagination>
    <div class="columns is-multiline">
        <div class="column is-3" v-for="character in characters">
            <CharacterCard :character="character"></CharacterCard>
        </div>
    </div>
</template>