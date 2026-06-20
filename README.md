<!doctype html>
<html lang="en">
 <head><script src="/_sdk/telemetry_sdk.js"></script>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Just Next</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500;600;700&amp;display=swap" rel="stylesheet">
  <script src="/_sdk/data_sdk.js"></script>
  <script src="/_sdk/editing_sdk.js"></script>
  <style>
        * { font-family: 'DM Sans', sans-serif; }
        :root {
            --sage: #8fae8b;
            --sage-light: #d4e4d2;
            --sage-dark: #5a7a57;
            --blue-soft: #a8c5d6;
            --cream: #faf6f0;
            --warm-gray: #6b6560;
            --warm-gray-light: #e8e4e0;
        }
        .tab-active { color: var(--sage-dark); border-top: 3px solid var(--sage-dark); }
        .energy-btn.selected { ring: 2px; transform: scale(1.05); }
        .fade-in { animation: fadeIn 0.4s ease; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }
        @keyframes pulse-gentle { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.05); } }
        .pulse-gentle { animation: pulse-gentle 2s ease-in-out infinite; }
        .view { display: none; }
        .view.active { display: block; }
        body { background: var(--cream); }
        .btn-primary { background: var(--sage); color: white; }
        .btn-primary:hover { background: var(--sage-dark); }
        .btn-secondary { background: var(--warm-gray-light); color: var(--warm-gray); }
        .card { background: white; border-radius: 16px; box-shadow: 0 2px 12px rgba(0,0,0,0.04); }
        .overwhelm-overlay { background: linear-gradient(135deg, #d4e4d2 0%, #faf6f0 100%); }
        input:focus, textarea:focus { outline: none; border-color: var(--sage); box-shadow: 0 0 0 3px rgba(143,174,139,0.2); }
    </style>
  <script src="/_sdk/resizing_sdk.js" type="text/javascript"></script>
 </head>
 <body data-template-id="__page-root" class="min-h-screen max-w-lg mx-auto relative overflow-x-hidden" style="min-height: calc(100 * min(var(--vh, 1vh), 1vh));"><!-- Header -->
  <header class="px-5 pt-6 pb-3 flex items-center justify-between">
   <h1 data-template-id="app-title" class="canva-text text-2xl font-bold" style="color: var(--sage-dark);"></h1><button id="calm-toggle" class="p-2 rounded-full" style="color: var(--warm-gray);" title="Calm Mode" aria-label="Toggle calm mode"> <i data-lucide="leaf" style="width:22px;height:22px;"></i> </button>
  </header><!-- Dashboard View -->
  <div id="view-dashboard" class="view active px-5 pb-24 fade-in">
   <div class="card p-5 mb-4">
    <p data-template-id="greeting-text" class="canva-text text-sm mb-1" style="color: var(--warm-gray);"></p>
    <p data-template-id="focus-prompt" class="canva-text text-lg font-semibold" style="color: var(--sage-dark);"></p>
   </div><!-- Energy Selector -->
   <div class="mb-4">
    <p data-template-id="energy-label" class="canva-text text-sm font-medium mb-2" style="color: var(--warm-gray);"></p>
    <div class="grid grid-cols-4 gap-2" id="energy-grid"><button class="energy-btn rounded-xl py-2 px-1 text-xs font-medium transition-all" data-energy="very_low" style="background:#e8e4e0;color:var(--warm-gray);">🌙 Very Low</button> <button class="energy-btn rounded-xl py-2 px-1 text-xs font-medium transition-all" data-energy="low" style="background:#d4e4d2;color:var(--sage-dark);">🍃 Low</button> <button class="energy-btn rounded-xl py-2 px-1 text-xs font-medium transition-all" data-energy="medium" style="background:#a8c5d6;color:#3a6b85;">☀️ Medium</button> <button class="energy-btn rounded-xl py-2 px-1 text-xs font-medium transition-all" data-energy="high" style="background:#8fae8b;color:white;">⚡ High</button>
    </div>
   </div><!-- Progress -->
   <div class="card p-4 mb-4 flex items-center justify-between">
    <div>
     <p data-template-id="progress-label" class="canva-text text-xs" style="color:var(--warm-gray);"></p>
     <p id="tasks-done-count" class="text-2xl font-bold" style="color:var(--sage-dark);">0</p>
    </div>
    <div class="text-center">
     <p data-template-id="streak-label" class="canva-text text-xs" style="color:var(--warm-gray);"></p>
     <p id="streak-count" class="text-2xl font-bold" style="color:var(--sage-dark);">0</p>
    </div>
    <div class="text-right">
     <p data-template-id="points-label" class="canva-text text-xs" style="color:var(--warm-gray);"></p>
     <p id="points-count" class="text-2xl font-bold" style="color:var(--sage-dark);">0</p>
    </div>
   </div><!-- Overwhelm Button --> <button id="overwhelm-btn" class="w-full card p-4 text-center transition-all hover:shadow-md"> <p data-template-id="overwhelm-btn-text" class="canva-text font-medium" style="color:var(--sage-dark);"></p><p data-template-id="overwhelm-btn-sub" class="canva-text text-xs mt-1" style="color:var(--warm-gray);"></p></button>
  </div><!-- Tasks View (Brain Dump + List) -->
  <div id="view-tasks" class="view px-5 pb-24 fade-in">
   <div class="flex items-center gap-2 mb-4"><label for="brain-dump-input" class="sr-only">Add a task</label> <input id="brain-dump-input" type="text" data-template-id="brain-dump-placeholder" class="canva-input flex-1 rounded-xl border px-4 py-3 text-sm" style="border-color:var(--warm-gray-light);"> <button id="add-task-btn" class="btn-primary rounded-xl px-4 py-3" aria-label="Add task"> <i data-lucide="plus" style="width:20px;height:20px;"></i> </button>
   </div>
   <div id="task-list" class="space-y-2"></div>
   <p id="empty-tasks" data-template-id="empty-tasks-msg" class="canva-text text-center py-12 text-sm" style="color:var(--warm-gray);"></p>
  </div><!-- Focus View (One Task Mode) -->
  <div id="view-focus" class="view px-5 pb-24 fade-in">
   <div class="card p-6 text-center mb-4">
    <p data-template-id="focus-title" class="canva-text text-sm font-medium mb-3" style="color:var(--warm-gray);"></p>
    <p id="focus-task-text" class="text-xl font-semibold mb-6" style="color:var(--sage-dark);">No tasks yet</p>
    <div class="flex gap-3 justify-center flex-wrap"><button id="focus-done-btn" class="btn-primary rounded-xl px-6 py-3 font-medium"> <span data-template-id="btn-done" class="canva-text"></span> </button> <button id="focus-skip-btn" class="btn-secondary rounded-xl px-6 py-3 font-medium"> <span data-template-id="btn-skip" class="canva-text"></span> </button> <button id="focus-toobig-btn" class="rounded-xl px-6 py-3 font-medium" style="background:#fff3e0;color:#bf6c00;"> <span data-template-id="btn-toobig" class="canva-text"></span> </button>
    </div>
   </div>
   <p id="focus-encouragement" class="text-center text-sm fade-in" style="color:var(--sage);">You've got this.</p>
  </div><!-- Rewards View -->
  <div id="view-rewards" class="view px-5 pb-24 fade-in">
   <div class="card p-5 mb-4 text-center">
    <p data-template-id="rewards-title" class="canva-text font-semibold mb-1" style="color:var(--sage-dark);"></p>
    <p id="total-points" class="text-3xl font-bold" style="color:var(--sage);">0</p>
    <p data-template-id="rewards-sub" class="canva-text text-xs mt-1" style="color:var(--warm-gray);"></p>
   </div>
   <div id="badges-grid" class="grid grid-cols-2 gap-3">
    <div data-template-id="badge-first" class="canva-card card p-4 text-center opacity-40">
     <p class="text-2xl mb-1">⭐</p>
     <p data-template-id="badge-first-text" class="canva-text text-xs font-medium" style="color:var(--sage-dark);"></p>
    </div>
    <div data-template-id="badge-five" class="canva-card card p-4 text-center opacity-40">
     <p class="text-2xl mb-1">🌟</p>
     <p data-template-id="badge-five-text" class="canva-text text-xs font-medium" style="color:var(--sage-dark);"></p>
    </div>
    <div data-template-id="badge-streak" class="canva-card card p-4 text-center opacity-40">
     <p class="text-2xl mb-1">🔥</p>
     <p data-template-id="badge-streak-text" class="canva-text text-xs font-medium" style="color:var(--sage-dark);"></p>
    </div>
    <div data-template-id="badge-started" class="canva-card card p-4 text-center opacity-40">
     <p class="text-2xl mb-1">🌱</p>
     <p data-template-id="badge-started-text" class="canva-text text-xs font-medium" style="color:var(--sage-dark);"></p>
    </div>
   </div>
  </div><!-- Overwhelm Overlay -->
  <div id="overwhelm-overlay" class="fixed inset-0 overwhelm-overlay z-50 flex flex-col items-center justify-center p-8 hidden"><button id="close-overwhelm" class="absolute top-5 right-5 p-2" aria-label="Close overwhelm mode" style="color:var(--warm-gray);"> <i data-lucide="x" style="width:24px;height:24px;"></i> </button>
   <div class="text-center max-w-sm">
    <p class="text-4xl mb-4 pulse-gentle">🍃</p>
    <p data-template-id="overwhelm-title" class="canva-text text-xl font-semibold mb-2" style="color:var(--sage-dark);"></p>
    <p data-template-id="overwhelm-message" class="canva-text text-sm mb-6" style="color:var(--warm-gray);"></p>
    <div class="card p-5 mb-6">
     <p class="text-xs mb-1" style="color:var(--warm-gray);">Your one tiny step:</p>
     <p id="overwhelm-task" class="font-semibold" style="color:var(--sage-dark);">Take a deep breath</p>
    </div><button id="overwhelm-done-btn" class="btn-primary rounded-xl px-8 py-3 font-medium">Done ✓</button>
    <div class="mt-6">
     <p class="text-xs mb-2" style="color:var(--warm-gray);">Focus timer</p>
     <p id="overwhelm-timer" class="text-2xl font-bold" style="color:var(--sage-dark);">5:00</p><button id="timer-toggle" class="mt-2 text-sm font-medium" style="color:var(--sage);">Start</button>
    </div>
   </div>
  </div><!-- Too Big Modal -->
  <div id="toobig-modal" class="fixed inset-0 bg-black/30 z-50 flex items-end justify-center hidden">
   <div class="bg-white rounded-t-2xl w-full max-w-lg p-6 fade-in">
    <p data-template-id="toobig-prompt" class="canva-text font-semibold mb-3" style="color:var(--sage-dark);"></p><label for="smaller-step-input" class="sr-only">Smallest possible action</label> <input id="smaller-step-input" type="text" class="w-full rounded-xl border px-4 py-3 text-sm mb-3" style="border-color:var(--warm-gray-light);" placeholder="e.g. Open the document">
    <div class="flex gap-2"><button id="toobig-save" class="btn-primary rounded-xl px-6 py-3 flex-1 font-medium">Add Step</button> <button id="toobig-cancel" class="btn-secondary rounded-xl px-6 py-3 font-medium">Cancel</button>
    </div>
   </div>
  </div><!-- Bottom Navigation -->
  <nav class="fixed bottom-0 left-0 right-0 bg-white border-t flex justify-around py-2 max-w-lg mx-auto" style="border-color:var(--warm-gray-light);"><button class="nav-tab flex flex-col items-center py-1 px-3 tab-active" data-view="dashboard" aria-label="Dashboard"> <i data-lucide="layout-dashboard" style="width:20px;height:20px;"></i> <span class="text-[10px] mt-0.5">Home</span> </button> <button class="nav-tab flex flex-col items-center py-1 px-3" data-view="tasks" style="color:var(--warm-gray);" aria-label="Tasks"> <i data-lucide="list" style="width:20px;height:20px;"></i> <span class="text-[10px] mt-0.5">Tasks</span> </button> <button class="nav-tab flex flex-col items-center py-1 px-3" data-view="focus" style="color:var(--warm-gray);" aria-label="Focus"> <i data-lucide="target" style="width:20px;height:20px;"></i> <span class="text-[10px] mt-0.5">Focus</span> </button> <button class="nav-tab flex flex-col items-center py-1 px-3" data-view="rewards" style="color:var(--warm-gray);" aria-label="Rewards"> <i data-lucide="star" style="width:20px;height:20px;"></i> <span class="text-[10px] mt-0.5">Rewards</span> </button>
  </nav>
  <script>
        let allTasks = [];
        let currentEnergy = 'medium';
        let calmMode = false;
        let focusIndex = 0;
        let timerInterval = null;
        let timerSeconds = 300;
        let timerRunning = false;

        const encouragements = [
            "You've got this.", "One step at a time.", "Progress counts.",
            "You showed up today.", "Small steps matter.", "You're doing great.",
            "Ready when you are.", "Let's focus on the next step."
        ];

        // Navigation
        document.querySelectorAll('.nav-tab').forEach(tab => {
            tab.addEventListener('click', () => {
                document.querySelectorAll('.nav-tab').forEach(t => { t.classList.remove('tab-active'); t.style.color = 'var(--warm-gray)'; });
                tab.classList.add('tab-active'); tab.style.color = '';
                document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
                document.getElementById('view-' + tab.dataset.view).classList.add('active');
                if (tab.dataset.view === 'focus') updateFocusView();
            });
        });

        // Energy selector
        document.querySelectorAll('.energy-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.energy-btn').forEach(b => { b.style.transform = ''; b.style.boxShadow = ''; });
                btn.style.transform = 'scale(1.08)';
                btn.style.boxShadow = '0 0 0 2px var(--sage)';
                currentEnergy = btn.dataset.energy;
                updateFocusView();
            });
        });

        // Calm mode
        document.getElementById('calm-toggle').addEventListener('click', () => {
            calmMode = !calmMode;
            document.getElementById('calm-toggle').style.color = calmMode ? 'var(--sage)' : 'var(--warm-gray)';
            updateDashboard();
        });

        // Add task
        document.getElementById('add-task-btn').addEventListener('click', addTask);
        document.getElementById('brain-dump-input').addEventListener('keydown', e => { if (e.key === 'Enter') { e.preventDefault(); addTask(); } });

        async function addTask() {
            const input = document.getElementById('brain-dump-input');
            const title = input.value.trim();
            if (!title) return;
            if (allTasks.length >= 999) { showToast("Maximum tasks reached. Complete some first!"); return; }
            input.disabled = true;
            const result = await window.dataSdk.create({
                title, parent_id: '', status: 'pending', energy_level: currentEnergy,
                order_index: allTasks.length, is_subtask: false,
                created_at: new Date().toISOString(), completed_at: '', points_earned: 0, scheduled_date: ''
            });
            input.disabled = false;
            if (result.isOk) { input.value = ''; } else { showToast("Couldn't add task. Try again."); }
        }

        // Focus view
        function getFilteredTasks() {
            return allTasks.filter(t => t.status === 'pending' && !t.is_subtask);
        }

        function updateFocusView() {
            const tasks = getFilteredTasks();
            const el = document.getElementById('focus-task-text');
            if (tasks.length === 0) { el.textContent = 'All clear! Add tasks to get started.'; return; }
            if (focusIndex >= tasks.length) focusIndex = 0;
            el.textContent = tasks[focusIndex].title;
            document.getElementById('focus-encouragement').textContent = encouragements[Math.floor(Math.random() * encouragements.length)];
        }

        document.getElementById('focus-done-btn').addEventListener('click', async () => {
            const tasks = getFilteredTasks();
            if (!tasks.length) return;
            const task = tasks[focusIndex];
            const btn = document.getElementById('focus-done-btn');
            btn.disabled = true;
            const result = await window.dataSdk.update({ ...task, status: 'completed', completed_at: new Date().toISOString(), points_earned: 10 });
            btn.disabled = false;
            if (!result.isOk) showToast("Error completing task.");
        });

        document.getElementById('focus-skip-btn').addEventListener('click', () => {
            focusIndex++;
            updateFocusView();
        });

        document.getElementById('focus-toobig-btn').addEventListener('click', () => {
            document.getElementById('toobig-modal').classList.remove('hidden');
        });

        document.getElementById('toobig-cancel').addEventListener('click', () => {
            document.getElementById('toobig-modal').classList.add('hidden');
        });

        document.getElementById('toobig-save').addEventListener('click', async () => {
            const input = document.getElementById('smaller-step-input');
            const title = input.value.trim();
            if (!title) return;
            const tasks = getFilteredTasks();
            const parentTask = tasks[focusIndex];
            const btn = document.getElementById('toobig-save');
            btn.disabled = true;
            const result = await window.dataSdk.create({
                title, parent_id: parentTask ? parentTask.__backendId : '', status: 'pending',
                energy_level: 'very_low', order_index: 0, is_subtask: true,
                created_at: new Date().toISOString(), completed_at: '', points_earned: 0, scheduled_date: ''
            });
            btn.disabled = false;
            if (result.isOk) { input.value = ''; document.getElementById('toobig-modal').classList.add('hidden'); }
        });

        // Overwhelm mode
        document.getElementById('overwhelm-btn').addEventListener('click', () => {
            document.getElementById('overwhelm-overlay').classList.remove('hidden');
            const tasks = getFilteredTasks();
            document.getElementById('overwhelm-task').textContent = tasks.length ? tasks[0].title : 'Take a deep breath';
        });
        document.getElementById('close-overwhelm').addEventListener('click', () => {
            document.getElementById('overwhelm-overlay').classList.add('hidden');
            stopTimer();
        });
        document.getElementById('overwhelm-done-btn').addEventListener('click', async () => {
            const tasks = getFilteredTasks();
            if (tasks.length) {
                await window.dataSdk.update({ ...tasks[0], status: 'completed', completed_at: new Date().toISOString(), points_earned: 5 });
            }
            document.getElementById('overwhelm-overlay').classList.add('hidden');
            stopTimer();
        });

        // Timer
        document.getElementById('timer-toggle').addEventListener('click', () => {
            if (timerRunning) stopTimer(); else startTimer();
        });
        function startTimer() {
            timerRunning = true;
            document.getElementById('timer-toggle').textContent = 'Pause';
            timerInterval = setInterval(() => {
                timerSeconds--;
                if (timerSeconds <= 0) { stopTimer(); timerSeconds = 300; }
                updateTimerDisplay();
            }, 1000);
        }
        function stopTimer() {
            timerRunning = false;
            clearInterval(timerInterval);
            document.getElementById('timer-toggle').textContent = 'Start';
        }
        function updateTimerDisplay() {
            const m = Math.floor(timerSeconds / 60);
            const s = timerSeconds % 60;
            document.getElementById('overwhelm-timer').textContent = `${m}:${s.toString().padStart(2, '0')}`;
        }

        // Dashboard update
        function updateDashboard() {
            const completed = allTasks.filter(t => t.status === 'completed');
            const today = new Date().toISOString().split('T')[0];
            const todayDone = completed.filter(t => t.completed_at && t.completed_at.startsWith(today));
            document.getElementById('tasks-done-count').textContent = todayDone.length;
            const totalPoints = completed.reduce((s, t) => s + (t.points_earned || 0), 0);
            document.getElementById('points-count').textContent = totalPoints;
            document.getElementById('total-points').textContent = totalPoints;

            // Streak (simplified: consecutive days with completions)
            const streakEl = document.getElementById('streak-count');
            if (calmMode) { streakEl.textContent = '—'; } else { streakEl.textContent = todayDone.length > 0 ? '1' : '0'; }

            // Badges
            document.querySelector('[data-template-id="badge-first"]').style.opacity = completed.length >= 1 ? '1' : '0.4';
            document.querySelector('[data-template-id="badge-five"]').style.opacity = completed.length >= 5 ? '1' : '0.4';
            document.querySelector('[data-template-id="badge-streak"]').style.opacity = todayDone.length >= 3 ? '1' : '0.4';
            document.querySelector('[data-template-id="badge-started"]').style.opacity = allTasks.length >= 1 ? '1' : '0.4';
        }

        // Task list rendering
        function renderTaskList() {
            const container = document.getElementById('task-list');
            const pending = allTasks.filter(t => t.status === 'pending');
            const emptyMsg = document.getElementById('empty-tasks');
            emptyMsg.style.display = pending.length === 0 ? 'block' : 'none';

            const existingEls = new Map([...container.children].map(el => [el.dataset.taskId, el]));
            const fragment = document.createDocumentFragment();

            pending.forEach(task => {
                let el = existingEls.get(task.__backendId);
                if (el) {
                    el.querySelector('.task-title').textContent = task.title;
                    existingEls.delete(task.__backendId);
                } else {
                    el = document.createElement('div');
                    el.dataset.taskId = task.__backendId;
                    el.className = 'card p-3 flex items-center gap-3';
                    el.innerHTML = `
                        <button class="complete-btn w-6 h-6 rounded-full border-2 flex-shrink-0 flex items-center justify-center" style="border-color:var(--sage);" aria-label="Complete task"></button>
                        <span class="task-title flex-1 text-sm" style="color:var(--warm-gray);">${task.title}</span>
                        <button class="delete-btn p-1" style="color:var(--warm-gray);" aria-label="Delete task"><i data-lucide="x" style="width:14px;height:14px;"></i></button>
                    `;
                    el.querySelector('.complete-btn').addEventListener('click', async () => {
                        await window.dataSdk.update({ ...task, status: 'completed', completed_at: new Date().toISOString(), points_earned: 10 });
                    });
                    el.querySelector('.delete-btn').addEventListener('click', async () => {
                        await window.dataSdk.delete(task);
                    });
                    fragment.appendChild(el);
                }
            });

            existingEls.forEach(el => el.remove());
            if (fragment.children.length) container.appendChild(fragment);
            lucide.createIcons();
        }

        // Toast
        function showToast(msg) {
            let toast = document.getElementById('toast');
            if (!toast) { toast = document.createElement('div'); toast.id = 'toast'; toast.className = 'fixed top-4 left-1/2 -translate-x-1/2 px-4 py-2 rounded-xl text-sm font-medium z-50 transition-opacity'; toast.style.cssText = 'background:var(--sage-dark);color:white;'; document.body.appendChild(toast); }
            toast.textContent = msg; toast.style.opacity = '1';
            setTimeout(() => { toast.style.opacity = '0'; }, 2500);
        }

        // Data SDK init
        const dataHandler = {
            onDataChanged(data) {
                allTasks = data;
                renderTaskList();
                updateDashboard();
                updateFocusView();
            }
        };

        (async () => {
            const result = await window.dataSdk.init(dataHandler);
            if (!result.isOk) showToast("Could not load data.");
            lucide.createIcons();
        })();
    </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'a0ed6ba8653a3501',t:'MTc4MTk4NjI2NC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
