<script setup>
import {computed} from 'vue';

const dice = defineModel();

const total = computed(() => {
    return dice.value.reduce((sum, current) => sum + current, 0);
});

const counts = computed(() => {
    const count = {1: 0, 2: 0, 3: 0, 4: 0, 5: 0, 6: 0};

    dice.value.forEach(n => count[n]++);

    return count;
});

const ones = computed(() => counts.value[1] * 1);

const twos = computed(() => counts.value[2] * 2);

const threes = computed(() => counts.value[3] * 3);

const fours = computed(() => counts.value[4] * 4);

const fives = computed(() => counts.value[5] * 5);

const sixes = computed(() => counts.value[6] * 6);

const hasThree = computed(() => Object.values(counts.value).some(count => count >= 3));

const hasFour = computed(() => Object.values(counts.value).some(count => count >= 4));

const hasFive = computed(() => Object.values(counts.value).some(count => count === 5));

const threeOfAKind = computed(() => (hasThree.value ? total.value : 0));

const fourOfAKind = computed(() => (hasFour.value ? total.value : 0));

const topScore = computed(() => (hasFive.value ? 50 : 0));

const fullHouse = computed(() => {
    const values = Object.values(counts.value);

    return values.includes(2) && values.includes(3) ? 25 : 0;
});

const sorted = computed(() => [...new Set(dice.value)].sort((a, b) => a - b));

const smallStraight = computed(() => {
    const string = sorted.value.join('');
    return string.includes('1234') || string.includes('2345') || string.includes('3456') ? 30 : 0;
});

const largeStraight = computed(() => {
    return sorted.value.length === 5 && sorted.value[4] - sorted.value[0] === 4 ? 40 : 0;
});

const upperSubTotal = computed(() => ones.value + twos.value + threes.value + fours.value + fives.value + sixes.value);

const bonus = computed(() => (upperSubTotal.value >= 63 ? 35 : 0));

const upperTotal = computed(() => upperSubTotal.value + bonus.value);

const lowerTotal = computed(
    () =>
        threeOfAKind.value +
        fourOfAKind.value +
        topScore.value +
        fullHouse.value +
        smallStraight.value +
        largeStraight.value +
        total.value,
);

const grandTotal = computed(() => upperTotal.value + lowerTotal.value);
</script>

<template>
    <table>
        <thead>
            <tr>
                <th>Categorie</th>
                <th>Uitleg</th>
                <th>Score</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Enen</td>
                <td>Tel alle enen</td>
                <td>{{ ones }}</td>
            </tr>
            <tr>
                <td>Tweeën</td>
                <td>Tel alle tweeën</td>
                <td>{{ twos }}</td>
            </tr>
            <tr>
                <td>Drieën</td>
                <td>Tel alle drieën</td>
                <td>{{ threes }}</td>
            </tr>
            <tr>
                <td>Vieren</td>
                <td>Tel alle vieren</td>
                <td>{{ fours }}</td>
            </tr>
            <tr>
                <td>Vijven</td>
                <td>Tel alle vijven</td>
                <td>{{ fives }}</td>
            </tr>
            <tr>
                <td>Zessen</td>
                <td>Tel alle zessen</td>
                <td>{{ sixes }}</td>
            </tr>
            <tr>
                <td><strong>Subtotaal</strong></td>
                <td></td>
                <td>{{ upperSubTotal }}</td>
            </tr>
            <tr>
                <td><strong>Bonus</strong></td>
                <td>63+ punten = 35 bonus</td>
                <td>{{ bonus }}</td>
            </tr>
            <tr>
                <td><strong>Totaal bovenste helft</strong></td>
                <td></td>
                <td>{{ upperTotal }}</td>
            </tr>
        </tbody>
        <tbody>
            <tr>
                <td>Three of a kind</td>
                <td>3 dezelfde</td>
                <td>{{ threeOfAKind }}</td>
            </tr>
            <tr>
                <td>Carré</td>
                <td>4 dezelfde</td>
                <td>{{ fourOfAKind }}</td>
            </tr>
            <tr>
                <td>Full House</td>
                <td>25 punten</td>
                <td>{{ fullHouse }}</td>
            </tr>
            <tr>
                <td>Kleine straat</td>
                <td>30 punten</td>
                <td>{{ smallStraight }}</td>
            </tr>
            <tr>
                <td>Grote straat</td>
                <td>40 punten</td>
                <td>{{ largeStraight }}</td>
            </tr>
            <tr>
                <td>Topscore</td>
                <td>50 punten</td>
                <td>{{ topScore }}</td>
            </tr>
            <tr>
                <td>Chance</td>
                <td>Som van alle stenen</td>
                <td>{{ total }}</td>
            </tr>
            <tr>
                <td><strong>Totaal onderste helft</strong></td>
                <td></td>
                <td>{{ lowerTotal }}</td>
            </tr>
            <tr>
                <td><strong>Totaal Generaal</strong></td>
                <td></td>
                <td>{{ grandTotal }}</td>
            </tr>
        </tbody>
    </table>
</template>
