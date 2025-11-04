<template>
    <h2 class="text-2xl font-extrabold bg-gradient-to-r from-primary to-secondary text-transparent bg-clip-text drop-shadow-lg">Composant affichage données</h2>
    <div class="card bg-base-100 w-96 shadow-sm">
        <div class="card-body">
            <h2 class="card-title">Nom: {{ user.name }}</h2>
            <p>Age: {{ user.age }}</p>
        </div>
    </div>
</template>

<script setup>
import { defineProps } from 'vue';

const props = defineProps({
    user: Object
})
</script>