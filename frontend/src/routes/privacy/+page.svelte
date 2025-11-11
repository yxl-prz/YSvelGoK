<script>
    // 1. SvelteKit directive to disable parent layout
    export const layout = false;

    // 2. Company-specific data
    const company = {
        name: 'YSvelGoK',
        contact: 'privacy@yourproject.com',
        address: '123 API Lane, City, ST ZIP',
        effectiveDate: 'November 10, 2025'
    };
</script>

<svelte:head>
    <title>Privacy Policy</title>
    <meta name="description" content="The official Privacy Policy for {company.name}, outlining how we collect, use, and protect your data." />
    <meta property="og:title" content="Privacy Policy | {company.name}" />
    <meta property="og:description" content="Learn how {company.name} protects your personal data and respects your privacy." />
    <meta property="og:type" content="website" />
</svelte:head>

<div class="min-h-screen flex bg-gray-900 text-gray-100">

    <!-- Sidebar -->
    <aside class="hidden lg:flex flex-col w-72 bg-gray-800 border-r border-gray-700 p-8 sticky top-0 h-screen">
        <div class="space-y-6">

            <!-- Brand -->
            <a href="/" class="flex items-center gap-3 focus:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500 rounded-lg -m-1 p-1">
                <div class="w-10 h-10 rounded-lg bg-gradient-to-br from-indigo-500 to-pink-500 flex items-center justify-center text-white font-bold text-xl shadow-md shrink-0">YSG</div>
                <h2 class="text-2xl font-bold">Privacy Policy</h2>
            </a>
            <br>
            <!-- Overview Card -->
            <section class="p-4 rounded-lg bg-gray-700 border border-gray-600 text-sm leading-relaxed">
                <h3 class="font-semibold text-white mb-2">Policy Overview</h3>
                <p class="text-gray-300">
                    This document outlines <strong>what data we collect</strong>, 
                    <strong>how we use it</strong>, and the <strong>measures we take to protect it</strong> 
                    in relation to the {company.name} service.
                </p>
            </section>

            <!-- Navigation -->
            <nav class="pt-4 border-t border-gray-700">
                <button 
                    on:click={() => history.back()}
                    class="flex items-center gap-2 px-3 py-2 rounded-lg text-sm font-medium text-indigo-400 hover:bg-gray-700 hover:text-indigo-300 transition focus-visible:ring-2 focus-visible:ring-indigo-500"
                >
                    <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                        <polyline points="15 18 9 12 15 6" stroke-linecap="round" stroke-linejoin="round" />
                    </svg>
                    Return to Application
                </button>
            </nav>
        </div>

        <!-- Footer -->
        <footer class="mt-auto pt-8 border-t border-gray-700 text-xs text-gray-500 space-y-1">
            <p>Effective: {company.effectiveDate}</p>
        </footer>
    </aside>

    <!-- Main Content -->
    <main class="flex-grow p-8 lg:p-12 overflow-y-auto">
        <article class="space-y-10 max-w-4xl mx-auto leading-relaxed">
            
            <!-- Header -->
            <header class="pb-4 border-b border-gray-700">
                <h1 class="text-4xl font-extrabold text-white">Privacy Policy</h1>
                <p class="mt-2 text-sm text-gray-400">Effective Date: <strong>{company.effectiveDate}</strong></p>
            </header>

            <!-- Intro -->
            <section class="space-y-4">
                <p class="lg:hidden text-center p-3 rounded-lg bg-gray-800 border border-gray-700 text-sm text-indigo-400">
                    <button on:click={() => history.back()} class="underline">&larr; Return to Application</button>
                </p>
                <p>
                    Welcome to <strong>{company.name}</strong> (“we,” “our,” or “us”). Your privacy is important to us.
This Privacy Policy explains how we collect, use, and protect your personal information when you use our application or related services.
                </p>
            </section>

            <!-- Section 1 -->
            <section>
                <h2 class="text-2xl font-bold text-indigo-400 mb-2">1. Information We Collect</h2>
                <p>We collect only the information necessary to create and manage your account:</p>
                <ul class="list-disc list-inside space-y-2 pl-4">
                    <li><strong>Username</strong> – chosen by you when you register.</li>
                    <li><strong>Password</strong> – provided during account creation and securely hashed using the Argon2 algorithm before being stored. We never store or have access to your plain-text password.</li>
                </ul>
            </section>

            <!-- Section 2 -->
            <section>
                <h2 class="text-2xl font-bold text-indigo-400 mb-2">2. How We Use Your Data</h2>
                <p>We use your personal data for the following essential purposes:</p>
                <ul class="list-disc list-inside space-y-2 pl-4">
                    <li><strong>Account Creation and Authentication</strong> – to allow you to register, log in, and use the application.</li>
                    <li><strong>Security and Access Control</strong> – to ensure only authorized users can access their accounts.</li>
                </ul>
                <p>Your information is not used for marketing, analytics, or shared with third parties for advertising.</p>
            </section>

            <!-- Section 3 -->
            <section>
                <h2 class="text-2xl font-bold text-indigo-400 mb-2">3. Data Sharing and Security</h2>
                <h3 class="text-xl font-semibold text-gray-200 mt-4">Data Sharing</h3>
                <p>
                    We share data with trusted <strong>third-party providers</strong> (e.g., cloud hosting, payment processing) only as necessary to operate our services.
                    We never sell your personal information.
                </p>

                <h3 class="text-xl font-semibold text-gray-200 mt-4">Data Security</h3>
                <p>
                    We apply robust technical and organizational measures — including encryption, and access controls — to protect your personal data
                    against unauthorized access, loss, or disclosure.
                </p>
            </section>

            <!-- Section 4 -->
            <section>
                <h2 class="text-2xl font-bold text-indigo-400 mb-2">4. Your Rights</h2>
                <p>
                    Depending on your jurisdiction, you may have the right to <strong>access, correct, delete, or restrict</strong> the processing of your personal data.
                    You may also object to certain uses or request data portability where applicable.
                </p>
                <p>To exercise these rights, please contact us using the details below.</p>
            </section>

            <!-- Section 5 -->
            <section class="pt-4 border-t border-gray-700">
                <h2 class="text-2xl font-bold text-indigo-400 mb-2">5. Contact Us</h2>
                <p>If you have any questions or concerns regarding this policy, please contact us:</p>
                <ul class="space-y-2">
                    <li><strong>Email:</strong> <a href="mailto:{company.contact}" class="text-indigo-400 hover:text-indigo-300">{company.contact}</a></li>
                    <li><strong>Address:</strong> {company.address}</li>
                </ul>
            </section>

            <!-- Section 6 -->
            <section class="pt-4 border-t border-gray-700">
                <h2 class="text-2xl font-bold text-indigo-400 mb-2">6. Changes to This Policy</h2>
                <p>We may update this Privacy Policy from time to time. When we do, we will update the “Effective Date” above. Continued use of the service after any updates constitutes your acceptance of the revised policy.</p>
            </section>
        </article>
    </main>
</div>
