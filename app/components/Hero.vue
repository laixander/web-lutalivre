<template>
    <section class="min-h-screen bg-zinc-950 pt-24 pb-12 px-4 md:px-8 border-b border-zinc-900 flex flex-col justify-center">
        <div class="container mx-auto px-4 md:px-8">
            <div class="flex flex-col md:flex-row justify-between items-start md:items-end mb-12 gap-8">
                <div class="max-w-full">
                    <h1 class="text-6xl md:text-8xl font-black font-[Oswald] uppercase leading-[0.85] text-white tracking-tighter mb-6">
                        Luta Livre <br><span class="text-yellow-500">Filipinas</span>
                    </h1>
                    <p class="text-zinc-400 font-mono text-sm md:text-base uppercase tracking-widest max-w-xl border-l-2 border-zinc-800 pl-4">
                        Is dedicated to the practice and preservation of Luta Livre as a functional grappling art
                    </p>
                </div>
                <button class="bg-white text-black px-8 py-4 font-black font-[Oswald] uppercase text-xl hover:bg-yellow-500 transition-colors flex items-center gap-2 group border border-white hover:border-yellow-500">
                    Start Training
                    <UIcon name="i-lucide-arrow-up-right" class="group-hover:translate-x-1 group-hover:-translate-y-1 transition-transform" />
                </button>
            </div>
            <div class="relative w-full h-[50vh] md:h-[60vh] bg-zinc-900 border border-zinc-800 mb-6 group overflow-hidden" style="opacity: 1; transform: none;">
                <img src="https://images.unsplash.com/photo-1644594569609-21e3b504b7da?q=80&amp;w=1080&amp;auto=format&amp;fit=crop" alt="Technical Grappling" class="w-full h-full object-cover grayscale opacity-80 group-hover:opacity-100 group-hover:scale-105 transition-all duration-700">
                <div class="absolute bottom-6 left-6 right-6 md:left-12 md:right-12 bg-zinc-950/90 backdrop-blur-sm border-t border-yellow-500/50 p-6 flex flex-col md:flex-row justify-between items-center gap-4">
                    <div class="flex items-center gap-6">
                        <div class="hidden md:flex flex-col border-r border-zinc-800 pr-6">
                            <span class="text-yellow-500 text-xs font-bold font-mono uppercase">
                                Discipline
                            </span>
                            <span class="text-white font-['Oswald'] uppercase">
                                Functional Grappling Art
                            </span>
                        </div>
                        <div>
                            <h3 class="text-white font-['Oswald'] font-bold uppercase text-lg leading-none">
                                Original Purpose
                            </h3>
                            <p class="text-zinc-500 text-xs font-mono uppercase mt-1">
                                Control. Submission. Survival under real resistance.
                            </p>
                        </div>
                    </div>
                    <div class="flex gap-2">
                        <span class="px-3 py-1 border border-zinc-700 text-zinc-400 text-[10px] font-mono uppercase rounded-full">
                            Real Grappling
                        </span>
                        <span class="px-3 py-1 border border-zinc-700 text-zinc-400 text-[10px] font-mono uppercase rounded-full">
                            Real Defense
                        </span>
                        <span class="px-3 py-1 border border-zinc-700 text-zinc-400 text-[10px] font-mono uppercase rounded-full">
                            No Illusions
                        </span>
                    </div>
                </div>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div class="bg-zinc-900 border border-zinc-800 p-8 flex flex-col justify-between h-40 group hover:border-yellow-500/30 transition-colors">
                    <div class="flex justify-between items-center">
                        <span class="text-3xl font-bold font-['Oswald'] text-white uppercase">
                            Quezon City
                        </span>
                        <UIcon name="i-lucide-map-pin" class="size-6 text-zinc-600 group-hover:text-yellow-500 transition-colors" />
                    </div>
                    <div class="flex justify-between items-end border-t border-zinc-800 pt-4">
                        <span class="text-zinc-500 text-xs font-mono uppercase tracking-widest">
                            Headquarters
                        </span>
                        <UIcon name="i-lucide-arrow-up-right" class="text-zinc-500" />
                    </div>
                </div>
                <div class="bg-zinc-900 border border-zinc-800 p-8 flex flex-col justify-between h-40 group hover:border-yellow-500/30 transition-colors">
                    <div class="flex justify-between items-center">
                        <span class="text-3xl font-bold font-['Oswald'] text-white uppercase">
                            Lineage
                        </span>
                        <UIcon name="i-lucide-history" class="size-6 text-zinc-600 group-hover:text-yellow-500 transition-colors" />
                    </div>
                    <div class="flex justify-between items-end border-t border-zinc-800 pt-4">
                        <span class="text-zinc-500 text-xs font-mono uppercase tracking-widest">
                            Direct from Brazil
                        </span>
                        <UIcon name="i-lucide-arrow-up-right" class="text-zinc-500" />
                    </div>
                </div>
                <div class="bg-yellow-500 text-black p-8 flex flex-col justify-between h-40 hover:bg-white transition-colors duration-300 cursor-pointer group">
                    <div class="flex justify-between items-center">
                        <span class="text-3xl font-bold font-['Oswald'] uppercase">
                            Community
                        </span>
                        <UIcon name="i-lucide-users" class="size-6 text-black group-hover:fill-black transition-colors" />
                    </div>
                    <div class="flex justify-between items-end border-t border-black/10 pt-4">
                        <span class="font-mono text-xs uppercase tracking-widest font-bold">
                            Join the team
                        </span>
                        <UIcon name="i-lucide-arrow-up-right" class="text-black" />
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>