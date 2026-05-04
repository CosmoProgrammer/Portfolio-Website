<script lang="ts">
  interface Project {
    title: string;
    advisor: string;
    tags: string[];
    description: string;
    link?: string;
  }

  interface Experience {
    role: string;
    company: string;
    period: string;
    description: string;
    tags: string[];
  }

  const tagColor: Record<string, string> = {
    'GNN':                'tag-amber',
    'Self-supervised':    'tag-teal',
    'Active':             'tag-red',
    'Heterogeneous GNN':  'tag-amber',
    'Spatio-temporal':    'tag-blue',
    'Geospatial ML':      'tag-green',
    'Medical Imaging':    'tag-red',
    'Finance':            'tag-blue',
    'Research':           'tag-gray',
    'Web Development':    'tag-teal',
    'Reinforcement Learning': 'tag-red',
    'Transfer Learning': 'tag-purple',
  };

  const projects: Project[] = [
    {
      title: "Urban Event Detection via Multimodal HeteroGNN",
      advisor: "Independent Research",
      tags: ["Heterogeneous GNN", "Spatio-temporal"],
      description: "Heterogeneous GNN fusing NYC taxi flow and subway ridership to detect event-driven urban traffic anomalies around Barclays Center. Full ablation study across four model variants confirms that heterogeneous message passing over both node types achieves <strong>23% lower RMSE</strong> vs traffic-only baseline, <strong>100% recall</strong> on <strong>17 NBA game nights</strong>, and successful zero-shot detection of unscheduled ghost events.",
      link: "/blog/traffic-anomaly-detection",
    },
    {
      title: "GNN-IL: Graph-Structured Decentralised Offloading in NTN-MEC Systems",
      advisor: "Independent Research",
      tags: ["GNN", "Reinforcement Learning", "Spatio-temporal"],
      description: "Proposed GNN-IL: a bipartite weighted GraphSAGE encoder combined with a shared Dueling DQN, trained fully decentralised via parameter sharing across all agents. Achieves <strong>41.1% cost reduction</strong> over Independent Learning at <strong>M=30 UEs</strong> and outperforms Centralised Training Decentralised Execution (CTDE) by <strong>10.1%</strong> at <strong>M=10</strong> without a central controller at any stage. The gain is driven by gradient coupling through shared weights and graph structure, not richer observations alone.",
      link: "https://github.com/CosmoProgrammer/GNN-IL-NTN-MEC",
    },
    {
      title: "Project WISE - Geospatial ML for Water Infrastructure Siting",
      advisor: "Prof. Dipanjan Chakraborty · BITS Pilani",
      tags: ["Geospatial ML", "Transfer Learning"],
      description: "Two stage ML pipeline for optimal water infrastructure siting in Anantapur district under MGNREGA. Using six bands (slope, TWI, drainage density, LULC, rainfall, NDVI); district prioritisation via supervised ML, followed by intra-district siting optimisation. Currently applying transfer learning for geographic generalisation across diverse contexts.",
    },
    {
      title: "Coronary Artery Segmentation for CFD Simulation",
      advisor: "Prof. Manik Gupta · BITS Pilani",
      tags: ["Medical Imaging"],
      description: "Vascular segmentation with custom loss functions enforcing geometric and topological consistency in coronary artery structures, where standard cross-entropy and Dice-based objectives fail on thin tubular geometry. Implemented postprocessing methods to repair predicted masks and enforce vessel continuity. Outputs prepared for downstream computational fluid dynamics flow simulations, requiring boundary precision beyond what segmentation metrics typically capture. Working under PhD student Pranay Sharma.",
    },
  ];

  const experience: Experience[] = [
    {
      role: "Undergraduate Researcher",
      company: "BITS Pilani, Hyderabad · Prof. Chittaranjan Hota",
      period: "October 2025 – Present",
      description: "Designing a self supervised foundation model for multimodal physiological time series (EEG, ECG, EMG, respiratory signals) using a heterogeneous graph with biologically grounded edge types. Architecture combines a 1D CNN ResNet node encoder with GraphMAE pretraining and scaled cosine error loss. Prior-graph supervised model outperformed MLP and fully-connected GAT baselines on PhysioNet 2018 Challenge Dataset, confirming biological structural inductive bias adds measurable signal. Work awarded dedicated GPU compute by the college. Collaborating with PhD student Shreea Bose.",
      tags: ["GNN", "Self-supervised"],
    },
    {
      role: "Developer",
      company: "Walford Capitals",
      period: "March 2025 – June 2025",
      description: "Built a real-time trading bot dashboard processing live market feeds with sub-second latency using WebSockets and event-driven architecture. Full-stack React + Deno application, containerised with Docker Compose. Collaborated with analysts to define requirements and visualise live trading signals, equity charts, and key performance metrics.",
      tags: ["Finance", "Web Development"],
    },
  ];

  let activeTab: 'projects' | 'experience' = $state('projects');

  function openTab(tab: 'projects' | 'experience') {
    activeTab = tab;
    document.getElementById('projects')?.scrollIntoView({ behavior: 'smooth', block: 'start' });
  }

  function openBackground() {
    document.getElementById('background')?.scrollIntoView({ behavior: 'smooth', block: 'start' });
  }
