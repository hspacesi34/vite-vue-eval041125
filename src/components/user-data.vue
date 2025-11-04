<template>
    <h2 class="text-2xl font-extrabold bg-gradient-to-r from-primary to-secondary text-transparent bg-clip-text drop-shadow-lg">Composant formulaire edition</h2>
    <fieldset class="fieldset">
        <legend class="fieldset-legend">What is your name?</legend>
        <input v-model="newUser.name" type="text" class="input" placeholder="Type here" />
        <legend class="fieldset-legend">What is your age?</legend>
        <input v-model="newUser.age" type="number" class="input" placeholder="Type here" />
        <button class="btn" @click="maj">Mettre à jour</button>
    </fieldset>
</template>

<script setup>
import { ref, defineEmits } from 'vue';

const newUser = ref({name:"",age:""});

const emit = defineEmits({
  maj: ({ name, age }) => {
    if (name && age) { 
      return true
    } else {
        throw new Error("Manque name ou age");
    }
  }
})

const maj = () => {
    try {
        emit("maj", newUser.value);
        newUser.value = {name:"",age:""};
    } catch (error) {
        console.warn(error);
    }
}

</script>