<script setup lang="ts">
import { Head } from '@inertiajs/vue3';
import { computed, onMounted, onUnmounted, ref } from 'vue';

type City = {
    id: string;
    name: string;
    country: string;
    image: string;
    course: {
        title: string;
        dates: string;
        type: string;
        fee: string;
        url: string;
        description: string;
    };
};

type QuizOption = {
    label: string;
    scores: Record<string, number>;
};

type QuizQuestion = {
    question: string;
    options: QuizOption[];
};

type Testimonial = {
    name: string;
    course: string;
    quote: string;
    photo?: string;
};

const cities: City[] = [
    {
        id: 'zagreb',
        name: 'Zagreb',
        country: 'Croatia',
        image: 'https://images.unsplash.com/photo-1599946347371-68eb71b16afc?auto=format&fit=crop&w=1600&q=80',
        course: {
            title: 'How to TrAIn Your Grid: The Hidden World of Sustainable Energy',
            dates: '4–12 April 2027',
            type: 'BEST Course',
            fee: '90.0€',
            url: 'https://www.best.eu.org/event/details.jsp?activity=k3bk10u',
            description:
                'Explore how renewable energy, smart grids, batteries, and AI work together to create reliable, sustainable energy systems through lectures and hands-on activities.',
        },
    },
    {
        id: 'thessaloniki',
        name: 'Thessaloniki',
        country: 'Greece',
        image: 'https://images.unsplash.com/photo-1603565816030-6b389eeb23cb?auto=format&fit=crop&w=1600&q=80',
        course: {
            title: 'Beyond the taste: Fermentation, Innovation and Sustainability',
            dates: '11–19 April 2027',
            type: 'BEST Course',
            fee: '90.0€',
            url: 'https://www.best.eu.org/event/details.jsp?activity=i4afz1r',
            description:
                'Dive into fermentation, food innovation, and sustainability—from traditional Greek products to modern biotechnology and eco-friendly food systems.',
        },
    },
    {
        id: 'athens',
        name: 'Athens',
        country: 'Greece',
        image: 'https://images.unsplash.com/photo-1555993539-1732b0258235?auto=format&fit=crop&w=1600&q=80',
        course: {
            title: 'Project Piltover: Engineering Sustainable Smart Cities',
            dates: '18–26 April 2027',
            type: 'BEST Course',
            fee: '72.0€',
            url: 'https://www.best.eu.org/event/details.jsp?activity=k3bk10z',
            description:
                'Learn how engineering and smart technologies can shape sustainable cities, covering smart mobility, green energy, resilient infrastructure, and urban innovation.',
        },
    },
    {
        id: 'valencia',
        name: 'Valencia',
        country: 'Spain',
        image: 'https://images.unsplash.com/photo-1562883676-8c7feb83f09b?auto=format&fit=crop&w=1600&q=80',
        course: {
            title: 'The Physics of Boo! Science has never been this scary',
            dates: '25 April – 2 May 2027',
            type: 'BEST Course',
            fee: '80.0€',
            url: 'https://www.best.eu.org/event/details.jsp?activity=m2co302',
            description:
                'Discover the physics of waves—from acoustics to optics—through beginner-friendly lectures, practical activities, and a final scientific poster session.',
        },
    },
    {
        id: 'turin',
        name: 'Turin',
        country: 'Italy',
        image: 'https://images.unsplash.com/photo-1568323993144-20d546ba585d?auto=format&fit=crop&w=1600&q=80',
        course: {
            title: 'AI need a hero: Innovating the Future with AI',
            dates: '2–9 May 2027',
            type: 'Flipped Learning BEST Course',
            fee: '80.0€',
            url: 'https://www.best.eu.org/event/details.jsp?activity=i4afz1o',
            description:
                'Explore the strategic adoption of AI across engineering and everyday life through expert lectures, company visits, and interactive case studies.',
        },
    },
];

