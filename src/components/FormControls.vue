<script setup>


</script>

<template>
    <div class="container-card">
        <p class="container-card-title">4. Form Controls</p>
        <p class="container-card-sub-title">Consistent form patterns with labels, helper text, and validation style.
        </p>
        <form action="" class="mt-5 space-y-5 gap-x-6 gap-y-8">
            <div class="grid grid-cols-2 gap-x-5">
                <div class="space-y-1">
                    <label for="name" class="form-label">Full Name</label>
                    <input type="text" class="form-input" placeholder="Enter your full name">
                    <p class="text-gray-500">Use a clear and complete student name.</p>
                </div>
                <div class="space-y-1">
                    <label for="email" class="form-label">Email Address</label>
                    <input type="email" class="form-input" placeholder="Enter your email">
                    <p class="text-gray-500">Example:student@mail.kmutt.ac.th</p>
                </div>
            </div>
            <div class="grid space-y-1">
                <label class="form-label" for="role">Role</label>
                <select class="form-input">
                    <option selected="">Select your role</option>
                </select>
            </div>
            <div class="grid space-y-1">
                <label for="message" class="form-label">Message</label>
                <textarea name="message" class="form-input h-30" placeholder="Write your message here"></textarea>
                <p class="mt-3 text-red-500">This is an example of validation/helper text styling.</p>
            </div>
            <button class="button primary-button">Submit Form</button>
        </form>
    </div>
</template>

<style scoped></style>