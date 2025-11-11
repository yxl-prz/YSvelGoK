<script>
    import "../../app.css";
    import { onDestroy, onMount } from "svelte";
    import { refresh as refreshSession } from "$lib/api/session";
    import { cookies } from "$lib/api/cookie";
    import { userStore } from "$lib/api/stores.js";
    import { writable } from "svelte/store";
    import { quintOut } from "svelte/easing";
    import { slide } from "svelte/transition";
    // User reactivity on session update
    export let data;
    userStore.set(data?.user ?? null);
    $: user = data.user;
    let unsubscribe = userStore.subscribe((value) => {
        user = value;
    });

    let sessionRefreshInterval = null;

    let mobileOpen = writable(false);

    onMount(() => {
        if (sessionRefreshInterval != null) {
            clearInterval(sessionRefreshInterval);
        }
        sessionRefreshInterval = setInterval(() => {
            let expiresInMS = user.exp * 1000 - new Date().valueOf();
            if (expiresInMS < 1000 * 60 * 5) {
                refreshSession(cookies.token)
                    .then((res) => {
                        cookies.token = res;
                        fetch("/app", {
                            method: "POST",
                            headers: { Authorization: res },
                        })
                            .then((res) => res.json())
                            .then((res) => {
                                userStore.set(res);
                                data.user = res;
                            })
                            .catch((err) => {
                                console.error("Unable to renew user data", err);
                            });
                    })
                    .catch((err) => {
                        console.error("Unable to renew session", err);
                    });
            }
        }, 1000*60);
    });

    onDestroy(() => {
        clearInterval(sessionRefreshInterval);
        sessionRefreshInterval = null;
        unsubscribe();
    });

    let mainNav = [
        { href: "/app", label: "Dashboard", icon: "🏠" },
        {
            href: "/app/user-management",
            label: "User Management",
            icon: "👤",
            group: 255,
        },
    ];

    let secondaryNav = [
        { href: "/app/documentation", label: "Documentation", icon: "📚" },
        { href: "/logout", label: "Sign out", icon: "🚪" },
    ];

    async function signOut() {
        window.location.href = "/logout";
    }

    $: userInitial = user
        ? user.username
            ? user.username.charAt(0).toUpperCase()
            : "G"
        : "U";
</script>

<svelte:head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width,initial-scale=1" />
    <title>{data?.title ?? "Starter API"}</title>
    <meta name="description" content="Starter API — Go · MongoDB · Svelte" />
    <link rel="icon" href="/favicon.ico" />
</svelte:head>

