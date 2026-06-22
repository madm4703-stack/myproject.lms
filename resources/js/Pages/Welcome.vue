<script setup>
import { Head, Link } from '@inertiajs/vue3';

defineProps({
    canLogin: Boolean,
    canRegister: Boolean,
});
</script>

<template>
    <Head title="Funny LMS" />

    <div class="min-h-screen bg-gradient-to-r from-purple-600 via-pink-500 to-indigo-600 text-white">

        <!-- Navbar -->
        <nav class="flex items-center justify-between px-8 py-6">
            <h1 class="text-3xl font-bold">
                🎓 Funny LMS
            </h1>

            <div class="space-x-4">
                <Link
                    v-if="canLogin"
                    :href="route('login')"
                    class="bg-white text-purple-700 px-5 py-2 rounded-full font-bold hover:scale-110 duration-300"
                >
                    Login 🔐
                </Link>

                <Link
                    v-if="canRegister"
                    :href="route('register')"
                    class="bg-yellow-400 text-black px-5 py-2 rounded-full font-bold hover:scale-110 duration-300"
                >
                    Register 🎉
                </Link>
            </div>
        </nav>

        <!-- Hero Section -->
        <section class="text-center py-20 px-5">

            <h1 class="text-6xl font-extrabold mb-6">
                📚 Learn, Laugh & Survive College 😂
            </h1>

            <p class="text-2xl mb-10">
                Join the funniest LMS platform ever created 🚀
            </p>

            <button
                class="bg-white text-purple-700 px-8 py-4 rounded-full text-xl font-bold hover:scale-110 duration-300"
            >
                🚀 Start Learning
            </button>

        </section>

        <!-- Statistics -->

        <section class="grid md:grid-cols-3 gap-6 px-10">

            <div class="bg-white text-black p-8 rounded-3xl text-center shadow-xl">
                <h2 class="text-5xl">👨‍🎓</h2>
                <h3 class="text-3xl font-bold mt-4">2500+</h3>
                <p>Students</p>
            </div>

            <div class="bg-white text-black p-8 rounded-3xl text-center shadow-xl">
                <h2 class="text-5xl">📚</h2>
                <h3 class="text-3xl font-bold mt-4">120+</h3>
                <p>Courses</p>
            </div>

            <div class="bg-white text-black p-8 rounded-3xl text-center shadow-xl">
                <h2 class="text-5xl">👨‍🏫</h2>
                <h3 class="text-3xl font-bold mt-4">35+</h3>
                <p>Instructors</p>
            </div>

        </section>

        <!-- Features -->

        <section class="py-20 px-10">

            <h2 class="text-4xl font-bold text-center mb-10">
                ⭐ Why choose Funny LMS?
            </h2>

            <div class="grid md:grid-cols-3 gap-8">

                <div class="bg-white text-black p-8 rounded-3xl">
                    <h3 class="text-3xl mb-4">📖</h3>

                    <h2 class="font-bold text-2xl">
                        Smart Courses
                    </h2>

                    <p class="mt-3">
                        Enroll with one click.
                    </p>
                </div>

                <div class="bg-white text-black p-8 rounded-3xl">

                    <h3 class="text-3xl mb-4">
                        🏆
                    </h3>

                    <h2 class="font-bold text-2xl">
                        Earn Badges
                    </h2>

                    <p class="mt-3">
                        Complete courses and win rewards.
                    </p>

                </div>

                <div class="bg-white text-black p-8 rounded-3xl">

                    <h3 class="text-3xl mb-4">
                        😂
                    </h3>

                    <h2 class="font-bold text-2xl">
                        No More Boring Learning
                    </h2>

                    <p class="mt-3">
                        Study while having fun.
                    </p>

                </div>

            </div>

        </section>

    </div>
</template>