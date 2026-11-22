<script lang="ts">
  import * as d3 from 'd3';
  import { onMount } from 'svelte';
  
  export let trafficData: any;

  // Configuration
  const width = 800;
  const height = 300;
  const margin = { top: 20, right: 30, bottom: 40, left: 50 };
  
  // Interaction State
  let hoveredHour: number | null = null;
  let mounted = false;
  let activeChart: 'zone' | 'total' | 'subway' = 'zone'; // Added subway option

  // Data Prep
  const hours: number[] = Array.from({ length: 24 }, (_, i) => i);

  // --- Prepare data arrays directly in reactive statements ---
  $: gameTotalData = trafficData?.game_day 
    ? hours.map(h => {
        const record = trafficData.game_day[String(h)];
        const value = record?.taxi_trips ?? 0;
        return { hour: h, value };
      })
    : hours.map(h => ({ hour: h, value: 0 }));

  $: baseTotalData = trafficData?.non_game_day
    ? hours.map(h => {
        const record = trafficData.non_game_day[String(h)];
        const value = record?.taxi_trips ?? 0;
        return { hour: h, value };
      })
    : hours.map(h => ({ hour: h, value: 0 }));

  $: gameZoneData = trafficData?.game_day
    ? hours.map(h => {
        const record = trafficData.game_day[String(h)];
        const value = record?.taxi_by_zone?.zone_181 ?? 0;
        return { hour: h, value };
      })
    : hours.map(h => ({ hour: h, value: 0 }));

  $: baseZoneData = trafficData?.non_game_day
    ? hours.map(h => {
        const record = trafficData.non_game_day[String(h)];
        const value = record?.taxi_by_zone?.zone_181 ?? 0;
        return { hour: h, value };
      })
    : hours.map(h => ({ hour: h, value: 0 }));

  // Subway data arrays
  $: gameSubwayData = trafficData?.game_day
    ? hours.map(h => {
        const record = trafficData.game_day[String(h)];
        const value = record?.subway_ridership ?? 0;
        return { hour: h, value };
      })
    : hours.map(h => ({ hour: h, value: 0 }));

  $: baseSubwayData = trafficData?.non_game_day
    ? hours.map(h => {
        const record = trafficData.non_game_day[String(h)];
        const value = record?.subway_ridership ?? 0;
        return { hour: h, value };
      })
    : hours.map(h => ({ hour: h, value: 0 }));

  // --- SCALES ---
  $: allTotalValues = [...gameTotalData, ...baseTotalData].map(d => d.value);
  $: allZoneValues = [...gameZoneData, ...baseZoneData].map(d => d.value);
  $: allSubwayValues = [...gameSubwayData, ...baseSubwayData].map(d => d.value);
  
  $: maxTotal = Math.max(...allTotalValues, 100);
  $: maxZone = Math.max(...allZoneValues, 100);
  $: maxSubway = Math.max(...allSubwayValues, 100);

  $: xScale = d3.scaleLinear().domain([0, 23]).range([margin.left, width - margin.right]);
  $: yScaleTotal = d3.scaleLinear().domain([0, maxTotal]).nice().range([height - margin.bottom, margin.top]);
  $: yScaleZone = d3.scaleLinear().domain([0, maxZone]).nice().range([height - margin.bottom, margin.top]);
  $: yScaleSubway = d3.scaleLinear().domain([0, maxSubway]).nice().range([height - margin.bottom, margin.top]);

  // --- PATH GENERATORS ---
  $: pathTotalGame = 'M ' + gameTotalData.map(d => `${xScale(d.hour)},${yScaleTotal(d.value)}`).join(' L ');
  $: pathTotalBase = 'M ' + baseTotalData.map(d => `${xScale(d.hour)},${yScaleTotal(d.value)}`).join(' L ');
  $: pathZoneGame = 'M ' + gameZoneData.map(d => `${xScale(d.hour)},${yScaleZone(d.value)}`).join(' L ');
  $: pathZoneBase = 'M ' + baseZoneData.map(d => `${xScale(d.hour)},${yScaleZone(d.value)}`).join(' L ');
  $: pathSubwayGame = 'M ' + gameSubwayData.map(d => `${xScale(d.hour)},${yScaleSubway(d.value)}`).join(' L ');
  $: pathSubwayBase = 'M ' + baseSubwayData.map(d => `${xScale(d.hour)},${yScaleSubway(d.value)}`).join(' L ');

  // --- Helper for tooltip values ---
  function getGameTotal(hour: number): number {
    return trafficData?.game_day?.[String(hour)]?.taxi_trips ?? 0;
  }
  
  function getBaseTotal(hour: number): number {
    return trafficData?.non_game_day?.[String(hour)]?.taxi_trips ?? 0;
  }
  
  function getGameZone(hour: number): number {
    return trafficData?.game_day?.[String(hour)]?.taxi_by_zone?.zone_181 ?? 0;
  }
  
  function getBaseZone(hour: number): number {
    return trafficData?.non_game_day?.[String(hour)]?.taxi_by_zone?.zone_181 ?? 0;
  }

  function getGameSubway(hour: number): number {
    return trafficData?.game_day?.[String(hour)]?.subway_ridership ?? 0;
  }
  
  function getBaseSubway(hour: number): number {
    return trafficData?.non_game_day?.[String(hour)]?.subway_ridership ?? 0;
  }

  // --- INTERACTION HANDLERS ---
  function handleMouseMove(event: MouseEvent) {
    const rect = (event.currentTarget as HTMLElement).getBoundingClientRect();
    const svgWidth = rect.width;
    const x = (event.clientX - rect.left) * (width / svgWidth);
    const h = Math.round(xScale.invert(x));
    if (h >= 0 && h <= 23) {
      hoveredHour = h;
    }
  }

  function handleMouseLeave() {
    hoveredHour = null;
  }
  
  function formatHour(h: number) {
    if (h === 0) return '12 AM';
    if (h === 12) return '12 PM';
    return h > 12 ? `${h - 12} PM` : `${h} AM`;
  }

  // Helper to calculate tooltip left position as percentage with clamping
  function getTooltipStyle(hour: number): string {
    const xPos = xScale(hour);
    const tooltipWidth = 160; // approximate tooltip width in pixels
    
    // Convert xPos to percentage of SVG width
    const xPercent = (xPos / width) * 100;
    
    // If in the right third of the chart, position tooltip to the left of the cursor
    if (xPercent > 65) {
      // Position tooltip to the left, using right positioning instead
      const rightPercent = 100 - xPercent;
      return `right: ${rightPercent}%; transform: translateX(20px);`;
    }
    // Otherwise position to the right of cursor
    return `left: ${xPercent}%; transform: translateX(10px);`;
  }

  onMount(() => { mounted = true; });