<div class="min-h-screen bg-gray-900 text-gray-100 font-sans flex flex-col">
    <header
        class="border-b border-gray-800 bg-gray-900/60 backdrop-blur-md sticky top-0 z-50"
    >
        <div class="max-w-screen-2xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <div class="flex items-center gap-4">
                    <button
                        class="p-2 rounded-md hover:bg-gray-800 transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500 lg:hidden"
                        aria-label="Toggle sidebar"
                        on:click={() => mobileOpen.update((v) => !v)}
                    >
                        {#if $mobileOpen}
                            <svg
                                class="w-6 h-6"
                                viewBox="0 0 24 24"
                                fill="none"
                                stroke="currentColor"
                                ><path
                                    stroke-width="1.5"
                                    stroke-linecap="round"
                                    stroke-linejoin="round"
                                    d="M6 18L18 6M6 6l12 12"
                                /></svg
                            >
                        {:else}
                            <svg
                                class="w-6 h-6"
                                viewBox="0 0 24 24"
                                fill="none"
                                stroke="currentColor"
                                ><path
                                    stroke-width="1.5"
                                    stroke-linecap="round"
                                    stroke-linejoin="round"
                                    d="M4 7h16M4 12h16M4 17h16"
                                /></svg
                            >
                        {/if}
                    </button>

                    <a
                        href="/app"
                        class="flex items-center gap-3 focus:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500 rounded-lg -m-1 p-1"
                    >
                        <div
                            class="w-9 h-9 rounded-lg bg-gradient-to-br from-indigo-500 to-pink-500 flex items-center justify-center text-white font-semibold shadow-md shrink-0"
                        >
                            YSG
                        </div>
                        <div class="hidden sm:block">
                            <div class="font-bold text-lg">YSvelGoK</div>
                            <div class="text-xs text-gray-400">
                                Go · MongoDB · Svelte
                            </div>
                        </div>
                    </a>
                </div>

                <div class="flex items-center gap-4">
                    <div
                        class="hidden md:flex items-center bg-gray-800 rounded-lg px-3 py-1.5 focus-within:ring-2 focus-within:ring-indigo-500 transition"
                    >
                        <svg
                            class="w-5 h-5 mr-2 text-gray-400"
                            viewBox="0 0 24 24"
                            fill="none"
                            aria-hidden
                            stroke="currentColor"
                        >
                            <path
                                stroke-width="1.5"
                                stroke-linecap="round"
                                stroke-linejoin="round"
                                d="M21 21l-4.35-4.35M11 18a7 7 0 100-14 7 7 0 000 14z"
                            />
                        </svg>
                        <input
                            placeholder="Search something..."
                            class="bg-transparent outline-none text-sm placeholder-gray-400 w-40"
                        />
                    </div>

                    <a
                        href="/app/me"
                        class="flex items-center gap-2 p-1.5 rounded-full hover:bg-gray-800 transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500"
                    >
                        <div
                            class="w-8 h-8 rounded-full bg-indigo-600 text-white flex items-center justify-center text-sm font-medium shadow-md shrink-0"
                        >
                            {userInitial}
                        </div>
                        <span
                            class="hidden lg:block text-sm font-medium text-gray-200 mr-1" title="Session expires: {user.exp - new Date().valueOf()/1000}m"
                            >{data?.user?.username ?? "Guest"}</span
                        >
                    </a>

                    <button
                        on:click={signOut}
                        class="hidden sm:block px-3 py-2 rounded-lg bg-red-900/20 text-red-300 text-sm font-medium hover:bg-red-900/30 transition shadow-sm focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-red-500"
                    >
                        Sign out
                    </button>
                </div>
            </div>
        </div>
    </header>

    <div class="flex-grow flex max-w-screen-2xl mx-auto w-full min-w-0">
        <aside
            class="hidden lg:block w-64 flex-shrink-0 border-r border-gray-800 bg-gray-900 pt-6 px-4 pb-4 sticky top-16 h-[calc(100vh-4rem)] overflow-hidden z-40"
        >
            <nav class="space-y-6">
                <div class="space-y-1">
                    <div
                        class="text-xs uppercase tracking-wider text-gray-500 font-semibold mb-2"
                    >
                        Workspace
                    </div>
                    <ul class="space-y-1 text-sm">
                        {#each mainNav as item}
                            {#if !item.group || item.group == data.user?.group}
                                <li>
                                    <a
                                        href={item.href}
                                        class="flex items-center gap-3 px-3 py-2 rounded-lg hover:bg-gray-800 transition font-medium text-gray-300 hover:text-white focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500"
                                    >
                                        <span
                                            class="text-lg w-5 flex justify-center"
                                            >{item.icon}</span
                                        >
                                        {item.label}
                                    </a>
                                </li>
                            {/if}
                        {/each}
                    </ul>
                </div>

                <div class="space-y-1 pt-4 border-t border-gray-800">
                    <div
                        class="text-xs uppercase tracking-wider text-gray-500 font-semibold mb-2"
                    >
                        General
                    </div>
                    <ul class="space-y-1 text-sm">
                        {#each secondaryNav as item}
                            {#if !item.group || item.group == data.user?.group}
                                <li>
                                    <a
                                        href={item.href}
                                        class="flex items-center gap-3 px-3 py-2 rounded-lg hover:bg-gray-800 transition font-medium text-gray-300 hover:text-white focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500"
                                    >
                                        <span
                                            class="text-lg w-5 flex justify-center"
                                            >{item.icon}</span
                                        >
                                        {item.label}
                                    </a>
                                </li>
                            {/if}
                        {/each}
                    </ul>
                </div>
            </nav>
        </aside>

        {#if $mobileOpen}
            <div
                class="lg:hidden fixed inset-0 z-40 bg-black/70 transition-opacity duration-300 ease-in-out"
                on:click={() => mobileOpen.set(false)}
            ></div>

            <aside
                id="mobile-sidebar"
                transition:slide={{ duration: 250, easing: quintOut }}
                class="lg:hidden fixed left-0 top-0 bottom-0 z-50 w-72 p-6 bg-gray-900 shadow-2xl overflow-y-auto"
            >
                <div class="flex items-center justify-between mb-8">
                    <a href="/" class="flex items-center gap-3">
                        <div
                            class="w-9 h-9 rounded-lg bg-gradient-to-br from-indigo-500 to-pink-500 flex items-center justify-center text-white font-semibold"
                        >
                            YSG
                        </div>
                        <div class="text-base font-bold">YSvelGoK</div>
                    </a>
                    <button
                        on:click={() => mobileOpen.set(false)}
                        aria-label="Close drawer"
                        class="p-2 rounded-md hover:bg-gray-800 transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500"
                    >
                        <svg
                            class="w-6 h-6"
                            viewBox="0 0 24 24"
                            fill="none"
                            stroke="currentColor"
                            ><path
                                stroke-width="1.5"
                                stroke-linecap="round"
                                stroke-linejoin="round"
                                d="M6 18L18 6M6 6l12 12"
                            /></svg
                        >
                    </button>
                </div>

                <nav class="space-y-6">
                    <div class="space-y-1">
                        <div
                            class="text-xs uppercase tracking-wider text-gray-500 font-semibold mb-2"
                        >
                            Workspace
                        </div>
                        <ul class="space-y-1 text-base">
                            {#each [...mainNav, ...secondaryNav] as item}
                                {#if !item.group || item.group == data.user?.group}
                                    <li>
                                        <a
                                            href={item.href}
                                            on:click={() =>
                                                mobileOpen.set(false)}
                                            class="flex items-center gap-3 px-3 py-2 rounded-lg hover:bg-gray-800 transition font-medium text-gray-300 hover:text-white focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500"
                                        >
                                            <span
                                                class="text-xl w-5 flex justify-center"
                                                >{item.icon}</span
                                            >
                                            {item.label}
                                        </a>
                                    </li>
                                {/if}
                            {/each}
                        </ul>
                    </div>

                    <div class="mt-10 pt-4 border-t border-gray-800">
                        <a
                            href="/me"
                            on:click={() => mobileOpen.set(false)}
                            class="flex items-center gap-3 px-2 py-2 rounded-lg hover:bg-gray-800 transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500"
                        >
                            <div
                                class="w-8 h-8 rounded-full bg-indigo-600 text-white flex items-center justify-center text-sm font-medium shrink-0"
                            >
                                {userInitial}
                            </div>
                            <div>
                                <div class="font-medium">
                                    {data?.user?.username ?? "Guest"}
                                </div>
                                <div class="text-xs text-gray-400">
                                    View profile
                                </div>
                            </div>
                        </a>
                        <button
                            on:click={signOut}
                            class="mt-4 inline-block w-full text-center px-3 py-2 rounded-lg bg-red-900/20 text-red-300 text-sm font-medium hover:bg-red-900/30 transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-red-500"
                            >Sign out</button
                        >
                    </div>
                </nav>
            </aside>
        {/if}

        <main class="flex-grow p-4 sm:p-6 lg:p-8 min-w-0">
            <div
                class="p-6 rounded-xl bg-gray-800/30 border border-gray-800 transition shadow-xl w-full max-w-full overflow-hidden"
            >
                <slot />
            </div>
        </main>
    </div>

    <footer class="border-t border-gray-800">
        <div
            class="max-w-screen-2xl mx-auto px-4 sm:px-6 lg:px-8 py-4 text-sm text-gray-400"
        >
            <div class="flex items-center justify-between">
                <div>© {new Date().getFullYear()} YSvelGoK</div>
                <div class="flex items-center gap-4">
                    <a
                        href="/privacy"
                        class="hover:text-gray-100 transition focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500 rounded-sm"
                        >Privacy</a
                    >
                </div>
            </div>
        </div>
    </footer>
</div>

<style>
    /* Small flourish: backdrop blur for header on supported browsers */
    header {
        backdrop-filter: blur(10px);
        -webkit-backdrop-filter: blur(10px);
    }
</style>
