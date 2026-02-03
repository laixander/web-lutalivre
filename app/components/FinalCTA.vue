<template>
    <section id="contact" class="py-24 bg-yellow-500 text-black relative overflow-hidden">
        <div class="absolute inset-0 z-0 opacity-10 pointer-events-none mix-blend-multiply">
            <img src="https://images.unsplash.com/photo-1617428882838-655fa863d613?q=80&amp;w=1080&amp;auto=format&amp;fit=crop" class="w-full h-full object-cover grayscale contrast-150" alt="Intensity">
        </div>
        <div class="container mx-auto px-4 md:px-8 relative z-10">
            <div class="grid lg:grid-cols-2 gap-16 items-center">
                <div>
                    <h2 class="text-6xl md:text-8xl font-black font-['Oswald'] uppercase leading-[0.85] mb-8 tracking-tighter">
                        Contact <br><span class="text-white text-stroke-2 text-stroke-black">&amp; Entry</span>
                    </h2>
                    <p class="text-xl font-bold uppercase tracking-wide mb-8 border-l-4 border-black pl-6 py-2">
                        Entry is intentional. Prospective students must submit an inquiry and attend a supervised trial session.
                    </p>
                    <div class="inline-block bg-black text-white px-6 py-3 font-mono text-sm uppercase tracking-widest hover:bg-white hover:text-black transition-colors cursor-default">
                        Serious training requires serious intent.
                    </div>
                </div>
                <div class="bg-black p-8 md:p-10 shadow-2xl relative border border-black">
                    <div class="absolute -top-4 -right-4 w-20 h-20 bg-[url('data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjAiIGhlaWdodD0iMjAiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PGNpcmNsZSBjeD0iMiIgY3k9IjIiIHI9IjIiIGZpbGw9IiNmZmZmZmYiLz48L3N2Zz4=')] opacity-20">
                    </div>
                    <form class="space-y-6 relative z-10">
                        <div class="grid grid-cols-2 gap-6">
                            <div class="space-y-2">
                                <label class="text-zinc-500 font-mono text-xs uppercase tracking-widest">
                                    Full Name
                                </label>
                                <input type="text" class="w-full bg-zinc-900 border-b-2 border-zinc-800 focus:border-yellow-500 p-3 text-white outline-none transition-colors" placeholder="Name">
                            </div>
                            <div class="space-y-2">
                                <label class="text-zinc-500 font-mono text-xs uppercase tracking-widest">Email</label>
                                <input type="email" class="w-full bg-zinc-900 border-b-2 border-zinc-800 focus:border-yellow-500 p-3 text-white outline-none transition-colors" placeholder="Email">
                            </div>
                        </div>
                        <div class="space-y-2">
                            <label class="text-zinc-500 font-mono text-xs uppercase tracking-widest">
                                Inquiry
                            </label>
                            <textarea rows="4" class="w-full bg-zinc-900 border-b-2 border-zinc-800 focus:border-yellow-500 p-3 text-white outline-none transition-colors" placeholder="Reason for inquiry..." />
                        </div>
                        <button class="w-full bg-yellow-500 hover:bg-white text-black py-4 font-black font-['Oswald'] text-xl uppercase tracking-widest transition-colors flex items-center justify-center gap-4 group">
                            <span>Submit Inquiry</span>
                            <UIcon name="i-lucide-arrow-right" class="size-6 group-hover:translate-x-2 transition-transform" />
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </section>
</template>