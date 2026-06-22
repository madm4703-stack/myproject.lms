<script setup>

import { useForm } from '@inertiajs/vue3'

const props = defineProps({
    category: Object
})

const form = useForm({
    name: props.category.name
})

const submit = () => {

    form.put(`/categories/${props.category.id}`)

}

</script>

<template>

<div class="p-8">

    <h1 class="text-3xl font-bold mb-6">

        ✏️ Edit Category

    </h1>

    <form @submit.prevent="submit">

        <input
            v-model="form.name"
            type="text"
            class="border p-2 w-full"
        >

        <button
            class="mt-4 bg-blue-600 text-white px-4 py-2 rounded"
        >

            Update

        </button>

    </form>

</div>

</template>