</script>

<div class="my-12 not-prose">
  <!-- Card Stack Container -->
  <div class="relative">
    
    <!-- Tab Buttons -->
    <div class="flex gap-2 mb-4 flex-wrap">
      <button
        class="px-4 py-2 text-sm font-medium rounded-lg transition-all
          {activeChart === 'zone' 
            ? 'bg-orange-100 text-orange-700 dark:bg-orange-900/30 dark:text-orange-300 shadow-sm' 
            : 'bg-gray-100 dark:bg-gray-800 text-subtext-light dark:text-subtext-dark hover:bg-gray-200 dark:hover:bg-gray-700'}"
        on:click={() => activeChart = 'zone'}
      >
        Park Slope (Zone 181)
      </button>
      <button
        class="px-4 py-2 text-sm font-medium rounded-lg transition-all
          {activeChart === 'total' 
            ? 'bg-blue-100 text-blue-700 dark:bg-blue-900/30 dark:text-blue-300 shadow-sm' 
            : 'bg-gray-100 dark:bg-gray-800 text-subtext-light dark:text-subtext-dark hover:bg-gray-200 dark:hover:bg-gray-700'}"
        on:click={() => activeChart = 'total'}
      >
        All Zones (Aggregated)
      </button>
      <button
        class="px-4 py-2 text-sm font-medium rounded-lg transition-all
          {activeChart === 'subway' 
            ? 'bg-emerald-100 text-emerald-700 dark:bg-emerald-900/30 dark:text-emerald-300 shadow-sm' 
            : 'bg-gray-100 dark:bg-gray-800 text-subtext-light dark:text-subtext-dark hover:bg-gray-200 dark:hover:bg-gray-700'}"
        on:click={() => activeChart = 'subway'}
      >
        Subway Ridership
      </button>
    </div>

    <!-- Stacked Cards -->
    <div class="relative h-105">
      
      <!-- Total Chart Card -->
      <div 
        class="absolute inset-0 transition-all duration-300 ease-out origin-top
          {activeChart === 'total' 
            ? 'z-20 translate-y-0 scale-100 opacity-100' 
            : 'z-10 translate-y-3 scale-[0.97] opacity-0 pointer-events-none'}"
      >
        <div class="bg-paper border border-border-light dark:border-border-dark rounded-xl overflow-hidden shadow-lg h-full flex flex-col">
          <div class="p-4 border-b border-border-light/50 dark:border-border-dark/50">
            <h3 class="font-display text-xl font-medium">Aggregated Traffic Inflow</h3>
            <p class="text-sm text-subtext-light dark:text-subtext-dark">Game nights push evening taxi demand 15-20% above baseline, with the surge starting around 6 PM.</p>
          </div>
          
          <div 
            class="relative flex-1 p-4 cursor-crosshair"
            on:mousemove={handleMouseMove}
            on:mouseleave={handleMouseLeave}
            role="application"
          >
            <svg viewBox="0 0 {width} {height}" class="w-full h-full block pointer-events-none">
              
              <g>
                {#each yScaleTotal.ticks(5) as tick}
                  <line x1={margin.left} x2={width - margin.right} y1={yScaleTotal(tick)} y2={yScaleTotal(tick)} stroke="currentColor" class="opacity-10 dark:opacity-20" />
                  <text x={margin.left - 10} y={yScaleTotal(tick)} dy="0.3em" text-anchor="end" class="text-[10px] font-mono fill-subtext-light dark:fill-subtext-dark">{tick}</text>
                {/each}
              </g>

              <g>
                {#each [0, 6, 12, 18, 23] as hour}
                  <text x={xScale(hour)} y={height - 10} text-anchor="middle" class="text-[10px] font-mono fill-subtext-light dark:fill-subtext-dark">
                    {formatHour(hour)}
                  </text>
                {/each}
              </g>

              <rect x={xScale(18)} width={xScale(22) - xScale(18)} y={margin.top} height={height - margin.bottom - margin.top} fill="blue" opacity="0.03" />
              <text x={xScale(20)} y={margin.top + 20} text-anchor="middle" class="text-[10px] font-bold fill-blue-700 dark:fill-blue-300 uppercase tracking-widest">Game Window</text>

              {#if pathTotalBase}
                <path d={pathTotalBase} fill="none" stroke="#a3a3a3" stroke-width="2" stroke-dasharray="4 4" />
              {/if}
              {#if pathTotalGame}
                <path d={pathTotalGame} fill="none" stroke="#2563eb" stroke-width="3" />
              {/if}

              {#if hoveredHour !== null && activeChart === 'total'}
                {@const gameVal = getGameTotal(hoveredHour)}
                {@const baseVal = getBaseTotal(hoveredHour)}
                
                <line 
                  x1={xScale(hoveredHour)} x2={xScale(hoveredHour)} 
                  y1={margin.top} y2={height - margin.bottom} 
                  stroke="#1a1a1a" stroke-width="1" stroke-dasharray="2 2"
                />

                <circle cx={xScale(hoveredHour)} cy={yScaleTotal(baseVal)} r="4" fill="white" stroke="#a3a3a3" stroke-width="2" />
                <circle cx={xScale(hoveredHour)} cy={yScaleTotal(gameVal)} r="4" fill="white" stroke="#2563eb" stroke-width="2" />
              {/if}
            </svg>

            {#if hoveredHour !== null && activeChart === 'total'}
              {@const gameVal = getGameTotal(hoveredHour)}
              {@const baseVal = getBaseTotal(hoveredHour)}
              
              <div 
                class="absolute z-10 bg-white/95 dark:bg-black/90 backdrop-blur border border-black/10 dark:border-white/10 p-3 rounded shadow-lg text-xs font-mono pointer-events-none w-40"
                style="top: 20px; {getTooltipStyle(hoveredHour)}"
              >
                <div class="font-bold mb-2 border-b border-gray-200 dark:border-gray-700 pb-1">{formatHour(hoveredHour)}</div>
                <div class="grid grid-cols-2 gap-x-4 gap-y-1">
                  <span class="text-blue-600 font-bold">Game Day:</span>
                  <span class="text-right">{gameVal}</span>
                  
                  <span class="text-subtext-light dark:text-subtext-dark">Baseline:</span>
                  <span class="text-right text-subtext-light dark:text-subtext-dark">{baseVal}</span>
                  
                  <span class="col-span-2 border-t border-gray-100 dark:border-gray-800 mt-1 pt-1 flex justify-between">
                    <span>Diff:</span>
                    <span class={gameVal > baseVal ? 'text-emerald-500' : 'text-red-500'}>
                      {gameVal > baseVal ? '+' : ''}{gameVal - baseVal}
                    </span>
                  </span>
                </div>
              </div>
            {/if}
          </div>

          <!-- Legend -->
          <div class="flex justify-center gap-6 p-3 border-t border-border-light/50 dark:border-border-dark/50 text-xs font-mono">
            <div class="flex items-center gap-2">
              <div class="w-4 h-0.5 bg-gray-400 border-t-2 border-dashed border-gray-400"></div>
              <span class="text-subtext-light dark:text-subtext-dark">Baseline</span>
            </div>
            <div class="flex items-center gap-2">
              <div class="w-4 h-1 bg-blue-600 rounded-full"></div>
              <span class="text-ink font-bold">Game Day</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Zone Chart Card -->
      <div 
        class="absolute inset-0 transition-all duration-300 ease-out origin-top
          {activeChart === 'zone' 
            ? 'z-20 translate-y-0 scale-100 opacity-100' 
            : 'z-10 translate-y-3 scale-[0.97] opacity-0 pointer-events-none'}"
      >
        <div class="bg-paper border border-border-light dark:border-border-dark rounded-xl overflow-hidden shadow-lg h-full flex flex-col">
          <div class="p-4 border-b border-border-light/50 dark:border-border-dark/50">
            <h3 class="font-display text-xl font-medium">Localized Anomaly: Park Slope (Zone 181)</h3>
            <p class="text-sm text-subtext-light dark:text-subtext-dark">Zone 181 shows a disproportionate spike compared to the city-wide average.</p>
          </div>
          
          <div 
            class="relative flex-1 p-4 cursor-crosshair"
            on:mousemove={handleMouseMove}
            on:mouseleave={handleMouseLeave}
            role="application"
          >
            <svg viewBox="0 0 {width} {height}" class="w-full h-full block pointer-events-none">
              
              <g>
                {#each yScaleZone.ticks(5) as tick}
                  <line x1={margin.left} x2={width - margin.right} y1={yScaleZone(tick)} y2={yScaleZone(tick)} stroke="currentColor" class="opacity-10 dark:opacity-20" />
                  <text x={margin.left - 10} y={yScaleZone(tick)} dy="0.3em" text-anchor="end" class="text-[10px] font-mono fill-subtext-light dark:fill-subtext-dark">{tick}</text>
                {/each}
              </g>

              <g>
                {#each [0, 6, 12, 18, 23] as hour}
                  <text x={xScale(hour)} y={height - 10} text-anchor="middle" class="text-[10px] font-mono fill-subtext-light dark:fill-subtext-dark">
                    {formatHour(hour)}
                  </text>
                {/each}
              </g>

              <rect x={xScale(18)} width={xScale(22) - xScale(18)} y={margin.top} height={height - margin.bottom - margin.top} fill="orange" opacity="0.03" />

              {#if pathZoneBase}
                <path d={pathZoneBase} fill="none" stroke="#a3a3a3" stroke-width="2" stroke-dasharray="4 4" />
              {/if}
              {#if pathZoneGame}
                <path d={pathZoneGame} fill="none" stroke="#ea580c" stroke-width="3" />
              {/if}

              {#if hoveredHour !== null && activeChart === 'zone'}
                {@const gameVal = getGameZone(hoveredHour)}
                {@const baseVal = getBaseZone(hoveredHour)}
                
                <line 
                  x1={xScale(hoveredHour)} x2={xScale(hoveredHour)} 
                  y1={margin.top} y2={height - margin.bottom} 
                  stroke="#1a1a1a" stroke-width="1" stroke-dasharray="2 2"
                />

                <circle cx={xScale(hoveredHour)} cy={yScaleZone(baseVal)} r="4" fill="white" stroke="#a3a3a3" stroke-width="2" />
                <circle cx={xScale(hoveredHour)} cy={yScaleZone(gameVal)} r="4" fill="white" stroke="#ea580c" stroke-width="2" />
              {/if}
            </svg>

            {#if hoveredHour !== null && activeChart === 'zone'}
              {@const gameVal = getGameZone(hoveredHour)}
              {@const baseVal = getBaseZone(hoveredHour)}
              
              <div 
                class="absolute z-10 bg-white/95 dark:bg-black/90 backdrop-blur border border-black/10 dark:border-white/10 p-3 rounded shadow-lg text-xs font-mono pointer-events-none w-40"
                style="top: 20px; {getTooltipStyle(hoveredHour)}"
              >
                <div class="font-bold mb-2 border-b border-gray-200 dark:border-gray-700 pb-1">{formatHour(hoveredHour)}</div>
                <div class="grid grid-cols-2 gap-x-4 gap-y-1">
                  <span class="text-orange-600 font-bold">Game Day:</span>
                  <span class="text-right">{gameVal}</span>
                  
                  <span class="text-subtext-light dark:text-subtext-dark">Baseline:</span>
                  <span class="text-right text-subtext-light dark:text-subtext-dark">{baseVal}</span>
                  
                  <span class="col-span-2 border-t border-gray-100 dark:border-gray-800 mt-1 pt-1 flex justify-between">
                    <span>Diff:</span>
                    <span class={gameVal > baseVal ? 'text-emerald-500' : 'text-red-500'}>
                      {gameVal > baseVal ? '+' : ''}{gameVal - baseVal}
                    </span>
                  </span>
                </div>
              </div>
            {/if}
          </div>

          <!-- Legend -->
          <div class="flex justify-center gap-6 p-3 border-t border-border-light/50 dark:border-border-dark/50 text-xs font-mono">
            <div class="flex items-center gap-2">
              <div class="w-4 h-0.5 bg-gray-400 border-t-2 border-dashed border-gray-400"></div>
              <span class="text-subtext-light dark:text-subtext-dark">Baseline</span>
            </div>
            <div class="flex items-center gap-2">
              <div class="w-4 h-1 bg-orange-600 rounded-full"></div>
              <span class="text-ink font-bold">Game Day</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Subway Chart Card -->
      <div 
        class="absolute inset-0 transition-all duration-300 ease-out origin-top
          {activeChart === 'subway' 
            ? 'z-20 translate-y-0 scale-100 opacity-100' 
            : 'z-10 translate-y-3 scale-[0.97] opacity-0 pointer-events-none'}"
      >
        <div class="bg-paper border border-border-light dark:border-border-dark rounded-xl overflow-hidden shadow-lg h-full flex flex-col">
          <div class="p-4 border-b border-border-light/50 dark:border-border-dark/50">
            <h3 class="font-display text-xl font-medium">Subway Ridership: Atlantic Av-Barclays Ctr</h3>
            <p class="text-sm text-subtext-light dark:text-subtext-dark">The post-game exodus creates a 3x spike in subway entries at 8-10 PM.</p>
            <p class="text-xs text-amber-600 dark:text-amber-400 mt-1 italic">
              ⚠ Note: MTA data only captures station entries (people leaving events), not exits (arrivals).
            </p>
          </div>
          
          <div 
            class="relative flex-1 p-4 cursor-crosshair"
            on:mousemove={handleMouseMove}
            on:mouseleave={handleMouseLeave}
            role="application"
          >
            <svg viewBox="0 0 {width} {height}" class="w-full h-full block pointer-events-none">
              
              <g>
                {#each yScaleSubway.ticks(5) as tick}
                  <line x1={margin.left} x2={width - margin.right} y1={yScaleSubway(tick)} y2={yScaleSubway(tick)} stroke="currentColor" class="opacity-10 dark:opacity-20" />
                  <text x={margin.left - 10} y={yScaleSubway(tick)} dy="0.3em" text-anchor="end" class="text-[10px] font-mono fill-subtext-light dark:fill-subtext-dark">{tick}</text>
                {/each}
              </g>

              <g>
                {#each [0, 6, 12, 18, 23] as hour}
                  <text x={xScale(hour)} y={height - 10} text-anchor="middle" class="text-[10px] font-mono fill-subtext-light dark:fill-subtext-dark">
                    {formatHour(hour)}
                  </text>
                {/each}
              </g>

              <rect x={xScale(18)} width={xScale(22) - xScale(18)} y={margin.top} height={height - margin.bottom - margin.top} fill="green" opacity="0.05" />
              <text x={xScale(20)} y={margin.top + 20} text-anchor="middle" class="text-[10px] font-bold fill-emerald-700 dark:fill-emerald-300 uppercase tracking-widest">Game Window</text>

              {#if pathSubwayBase}
                <path d={pathSubwayBase} fill="none" stroke="#a3a3a3" stroke-width="2" stroke-dasharray="4 4" />
              {/if}
              {#if pathSubwayGame}
                <path d={pathSubwayGame} fill="none" stroke="#10b981" stroke-width="3" />
              {/if}

              {#if hoveredHour !== null && activeChart === 'subway'}
                {@const gameVal = getGameSubway(hoveredHour)}
                {@const baseVal = getBaseSubway(hoveredHour)}
                
                <line 
                  x1={xScale(hoveredHour)} x2={xScale(hoveredHour)} 
                  y1={margin.top} y2={height - margin.bottom} 
                  stroke="#1a1a1a" stroke-width="1" stroke-dasharray="2 2"
                />

                <circle cx={xScale(hoveredHour)} cy={yScaleSubway(baseVal)} r="4" fill="white" stroke="#a3a3a3" stroke-width="2" />
                <circle cx={xScale(hoveredHour)} cy={yScaleSubway(gameVal)} r="4" fill="white" stroke="#10b981" stroke-width="2" />
              {/if}
            </svg>

            {#if hoveredHour !== null && activeChart === 'subway'}
              {@const gameVal = getGameSubway(hoveredHour)}
              {@const baseVal = getBaseSubway(hoveredHour)}
              
              <div 
                class="absolute z-10 bg-white/95 dark:bg-black/90 backdrop-blur border border-black/10 dark:border-white/10 p-3 rounded shadow-lg text-xs font-mono pointer-events-none w-40"
                style="top: 20px; {getTooltipStyle(hoveredHour)}"
              >
                <div class="font-bold mb-2 border-b border-gray-200 dark:border-gray-700 pb-1">{formatHour(hoveredHour)}</div>
                <div class="grid grid-cols-2 gap-x-4 gap-y-1">
                  <span class="text-emerald-600 font-bold">Game Day:</span>
                  <span class="text-right">{gameVal}</span>
                  
                  <span class="text-subtext-light dark:text-subtext-dark">Baseline:</span>
                  <span class="text-right text-subtext-light dark:text-subtext-dark">{baseVal}</span>
                  
                  <span class="col-span-2 border-t border-gray-100 dark:border-gray-800 mt-1 pt-1 flex justify-between">
                    <span>Diff:</span>
                    <span class={gameVal > baseVal ? 'text-emerald-500' : 'text-red-500'}>
                      {gameVal > baseVal ? '+' : ''}{gameVal - baseVal}
                    </span>
                  </span>
                </div>
              </div>
            {/if}
          </div>

          <!-- Legend -->
          <div class="flex justify-center gap-6 p-3 border-t border-border-light/50 dark:border-border-dark/50 text-xs font-mono">
            <div class="flex items-center gap-2">
              <div class="w-4 h-0.5 bg-gray-400 border-t-2 border-dashed border-gray-400"></div>
              <span class="text-subtext-light dark:text-subtext-dark">Baseline</span>
            </div>
            <div class="flex items-center gap-2">
              <div class="w-4 h-1 bg-emerald-500 rounded-full"></div>
              <span class="text-ink font-bold">Game Day</span>
            </div>
          </div>
        </div>
      </div>

    </div>
  </div>
</div>