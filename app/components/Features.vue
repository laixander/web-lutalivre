<template>
    <section id="difference" class="py-24 bg-zinc-950 text-white border-b border-zinc-900">
        <div class="container mx-auto px-4 md:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
                <div class="lg:col-span-7">
                    <h2 class="text-5xl md:text-7xl font-black font-['Oswald'] uppercase mb-10 leading-none">
                        What Makes <br>Luta Livre 
                        <span class="text-zinc-800 text-stroke-1 text-stroke-white">Different</span>
                    </h2>
                    <div class="bg-zinc-900/50 border border-zinc-800 p-8 mb-12 relative overflow-hidden group">
                        <div class="absolute inset-0 z-0 opacity-0 group-hover:opacity-10 transition-opacity duration-500">
                            <img src="https://images.unsplash.com/photo-1732485140151-94cc1faa6a45?q=80&amp;w=1080&amp;auto=format&amp;fit=crop" class="w-full h-full object-cover grayscale" alt="Grappling">
                        </div>
                        <p class="text-xl md:text-2xl text-white font-medium mb-4 font-['Oswald'] uppercase relative z-10">
                            Luta Livre is often misunderstood or mislabeled as “no-gi BJJ.”
                        </p>
                        <p class="text-yellow-500 font-mono text-sm tracking-widest uppercase relative z-10">
                            // That comparison is incorrect.
                        </p>
                    </div>
                    <ul v-for="(item, index) in comparisons" :key="index" class="grid gap-px bg-zinc-900 border border-zinc-900">
                        <li class="bg-zinc-950 p-6 flex items-center justify-between group hover:bg-zinc-900 transition-colors relative overflow-hidden">
                            <span class="text-zinc-300 font-bold uppercase tracking-wide font-['Oswald'] text-lg relative z-10">
                                {{ item }}
                            </span>
                            <UIcon name="i-lucide-chevrons-right" class="size-6 text-yellow-500 opacity-0 group-hover:opacity-100 transition-transform -translate-x-2 group-hover:translate-x-0 relative z-10" />
                        </li>
                    </ul>
                </div>
                <div class="lg:col-span-5 flex flex-col gap-8">
                    <div class="relative h-80 w-full overflow-hidden border border-zinc-800">
                        <div class="absolute inset-0 bg-yellow-500/20 mix-blend-overlay z-10"></div>
                        <img src="https://images.unsplash.com/photo-1732485140151-94cc1faa6a45?q=80&amp;w=1080&amp;auto=format&amp;fit=crop" alt="Submission Wrestling" class="w-full h-full object-cover grayscale contrast-125 hover:scale-105 transition-transform duration-700 ease-out">
                        <div class="absolute bottom-4 right-4 z-20 bg-black text-yellow-500 text-xs font-mono px-2 py-1 uppercase tracking-widest">
                            Fig 01. Control
                        </div>
                    </div>
                    <div class="bg-yellow-500 text-black p-10 md:p-14 relative overflow-hidden flex-grow flex flex-col justify-center">
                        <div class="absolute top-0 right-0 p-4 opacity-20">
                            <UIcon name="i-lucide-chevrons-right" class="size-30" />
                        </div>
                        <p class="text-3xl md:text-4xl font-black font-['Oswald'] uppercase leading-tight mb-8 relative z-10">
                            "There is no dependency on uniforms, grip-based stalling, or point optimization."
                        </p>
                        <div class="w-full h-2 bg-black mb-8"></div>
                        <p class="text-black font-bold font-mono text-sm uppercase tracking-widest">
                            This is grappling as combat, not a game.
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>

<script setup lang="ts">
const comparisons = [
    "Aggressive positional dominance",
    "Direct submission chains",
    "Continuous pressure and pace",
    "Minimal reliance on sport-specific rules",
    "Adaptability to real-world environments"
];
</script>