<script>
	import { writable } from 'svelte/store';
    export let data;

	const mobileOpen = writable(false);
</script>

<svelte:head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width,initial-scale=1" />
    <title>YSvelGoK - Home</title>
    <meta name="description" content="Go · MongoDB · Svelte" />
    <link rel="icon" href="/favicon.ico" />
</svelte:head>

<div class="bg-gray-900 text-gray-100 font-sans min-h-screen flex flex-col">
    <header class="border-b border-gray-800 bg-gray-900/60 backdrop-blur-md sticky top-0 z-40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16"> 
                <div class="flex items-center gap-4">
                    <button 
                        class="p-2 rounded-md hover:bg-gray-800 transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500 md:hidden" 
                        aria-label="Toggle navigation" 
                        aria-controls="mobile-nav"
                        aria-expanded={$mobileOpen}
                        on:click={() => mobileOpen.update(v => !v)}>
                        {#if $mobileOpen}
                            <svg class="w-6 h-6 transition-transform duration-300" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" stroke="currentColor" aria-hidden><path stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" /></svg>
                        {:else}
                            <svg class="w-6 h-6 transition-transform duration-300" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" stroke="currentColor" aria-hidden><path stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" d="M4 7h16M4 12h16M4 17h16" /></svg>
                        {/if}
                    </button>

                    <a href="/" class="flex items-center gap-3 focus:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500 rounded-lg -m-1 p-1">
                        <div class="w-9 h-9 rounded-lg bg-gradient-to-br from-indigo-500 to-pink-500 flex items-center justify-center text-white font-semibold shadow-md shrink-0">YSG</div>
                        <div class="hidden sm:block">
                            <div class="font-bold text-lg">YSvelGoK</div>
                            <div class="text-xs text-gray-400">Go · MongoDB · Svelte</div>
                        </div>
                    </a>

                    <nav class="hidden md:flex items-center gap-1 ml-6 text-sm font-medium">
                        <a href="/api" class="px-3 py-2 rounded-lg hover:bg-gray-800 transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500">API</a>
                    </nav>
                </div>

                <div class="flex items-center gap-3">
                    {#if data?.user != undefined}
                        <a href="/app" class="px-3 py-2 rounded-lg bg-indigo-600 text-white text-sm font-medium hover:bg-indigo-700 transition shadow-sm focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500">
                            Go to app
                        </a>
                    {:else}
                        <a  href="/login" class="px-3 py-2 rounded-lg text-sm font-medium hover:bg-gray-800 transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500">
                            Log in
                        </a>
                        <a href="/login?register" class="px-3 py-2 rounded-lg bg-indigo-600 text-white text-sm font-medium hover:bg-indigo-700 transition shadow-sm focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500">
                            Sign up
                        </a>
                    {/if}
                </div>
            </div>
        </div>
    </header>

    {#if $mobileOpen}
        <div class="md:hidden fixed inset-0 z-40 bg-black/70 transition-opacity duration-300 ease-in-out" on:click={() => mobileOpen.set(false)}></div>
        
        <aside id="mobile-nav" class="md:hidden fixed left-0 top-0 bottom-0 z-50 w-72 p-4 bg-gray-900 shadow-2xl transform transition-transform duration-300 ease-in-out translate-x-0">
            <div class="flex items-center justify-between mb-6">
                <a href="/" class="flex items-center gap-3">
                    <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-indigo-500 to-pink-500 flex items-center justify-center text-white font-semibold">YSG</div>
                    <div class="text-base font-bold">Starter API</div>
                </a>
                <button on:click={() => mobileOpen.set(false)} aria-label="Close navigation" class="p-2 rounded-md hover:bg-gray-800 transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500">
                    <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" aria-hidden stroke="currentColor"><path stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" /></svg>
                </button>
            </div>
            <nav class="space-y-1 text-sm">
                <a href="/pricing" class="block px-3 py-2 rounded-lg hover:bg-gray-800 transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500">Pricing</a>
                <a href="/api" class="block px-3 py-2 rounded-lg hover:bg-gray-800 transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500">API</a>
                <a href="/docs" class="block px-3 py-2 rounded-lg hover:bg-gray-800 transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500">Docs</a>
                <div class="mt-8 border-t border-gray-700 pt-4">
                    <a href="/login" class="inline-block w-full text-center px-3 py-2 rounded-lg hover:bg-gray-800 transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500">Log in</a>
                    <a href="/login?register" class="mt-2 inline-block w-full text-center px-3 py-2 rounded-lg bg-indigo-600 text-white text-sm font-medium hover:bg-indigo-700 transition shadow-sm focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500">Sign up</a>
                </div>
            </nav>
        </aside>
    {/if}

    
    <main class="flex-grow">
        
        <section class="py-16 md:py-24 text-center">
            <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
                <h1 class="text-5xl md:text-7xl font-extrabold text-white leading-tight mb-4">
                    Build Faster with 
                    <span class="bg-clip-text text-transparent bg-gradient-to-r from-indigo-400 to-pink-400">YSvelGoK</span>
                </h1>
                
                <p class="text-xl text-gray-400 mb-10 max-w-2xl mx-auto">
                    A robust foundation for your next project, built with <strong>Go</strong>, <strong>MongoDB</strong>, and <strong>SvelteKit</strong>.
                    Focus on your features, we handle the boilerplate.
                </p>

                <div class="flex flex-col sm:flex-row justify-center gap-4">
                    <a 
                        href="/login" 
                        class="inline-flex items-center justify-center px-8 py-3 border border-transparent text-base font-medium rounded-lg shadow-sm text-white bg-indigo-600 hover:bg-indigo-700 transition duration-150 ease-in-out focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-indigo-500 focus-visible:ring-offset-gray-900"
                    >
                        Log In
                    </a>
                    <a 
                        href="https://github.com/yxl-prz/YSvelGoK"
                        class="inline-flex items-center justify-center px-8 py-3 border border-gray-700 text-base font-medium rounded-lg text-gray-100 bg-gray-800 hover:bg-gray-700/70 transition duration-150 ease-in-out focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-gray-600 focus-visible:ring-offset-gray-900"
                    >
                        Read the Documentation
                    </a>
                </div>
            </div>
        </section>

        
        <section class="py-16 border-t border-gray-800">
            <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-3xl font-bold text-center text-white mb-12">Powerful Stack, Seamless Experience</h2>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <div class="p-6 bg-gray-800/50 rounded-xl border border-gray-700 shadow-lg">
                        <div class="text-indigo-400 mb-4">
                            <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
                        </div>
                        <h3 class="text-xl font-semibold text-white mb-2">Blazing Fast Go Backend</h3>
                        <p class="text-gray-400 text-sm">Experience the performance and concurrency of <a class="bg-clip-text text-transparent bg-gradient-to-r from-indigo-400 to-pink-400 undeline" href="https://go.dev/">Go</a>, ensuring your API scales effortlessly under heavy load.</p>
                    </div>

                    <div class="p-6 bg-gray-800/50 rounded-xl border border-gray-700 shadow-lg">
                        <div class="text-pink-400 mb-4">
                            <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 7v10h16V7M4 7h16M4 7L12 3l8 4M4 7l-4 4v2l4 4M20 7l4 4v2l-4 4M12 3v4"></path></svg>
                        </div>
                        <h3 class="text-xl font-semibold text-white mb-2">MongoDB's Flexibility</h3>
                        <p class="text-gray-400 text-sm">Harness the power of NoSQL with <a class="bg-clip-text text-transparent bg-gradient-to-r from-indigo-400 to-pink-400 undeline" href="https://www.mongodb.com/">MongoDB</a>, perfect for rapid iteration and evolving data structures.</p>
                    </div>

                    <div class="p-6 bg-gray-800/50 rounded-xl border border-gray-700 shadow-lg">
                        <div class="text-green-400 mb-4">
                            <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"></path></svg>
                        </div>
                        <h3 class="text-xl font-semibold text-white mb-2">Interactive SvelteKit UI</h3>
                        <p class="text-gray-400 text-sm">Deliver a slick, fast, and highly reactive user experience with the powerful <a class="bg-clip-text text-transparent bg-gradient-to-r from-indigo-400 to-pink-400 undeline" href="https://svelte.dev/">SvelteKit</a> framework.</p>
                    </div>
                </div>
            </div>
        </section>

        
        <section class="py-12 border-t border-gray-800 text-center">
            <h2 class="text-2xl font-bold text-white mb-4">Ready to create your full-stack Project?</h2>
            <p class="text-lg text-gray-400 mb-6">Get started now with YSvelGoK</p>
        </section>
    </main>

    
    <footer class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 text-sm text-gray-400 mt-auto">
        <div class="flex items-center justify-between border-t border-gray-700 pt-4">
            <div>© {new Date().getFullYear()} YSvelGoK </div>
            <div class="flex items-center gap-4">
                <a href="/privacy" class="hover:text-gray-100 transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500 rounded-sm">Privacy</a>
            </div>
        </div>
    </footer>
</div>

<style>
    header { 
        backdrop-filter: blur(10px); 
        -webkit-backdrop-filter: blur(10px); 
    }
</style>