<script setup>
import { ref } from "vue";

import Card from './Card.vue';

const cardItems = ref([
    {
        title: "Basic Card",
        subTitle: "A simple reusable card for general content blocks in a dashboard or landing page.",
        badgeText: "New"
    },
    {
        title: "Student Profile Card",
        subTitle: "A profiles summary card showing student status, program, and quick information.",
        badgeText: "Profile"
    },
    {
        title: "Event Card",
        subTitle: "A reusable event component for workshops, seminars, or hackathon activities.",
        badgeText: "Event"
    },

])
</script>

<template>
    <div class="container-card">
        <p class="container-card-title">5. Cards</p>
        <p class="container-card-sub-title">Responsice card layout for reusable content blocks such as event, profile,
            or product cards.
        </p>
        <div class="mt-5 grid grid-cols-3 gap-5">
            <Card v-for="item in cardItems" :key="item.title" :item="item"/>
        </div>
    </div>

</template>

<style scoped></style>