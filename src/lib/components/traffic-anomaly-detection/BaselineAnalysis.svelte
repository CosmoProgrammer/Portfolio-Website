<script lang="ts">
  import * as d3 from 'd3';
  import data from '$lib/data/traffic-anomaly-detection/baseline_results.json';

  type MethodId = 'rolling' | 'historical' | 'stl';

  const methods: Array<{
    id: MethodId;
    title: string;
    subtitle: string;
    result: string;
    status: 'fail' | 'warn' | 'success';
  }> = [
    {
      id: 'rolling',
      title: 'Rolling Mean + Threshold',
      subtitle: 'Adapts to gradual buildups, often missing the event entirely.',
      result: 'Missed Events',
      status: 'fail',
    },
    {
      id: 'historical',
      title: 'Weekday-Hour Z-Score',
      subtitle: 'Detects games, but triggers constantly on busy weekends.',
      result: 'Too Sensitive',
      status: 'warn',
    },
    {
      id: 'stl',
      title: 'STL Decomposition',
      subtitle: 'Detects late and flags structural noise as anomalies.',
      result: 'Late Detection',
      status: 'fail',
    }
  ];

  const width = 800;
  const height = 250; 
  const margin = { top: 25, right: 20, bottom: 30, left: 45 };

  const parseTime = d3.timeParse('%Y-%m-%d %H:%M');
  const timestamps = data.timestamps.map(t => parseTime(t)!);

  $: xScale = d3.scaleTime()
    .domain(d3.extent(timestamps) as [Date, Date])
    .range([margin.left, width - margin.right]);

  const maxY = d3.max(data.traffic) || 800;
  $: yScale = d3.scaleLinear()
    .domain([0, maxY])
    .range([height - margin.bottom, margin.top]);

  $: lineGen = d3.line()
    .curve(d3.curveMonotoneX)
    .x((d: number, i: number) => xScale(timestamps[i]))
    .y((d: number) => yScale(d));

  let activeMethod: MethodId = methods[0].id;

</script>

<div class="my-12 not-prose">
  <div class="flex gap-2 mb-4 flex-wrap">
    {#each methods as method}
      <button
        class="px-4 py-2 text-sm font-medium rounded-lg transition-all
          {activeMethod === method.id
            ? method.status === 'fail'
              ? 'bg-red-100 text-red-700 dark:bg-red-900/30 dark:text-red-400 shadow-sm'
              : method.status === 'warn'
                ? 'bg-amber-100 text-amber-700 dark:bg-amber-900/30 dark:text-amber-400 shadow-sm'
                : 'bg-emerald-100 text-emerald-700 dark:bg-emerald-900/30 dark:text-emerald-400 shadow-sm'
            : 'bg-gray-100 dark:bg-gray-800 text-subtext-light dark:text-subtext-dark hover:bg-gray-200 dark:hover:bg-gray-700'}"
        on:click={() => activeMethod = method.id}
      >
        {method.title}
      </button>
    {/each}
  </div>

  <div class="relative h-105">
    {#each methods as method}
      {@const methodData = data.methods[method.id]}
      <div
        class="absolute inset-0 transition-all duration-300 ease-out origin-top
          {activeMethod === method.id
            ? 'z-20 translate-y-0 scale-100 opacity-100'
            : 'z-10 translate-y-3 scale-[0.97] opacity-0 pointer-events-none'}"
      >
        <div class="bg-paper border border-border-light dark:border-border-dark rounded-xl overflow-hidden shadow-sm">
          <div class="flex justify-between items-center px-4 py-3 border-b border-border-light/50 dark:border-border-dark/50 bg-gray-50/50 dark:bg-white/5">
            <div>
              <h3 class="font-display text-lg font-medium text-ink">{method.title}</h3>
              <p class="text-xs text-subtext-light dark:text-subtext-dark">{method.subtitle}</p>
            </div>
            <span class="px-2.5 py-1 rounded text-[10px] font-bold uppercase tracking-wide
              {method.status === 'fail' ? 'bg-red-100 text-red-700 dark:bg-red-900/30 dark:text-red-400' : 
               method.status === 'warn' ? 'bg-amber-100 text-amber-700 dark:bg-amber-900/30 dark:text-amber-400' : 
               'bg-emerald-100 text-emerald-700'}">
              {method.result}
            </span>
          </div>

          <div class="p-4 relative">
            <svg viewBox="0 0 {width} {height}" class="w-full h-auto overflow-visible">
              {#each data.ground_truth as [startIdx, endIdx]}
                <rect 
                  x={xScale(timestamps[startIdx])} 
                  width={xScale(timestamps[endIdx]) - xScale(timestamps[startIdx])}
                  y={margin.top} 
                  height={height - margin.bottom - margin.top}
                  class="fill-blue-500/10 dark:fill-blue-400/10"
                />
              {/each}

              <path 
                d={lineGen(methodData.line)} 
                fill="none" 
                class="stroke-gray-400 dark:stroke-gray-500" 
                stroke-width="1.5" 
                stroke-dasharray="3 3"
              />

              <path 
                d={lineGen(data.traffic)} 
                fill="none" 
                class="stroke-gray-800 dark:stroke-gray-200" 
                stroke-width="1.5"
                opacity="0.8"
              />

              {#each methodData.anomalies as isAnomaly, i}
                {#if isAnomaly}
                  <circle 
                    cx={xScale(timestamps[i])} 
                    cy={yScale(data.traffic[i])} 
                    r="2" 
                    class="fill-red-500"
                  />
                {/if}
              {/each}

              <g transform="translate(0, {height - margin.bottom})">
                <line x1={margin.left} x2={width - margin.right} stroke="currentColor" class="text-border-light dark:text-border-dark opacity-50" />
                {#each xScale.ticks(6) as t}
                  <text 
                    x={xScale(t)} 
                    y={15} 
                    text-anchor="middle" 
                    class="text-[9px] font-mono fill-subtext-light dark:fill-subtext-dark"
                  >
                    {d3.timeFormat('%b %d')(t)}
                  </text>
                {/each}
              </g>
            </svg>
          </div>
          
          <div class="flex flex-wrap gap-x-6 gap-y-2 px-4 pb-4 justify-center border-t border-border-light/30 dark:border-border-dark/30 pt-3">
            <div class="flex items-center gap-2 text-[10px] text-subtext-light dark:text-subtext-dark font-mono">
              <svg width="20" height="2" class="overflow-visible"><line x1="0" y1="1" x2="20" y2="1" class="stroke-gray-800 dark:stroke-gray-200" stroke-width="1.5" /></svg>
              <span>Traffic</span>
            </div>
            <div class="flex items-center gap-2 text-[10px] text-subtext-light dark:text-subtext-dark font-mono">
              <svg width="20" height="2" class="overflow-visible"><line x1="0" y1="1" x2="20" y2="1" class="stroke-gray-400 dark:stroke-gray-500" stroke-width="1.5" stroke-dasharray="3 3" /></svg>
              <span>Baseline</span>
            </div>
            <div class="flex items-center gap-2 text-[10px] text-subtext-light dark:text-subtext-dark font-mono">
              <div class="w-3 h-3 rounded bg-blue-500/20 border border-blue-500/30"></div>
              <span>Game Time</span>
            </div>
            <div class="flex items-center gap-2 text-[10px] text-subtext-light dark:text-subtext-dark font-mono">
              <div class="w-2 h-2 rounded-full bg-red-500 shadow-sm"></div>
              <span>Anomaly</span>
            </div>
          </div>
        </div>
      </div>
    {/each}
  </div>
</div>