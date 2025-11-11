<script>
    import { request } from "$lib/api/util";
    const TABS = {
        SESSION: 1,
        USER: 2,
    };
    let activeTab = TABS.SESSION;
    let selectedEndpoint = null;

    const TEST_VIEWS = {
        INPUT: 1,
        RESPONSE: 2,
    };

    let testPaneView = TEST_VIEWS.INPUT;

    let testResponse = null;
    let bodyInputs = {};
    let authorizationToken = "";

    // Helper to get Tailwind color for HTTP metho
    const getMethodColor = (method) => {
        switch (method) {
            case "POST":
                return "bg-green-600";
            case "GET":
                return "bg-blue-600";
            case "PATCH":
                return "bg-yellow-600";
            default:
                return "bg-gray-600";
        }
    };

    const sessionEndpoints = [
        {
            id: 101,
            method: "POST",
            path: "/session",
            description: "Authenticate user, and create a new user session.",
            requiresAuth: false,
            body: [
                {
                    name: "username",
                    type: "string",
                    required: true,
                    details: "User's registered username.",
                },
                {
                    name: "password",
                    type: "string",
                    required: true,
                    details: "User's secret password.",
                },
            ],
            response: {
                status: "200",
                body: '{ "session": "NEW_JWT_TOKEN" }',
            },
        },
        {
            id: 102,
            method: "PATCH",
            path: "/session",
            description: "Renew the current session.",
            requiresAuth: true,
            body: [],
            response: {
                status: "200",
                body: '{ "session": "RENEWED_JWT_TOKEN" }',
            },
        },
        {
            id: 103,
            method: "DELETE",
            path: "/session",
            description: "Delete the current session.",
            requiresAuth: true,
            body: [],
            response: {
                status: "200",
                body: '{}',
            },
        },
    ];

    const userEndpoints = [
        {
            id: 201,
            method: "GET",
            path: "/user",
            description:
                "Retrieve detailed information for the currently authenticated user. Requires a valid JWT.",
            requiresAuth: true,
            body: [],
            response: {
                status: "200 OK",
                body: '{ "id": "uuid", "username": "...", "email": "...", "created_at": "..." }',
                notes: "Password field is explicitly excluded from this response.",
            },
        },
    ];

    const selectEndpoint = (endpoint) => {
        selectedEndpoint = endpoint;
        testResponse = null;
        testPaneView = TEST_VIEWS.INPUT;

        bodyInputs = endpoint.body.reduce((acc, field) => {
            acc[field.name] = "";
            return acc;
        }, {});

        if (endpoint.response) {
            testResponse = JSON.stringify(
                {
                    status: endpoint.response.status,
                    example: JSON.parse(
                        endpoint.response.body.replace(/\.\.\./g, "..."),
                    ),
                },
                null,
                2,
            );
        }
    };

    const sendRequest = () => {
        if (!selectedEndpoint) return;
        testPaneView = TEST_VIEWS.RESPONSE;
        let headers = {};
        if (authorizationToken) {
            headers["Authorization"] = `Bearer ${authorizationToken.trim()}`;
        }

        request(
            selectedEndpoint.path,
            selectedEndpoint.method,
            selectedEndpoint.body.length > 0
                ? JSON.stringify(bodyInputs)
                : null,
            headers,
        )
            .then((res) => {
                if (res?.session) {
                    authorizationToken = res?.session;
                }
                testResponse = JSON.stringify(res, null, 2);
            })
            .catch((err) => {
                console.log(err.toString());
                if (err instanceof TypeError) {
                    testResponse = `${err}\nThis could be due to:\n- Access-Control-Allow-Origin (CORS)\n- Unreachable network (Connection, DNS)`;
                } else {
                    testResponse = err;
                }
            });
    };

    $: {
        if (!selectedEndpoint) {
            selectEndpoint(sessionEndpoints[0]);
        }
    }
</script>

<svelte:head>
    <title>API Console</title>
</svelte:head>

