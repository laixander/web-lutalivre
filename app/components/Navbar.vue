<template>
    <!-- <nav
        class="fixed w-full z-50 transition-all duration-300 border-b bg-zinc-950/95 border-zinc-800 py-3 shadow-lg backdrop-blur-sm"> -->

    <nav :class="[
        'fixed w-full z-50 transition-all duration-300 border-b',
        isScrolled
            ? 'bg-zinc-950/95 border-zinc-800 py-3 shadow-lg backdrop-blur-sm'
            : 'bg-transparent border-transparent py-6'
    ]">
        <div class="container mx-auto px-4 md:px-8 flex justify-between items-center">
            <a href="#" class="flex items-center gap-2 group">
                <div class="text-2xl md:text-3xl font-black font-['Oswald'] text-white tracking-tighter uppercase group-hover:text-yellow-500 transition-colors">
                    Luta Livre <span class="text-yellow-500 group-hover:text-white transition-colors">Filipinas</span>
                </div>
            </a>
            <div class="hidden md:flex items-center gap-10">
                <a href="#difference" class="text-zinc-400 hover:text-yellow-500 font-bold font-mono text-xs tracking-widest transition-colors uppercase">
                    The Difference
                </a>
                <a href="#history" class="text-zinc-400 hover:text-yellow-500 font-bold font-mono text-xs tracking-widest transition-colors uppercase">
                    History
                </a>
                <a href="#philosophy" class="text-zinc-400 hover:text-yellow-500 font-bold font-mono text-xs tracking-widest transition-colors uppercase">
                    Philosophy
                </a>
                <a href="#contact" class="bg-yellow-500 hover:bg-yellow-400 text-black px-8 py-2.5 font-black font-['Oswald'] uppercase tracking-widest transition-all hover:translate-x-1 hover:-translate-y-1 hover:shadow-[4px_4px_0px_0px_rgba(255,255,255,0.2)]">
                    <span>Entry</span>
                </a>
            </div>
            <button class="md:hidden text-white hover:text-yellow-500 transition-colors"
                @click="isOpen = !isOpen">
                <UIcon :name="isOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="flex size-7" />
            </button>
        </div>

        <div v-show="isOpen" class="md:hidden bg-zinc-950 border-b border-zinc-800 overflow-hidden" style="opacity: 1; height: auto;">
            <div class="flex flex-col p-6 gap-6">
                <a href="#difference" class="text-zinc-400 hover:text-white font-bold font-['Oswald'] text-2xl uppercase tracking-wide">
                    The Difference
                </a>
                <a href="#history" class="text-zinc-400 hover:text-white font-bold font-['Oswald'] text-2xl uppercase tracking-wide">
                    History
                </a>
                <a href="#philosophy" class="text-zinc-400 hover:text-white font-bold font-['Oswald'] text-2xl uppercase tracking-wide">
                    Philosophy
                </a>
                <a href="#contact" class="bg-yellow-500 text-black text-center py-4 font-black font-['Oswald'] uppercase tracking-widest mt-4">
                    Inquire
                </a>
            </div>
        </div>
    </nav>
</template>
<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const isOpen = ref(false)

const isScrolled = ref(false);
const onScroll = () => {
    isScrolled.value = window.scrollY > 50
}

onMounted(() => window.addEventListener('scroll', onScroll))
onUnmounted(() => window.removeEventListener('scroll', onScroll))
</script>