<script lang="ts">
  import { tweened } from 'svelte/motion';
  import { cubicInOut } from 'svelte/easing';
  import { fly, fade } from 'svelte/transition';

  // --- TOPOLOGY ---
  const nodes = [
    { id: 'Subway', label: 'Atlantic Av', type: 'station', x: 280, y: 170, val: 50 },
    { id: '181', label: 'Park Slope',     type: 'zone',    x: 410, y: 230, val: 20 },
    { id: '25',  label: 'Boerum Hill',    type: 'zone',    x: 150, y: 240, val: 25 },
    { id: '97',  label: 'Ft Greene',      type: 'zone',    x: 240, y: 80,  val: 15 },
    { id: '189', label: 'Prospect Hts',   type: 'zone',    x: 480, y: 100, val: 10 },
  ];

  const links = [
    { source: 'Subway', target: '181', type: 'station' },
    { source: '25', target: '181', type: 'zone' },
    { source: '25', target: '97',  type: 'zone' },
    { source: '181', target: '97',  type: 'zone' },
    { source: '181', target: '189', type: 'zone' },
    { source: '97', target: '189', type: 'zone' },
  ];

  // --- STATE ---
  let currentValues = nodes.map(n => n.val);
  const progress = tweened(0, { duration: 2000, easing: cubicInOut });
  
  let isRunning = false;
  let statusText = "Ready to simulate";
  let epoch = 0;

  let activePhase: 'idle' | 'input' | 'message' | 'aggregate' = 'idle';
  let floatingTexts: Array<{ id: number, x: number, y: number, val: number, color: string }> = [];
  let floatIdCounter = 0;

  function addFloatingText(nodeIdx: number, amount: number, color: string) {
    const n = nodes[nodeIdx];
    const id = floatIdCounter++;
    floatingTexts = [...floatingTexts, { id, x: n.x, y: n.y - 20, val: amount, color }];
    
    setTimeout(() => {
      floatingTexts = floatingTexts.filter(ft => ft.id !== id);
    }, 2000);
  }

  // --- SIMULATION LOGIC ---
  async function runSimulation() {
    if (isRunning) return;
    isRunning = true;
    epoch = 0;
    
    currentValues = nodes.map(n => n.val);
    activePhase = 'idle';

    for (let i = 1; i <= 3; i++) {
      epoch = i;
      
      // PHASE 1: INPUT
      statusText = `Hour ${i}: New Traffic Inflow...`;
      activePhase = 'input';
      
      const inputUpdates = currentValues.map(v => Math.floor(Math.random() * 10) + 5);
      inputUpdates.forEach((add, idx) => addFloatingText(idx, add, '#F59E0B'));
      currentValues = currentValues.map((v, idx) => v + inputUpdates[idx]);
      
      await new Promise(r => setTimeout(r, 2000));

      // PHASE 2: MESSAGE PASSING
      statusText = `Hour ${i}: Message Passing...`;
      activePhase = 'message';
      await progress.set(0, { duration: 0 });
      await progress.set(1);
      
      // PHASE 3: AGGREGATION
      statusText = `Hour ${i}: Aggregating Neighbors...`;
      activePhase = 'aggregate';
      
      const nextValues = currentValues.map((val, idx) => {
        const nodeId = nodes[idx].id;
        let incoming = 0;
        links.forEach(l => {
          const isTarget = l.target === nodeId;
          const isSource = l.source === nodeId && l.type === 'zone';
          if (isTarget || isSource) {
            const neighborId = isTarget ? l.source : l.target;
            const neighborIdx = nodes.findIndex(n => n.id === neighborId);
            if (neighborIdx !== -1) incoming += currentValues[neighborIdx] * 0.2; 
          }
        });
        return Math.round(val + incoming);
      });

      nextValues.forEach((newVal, idx) => {
        const diff = newVal - currentValues[idx];
        if (diff > 0) addFloatingText(idx, diff, '#10B981');
      });

      currentValues = nextValues;
      
      await new Promise(r => setTimeout(r, 2500));
    }

    statusText = "Simulation Complete";
    activePhase = 'idle';
    isRunning = false;
  }

  // --- PARTICLE CALCULATION ---
  $: particles = getParticles($progress);

  function getParticles(t: number) {
    if (t <= 0 || t >= 1) return [];
    const activeParticles: any[] = [];
    links.forEach(l => {
      const src = nodes.find(n => n.id === l.source)!;
      const tgt = nodes.find(n => n.id === l.target)!;
      const curX = src.x + (tgt.x - src.x) * t;
      const curY = src.y + (tgt.y - src.y) * t;
      activeParticles.push({ x: curX, y: curY, color: l.type === 'station' ? '#F59E0B' : '#3B82F6' });

      if (l.type === 'zone') {
        const revX = tgt.x + (src.x - tgt.x) * t;
        const revY = tgt.y + (src.y - tgt.y) * t;
        activeParticles.push({ x: revX, y: revY, color: '#3B82F6' });
      }
    });
    return activeParticles;
  }
