<script setup>

import { useForm } from '@inertiajs/vue3'

const form = useForm({
    name: ''
})

const submit = () => {
    form.post('/categories')
}

</script>

<template>

<div class="p-8">

    <h1 class="text-3xl font-bold mb-6">

        ➕ Create Category

    </h1>

    <form @submit.prevent="submit">

        <input
            v-model="form.name"
            type="text"
            placeholder="Category name"
            class="border p-2 w-full"
        >

        <button
            class="mt-4 bg-green-600 text-white px-4 py-2 rounded"
        >

            Save

        </button>

    </form>

</div>

</template>