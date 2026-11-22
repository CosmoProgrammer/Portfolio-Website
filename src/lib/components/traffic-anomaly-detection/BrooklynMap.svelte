<script lang="ts">
  import { onMount, onDestroy } from 'svelte';
  import * as d3 from 'd3';
  import { parse } from 'wellknown';
  
  export let zoneData: any;
  export let trafficData: any;

  let width = 800;
  let height = 600;
  let selectedHour = 6;
  let selectedDay = 'weekday';
  let mounted = false;

  // --- STORYBOARD CONFIGURATION (UPDATED) ---
  const chapters = [
    { 
      id: 'morning', 
      label: 'Morning Rush', 
      day: 'weekday', 
      hour: 8, 
      text: 'Commuter traffic peaks across all zones as the workday begins.' 
    },
    { 
      id: 'rush', 
      label: 'Evening Rush', // Changed from Midday Lull
      day: 'weekday', 
      hour: 18, 
      text: 'The standard workday commute home creates high density in Park Slope.' 
    },
    { 
      id: 'game_start', 
      label: 'Game Start', 
      day: 'gameday', 
      hour: 18, // Changed to 6 PM
      text: 'A sharp anomaly: Heavy congestion hits the stadium zone as the game is about to start.' 
    },
    { 
      id: 'post_game', 
      label: 'The Exit', 
      day: 'gameday', 
      hour: 22, 
      text: 'Crowds disperse, causing a secondary wave of high traffic late at night.' 
    }
  ];

  let isPlaying = false;
  let playInterval: any;
  const stationCoords: [number, number] = [-73.9785, 40.6830]; 

  let tooltip = { 
    visible: false, 
    x: 0, 
    y: 0, 
    title: '', 
    metrics: [] as { label: string; value: number | string }[] 
  };

  function formatHour(h: number) {
    if (h === 0) return '12 AM';
    if (h === 12) return '12 PM';
    return h > 12 ? `${h - 12} PM` : `${h} AM`;
  }

  $: activeChapter = chapters.find(c => c.day === selectedDay && c.hour === selectedHour);

  $: geoFeatures = Object.values(zoneData).map((zone: any) => ({
    type: 'Feature',
    properties: {
      id: zone.zone_name,
      internalId: `zone_${zone.location_id}`,
      borough: zone.borough
    },
    geometry: parse(zone.geometry)
  }));

  $: projection = d3.geoMercator()
    .fitExtent(
      [[60, 60], [width - 60, height - 60]], 
      { type: 'FeatureCollection', features: geoFeatures }
    );

  $: pathGenerator = d3.geoPath().projection(projection);
  $: stationPos = projection(stationCoords);

  $: currentHourData = trafficData[selectedDay]?.[selectedHour.toString()] || {};
  $: maxTraffic = 350;
  
  $: colorScale = d3.scalePow()
    .exponent(0.8) 
    .domain([0, maxTraffic])
    .range(["#eff3ff", "#08519c"]);

  function getTextColor(val: number) {
    return val > (maxTraffic * 0.7) ? 'white' : '#1a1a1a'; 
  }

  function togglePlay() {
    isPlaying = !isPlaying;
    if (isPlaying) {
      playInterval = setInterval(() => {
        selectedHour = (selectedHour + 1) % 24;
      }, 600);
    } else {
      clearInterval(playInterval);
    }
  }

  function selectChapter(chapter: typeof chapters[0]) {
    if (isPlaying) togglePlay();
    selectedDay = chapter.day;
    selectedHour = chapter.hour;
  }

  function handleZoneHover(event: MouseEvent, feature: any) {
    const val = currentHourData[feature.properties.internalId] || 0;
    tooltip = {
      visible: true,
      x: event.offsetX,
      y: event.offsetY,
      title: feature.properties.id,
      metrics: [{ label: 'Taxi Trips', value: val }]
    };
  }

  function handleStationHover(event: MouseEvent) {
    event.stopPropagation();
    const ridership = currentHourData['subway_ridership'] || 0;
    const transfers = currentHourData['subway_transfers'] || 0;
    tooltip = {
      visible: true,
      x: event.offsetX,
      y: event.offsetY,
      title: 'Atlantic Av-Barclays Ctr',
      metrics: [
        { label: 'Ridership', value: ridership },
        { label: 'Transfers', value: transfers }
      ]
    };
  }

  function handleMouseLeave() {
    tooltip.visible = false;
  }

  onMount(() => { mounted = true; });
  onDestroy(() => { if(playInterval) clearInterval(playInterval); });
</script>

