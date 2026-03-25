<script setup>
import Alerts from './components/Alerts.vue';
import Badges from './components/Badges.vue';
import Buttons from './components/Buttons.vue';
import CardsLayout from './components/CardsLayout.vue';
import FormControls from './components/FormControls.vue';
import Responsive from './components/Responsive.vue';

</script>

<template>
  <div class="py-20 flex flex-col gap-10 bg-gray-50">
    <Buttons />
    <Badges />
    <Alerts />
    <FormControls />
    <CardsLayout />
    <Responsive />
  </div>
</template>

<style scoped></style>
