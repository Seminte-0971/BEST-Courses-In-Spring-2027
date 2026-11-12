<script setup lang="ts">
import { ref } from 'vue';

const menuOpen = ref(false);

const scrollTop = () => {
    menuOpen.value = false;
    window.scrollTo({ top: 0, behavior: 'smooth' });
};

const closeMenu = () => {
    menuOpen.value = false;
};
</script>

<template>
    <header class="relative z-20 w-full bg-white/20 shadow-lg backdrop-blur-md">
        <div class="relative flex h-20 w-full items-center justify-between px-4 sm:px-6 lg:px-8">
            <div class="flex items-center gap-3 md:gap-6">
                <!-- Mobile: menu button all the way left -->
                <div class="relative md:hidden">
                    <button
                        type="button"
                        class="inline-flex items-center gap-2 rounded-full bg-white/40 px-4 py-2 text-sm font-bold text-slate-900 shadow-sm backdrop-blur-sm transition hover:bg-white/60"
                        @click="menuOpen = !menuOpen"
                        aria-label="Open menu"
                        :aria-expanded="menuOpen"
                    >
                        More
                        <svg class="h-4 w-4 transition-transform" :class="menuOpen ? 'rotate-180' : ''" viewBox="0 0 20 20" fill="currentColor" aria-hidden="true">
                            <path fill-rule="evenodd" d="M5.23 7.21a.75.75 0 011.06.02L10 11.168l3.71-3.938a.75.75 0 111.08 1.04l-4.25 4.5a.75.75 0 01-1.08 0l-4.25-4.5a.75.75 0 01.02-1.06z" clip-rule="evenodd" />
                        </svg>
                    </button>
                    <div
                        v-if="menuOpen"
                        class="absolute left-0 top-full z-30 mt-2 w-64 rounded-xl border border-white/40 bg-white/90 p-2 shadow-xl backdrop-blur-md"
                    >
                        <a href="#top" class="block rounded-lg px-3 py-2 text-sm font-semibold text-slate-900 hover:bg-orange-100/70" @click.prevent="scrollTop">Home</a>
                        <a href="https://www.best.eu.org/courses/frequentlyAskedQuestions.jsp" target="_blank" rel="noopener noreferrer" class="block rounded-lg px-3 py-2 text-sm font-semibold text-slate-900 hover:bg-orange-100/70" @click="closeMenu">FAQ</a>
                        <a href="https://www.best.eu.org/courses/howToWriteAMotivationLetter.jsp" target="_blank" rel="noopener noreferrer" class="block rounded-lg px-3 py-2 text-sm font-semibold text-slate-900 hover:bg-orange-100/70" @click="closeMenu">How to write a motivational letter</a>
                        <a href="#testimonials" class="block rounded-lg px-3 py-2 text-sm font-semibold text-slate-900 hover:bg-orange-100/70" @click="closeMenu">Testimonials</a>
                    </div>
                </div>

                <a
                    href="https://www.best.eu.org/courses/welcome.jsp"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="group flex-shrink-0 transition"
                    aria-label="BEST Courses"
                >
                    <div class="relative h-6 md:h-7">
                        <img
                            src="https://courses.bestcj.ro/images/logoCourses.png"
                            alt="Courses Logo"
                            class="h-6 w-auto object-contain transition-opacity duration-200 group-hover:opacity-0 md:h-7"
                        />
                        <img
                            src="https://courses.bestcj.ro/images/logoCourses_hover.png"
                            alt=""
                            class="absolute left-0 top-0 h-6 w-auto object-contain opacity-0 transition-opacity duration-200 group-hover:opacity-100 md:h-7"
                        />
                    </div>
                </a>

                <a
                    href="https://bestcj.ro/"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="group flex-shrink-0 transition"
                    aria-label="BEST Cluj-Napoca"
                >
                    <div class="relative h-14 md:h-16">
                        <img
                            src="https://courses.bestcj.ro/images/logoBEST.png"
                            alt="BEST Logo"
                            class="h-14 w-auto object-contain transition-opacity duration-200 group-hover:opacity-0 md:h-16"
                        />
                        <img
                            src="https://courses.bestcj.ro/images/logoBEST_hover.png"
                            alt=""
                            class="absolute left-0 top-0 h-14 w-auto object-contain opacity-0 transition-opacity duration-200 group-hover:opacity-100 md:h-16"
                        />
                    </div>
                </a>
            </div>

            <!-- Desktop nav -->
            <nav class="hidden items-center gap-3 text-sm font-bold text-slate-900 drop-shadow-sm md:flex sm:gap-5 lg:gap-6">
                <a href="#top" class="whitespace-nowrap rounded-full bg-white/30 px-3 py-1.5 backdrop-blur-sm transition hover:bg-white/50 hover:text-orange-700" @click.prevent="scrollTop">Home</a>
                <a
                    href="https://www.best.eu.org/courses/frequentlyAskedQuestions.jsp"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="whitespace-nowrap rounded-full bg-white/30 px-3 py-1.5 backdrop-blur-sm transition hover:bg-white/50 hover:text-orange-700"
                >
                    FAQ
                </a>
                <a
                    href="https://www.best.eu.org/courses/howToWriteAMotivationLetter.jsp"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="whitespace-nowrap rounded-full bg-white/30 px-3 py-1.5 backdrop-blur-sm transition hover:bg-white/50 hover:text-orange-700"
                >
                    How to write a motivational letter
                </a>
                <a
                    href="#testimonials"
                    class="whitespace-nowrap rounded-full bg-white/30 px-3 py-1.5 backdrop-blur-sm transition hover:bg-white/50 hover:text-orange-700"
                >
                    Testimonials
                </a>
            </nav>
        </div>
    </header>
</template>