<div class="w-full bg-paper border border-border-light dark:border-border-dark rounded-xl overflow-hidden shadow-sm" bind:clientWidth={width}>
  
  <div class="relative w-full aspect-4/3 border-b border-border-light dark:border-border-dark">
    <div class="absolute top-6 left-6 z-10 pointer-events-none max-w-[60%]">
      <h3 class="font-display text-2xl text-ink font-medium">Zone Activity</h3>
      <div class="font-mono text-xs text-subtext-light dark:text-subtext-dark uppercase tracking-widest mt-1 mb-3">
        {selectedDay} • {formatHour(selectedHour)}
      </div>
      
      {#if activeChapter}
        <div class="bg-white/90 dark:bg-black/80 backdrop-blur-md p-3 rounded-l border-l-2 border-blue-600 shadow-sm text-sm text-ink transition-all duration-300">
          {activeChapter.text}
        </div>
      {/if}
    </div>

    <svg {width} {height} class="w-full h-full block">
      {#if mounted && geoFeatures.length > 0}
        <g>
          {#each geoFeatures as feature}
            {@const val = currentHourData[feature.properties.internalId] || 0}
            <path
              d={pathGenerator(feature)}
              fill={colorScale(val)}
              stroke="white"
              stroke-width="1.5"
              stroke-linejoin="round"
              class="transition-colors duration-200 ease-out cursor-crosshair hover:brightness-90"
              role="img"
              aria-label="{feature.properties.id}: {val} taxi trips"
              on:mousemove={(e) => handleZoneHover(e, feature)}
              on:mouseleave={handleMouseLeave}
            />
            <text
              transform={`translate(${pathGenerator.centroid(feature)})`}
              text-anchor="middle"
              dy=".35em"
              class="font-sans text-[10px] font-medium pointer-events-none select-none transition-colors duration-200"
              fill={getTextColor(val)} 
            >
              {feature.properties.id}
            </text>
          {/each}

          {#if stationPos}
            <g transform={`translate(${stationPos[0]}, ${stationPos[1]})`}>
              <g class="pointer-events-none transition-transform duration-200" class:hover-scale={tooltip.title === 'Atlantic Av-Barclays Ctr'}>
                <circle r="6" fill="white" stroke="#1a1a1a" stroke-width="1.5" />
                <circle r="3" fill="#1a1a1a" />
              </g>
              <circle 
                r="15" 
                fill="transparent" 
                class="cursor-pointer"
                on:mousemove={handleStationHover}
                on:mouseleave={handleMouseLeave}
                tabindex="0"
                role="button"
                aria-label="Subway Station"
              />
            </g>
          {/if}
        </g>
      {/if}
    </svg>

    {#if tooltip.visible}
      <div 
        class="absolute z-50 pointer-events-none bg-slate-900 text-white px-3 py-2 rounded shadow-lg text-sm flex flex-col gap-1 min-w-35"
        style="top: {tooltip.y - 15}px; left: {tooltip.x}px; transform: translate(-50%, -100%);"
      >
        <span class="font-bold border-b border-white/20 pb-1 mb-0.5">{tooltip.title}</span>
        {#each tooltip.metrics as metric}
          <div class="flex justify-between items-center gap-4 text-xs font-mono">
            <span class="text-slate-400">{metric.label}:</span>
            <span class="text-white">{metric.value}</span>
          </div>
        {/each}
        <div class="absolute -bottom-1 left-1/2 -translate-x-1/2 w-2 h-2 bg-slate-900 rotate-45"></div>
      </div>
    {/if}
  </div>

  <div class="p-4 bg-gray-50/50 dark:bg-white/5 flex flex-col gap-3">
    
    <div class="flex flex-wrap items-center gap-2 border-b border-border-light/50 dark:border-border-dark/50 pb-3">
      <span class="text-[10px] font-mono uppercase tracking-widest text-subtext-light dark:text-subtext-dark mr-1">Moments:</span>
      {#each chapters as chapter}
        <button 
          class="px-2.5 py-1 text-[11px] font-medium rounded border transition-all
          {activeChapter === chapter 
            ? 'bg-blue-100 border-blue-200 text-blue-700 dark:bg-blue-900/30 dark:border-blue-800 dark:text-blue-300 shadow-sm' 
            : 'bg-white dark:bg-transparent border-gray-200 dark:border-gray-700 text-subtext-light dark:text-subtext-dark hover:border-blue-300 hover:text-blue-600'}"
          on:click={() => selectChapter(chapter)}
        >
          {chapter.label}
        </button>
      {/each}
    </div>

    <div class="flex flex-col md:flex-row gap-4 items-center justify-between">
      
      <div class="flex bg-gray-200/50 dark:bg-white/10 rounded-lg p-0.5">
        {#each ['weekday', 'weekend', 'gameday'] as day}
          <button
            class="px-3 py-1 text-xs font-medium rounded-md transition-all capitalize
            {selectedDay === day 
              ? 'bg-white dark:bg-black text-ink shadow-sm' 
              : 'text-subtext-light dark:text-subtext-dark hover:text-ink'}"
            on:click={() => { if(isPlaying) togglePlay(); selectedDay = day; }}
          >
            {day}
          </button>
        {/each}
      </div>

      <div class="grow w-full md:w-auto flex items-center gap-3">
        
        <button 
          class="shrink-0 w-7 h-7 flex items-center justify-center rounded-full bg-blue-600 hover:bg-blue-700 text-white shadow-sm transition-transform active:scale-95"
          on:click={togglePlay}
          aria-label={isPlaying ? "Pause" : "Play"}
        >
          {#if isPlaying}
            <span class="material-icons text-sm">pause</span>
          {:else}
            <span class="material-icons text-sm ml-0.5">play_arrow</span>
          {/if}
        </button>

        <span class="font-mono text-[10px] text-subtext-light dark:text-subtext-dark w-8 text-right">12AM</span>
        <input
          type="range"
          min="0"
          max="23"
          step="1"
          bind:value={selectedHour}
          class="w-full h-1.5 bg-gray-200 dark:bg-gray-700 rounded-lg appearance-none cursor-pointer accent-blue-600 hover:accent-blue-700"
        />
        <span class="font-mono text-[10px] text-subtext-light dark:text-subtext-dark w-8">11PM</span>
      </div>
    </div>
  </div>

</div>

<style>
  .hover-scale { transform: scale(1.3); }
</style>