const quizQuestions: QuizQuestion[] = [
    {
        question: 'Placeholder question 1: Which option do you prefer?',
        options: [
            { label: 'Placeholder answer 1 (Zagreb)', scores: { zagreb: 1 } },
            { label: 'Placeholder answer 2 (Thessaloniki)', scores: { thessaloniki: 1 } },
            { label: 'Placeholder answer 3 (Athens)', scores: { athens: 1 } },
            { label: 'Placeholder answer 4 (Valencia)', scores: { valencia: 1 } },
            { label: 'Placeholder answer 5 (Turin)', scores: { turin: 1 } },
        ],
    },
    {
        question: 'Placeholder question 2: Which option do you prefer?',
        options: [
            { label: 'Placeholder answer 1 (Zagreb)', scores: { zagreb: 1 } },
            { label: 'Placeholder answer 2 (Thessaloniki)', scores: { thessaloniki: 1 } },
            { label: 'Placeholder answer 3 (Athens)', scores: { athens: 1 } },
            { label: 'Placeholder answer 4 (Valencia)', scores: { valencia: 1 } },
            { label: 'Placeholder answer 5 (Turin)', scores: { turin: 1 } },
        ],
    },
    {
        question: 'Placeholder question 3: Which option do you prefer?',
        options: [
            { label: 'Placeholder answer 1 (Zagreb)', scores: { zagreb: 1 } },
            { label: 'Placeholder answer 2 (Thessaloniki)', scores: { thessaloniki: 1 } },
            { label: 'Placeholder answer 3 (Athens)', scores: { athens: 1 } },
            { label: 'Placeholder answer 4 (Valencia)', scores: { valencia: 1 } },
            { label: 'Placeholder answer 5 (Turin)', scores: { turin: 1 } },
        ],
    },
];

const testimonials: Testimonial[] = [
    { name: 'Student Name 1', course: 'Course / City', quote: '“Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam.”', photo: '' },
    { name: 'Student Name 2', course: 'Course / City', quote: '“Quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse.”', photo: '' },
    { name: 'Student Name 3', course: 'Course / City', quote: '“Cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.”', photo: '' },
    { name: 'Student Name 4', course: 'Course / City', quote: '“Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam eaque ipsa quae ab illo.”', photo: '' },
    { name: 'Student Name 5', course: 'Course / City', quote: '“Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt.”', photo: '' },
    { name: 'Student Name 6', course: 'Course / City', quote: '“Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt.”', photo: '' },
];

const activeCity = ref(cities[0]);
const slideDirection = ref<'slide-left' | 'slide-right'>('slide-left');
const showQuiz = ref(false);

const quizStep = ref(0);
const quizAnswers = ref<number[]>([]);
const quizResult = ref<City | null>(null);

const testimonialIndex = ref(0);
const testimonialTransition = ref(true);
const extendedTestimonials = [...testimonials, testimonials[0], testimonials[1]];
const isMobile = ref(false);
let mediaQuery: MediaQueryList | undefined;
let intervalId: ReturnType<typeof setInterval> | undefined;
let testimonialIntervalId: ReturnType<typeof setInterval> | undefined;

const itemsPerView = computed(() => (isMobile.value ? 1 : 3));
const testimonialStep = computed(() => 100 / itemsPerView.value);

const nextTestimonial = () => {
    testimonialTransition.value = true;
    testimonialIndex.value += 1;
    if (testimonialIndex.value === testimonials.length) {
        setTimeout(() => {
            testimonialTransition.value = false;
            testimonialIndex.value = 0;
        }, 700);
    }
};

const goToTestimonial = (idx: number) => {
    const highlightedOffset = isMobile.value ? 0 : 1;
    let target = idx - highlightedOffset;
    if (target < 0) target = (target + testimonials.length) % testimonials.length;
    if (target >= testimonials.length) target = target % testimonials.length;
    testimonialTransition.value = true;
    testimonialIndex.value = target;
};

const setActiveCity = (city: City, direction?: 'slide-left' | 'slide-right') => {
    const currentIndex = cities.findIndex((c) => c.id === activeCity.value.id);
    const nextIndex = cities.findIndex((c) => c.id === city.id);
    if (nextIndex === currentIndex) return;
    slideDirection.value = direction ?? (nextIndex > currentIndex ? 'slide-left' : 'slide-right');
    activeCity.value = city;
};

