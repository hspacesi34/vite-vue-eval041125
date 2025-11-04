<template>
    <div class="flex flex-col items-center mt-4 gap-10">
        <h1 class="text-4xl font-extrabold bg-gradient-to-r from-primary to-secondary text-transparent bg-clip-text drop-shadow-lg">
            Composant gestion utilisateur
        </h1>
        <userActive :user="user" />
        <userData @maj="majDonnees" />
    </div>
</template>

<script setup>
import { ref } from 'vue';
import userActive from './user-active.vue';
import userData from './user-data.vue';

const user = ref({name:"Bob", age:19});

const majDonnees = (newUser) => {
    user.value = newUser;
}
</script>