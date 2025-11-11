<script>
    const stats = [
        { title: 'API Requests (24h)', value: '1,502,345', trend: '+12.5%', color: 'green' },
        { title: 'Average Latency', value: '48ms', trend: '-5ms', color: 'green' },
        { title: 'Critical Errors', value: '17', trend: '+3', color: 'red' },
        { title: 'Active Deployments', value: '3', trend: '0', color: 'indigo' },
    ];

    const tasks = [
        { label: 'Database Migration', progress: 85, color: 'indigo' },
        { label: 'Frontend Hotfix', progress: 100, color: 'green' },
        { label: 'Security Review', progress: 40, color: 'yellow' },
    ];

    const logs = [
        { name: 'Password Change', time: '5m ago', detail: 'By user \'User A\'' },
        { name: 'Post Edit', time: '10h ago', detail: 'By user \'User B\'' },
    ];

    const alerts = [
        { message: 'API functional', type: 'info', icon: 'ⓘ' },
        { message: 'High CPU usage on Server #3', type: 'warning', icon: '⚠️' },
    ];

    const leaderboard = [
        { user: 'User A', score: '9,450' },
        { user: 'User B', score: '8,120' },
        { user: 'User C', score: '7,500' }
    ];
</script>

<svelte:head>
    <title>Components</title>
</svelte:head>

<div class="space-y-10">

    <h1 class="text-3xl font-bold text-white">⚙️ Pure HTML/CSS Widget Collection</h1>
    <p class="text-gray-400">These are drop-in widgets require <strong>zero JavaScript interactions or handlers</strong> to display.</p>

    <section>
        <h2 class="text-2xl font-semibold text-indigo-400 mb-6">📊 Core Statistics</h2>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            {#each stats as stat}
                <div class="p-5 rounded-xl bg-gray-800 border border-gray-700 shadow-lg">
                    <h3 class="text-sm font-medium text-gray-400 mb-1">{stat.title}</h3>
                    <div class="text-3xl font-bold text-white">{stat.value}</div>
                    <div class="mt-2 text-xs font-medium" 
                        class:text-green-400={stat.color === 'green'}
                        class:text-red-400={stat.color === 'red'}
                        class:text-indigo-400={stat.color === 'indigo'}
                    >
                        {stat.trend}
                    </div>
                </div>
            {/each}
        </div>
    </section>

    <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
        
        <div class="lg:col-span-2 p-6 rounded-xl bg-gray-800 border border-gray-700 shadow-xl space-y-4">
            <h2 class="text-xl font-semibold text-white border-b border-gray-800 pb-2">Recent User Activity</h2>
            <ul class="space-y-3">
                {#each logs as log}
                    <li class="flex items-start gap-3 p-3 rounded-lg hover:bg-gray-700 transition">
                        <div class="w-2 h-2 mt-2 bg-indigo-500 rounded-full shrink-0"></div>
                        <div class="flex-grow">
                            <p class="text-sm text-gray-300">
                                <strong>{log.name}</strong> - {log.detail}
                            </p>
                            <span class="text-xs text-gray-500">{log.time}</span>
                        </div>
                    </li>
                {/each}
                <li class="text-sm pt-2 text-indigo-400 cursor-default hover:text-indigo-300">View All Users &rarr;</li>
            </ul>
        </div>

        <div class="p-6 rounded-xl bg-gray-800 border border-gray-700 shadow-xl space-y-4">
            <h2 class="text-xl font-semibold text-white border-b border-gray-800 pb-2">System Notifications</h2>
            {#each alerts as alert}
                <div class="flex items-center gap-3 p-3 rounded-lg border"
                    class:bg-blue-900={alert.type === 'info'}
                    class:border-blue-700={alert.type === 'info'}
                    class:text-blue-300={alert.type === 'info'}
                    class:bg-yellow-900={alert.type === 'warning'}
                    class:border-yellow-700={alert.type === 'warning'}
                    class:text-yellow-300={alert.type === 'warning'}
                >
                    <span class="text-xl shrink-0">{alert.icon}</span>
                    <div class="text-sm font-medium">{alert.message}</div>
                </div>
            {/each}
             <div class="text-sm pt-2 text-gray-500">Last updated: 2:30 PM EST</div>
        </div>
    </div>

    <section class="grid grid-cols-1 md:grid-cols-2 gap-8">
        <div class="p-6 rounded-xl bg-gray-800 border border-gray-700 shadow-xl space-y-4">
            <h2 class="text-xl font-semibold text-white border-b border-gray-800 pb-2">Deployment Progress</h2>
            {#each tasks as task}
                <div class="space-y-1">
                    <div class="flex justify-between text-sm">
                        <span class="font-medium text-gray-300">{task.label}</span>
                        <span class="text-gray-400">{task.progress}%</span>
                    </div>
                    <div class="w-full bg-gray-700 rounded-full h-2">
                        <div 
                            class="h-2 rounded-full" 
                            style="width: {task.progress}%;"
                            class:bg-indigo-500={task.color === 'indigo'}
                            class:bg-green-500={task.color === 'green'}
                            class:bg-yellow-500={task.color === 'yellow'}
                        ></div>
                    </div>
                </div>
            {/each}
        </div>

        <div class="p-6 rounded-xl bg-gray-800 border border-gray-700 shadow-xl space-y-4">
            <h2 class="text-xl font-semibold text-white border-b border-gray-800 pb-2">Top API Consumers</h2>
            <ul class="space-y-2">
                {#each leaderboard as user, i}
                    <li class="flex justify-between items-center p-3 rounded-lg hover:bg-gray-700/50">
                        <div class="flex items-center gap-3">
                            <span class="font-bold w-6 text-indigo-400">{i + 1}.</span>
                            <span class="font-medium">{user.user}</span>
                        </div>
                        <span class="text-sm text-gray-400">{user.score} requests</span>
                    </li>
                {/each}
            </ul>
            <div class="text-sm pt-2 text-gray-500">Scores reset monthly.</div>
        </div>
    </section>
</div>