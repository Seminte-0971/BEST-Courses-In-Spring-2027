<script setup lang="ts">
import SiteFooter from '@/components/SiteFooter.vue';
import SiteHeader from '@/components/SiteHeader.vue';
</script>

<template>
    <div id="top" class="flex min-h-screen flex-col">
        <SiteHeader />
        <div class="flex-1">
            <slot />
        </div>
        <SiteFooter />
    </div>
</template>