<div class="flex flex-row gap-8 max-w-7xl mx-auto w-full min-w-0">
    <div class="flex-1 space-y-6 border-gray-700 pr-4">
        <header class="pb-4 border-b border-gray-700">
            <h1 class="text-3xl font-bold text-white">Endpoints</h1>
            <p class="mt-1 text-gray-400">
                See available endpoints and test them.
            </p>
        </header>

        <section>
            <div class="flex border-b border-gray-700">
                {#each Object.entries(TABS) as [key, value]}
                    <button
                        on:click={() => (activeTab = value)}
                        class="px-4 py-2 font-medium capitalize transition"
                        class:text-indigo-400={activeTab === value}
                        class:border-indigo-400={activeTab === value}
                        class:border-transparent={activeTab !== value}
                        class:text-gray-400={activeTab !== value}
                        class:hover:text-indigo-300={activeTab !== value}
                        class:border-b-2={activeTab === value}
                    >
                        {key.toLowerCase()}
                    </button>
                {/each}
            </div>

            <div
                class="space-y-8 p-6 rounded-xl bg-gray-800 border border-gray-700 shadow-xl mt-6 min-h-[400px]"
            >
                {#if activeTab === TABS.SESSION}
                    <h2 class="text-xl font-semibold text-white">
                        Session Endpoints
                    </h2>
                    {#each sessionEndpoints as endpoint}
                        <div
                            class="flex justify-between items-center p-4 rounded-lg border border-gray-700 transition duration-150"
                            class:bg-indigo-900={selectedEndpoint?.id ===
                                endpoint.id}
                            class:hover:bg-gray-700={selectedEndpoint?.id !==
                                endpoint.id}
                        >
                            <div class="flex flex-col">
                                <code class="text-lg font-mono text-gray-200">
                                    <span
                                        class="px-2 py-0.5 rounded text-xs font-semibold text-white {getMethodColor(
                                            endpoint.method,
                                        )} mr-2"
                                    >
                                        {endpoint.method}
                                    </span>
                                    {endpoint.path}
                                </code>
                                <p class="text-sm text-gray-400 mt-1">
                                    {endpoint.description}
                                </p>
                            </div>
                            <button
                                on:click={() => selectEndpoint(endpoint)}
                                class="px-3 py-1.5 rounded-lg text-sm font-medium transition"
                                class:bg-indigo-600={selectedEndpoint?.id !==
                                    endpoint.id}
                                class:hover:bg-indigo-700={selectedEndpoint?.id !==
                                    endpoint.id}
                                class:bg-green-600={selectedEndpoint?.id ===
                                    endpoint.id}
                                class:text-white={true}
                            >
                                {selectedEndpoint?.id === endpoint.id
                                    ? "Selected"
                                    : "Test"}
                            </button>
                        </div>
                    {/each}
                {:else if activeTab === TABS.USER}
                    <h2 class="text-xl font-semibold text-white">
                        User Endpoints
                    </h2>
                    {#each userEndpoints as endpoint}
                        <div
                            class="flex justify-between items-center p-4 rounded-lg border border-gray-700 transition duration-150"
                            class:bg-indigo-900={selectedEndpoint?.id ===
                                endpoint.id}
                            class:hover:bg-gray-700={selectedEndpoint?.id !==
                                endpoint.id}
                        >
                            <div class="flex flex-col">
                                <code class="text-lg font-mono text-gray-200">
                                    <span
                                        class="px-2 py-0.5 rounded text-xs font-semibold text-white {getMethodColor(
                                            endpoint.method,
                                        )} mr-2"
                                    >
                                        {endpoint.method}
                                    </span>
                                    {endpoint.path}
                                </code>
                                <p class="text-sm text-gray-400 mt-1">
                                    {endpoint.description}
                                </p>
                            </div>
                            <button
                                on:click={() => selectEndpoint(endpoint)}
                                class="px-3 py-1.5 rounded-lg text-sm font-medium transition"
                                class:bg-indigo-600={selectedEndpoint?.id !==
                                    endpoint.id}
                                class:hover:bg-indigo-700={selectedEndpoint?.id !==
                                    endpoint.id}
                                class:bg-green-600={selectedEndpoint?.id ===
                                    endpoint.id}
                                class:text-white={true}
                            >
                                {selectedEndpoint?.id === endpoint.id
                                    ? "Selected"
                                    : "Test"}
                            </button>
                        </div>
                    {/each}
                {/if}
            </div>
        </section>
    </div>
    <div class="flex-1 space-y-6 min-w-0">
        <div
            class="p-6 rounded-xl bg-gray-800 border border-gray-700 shadow-xl"
        >
            {#if selectedEndpoint}
                <div class="space-y-4">
                    <div
                        class="p-3 rounded-lg bg-gray-700 border border-gray-600"
                    >
                        <h3 class="text-base font-semibold text-gray-400 mb-1">
                            Testing Path:
                        </h3>
                        <code class="text-xl font-mono text-gray-200 flex items-center gap-3">
                            <span class="px-3 py-1 rounded text-base font-semibold text-white {getMethodColor(selectedEndpoint.method)}">
                                {selectedEndpoint.method}
                            </span>
                            {selectedEndpoint.path}
                        </code>
                    </div>

                    {#if selectedEndpoint.requiresAuth}
                    <div class="space-y-3">
                        <h3 class="text-base font-semibold text-gray-400 border-b border-gray-700 pb-2">
                            Headers
                        </h3>

                        <div>
                            <label
                                for="auth-token"
                                class="block text-sm font-medium text-gray-300"
                            >
                                Authorization: Bearer <span
                                    class="text-xs text-gray-500"
                                    >(Paste token here)</span
                                >
                            </label>
                            <input
                                id="auth-token"
                                type="text"
                                bind:value={authorizationToken}
                                class="mt-1 block w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white shadow-sm font-mono text-sm focus:outline-none focus:ring-indigo-500 focus:border-indigo-500"
                                placeholder="e.g., eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
                            />
                        </div>
                    </div>
                    {/if}

                    <div class="space-y-3">
                        <h3 class="text-base font-semibold text-gray-400 border-b border-gray-700 pb-2">
                        Request Body
                    </h3>
                    {#if selectedEndpoint.body.length > 0}
                            {#each selectedEndpoint.body as field}
                                <div>
                                    <label for={field.name} class="block text-sm font-medium text-gray-300">
                                        {field.name}
                                        <span class="text-xs text-red-400">{field.required ? "(Required)" : ""}</span>
                                    </label>
                                    <input id={field.name} type={field.name === "password" ? "password" : "text"} bind:value={bodyInputs[field.name]} class="mt-1 block w-full px-3 py-2 bg-gray-700 border border-gray-600 rounded-md text-white shadow-sm focus:outline-none focus:ring-indigo-500 focus:border-indigo-500 sm:text-sm" placeholder={field.details}/>
                                </div>
                            {/each}
                            {:else}
                                <div class="p-3 text-sm text-gray-400 border border-dashed border-gray-600 rounded-lg">
                                    This endpoint does not require a request body.
                                </div>
                            {/if}
                        </div>

                    <button on:click={sendRequest} class="w-full py-3 px-4 rounded-lg text-lg font-bold text-white bg-indigo-600 hover:bg-indigo-700 transition focus:ring-2 focus:ring-indigo-500 focus:ring-offset-2 focus:ring-offset-gray-900">
                        Send Request
                    </button>
                </div>

                <div class="space-y-4">
                    <div class="flex border-b border-gray-700">
                        {#each Object.entries(TEST_VIEWS) as [key, value]}
                            <button
                                on:click={() => (testPaneView = value)}
                                class="px-4 py-2 font-medium transition"
                                class:text-indigo-400={testPaneView === value}
                                class:border-indigo-400={testPaneView === value}
                                class:border-transparent={testPaneView !==
                                    value}
                                class:text-gray-400={testPaneView !== value}
                                class:hover:text-indigo-300={testPaneView !==
                                    value}
                                class:border-b-2={testPaneView === value}
                            >
                                {key.charAt(0).toUpperCase() +
                                    key.slice(1).toLowerCase()}
                            </button>
                        {/each}
                    </div>

                    <div
                        class="p-4 rounded-lg bg-gray-900 border border-gray-700 shadow-lg space-y-3 h-full min-h-[500px] overflow-y-auto w-full max-w-full"
                    >
                        {#if testPaneView === TEST_VIEWS.INPUT}
                            <h3
                                class="text-base font-semibold text-gray-400 pb-2 border-b border-gray-700"
                            >
                                Request Setup Summary
                            </h3>
                            <div class="overflow-x-auto">
                                <pre
                                    class="text-sm font-mono text-gray-300 whitespace-pre-wrap break-words max-w-full p-2 rounded-md bg-gray-950 border border-gray-800">
{JSON.stringify(
                                        {
                                            headers: {
                                                Authorization:
                                                    authorizationToken
                                                        ? "Bearer ..."
                                                        : null,
                                            },
                                            body:
                                                selectedEndpoint.body.length > 0
                                                    ? bodyInputs
                                                    : null,
                                        },
                                        null,
                                        2,
                                    )}</pre>
                            </div>
                        {:else if testPaneView === TEST_VIEWS.RESPONSE}
                            <h3
                                class="text-base font-semibold text-gray-400 pb-2 border-b border-gray-700"
                            >
                                Response Output
                            </h3>
                            <div class="overflow-x-auto">
                                <pre
                                    class="text-sm font-mono text-gray-300 whitespace-pre-wrap break-words max-w-full p-2 rounded-md bg-gray-950 border border-gray-800">
{testResponse || "Click Send Request to view the response..."}</pre>
                            </div>
                        {/if}
                    </div>
                </div>
            {:else}
                <div class="p-8 text-center text-gray-500">
                    Select an endpoint above to load the test configuration.
                </div>
            {/if}
        </div>
    </div>
</div>
