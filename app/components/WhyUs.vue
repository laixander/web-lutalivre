<template>
    <section id="history" class="py-24 bg-zinc-900 text-white border-b border-zinc-800 relative overflow-hidden">
        <div lass="absolute top-0 right-0 w-1/3 h-full bg-[repeating-linear-gradient(45deg,rgba(0,0,0,0.1)_0,rgba(0,0,0,0.1)_10px,transparent_10px,transparent_20px)] pointer-events-none"></div>
        <div class="container mx-auto px-4 max-w-6xl relative z-10">
            <div class="flex flex-col md:flex-row gap-12 mb-20">
                <div class="md:w-1/3">
                    <h2 class="text-4xl md:text-5xl font-black font-['Oswald'] uppercase leading-none sticky top-24">
                        A Brief <br> History of <br> <span class="text-yellow-500">Luta Livre</span>
                    </h2>
                </div>
                <div class="md:w-2/3">
                    <p class="text-xl md:text-2xl font-light leading-relaxed text-zinc-300 border-b border-zinc-700 pb-8 mb-8">
                        Luta Livre emerged in Brazil in the early 20th century, heavily influenced by <span class="text-white font-bold">Catch Wrestling</span>, a European and American grappling tradition focused on submissions, pins, and control without a gi.
                    </p>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-8 mb-12">
                        <div class="space-y-6">
                            <h3 class="text-yellow-500 font-mono font-bold text-sm uppercase tracking-widest border-b border-yellow-500/30 pb-2">
                                Catch Wrestling emphasized
                            </h3>
                            <ul class="space-y-0">
                                <li v-for="(item, index) in catchWrestling" :key="index" class="flex items-center gap-4 py-3 border-b border-zinc-800 text-zinc-400 text-sm uppercase tracking-wide font-medium">
                                    <span class="w-1.5 h-1.5 bg-yellow-500"></span>{{ item }}
                                </li>
                            </ul>
                        </div>
                        <div>
                            <div class="h-64 w-full bg-black border border-zinc-700 mb-6 relative overflow-hidden group">
                                <img src="https://images.unsplash.com/photo-1681259272324-df183b6700e2?q=80&amp;w=1080&amp;auto=format&amp;fit=crop" alt="Wrestler Preparing" class="w-full h-full object-cover grayscale opacity-70 group-hover:opacity-100 group-hover:scale-105 transition-all duration-700">
                                <div class="absolute bottom-0 left-0 bg-yellow-500 text-black px-3 py-1 text-xs font-mono uppercase font-bold">
                                    Origins
                                </div>
                            </div>
                            <p class="text-zinc-400 text-sm leading-relaxed font-mono">
                                As grappling evolved in Brazil, Luta Livre developed alongside—and often in opposition to—Brazilian Jiu-Jitsu.
                            </p>
                        </div>
                    </div>
                    <div class="bg-white text-black p-8 md:p-12 relative overflow-hidden">
                        <div class="absolute -right-10 -bottom-10 opacity-5">
                            <img src="https://images.unsplash.com/photo-1649369466246-369915cae3d6?q=80&amp;w=1080&amp;auto=format&amp;fit=crop" class="w-96 h-96 object-cover grayscale">
                        </div>
                        <div class="relative z-10 flex flex-col md:flex-row gap-12 items-start">
                            <div class="md:w-1/3">
                                <h3 class="font-['Oswald'] font-black text-3xl uppercase leading-none transform -rotate-1 md:rotate-0 origin-left">
                                    Contrary to <br> popular <br> narratives
                                </h3>
                            </div>
                            <div class="md:w-2/3">
                                <ul class="space-y-2 mb-8">
                                    <li v-for="(item, index) in contraries" :key="index" class="flex items-start gap-3 font-bold uppercase text-sm md:text-base tracking-tight">
                                        <span class="text-yellow-600 font-black">/</span>{{ item }}
                                    </li>
                                </ul>
                                <p class="text-4xl md:text-5xl font-['Oswald'] font-black uppercase text-transparent bg-clip-text bg-gradient-to-r from-zinc-800 to-zinc-500">
                                    Luta Livre was never inferior—it was simply less commercialized.
                                </p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>

<script setup lang="ts">
const catchWrestling = [
    "Pain compliance",
    "Leg locks and cranks",
    "Continuous engagement",
    "Winning by submission, not points"
];

const contraries = [
    "BJJ and Luta Livre cross-trained extensively",
    "Many BJJ practitioners adopted no-gi and leg-lock strategies from Luta Livre",
    "Rivalries were real, but so was technical exchange"
];
</script>