</script>

<section class="mb-16">
  <h1 class="font-display text-4xl md:text-5xl font-medium mb-8 leading-tight">
    About me.
  </h1>
  <div class="prose dark:prose-invert text-[0.95rem] md:text-[1rem] text-subtext-light dark:text-subtext-dark leading-relaxed font-light">
    <p class="mb-4">
      I'm a second-year CS undergrad at BITS Pilani, Hyderabad. I got into ML through the usual routes, but GNNs were different. ML directly on graphs, without flattening everything into a vector first. I hadn't seen anything like that before.
    </p>
    <p class="mb-4">
      That led me to geometric deep learning, which is the broader version of the same idea: that the structure and symmetries in data should shape how we build models that learn from it, not get engineered away in preprocessing. I find that framing more interesting than most things in ML right now; it's less "here's a bigger model" and more "here's a better way to think about what a model should know."
    </p>
    <p class="mb-4">
      Most of my work lives somewhere in that space. The application domain changes (sensor networks, urban systems, geospatial data) but the underlying question is usually the same.
    </p>
  </div>

  <div class="mt-6 flex flex-wrap items-center gap-2">
    <span class="font-mono text-[10.5px] uppercase tracking-widest text-subtext-light/60 dark:text-subtext-dark/60 mr-2">Selected work</span>
    <button type="button" onclick={() => openTab('projects')} class="inline-flex items-center gap-2 rounded-full border border-black/10 dark:border-white/10 px-3 py-1.5 text-sm text-subtext-light dark:text-subtext-dark transition-colors hover:border-black/20 dark:hover:border-white/20 hover:text-text-light dark:hover:text-text-dark">
      <span class="font-display text-sm">Projects</span>
      <span class="font-mono text-[10px] uppercase tracking-widest text-subtext-light/50 dark:text-subtext-dark/50">04</span>
    </button>
    <button type="button" onclick={() => openTab('experience')} class="inline-flex items-center gap-2 rounded-full border border-black/10 dark:border-white/10 px-3 py-1.5 text-sm text-subtext-light dark:text-subtext-dark transition-colors hover:border-black/20 dark:hover:border-white/20 hover:text-text-light dark:hover:text-text-dark">
      <span class="font-display text-sm">Experience</span>
      <span class="font-mono text-[10px] uppercase tracking-widest text-subtext-light/50 dark:text-subtext-dark/50">02</span>
    </button>
    <button type="button" onclick={openBackground} class="inline-flex items-center gap-2 rounded-full border border-black/10 dark:border-white/10 px-3 py-1.5 text-sm text-subtext-light dark:text-subtext-dark transition-colors hover:border-black/20 dark:hover:border-white/20 hover:text-text-light dark:hover:text-text-dark">
      <span class="font-display text-sm">Background</span>
      <span class="font-mono text-[10px] uppercase tracking-widest text-subtext-light/50 dark:text-subtext-dark/50">04</span>
    </button>
  </div>
</section>