</script>

<div class="my-16 flex flex-col items-center not-prose w-full max-w-175 mx-auto">
  
  <div class="w-full flex flex-wrap gap-2 justify-between items-center mb-2 px-1">
    <div class="px-3 py-1.5 text-xs font-mono">
      <span class="text-subtext-light dark:text-subtext-dark uppercase tracking-wider mr-2">Status:</span>
      <span class="font-bold text-blue-600 dark:text-blue-400 sm:min-w-45 inline-block">{statusText}</span>
    </div>

    <button 
      class="text-xs font-mono font-bold uppercase tracking-wider px-4 py-2 rounded border border-gray-200 hover:border-blue-400 hover:text-blue-600 transition-colors text-gray-500 bg-white shadow-sm dark:bg-white/5"
      on:click={runSimulation}
      disabled={isRunning}
    >
      {#if isRunning}
        ... Simulating ...
      {:else if epoch > 0}
        ↺ Restart
      {:else}
        ▶ Run Simulation
      {/if}
    </button>
  </div>

  <div class="relative w-full aspect-video">
    
    <svg viewBox="0 0 600 350" class="w-full h-full overflow-visible">
      <defs>
        <marker id="arrow" viewBox="0 0 10 10" refX="24" refY="5" markerWidth="6" markerHeight="6" orient="auto">
          <path d="M 0 0 L 10 5 L 0 10 z" fill="#cbd5e1" />
        </marker>
      </defs>

      {#each links as l}
        {@const s = nodes.find(n => n.id === l.source)}
        {@const t = nodes.find(n => n.id === l.target)}
        {#if s && t}
          <line 
            x1={s.x} y1={s.y} x2={t.x} y2={t.y} 
            stroke={l.type === 'station' ? '#F59E0B' : '#cbd5e1'} 
            stroke-width={l.type === 'station' ? 2 : 1.5}
            stroke-dasharray={l.type === 'station' ? '4 4' : '0'}
            opacity={l.type === 'station' ? 0.8 : 0.4}
          />
        {/if}
      {/each}

      {#each particles as p}
        <circle cx={p.x} cy={p.y} r="5" fill={p.color} class="shadow-sm" />
      {/each}

      {#each nodes as n, i}
        <g transform="translate({n.x},{n.y})" class="transition-transform duration-300">
          
          <circle 
            r={n.type === 'station' ? 26 : 22} 
            fill="none" 
            stroke={activePhase === 'input' ? '#F59E0B' : activePhase === 'aggregate' ? '#10B981' : 'transparent'}
            stroke-width="3"
            opacity={activePhase === 'idle' || activePhase === 'message' ? 0 : 1}
            class="transition-all duration-300"
          />

          <circle 
            r={n.type === 'station' ? 22 : 18} 
            fill="white" 
            stroke={n.type === 'station' ? '#F59E0B' : '#3B82F6'}
            stroke-width="2"
            class="shadow-sm dark:fill-gray-900"
          />

          <text 
            text-anchor="middle" dy="5" 
            font-family="monospace" font-size="12" font-weight="bold" 
            fill="#1e293b"
            class="transition-colors duration-200 dark:fill-gray-100"
          >
            {currentValues[i]}
          </text>

          <text 
            text-anchor="middle" dy={n.type === 'station' ? 40 : 35} 
            class="text-[10px] font-sans font-medium fill-gray-400 uppercase tracking-widest pointer-events-none"
          >
            {n.label}
          </text>
        </g>
      {/each}
    </svg>

    <div class="absolute inset-0 pointer-events-none overflow-hidden">
      {#each floatingTexts as ft (ft.id)}
        <div 
          class="absolute font-mono font-bold text-sm z-10"
          style="left: {ft.x}px; top: {ft.y}px; color: {ft.color};"
          in:fly={{ y: 10, duration: 200 }} 
          out:fade={{ duration: 500 }}
        >
          <div class="animate-float-up">+{ft.val}</div>
        </div>
      {/each}
    </div>

  </div>
</div>

<style>
  .animate-float-up {
    animation: floatUp 2s ease-out forwards;
  }
  @keyframes floatUp {
    0% { transform: translateY(0); opacity: 1; }
    100% { transform: translateY(-40px); opacity: 0; }
  }
</style>