const currentQuestion = computed(() => quizQuestions[quizStep.value]);
const quizProgress = computed(() => Math.round((quizStep.value / quizQuestions.length) * 100));

const answerQuestion = (optionIndex: number) => {
    quizAnswers.value.push(optionIndex);
    if (quizStep.value < quizQuestions.length - 1) {
        quizStep.value++;
    } else {
        finishQuiz();
    }
};

const finishQuiz = () => {
    const totals: Record<string, number> = {};
    cities.forEach((c) => (totals[c.id] = 0));
    quizAnswers.value.forEach((answerIndex, qIndex) => {
        const option = quizQuestions[qIndex].options[answerIndex];
        Object.entries(option.scores).forEach(([id, score]) => {
            totals[id] = (totals[id] || 0) + score;
        });
    });
    let bestId = cities[0].id;
    let bestScore = -1;
    Object.entries(totals).forEach(([id, score]) => {
        if (score > bestScore) {
            bestScore = score;
            bestId = id;
        }
    });
    const best = cities.find((c) => c.id === bestId) ?? cities[0];
    quizResult.value = best;
    setActiveCity(best, 'slide-left');
    window.open(best.course.url, '_blank', 'noopener,noreferrer');
};

const resetQuiz = () => {
    quizStep.value = 0;
    quizAnswers.value = [];
    quizResult.value = null;
};

const openQuiz = () => {
    resetQuiz();
    showQuiz.value = true;
};

const closeQuiz = () => {
    showQuiz.value = false;
};

const updateIsMobile = () => {
    isMobile.value = window.matchMedia('(max-width: 767px)').matches;
};

onMounted(() => {
    updateIsMobile();
    mediaQuery = window.matchMedia('(max-width: 767px)');
    mediaQuery.addEventListener('change', updateIsMobile);

    intervalId = setInterval(() => {
        const currentIndex = cities.findIndex((city) => city.id === activeCity.value.id);
        const nextIndex = (currentIndex + 1) % cities.length;
        slideDirection.value = 'slide-left';
        activeCity.value = cities[nextIndex];
    }, 10000);

    testimonialIntervalId = setInterval(() => {
        nextTestimonial();
    }, 10000);
});

onUnmounted(() => {
    if (intervalId) clearInterval(intervalId);
    if (testimonialIntervalId) clearInterval(testimonialIntervalId);
    if (mediaQuery) mediaQuery.removeEventListener('change', updateIsMobile);
});
</script>