<section class="mb-16">
  <h2 class="font-mono text-xs uppercase tracking-widest text-subtext-light dark:text-subtext-dark mb-4">Research Interests</h2>
  <div class="flex flex-wrap gap-2">
    {#each ['Graph Neural Networks', 'Geometric Deep Learning', 'Self-Supervised Learning', 'Representation Learning', 'Spatio-temporal Modelling', 'Foundation Models for Scientific Data'] as interest}
      <span class="font-mono text-xs px-2.5 py-1 rounded-sm border
        text-subtext-light/70 dark:text-subtext-dark/70
        border-black/10 dark:border-white/10">
        {interest}
      </span>
    {/each}
  </div>
</section>

<section id="projects" class="mb-16">
  <!-- Tab switcher -->
  <div class="flex gap-6 mb-6 border-b border-black/5 dark:border-white/5">
    <button
      class="font-mono text-xs uppercase tracking-widest pb-3 border-b-[1.5px] transition-colors duration-150 cursor-pointer bg-transparent
        {activeTab === 'projects'
          ? 'text-text-light dark:text-text-dark border-text-light dark:border-text-dark'
          : 'text-subtext-light/60 dark:text-subtext-dark/60 border-transparent hover:text-subtext-light dark:hover:text-subtext-dark'}"
      onclick={() => activeTab = 'projects'}
    >
      Projects
    </button>
    <button
      class="font-mono text-xs uppercase tracking-widest pb-3 border-b-[1.5px] transition-colors duration-150 cursor-pointer bg-transparent
        {activeTab === 'experience'
          ? 'text-text-light dark:text-text-dark border-text-light dark:border-text-dark'
          : 'text-subtext-light/60 dark:text-subtext-dark/60 border-transparent hover:text-subtext-light dark:hover:text-subtext-dark'}"
      onclick={() => activeTab = 'experience'}
    >
      Experience
    </button>
  </div>

  <!-- Projects pane -->
  {#if activeTab === 'projects'}
    <div class="space-y-4">
      {#each projects as project}
        <article class="group border border-black/[0.07] dark:border-white/[0.07] rounded-sm p-5 transition-all duration-150 hover:border-black/15 dark:hover:border-white/15 hover:-translate-y-px">
          {#if project.link}
            <a href={project.link} class="block">
              <h3 class="font-display text-lg font-medium leading-snug mb-1 group-hover:text-subtext-light dark:group-hover:text-subtext-dark transition-colors">
                {project.title}
              </h3>

              <p class="font-mono text-[10.5px] text-subtext-light/60 dark:text-subtext-dark/60 mb-3">{project.advisor}</p>

              <div class="flex flex-wrap gap-1.5 mb-3">
                {#each project.tags as tag}
                  <span class="font-mono text-[10.5px] px-2 py-0.5 rounded-sm border {tagColor[tag] ?? 'tag-gray'}">
                    {tag}
                  </span>
                {/each}
              </div>

              <p class="text-sm text-subtext-light dark:text-subtext-dark leading-relaxed">
                {@html project.description}
              </p>

              <span class="inline-flex items-center gap-1 mt-3 font-mono text-[10.5px] text-subtext-light/50 dark:text-subtext-dark/50">
                Read writeup
                <svg width="9" height="9" viewBox="0 0 10 10" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M1 9L9 1M9 1H3M9 1V7"/>
                </svg>
              </span>
            </a>
          {:else}
            <h3 class="font-display text-lg font-medium leading-snug mb-1">
              {project.title}
            </h3>

            <p class="font-mono text-[10.5px] text-subtext-light/60 dark:text-subtext-dark/60 mb-3">{project.advisor}</p>

            <div class="flex flex-wrap gap-1.5 mb-3">
              {#each project.tags as tag}
                <span class="font-mono text-[10.5px] px-2 py-0.5 rounded-sm border {tagColor[tag] ?? 'tag-gray'}">
                  {tag}
                </span>
              {/each}
            </div>

            <p class="text-sm text-subtext-light dark:text-subtext-dark leading-relaxed">
              {@html project.description}
            </p>
          {/if}
        </article>
      {/each}
    </div>

  <!-- Experience pane -->
  {:else}
    <div id="experience" class="space-y-4">
      {#each experience as job}
        <article class="border border-black/[0.07] dark:border-white/[0.07] rounded-sm p-5 transition-all duration-150 hover:border-black/15 dark:hover:border-white/15 hover:-translate-y-px">
          <div class="flex justify-between items-start gap-4 mb-1">
            <h3 class="font-display text-lg font-medium leading-snug">{job.role}</h3>
            <span class="font-mono text-[10.5px] text-subtext-light/60 dark:text-subtext-dark/60 whitespace-nowrap mt-1">{job.period}</span>
          </div>

          <p class="font-mono text-[10.5px] text-subtext-light/60 dark:text-subtext-dark/60 mb-3">{job.company}</p>

          <div class="flex flex-wrap gap-1.5 mb-3">
            {#each job.tags as tag}
              <span class="font-mono text-[10.5px] px-2 py-0.5 rounded-sm border {tagColor[tag] ?? 'tag-gray'}">
                {tag}
              </span>
            {/each}
          </div>

          <p class="text-sm text-subtext-light dark:text-subtext-dark leading-relaxed">{@html job.description}</p>
        </article>
      {/each}
    </div>
  {/if}
</section>

<section id="background" class="mb-24 scroll-mt-24">
  <h2 class="font-mono text-xs uppercase tracking-widest text-subtext-light dark:text-subtext-dark mb-6">Background</h2>
  <div class="grid gap-3 md:grid-cols-2">
    <article class="group border border-black/[0.07] dark:border-white/[0.07] rounded-sm p-4 transition-all duration-150 hover:border-black/15 dark:hover:border-white/15 hover:-translate-y-px md:col-span-2">
      <div class="flex justify-between items-baseline gap-4">
        <span class="text-[0.95rem] leading-snug">BITS Pilani Hyderabad, B.E. Computer Science</span>
        <span class="font-mono text-[10.5px] text-subtext-light/70 dark:text-subtext-dark/70 text-right shrink-0">CGPA 8.60 · 2024–Present</span>
      </div>
    </article>
    <article class="group border border-black/[0.07] dark:border-white/[0.07] rounded-sm p-4 transition-all duration-150 hover:border-black/15 dark:hover:border-white/15 hover:-translate-y-px">
      <div class="flex justify-between items-baseline gap-4">
        <span class="text-[0.95rem] leading-snug">JEE Mains</span>
        <span class="font-mono text-[10.5px] text-subtext-light/70 dark:text-subtext-dark/70 text-right shrink-0">98.6 percentile</span>
      </div>
    </article>
    <article class="group border border-black/[0.07] dark:border-white/[0.07] rounded-sm p-4 transition-all duration-150 hover:border-black/15 dark:hover:border-white/15 hover:-translate-y-px">
      <div class="flex justify-between items-baseline gap-4">
        <span class="text-[0.95rem] leading-snug">Class 12 · CBSE</span>
        <span class="font-mono text-[10.5px] text-subtext-light/70 dark:text-subtext-dark/70 text-right shrink-0">93.6%</span>
      </div>
    </article>
    <article class="group border border-black/[0.07] dark:border-white/[0.07] rounded-sm p-4 transition-all duration-150 hover:border-black/15 dark:hover:border-white/15 hover:-translate-y-px">
      <div class="flex justify-between items-baseline gap-4">
        <span class="text-[0.95rem] leading-snug">Class 10 · CBSE</span>
        <span class="font-mono text-[10.5px] text-subtext-light/70 dark:text-subtext-dark/70 text-right shrink-0">98.2%</span>
      </div>
    </article>
  </div>
</section>

<style>
  /* Tag color variants - defined here so Tailwind purge doesn't strip them */

  :global(.tag-amber) {
    background: rgba(250, 199, 117, 0.18);
    color: #854F0B;
    border-color: rgba(250, 199, 117, 0.55);
  }
  :global(.dark .tag-amber) {
    background: rgba(65, 36, 2, 0.6);
    color: #FAC775;
    border-color: rgba(133, 79, 11, 0.6);
  }

  :global(.tag-teal) {
    background: rgba(159, 225, 203, 0.18);
    color: #0F6E56;
    border-color: rgba(159, 225, 203, 0.55);
  }
  :global(.dark .tag-teal) {
    background: rgba(4, 52, 44, 0.6);
    color: #9FE1CB;
    border-color: rgba(15, 110, 86, 0.6);
  }

  :global(.tag-red) {
    background: rgba(247, 193, 193, 0.18);
    color: #A32D2D;
    border-color: rgba(247, 193, 193, 0.55);
  }
  :global(.dark .tag-red) {
    background: rgba(80, 19, 19, 0.6);
    color: #F7C1C1;
    border-color: rgba(163, 45, 45, 0.6);
  }

  :global(.tag-blue) {
    background: rgba(181, 212, 244, 0.18);
    color: #185FA5;
    border-color: rgba(181, 212, 244, 0.55);
  }
  :global(.dark .tag-blue) {
    background: rgba(4, 44, 83, 0.6);
    color: #B5D4F4;
    border-color: rgba(24, 95, 165, 0.6);
  }

  :global(.tag-green) {
    background: rgba(192, 221, 151, 0.18);
    color: #3B6D11;
    border-color: rgba(192, 221, 151, 0.55);
  }
  :global(.dark .tag-green) {
    background: rgba(23, 52, 4, 0.6);
    color: #C0DD97;
    border-color: rgba(59, 109, 17, 0.6);
  }

  :global(.tag-purple) {
    background: rgba(206, 203, 246, 0.18);
    color: #534AB7;
    border-color: rgba(206, 203, 246, 0.55);
  }
  :global(.dark .tag-purple) {
    background: rgba(38, 33, 92, 0.6);
    color: #CECBF6;
    border-color: rgba(83, 74, 183, 0.6);
  }

  :global(.tag-gray) {
    background: rgba(211, 209, 199, 0.18);
    color: #5F5E5A;
    border-color: rgba(211, 209, 199, 0.55);
  }
  :global(.dark .tag-gray) {
    background: rgba(44, 44, 42, 0.6);
    color: #D3D1C7;
    border-color: rgba(95, 94, 90, 0.6);
  }
</style>