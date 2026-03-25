<script setup>


</script>

<template>
    <div class="container-card">
        <p class="container-card-title">6. Responsive Layout Example</p>
        <p class="container-card-sub-title">A reusable section layout with content on the left and summary panel on the right.
        </p>
        <div class="grid gap-5 grid-cols-3 mt-5">
            <div class="bg-slate-100 rounded-xl p-5 col-span-2">
                <h2 class="font-bold text-xl">Main Content Area</h2>
                <p class="mt-4 text-gray-600">This area can be used for dashboard content, a feature section, course details, or product descriptions. It demonstrates a simple reusable container pattern with consistent padding, rounded corners, and spacing.</p>
            </div>
            <div class="p-5 bg-blue-600 text-white rounded-xl col-span-1">
                <h2 class="font-bold">Summary Panel</h2>
                <p class="my-4">This panel can be reused for quick stats, announcements, or call-to-action content</p>
                <button class="rounded-xl py-2 px-4 bg-white text-blue-600 font-bold">Learn More</button>
            </div>
        </div>
    </div>
</template>

<style scoped></style>