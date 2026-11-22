<script lang="ts">
  import { fade } from 'svelte/transition';

  // Import images from lib/assets
  import madonnaImg from '$lib/assets/traffic-anomaly-detection/MadonnaConcert.webp';
  import laurynImg from '$lib/assets/traffic-anomaly-detection/LaurynHill.jpg';
  import nyeImg from '$lib/assets/traffic-anomaly-detection/NYE.jpg';
  import rodwaveImg from '$lib/assets/traffic-anomaly-detection/RodWaveConcert.webp';
  import dstImg from '$lib/assets/traffic-anomaly-detection/DayLightSavingTime.jpg';

  let activeTab = 0;

  const cases = [
    {
      id: "madonna",
      tabLabel: "Madonna",
      title: "The Delayed Madonna Concert",
      date: "Dec 13, 2023",
      imageAlign: "right", 
      aspect: "aspect-video",
      detected: ["Model C", "Model D"],
      missed: ["Model A", "Model B"],
      content: `
        <p class="mb-4">Madonna performed at Barclays Center on Dec 13, 2023. The show was delayed by almost 3 hours and ended around 1:00 AM on Dec 14.</p>
        
        <p class="mb-4">At 1:00 AM on a Thursday morning, thousands tried to leave simultaneously, creating gridlock. Model D saw this as a massive traffic surge (Actual &gt; Predicted). Models A and B saw cars barely moving and interpreted this as "low traffic", confusing speed with volume.</p>
        
        <div class="my-6 p-4 bg-blue-50 dark:bg-blue-900/20 border border-blue-100 dark:border-blue-800 rounded-lg text-sm text-subtext-light dark:text-subtext-dark">
          <span class="font-bold text-blue-600 dark:text-blue-400 block mb-1 uppercase text-xs tracking-wider">For an Uber Driver</span>
          If you accepted a pickup request just before the concert ended, Google Maps might show clear roads. A correct, early warning (like from Model D) routes you around the congestion, saving time and fuel.
        </div>
      `
    },
    {
      id: "lauryn",
      tabLabel: "Lauryn Hill",
      title: "The Lauryn Hill Egress",
      date: "Oct 19, 2023",
      imageAlign: "left", 
      aspect: "aspect-square",
      detected: ["Model D (Score: 11.17)"],
      missed: ["Model C (Negative Anomaly)"],
      content: `
        <p class="mb-4">On October 19, 2023, Lauryn Hill performed with The Fugees at the Barclays Center.</p>

        <p class="mb-4">Similar to Madonna, midnight egress created a traffic jam. This time, Model C got the direction wrong, just like the MLPs did. Model D got it right.</p>
        
        <p class="mb-2 font-bold text-ink">Why did Model D succeed?</p>
        <p class="mb-4">Without subway data, even the spatial GNN couldn't differentiate "cars moving slowly" from "low traffic volume." The subway turnstile spike at midnight provided the important context.</p>
      `
    },
    {
      id: "nye",
      tabLabel: "NYE",
      title: "New Year's Eve",
      date: "Dec 31, 2023",
      imageAlign: "right", 
      aspect: "aspect-[4/3]",
      detected: ["All Models"],
      missed: [],
      content: `
        <p class="mb-4">The models caught the massive surge of people heading to NYE parties and events at 7-8 PM on a Sunday.</p> 
        
        <p class="mb-4">This is a true positive ingress detection on a weekend. Because the baseline traffic for a Sunday evening is generally lower, the signal pops out clearly for all model architectures.</p>
      `
    },
    {
      id: "rodwave",
      tabLabel: "Rod Wave",
      title: "Rod Wave Concert",
      date: "Nov 11, 2023",
      imageAlign: "left",
      aspect: "aspect-video",
      detected: ["Model C", "Model D"],
      missed: ["Model A", "Model B"],
      content: `
        <p class="mb-4">Rod Wave performed at the Barclays Center on November 11, 2023.</p>

        <p class="mb-4">The spatial models again outperformed the temporal only models. Models A and B only look at each zone's own history (slightly more busy Saturday evenings than normal), but Models C and D saw all the zones spiking at the same time, which is unusual.</p>
        
        <p class="mb-2 font-bold text-ink">Key Insight</p>
        <p class="mb-4">That spatial coherence is the signature of a centralized event, not random activity and transit.</p>
      `
    },
    {
      id: "dst",
      tabLabel: "DST",
      title: "Daylight Saving Time",
      date: "Nov 5, 2023",
      imageAlign: "right",
      aspect: "aspect-square",
      detected: [],
      missed: [],
      content: `
        <p class="mb-4">On Nov 5, 2023, at 2:00 AM, clocks fell back for Daylight Saving Time.</p>
        
        <p class="mb-4">This created a duplicate hour in the dataset. While not a traffic event, it acted as a stress test for the data pipeline. The resulting data artifact confused the models, creating a distinctive double-peak pattern in the residuals.</p>
      `
    }
  ];

  const caseImages: Record<string, string> = {
    madonna: madonnaImg,
    lauryn: laurynImg,
    nye: nyeImg,
    rodwave: rodwaveImg,
    dst: dstImg
  };
