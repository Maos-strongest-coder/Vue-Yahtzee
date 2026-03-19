<script setup>
const dice = defineModel();

const rollDice = () => {
    const newRolls = [];

    for (let i = 0; i < 5; i++) {
        newRolls.push(Math.ceil(Math.random() * 6));
    }

    dice.value = newRolls;
};
</script>

<template>
    <table>
        <tr>
            <td v-for="(die, index) in dice" :key="index">{{ die }}</td>
        </tr>
    </table>

    <button @click="rollDice">Gooi!</button>
</template>
