<script setup>
defineProps({
    categories: Array,
})
</script>

<template>
    <div class="p-8">

        <div class="flex justify-between items-center mb-6">

            <h1 class="text-3xl font-bold">
                📚 Categories
            </h1>

            <a
                href="/categories/create"
                class="bg-blue-600 text-white px-4 py-2 rounded-lg"
            >
                + Add Category
            </a>

        </div>

        <div class="space-y-3">

            <div
                v-for="category in categories"
                :key="category.id"
                class="border p-4 rounded-lg flex justify-between"
            >

                <span>{{ category.name }}</span>

                <a
                    :href="`/categories/${category.id}/edit`"
                    class="text-blue-600"
                >
                    Edit
                </a>

            </div>

        </div>

    </div>
</template>