</script>

<div class="my-12 not-prose bg-paper border border-border-light dark:border-border-dark rounded-xl shadow-sm overflow-hidden flex flex-col min-h-125">
  
  <div class="flex border-b border-border-light dark:border-border-dark bg-gray-50/30 dark:bg-white/5 overflow-x-auto no-scrollbar">
    {#each cases as c, i}
      <button 
        class="group relative px-6 py-4 text-xs font-bold font-mono uppercase tracking-widest whitespace-nowrap transition-colors
        {activeTab === i ? 'text-ink' : 'text-subtext-light dark:text-subtext-dark hover:text-ink'}"
        on:click={() => activeTab = i}
      >
        {c.tabLabel}
        
        {#if activeTab === i}
          <div class="absolute bottom-0 left-0 w-full h-0.5 bg-blue-600 dark:bg-blue-400" transition:fade={{ duration: 200 }}></div>
        {/if}
      </button>
    {/each}
  </div>

  <div class="p-6 md:p-8 relative flex-1">
    {#key activeTab}
      <div in:fade={{ duration: 200 }} class="h-full flex flex-col">
        
        <div class="mb-6 border-b border-border-light/50 dark:border-border-dark/50 pb-5">
          <div class="flex flex-col md:flex-row md:items-baseline md:justify-between gap-4 mb-3">
            <div>
              <h3 class="font-display text-2xl font-bold text-ink tracking-tight">{cases[activeTab].title}</h3>
              <div class="text-xs font-mono text-subtext-light dark:text-subtext-dark mt-1 uppercase tracking-wider">{cases[activeTab].date}</div>
            </div>
          </div>

          <div class="flex flex-wrap gap-2">
            {#each cases[activeTab].detected as model}
              <div class="flex items-center gap-1.5 px-2.5 py-1 rounded-full border border-emerald-200 dark:border-emerald-800 bg-emerald-50 dark:bg-emerald-900/20 text-emerald-700 dark:text-emerald-400 text-[10px] font-bold uppercase tracking-wide">
                <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
                Detected: {model}
              </div>
            {/each}
            {#each cases[activeTab].missed as model}
              <div class="flex items-center gap-1.5 px-2.5 py-1 rounded-full border border-red-200 dark:border-red-800 bg-red-50 dark:bg-red-900/20 text-red-700 dark:text-red-400 text-[10px] font-bold uppercase tracking-wide">
                <span class="w-1.5 h-1.5 rounded-full bg-red-500"></span>
                Missed: {model}
              </div>
            {/each}
          </div>
        </div>

        <div class="text-subtext-light dark:text-subtext-dark leading-7 text-base font-normal">
          
          <div 
            class="
              relative rounded-lg overflow-hidden border border-border-light dark:border-border-dark shadow-sm
              w-full sm:w-1/2 lg:w-5/12 mb-4
              {cases[activeTab].imageAlign === 'right' ? 'sm:float-right sm:ml-6' : 'sm:float-left sm:mr-6'}
              flex items-start justify-center
            "
            style="max-width: 100%;"
          >
            <img
              src={caseImages[cases[activeTab].id]}
              alt={cases[activeTab].title}
              class="block max-w-full h-auto m-0 p-0"
              style="display: block; margin: 0; padding: 0;"
              loading="lazy"
            />
          </div>

          {@html cases[activeTab].content}
          
          <div class="clear-both"></div>
        </div>

      </div>
    {/key}
  </div>

</div>

<style>
  .no-scrollbar::-webkit-scrollbar {
    display: none;
  }
  .no-scrollbar {
    -ms-overflow-style: none;
    scrollbar-width: none;
  }
</style>