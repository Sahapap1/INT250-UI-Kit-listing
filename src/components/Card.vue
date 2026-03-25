<script setup>
defineProps({
    item: {
        type: Array,
        required: true,
    },
})
</script>

<template>
    <div class="card">
        <div class="flex items-center justify-between">
            <div class="badge info">{{item.badgeText}}</div>
            <p class="text-gray-500 font-semibold text-md">Reusable</p>
        </div>
        <p class="font-bold text-xl">{{ item.title }}</p>
        <p class="text-gray-500">{{ item.subTitle }}</p>
        <button class="button outline-button text-gray-500 border-gray-300">View Details</button>
    </div>
</template>

<style scoped></style>