<template>
    <Head title="BEST Courses In Spring 2027">
        <link rel="preconnect" href="https://rsms.me/" />
        <link rel="stylesheet" href="https://rsms.me/inter/inter.css" />
    </Head>
    <div class="relative flex flex-1 flex-col overflow-x-hidden bg-gradient-to-br from-amber-200 via-orange-300 to-sky-400 text-slate-900">
        <main class="relative z-10 flex w-full flex-1 flex-col">
            <!-- Hero with sliding backgrounds -->
            <div class="relative flex min-h-[calc(100vh-5rem)] w-full flex-1 flex-col overflow-hidden">
                <!-- Sliding backgrounds -->
                <div class="absolute inset-0">
                    <Transition :name="slideDirection">
                        <div :key="activeCity.id" class="absolute inset-0">
                            <img :src="activeCity.image" :alt="`${activeCity.name}, ${activeCity.country}`" class="absolute inset-0 h-full w-full object-cover" />
                        </div>
                    </Transition>
                    <div class="absolute inset-0 bg-gradient-to-b from-slate-950/55 via-slate-900/20 to-slate-950/60"></div>
                    <div class="absolute inset-0 bg-gradient-to-r from-amber-500/10 via-transparent to-sky-500/10"></div>
                </div>

                <!-- Overlay -->
                <div class="relative z-10 flex h-full flex-1 flex-col">
                    <div class="bg-gradient-to-b from-black/55 via-black/25 to-transparent px-4 pb-6 pt-4 sm:px-6 lg:px-8 lg:pt-6">
                        <p class="text-xs font-semibold uppercase tracking-[0.2em] text-amber-200 drop-shadow-md">BEST Courses · Spring 2027</p>
                        <div class="mt-2 flex flex-wrap items-center gap-3">
                            <h1 class="text-2xl font-semibold text-white drop-shadow-lg sm:text-3xl">Spring Courses by City</h1>
                            <span class="hidden rounded-full bg-black/35 px-3 py-1 text-sm font-medium text-white shadow-sm backdrop-blur-sm md:inline-flex">
                                {{ activeCity.name }}, {{ activeCity.country }}
                            </span>
                        </div>
                        <div role="tablist" aria-label="Cities" class="mt-4 grid grid-cols-6 gap-2 md:flex md:flex-wrap">
                            <button
                                v-for="(city, index) in cities"
                                :key="city.id"
                                type="button"
                                role="tab"
                                :aria-selected="activeCity.id === city.id"
                                @click="setActiveCity(city)"
                                :class="[
                                    'col-span-2 whitespace-nowrap rounded-full px-2 py-1.5 text-xs font-medium shadow-sm transition-all duration-300 ease-out focus:outline-none focus-visible:ring-2 focus-visible:ring-orange-400/70 hover:-translate-y-0.5 hover:shadow-md sm:px-3 sm:text-sm md:col-span-auto md:col-start-auto',
                                    index === 3 ? 'col-start-2 md:col-start-auto' : '',
                                    index === 4 ? 'col-start-4 md:col-start-auto' : '',
                                    activeCity.id === city.id
                                        ? 'bg-gradient-to-r from-orange-500 to-pink-500 text-white shadow-md shadow-orange-500/30'
                                        : 'bg-black/30 text-white backdrop-blur-sm hover:bg-black/45',
                                ]"
                            >
                                {{ city.name }}
                            </button>
                        </div>
                    </div>

                    <div class="mt-auto px-4 pb-16 sm:px-6 lg:px-8 lg:pb-24">
                        <div class="max-w-2xl rounded-2xl border border-white/30 bg-white/20 p-4 shadow-xl backdrop-blur-md sm:p-5">
                            <template v-if="!showQuiz">
                                <Transition name="fade-details" mode="out-in">
                                    <div :key="activeCity.id">
                                        <p class="text-xs font-semibold uppercase tracking-wide text-amber-200">
                                            {{ activeCity.course.type }} · {{ activeCity.name }}, {{ activeCity.country }}
                                        </p>
                                        <h2 class="mt-2 text-xl font-bold leading-snug text-white drop-shadow-sm sm:text-2xl">
                                            {{ activeCity.course.title }}
                                        </h2>
                                        <p class="mt-2 text-sm leading-relaxed text-white/90 sm:text-base">
                                            {{ activeCity.course.description }}
                                        </p>
                                        <div class="mt-3 flex flex-wrap gap-2 text-sm">
                                            <span class="inline-flex items-center rounded-full bg-white/20 px-3 py-1 font-medium text-white">{{ activeCity.course.dates }}</span>
                                            <span class="inline-flex items-center rounded-full bg-white/20 px-3 py-1 font-medium text-white">Fee: {{ activeCity.course.fee }}</span>
                                        </div>
                                        <div class="mt-4 flex flex-wrap items-center gap-3">
                                            <a
                                                :href="activeCity.course.url"
                                                target="_blank"
                                                rel="noopener noreferrer"
                                                class="inline-flex items-center rounded-full bg-gradient-to-r from-orange-500 to-pink-500 px-4 py-2 text-sm font-semibold text-white shadow-md shadow-orange-500/30 transition-all duration-300 hover:-translate-y-0.5 hover:brightness-110"
                                            >
                                                Learn more
                                            </a>
                                            <button
                                                type="button"
                                                class="text-sm font-medium text-amber-100 transition hover:text-white"
                                                @click="openQuiz"
                                            >
                                                Not sure which course to take? Take this simple quiz!
                                            </button>
                                        </div>
                                    </div>
                                </Transition>
                            </template>

                            <template v-else>
                                <div class="flex items-start justify-between gap-3">
                                    <div>
                                        <p class="text-xs font-semibold uppercase tracking-[0.2em] text-amber-200">Course finder quiz</p>
                                        <h2 class="mt-1 text-lg font-bold text-white sm:text-xl">Find your best-fit course</h2>
                                    </div>
                                    <button
                                        type="button"
                                        class="rounded-full bg-white/15 px-3 py-1.5 text-xs font-semibold text-white hover:bg-white/25 sm:text-sm"
                                        @click="closeQuiz"
                                    >
                                        Close
                                    </button>
                                </div>

                                <template v-if="!quizResult">
                                    <div class="mt-3">
                                        <div class="mb-2 flex items-center justify-between text-xs font-medium text-white/90">
                                            <span>Question {{ quizStep + 1 }} of {{ quizQuestions.length }}</span>
                                            <span>{{ quizProgress }}%</span>
                                        </div>
                                        <div class="h-1.5 w-full overflow-hidden rounded-full bg-white/25">
                                            <div class="h-full rounded-full bg-gradient-to-r from-orange-500 to-pink-500 transition-all duration-300" :style="{ width: `${((quizStep) / quizQuestions.length) * 100}%` }"></div>
                                        </div>
                                    </div>

                                    <h3 class="mt-3 text-sm font-semibold text-white sm:text-base">{{ currentQuestion.question }}</h3>
                                    <div class="mt-3 grid gap-2 sm:grid-cols-2">
                                        <button
                                            v-for="(option, idx) in currentQuestion.options"
                                            :key="idx"
                                            type="button"
                                            class="rounded-xl border border-white/30 bg-black/20 px-3 py-2.5 text-left text-sm font-medium text-white transition-all duration-200 hover:-translate-y-0.5 hover:border-orange-300/70 hover:bg-black/30"
                                            @click="answerQuestion(idx)"
                                        >
                                            {{ option.label }}
                                        </button>
                                    </div>
                                </template>

                                <template v-else>
                                    <div class="mt-3">
                                        <p class="text-sm text-white/90">Best match for you:</p>
                                        <h3 class="mt-1 text-xl font-bold text-white">{{ quizResult.name }}, {{ quizResult.country }}</h3>
                                        <p class="mt-1 text-sm font-medium text-amber-100">{{ quizResult.course.title }}</p>
                                        <p class="mt-2 text-sm text-white/85">{{ quizResult.course.description }}</p>
                                        <div class="mt-3 flex flex-wrap items-center gap-2 text-xs sm:text-sm">
                                            <span class="rounded-full bg-white/20 px-3 py-1 text-white">{{ quizResult.course.dates }}</span>
                                            <span class="rounded-full bg-white/20 px-3 py-1 text-white">Fee: {{ quizResult.course.fee }}</span>
                                        </div>
                                        <div class="mt-4 flex flex-wrap gap-3">
                                            <a
                                                :href="quizResult.course.url"
                                                target="_blank"
                                                rel="noopener noreferrer"
                                                class="inline-flex items-center rounded-full bg-gradient-to-r from-orange-500 to-pink-500 px-5 py-2.5 text-sm font-semibold text-white shadow-md shadow-orange-500/30 hover:brightness-110"
                                            >
                                                Open course in new window
                                            </a>
                                            <button
                                                type="button"
                                                class="inline-flex items-center rounded-full bg-white/20 px-5 py-2.5 text-sm font-semibold text-white hover:bg-white/30"
                                                @click="resetQuiz"
                                            >
                                                Retake quiz
                                            </button>
                                        </div>
                                        <p class="mt-2 text-xs text-white/75">Course details opened in a new window. If blocked, use “Open course in new window”.</p>
                                    </div>
                                </template>
                            </template>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Testimonials -->
            <section id="testimonials" class="relative overflow-hidden border-t border-white/20 bg-white/25 px-4 py-14 backdrop-blur-md sm:px-6 lg:px-8">
                <div class="relative z-10 mx-auto max-w-6xl">
                    <div class="text-center">
                        <p class="text-xs font-semibold uppercase tracking-[0.2em] text-orange-700">Testimonials</p>
                        <h2 class="mt-1 text-2xl font-bold text-slate-900 sm:text-3xl">What students say</h2>
                        <p class="mt-2 text-sm text-slate-700">Hear from students who experienced BEST courses.</p>
                    </div>

                    <div class="testimonial-viewport relative mt-10 overflow-hidden px-2 py-6">
                        <div
                            class="flex"
                            :class="testimonialTransition ? 'transition-transform duration-700 ease-in-out' : ''"
                            :style="{ transform: `translateX(-${testimonialIndex * testimonialStep}%)` }"
                        >
                            <div
                                v-for="(item, idx) in extendedTestimonials"
                                :key="idx"
                                class="flex-shrink-0 cursor-pointer px-2"
                                :class="isMobile ? 'w-full' : 'w-1/3'"
                                @click="goToTestimonial(idx)"
                            >
                                <div
                                    class="testimonial-card h-full transition-all duration-500 ease-out"
                                    :class="
                                        idx === testimonialIndex + (isMobile ? 0 : 1)
                                            ? 'z-10 scale-[1.02] md:scale-105'
                                            : 'scale-95 opacity-80 hover:opacity-100'
                                    "
                                >
                                    <div
                                        class="mx-auto flex h-full max-w-xl flex-col items-center rounded-2xl border p-6 text-center backdrop-blur-sm transition-all duration-500 md:max-w-none"
                                        :class="
                                            idx === testimonialIndex + (isMobile ? 0 : 1)
                                                ? 'border-orange-300/70 bg-white/75 shadow-xl shadow-orange-500/10 md:-translate-y-2'
                                                : 'border-white/40 bg-white/45 shadow-md'
                                        "
                                    >
                                        <img
                                            v-if="item.photo"
                                            :src="item.photo"
                                            :alt="`${item.name} photo`"
                                            class="h-20 w-20 rounded-full border-2 border-white/70 object-cover shadow-sm"
                                        />
                                        <div
                                            v-else
                                            class="flex h-20 w-20 items-center justify-center rounded-full border-2 border-dashed border-slate-400/60 bg-gradient-to-br from-amber-100 to-sky-100 text-[10px] font-semibold uppercase tracking-wide text-slate-600"
                                        >
                                            Photo of<br />student
                                        </div>
                                        <p class="mt-5 flex-1 text-sm leading-relaxed text-slate-700">{{ item.quote }}</p>
                                        <div class="mt-5">
                                            <p class="font-semibold text-slate-900">{{ item.name }}</p>
                                            <p class="text-xs font-medium text-orange-700">{{ item.course }}</p>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </section>
        </main>
    </div>
</template>

<style scoped>
.slide-left-enter-active,
.slide-left-leave-active,
.slide-right-enter-active,
.slide-right-leave-active {
    transition: transform 0.8s ease, opacity 0.8s ease;
}
.slide-left-enter-from { opacity: 1; transform: translateX(100%); }
.slide-left-leave-to { opacity: 1; transform: translateX(-100%); }
.slide-right-enter-from { opacity: 1; transform: translateX(-100%); }
.slide-right-leave-to { opacity: 1; transform: translateX(100%); }
.slide-left-enter-to, .slide-left-leave-from, .slide-right-enter-to, .slide-right-leave-from { opacity: 1; transform: translateX(0); }

.fade-details-enter-active,
.fade-details-leave-active {
    transition: opacity 0.25s ease, transform 0.25s ease;
}
.fade-details-enter-from,
.fade-details-leave-to {
    opacity: 0;
    transform: translateY(4px);
}

.testimonial-viewport {
    -webkit-mask-image: linear-gradient(to right, transparent 0%, black 8%, black 92%, transparent 100%);
    mask-image: linear-gradient(to right, transparent 0%, black 8%, black 92%, transparent 100%);
}
</style>
