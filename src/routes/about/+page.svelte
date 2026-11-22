<script lang="ts">
  interface Entry {
    title: string;
    location?: string;
    role: string;
    period?: string;
    description?: string;
    bullets?: string[];
    tags?: string[];
    href?: string;
  }

  const tagColor: Record<string, string> = {
    'Reinforcement learning': 'tag-red',
    'GNN': 'tag-amber',
    'HPC': 'tag-blue',
    'Scientific computing': 'tag-purple',
    'Federated learning': 'tag-green',
    'State-space models': 'tag-purple',
    'Self-supervised': 'tag-teal',
    'Networking': 'tag-blue',
    'Systems': 'tag-gray',
    'Web development': 'tag-teal',
    'Heterogeneous GNN': 'tag-amber',
    'Spatio-temporal': 'tag-blue',
    'SvelteKit': 'tag-red',
    'PocketBase': 'tag-green',
    'Docker': 'tag-blue',
    'Redis': 'tag-red',
    'AWS S3': 'tag-amber',
  };

  const interestColor: Record<string, string> = {
    'Graph neural networks': 'tag-amber',
    'Geometric deep learning': 'tag-purple',
    'Multi-agent RL': 'tag-red',
    'Training dynamics of deep RL': 'tag-teal',
    'Efficient ML systems': 'tag-blue',
  };

  const interests = ["Graph neural networks", "Geometric deep learning", "Multi-agent RL", "Training dynamics of deep RL", "Efficient ML systems"];

  const sections: { heading: string; entries: Entry[] }[] = [
    {
      heading: 'Research',
      entries: [
        {
          title: "BITS Pilani, Hyderabad",
          role: "Undergraduate researcher with Prof. Paresh Saxena",
          period: "Apr 2026 – present",
          bullets: ["Multi-agent deep RL for <strong>computation offloading</strong> in satellite-edge networks: why shared learners <strong>lose a policy they've already learnt</strong>, and how <strong>congestion information on a graph</strong> prevents it.", "This led to the AAMAS submission above (<strong>3,090 runs, 784K episodes</strong>)."],
          tags: ["Reinforcement learning", "GNN"],
        },
        {
          title: "IIT Madras",
          role: "IASc–INSA–NASI Summer Research Fellow with Prof. N. R. Vadlamani",
          period: "Nov 2026 – present",
          bullets: ["Integrating <strong>ParaView Catalyst</strong> into the group's Fortran compressible-flow CFD solver, so images and derived fields come straight from the solver's memory instead of the raw and heavy snapshots (about 30 GB each at production scale).", "Inside the production GPU solver (pitching aerofoil, 2 MPI ranks on 2 GPUs, 10,000 steps), it writes about <strong>1,000× less data</strong> (6.02 GB → 5.6 MB) for a <strong>3.8% runtime cost</strong>."],
          tags: ["HPC", "Scientific computing"],
        },
        {
          title: "IISc Bengaluru (RBCCPS)",
          role: "Research intern with Prof. Pandarasamy Arjunan",
          period: "Jun – Aug 2026",
          bullets: ["Built a <strong>federated multi-task Mamba</strong> backbone (~830K parameters) over <strong>~1,300 buildings</strong>, doing anomaly detection and forecasting together.", "Sharing across tasks pulled the detector away from the centralised optimum (rank correlation 0.907), while per-task federated learning nearly recovered it (0.965).", "Traced this to a <strong>bias–variance trade-off rather than gradient conflict</strong> (the task gradients at the shared backbone were near-orthogonal), and wrote a closed-form model of partial parameter sharing, checked by Monte-Carlo simulation.", "Profiling showed the selective-scan step was launch-bound; a <strong>fused Triton kernel</strong> made each step about <strong>10× faster</strong> (200 → 22 ms) and a full federated run went from <strong>48 h to 3.3 h</strong>."],
          tags: ["Federated learning", "State-space models"],
        },
        {
          title: "BITS Pilani, Hyderabad",
          role: "Undergraduate researcher with Prof. Chittaranjan Hota",
          period: "Oct 2025 – Mar 2026",
          bullets: ["Graph models for <strong>multimodal physiological signals</strong> (EEG, ECG, EMG) from wireless body-area networks, with PhD student Shreea Bose.", "Built a <strong>prior graph over the channels from physiology</strong> (spectral, spatial, EOG–frontal and respiratory edges); the prior-graph model <strong>beat MLP and fully connected GAT baselines</strong> on the PhysioNet 2018 Challenge data.", "The work got a <strong>dedicated GPU allocation</strong> from the institute."],
          tags: ["GNN", "Self-supervised"],
        },
      ],
    },
    {
      heading: 'Industry',
      entries: [
        {
          title: "Issquared Inc.",
          location: " (Westlake Village, CA)",
          role: "Systems engineering student consultant",
          period: "Aug 2026 – present",
          bullets: ["Building the <strong>DPDK/VPP</strong> user-space fast path for a hybrid VyOS router with SAI-programmed ASIC offload.", "Reaches <strong>24.81 Mpps on one core</strong> with 64-byte packets: batching took vectors per call from 1.01 to 137, about 18× fewer clocks per packet.", "A per-node <strong>clock-accounting model</strong> I built predicts throughput <strong>within 1%</strong> and punt cost within 4.6%.", "Found VPP's fixed <strong>500K-session ceiling</strong> in its reflexive ACL path, and measured the exception path at 12–19× the fast-path cost, which makes offload admission the main constraint.", "Traced periodic packet loss to <strong>server-firmware interrupts</strong> stalling every core for about 137 µs twice a second, and absorbed it by resizing the NIC receive ring, bringing loss down to <strong>0.00006%</strong>."],
          tags: ["Networking", "Systems"],
        },
        {
          title: "Teradata",
          role: "Incoming software engineering intern",
          period: "Summer 2027",
        },
        {
          title: "Walford Capitals LLP",
          role: "Software developer",
          period: "Mar – Jun 2025",
          description: "Sole developer of a <strong>real-time trading dashboard</strong> streaming ~50 live instruments at <strong>800–1,000 updates/sec</strong> with about <strong>200 ms</strong> from feed to screen (WebSockets, event-driven, React + Deno, shipped with Docker).",
          tags: ["Web development"],
        },
      ],
    },
    {
      heading: 'Projects',
      entries: [
        {
          title: "Urban event detection with heterogeneous GNNs",
          role: "Independent project",
          bullets: ["A <strong>heterogeneous GNN</strong> that combines NYC taxi trips and subway ridership around Barclays Center to predict event-driven traffic surges.", "<strong>23% lower error</strong> than a traffic-only model (28% during events), and catches <strong>all 17 NBA game nights</strong> in the test set about 80 minutes ahead.", "Also picks up <strong>unscheduled surges</strong> like concerts and New Year's Eve that it was never told about."],
          tags: ["Heterogeneous GNN", "Spatio-temporal"],
          href: "/blog/traffic-anomaly-detection",
        },
        {
          title: "Arena",
          role: "College fest web app",
          period: "Feb – Mar 2025",
          description: "The backend for the BITS Hyderabad fest app: <strong>300+ simultaneous WebSocket connections</strong> for live event updates, and a virtual-currency <strong>betting engine</strong> with odds pools and automatic payouts.",
          tags: ["SvelteKit", "PocketBase", "Docker"],
        },
        {
          title: "CRUxDrive",
          role: "Group file storage",
          period: "Nov – Dec 2024",
          description: "A file-storage system for groups, built on <strong>VoiDB</strong>, my own JSON-backed metadata store with an in-memory sorted index. <strong>Redis caching over S3</strong>, OAuth2 + JWT login and <strong>per-file AES encryption</strong>.",
          tags: ["Redis", "AWS S3"],
        },
      ],
    },
  ];

  type Tab = 'research' | 'industry' | 'projects';
  const tabs: { id: Tab; label: string }[] = [
    { id: 'research', label: 'Research' },
    { id: 'industry', label: 'Industry' },
    { id: 'projects', label: 'Projects' },
  ];
  let activeTab: Tab = $state('research');
  const byId = (id: Tab) => sections.find((x) => x.heading.toLowerCase() === id)!;

  function openTab(tab: Tab) {
    activeTab = tab;
    document.getElementById('work')?.scrollIntoView({ behavior: 'smooth', block: 'start' });
  }
  function goTo(id: string) {
    document.getElementById(id)?.scrollIntoView({ behavior: 'smooth', block: 'start' });
  }
  function onTabKey(e: KeyboardEvent, i: number) {
    if (e.key !== 'ArrowRight' && e.key !== 'ArrowLeft') return;
    const next = tabs[(i + (e.key === 'ArrowRight' ? 1 : tabs.length - 1)) % tabs.length].id;
    activeTab = next;
    document.getElementById(`tab-${next}`)?.focus();
  }
</script>

<svelte:head>
  <title>About · Anirudh M</title>
  <meta name="description" content="Research, papers and projects of Anirudh M: multi-agent RL, graph neural networks and ML systems." />
  <link rel="canonical" href="https://voidemerald.vercel.app/about" />
</svelte:head>

<section class="mb-16">
  <h1 class="font-display text-4xl md:text-5xl font-medium mb-8 leading-tight">
    About me.
  </h1>

  <div class="emph prose dark:prose-invert text-[0.95rem] md:text-[1rem] text-subtext-light dark:text-subtext-dark leading-relaxed font-light">
    <p class="mb-4">I'm a third-year CS undergrad at <a href="https://www.bits-pilani.ac.in/hyderabad/" target="_blank" rel="noopener noreferrer" class="text-text-light dark:text-text-dark font-medium hover-underline no-underline whitespace-nowrap">BITS Pilani, Hyderabad</a>. I first got into Machine Learning in second year, but came across GNNs a bit later while trying to work with graphical data for a project.</p>
    <p class="mb-4">That led me to <strong>geometric deep learning</strong>: the idea that the structure and symmetries in data should help the model, not get engineered away in preprocessing. It's less "here's a bigger model" and more (in my opinion) a better way to think about what a model should know or care about.</p>
    <p class="mb-4">Right now most of my time goes into <strong>multi-agent RL</strong>. With <em>Prof. Paresh Saxena</em> I've been looking at shared deep Q-learners that learn a good offloading policy but then lose it, and at what stops that from happening. I also like working with systems; currently I'm building a <strong>packet-processing fast path</strong> for a router at <a href="https://www.issquaredinc.com/" class="text-text-light dark:text-text-dark font-medium hover-underline no-underline whitespace-nowrap" target="_blank" rel="noopener noreferrer">Issquared</a>, and putting <strong>in-situ visualisation</strong> into a CFD solver at <a href="https://www.iitm.ac.in/" class="text-text-light dark:text-text-dark font-medium hover-underline no-underline whitespace-nowrap" target="_blank" rel="noopener noreferrer">IIT Madras</a>.</p>
    <p class="mb-4">Next summer I'll be at <a href="https://www.teradata.com/" class="text-text-light dark:text-text-dark font-medium hover-underline no-underline whitespace-nowrap" target="_blank" rel="noopener noreferrer">Teradata</a> as a software engineering intern.</p>
  </div>

  <div class="mt-6 flex flex-wrap items-center gap-2">
    <span class="font-mono text-[10.5px] uppercase tracking-widest text-subtext-light dark:text-subtext-dark mr-2">Selected work</span>
    <button type="button" onclick={() => goTo('paper')} class="pill">
      <span class="font-sans text-sm font-medium">Paper</span>
      <span class="font-mono text-[10px] uppercase tracking-widest">01</span>
    </button>
    {#each tabs as t}
      <button type="button" onclick={() => openTab(t.id)} class="pill">
        <span class="font-sans text-sm font-medium">{t.label}</span>
        <span class="font-mono text-[10px] uppercase tracking-widest">{String(byId(t.id).entries.length).padStart(2, '0')}</span>
      </button>
    {/each}
    <button type="button" onclick={() => goTo('background')} class="pill">
      <span class="font-sans text-sm font-medium">Background</span>
      <span class="font-mono text-[10px] uppercase tracking-widest">03</span>
    </button>
  </div>
</section>

<section class="mb-16">
  <h2 class="font-mono text-xs uppercase tracking-widest text-subtext-light dark:text-subtext-dark mb-4">Research Interests</h2>
  <div class="flex flex-wrap gap-2">
    {#each interests as interest}
      <span class="font-mono text-xs px-2.5 py-1 rounded-sm border {interestColor[interest] ?? 'tag-gray'}">
        {interest}
      </span>
    {/each}
  </div>
</section>

<section id="paper" class="mb-16 scroll-mt-24">
  <h2 class="font-mono text-xs uppercase tracking-widest text-subtext-light dark:text-subtext-dark mb-6">Paper</h2>
  <article class="card">
    <p class="font-mono text-[10.5px] uppercase tracking-widest text-subtext-light dark:text-subtext-dark mb-2">Under review · AAMAS 2027</p>
    <h3 class="font-sans text-base md:text-[1.05rem] font-semibold leading-snug mb-1">Multi-agent deep RL for computation offloading in satellite-edge networks</h3>
    <p class="font-mono text-[10.5px] text-subtext-light dark:text-subtext-dark mb-3"><strong class="text-text-light dark:text-text-dark">Anirudh M</strong>, Chandrasekhar V, Paresh Saxena</p>
    <div class="flex flex-wrap gap-1.5 mb-3">
      <span class="tag tag-red">Reinforcement learning</span>
      <span class="tag tag-amber">GNN</span>
    </div>
    <ul class="emph points text-sm text-subtext-light dark:text-subtext-dark leading-relaxed">
      <li>Parameter-shared deep Q-learners learn a good offloading policy in all 110 runs, then <strong>lose it in 52.7%</strong> of them; 44.5% end up costlier than processing every task locally.</li>
      <li>A <strong>GNN learner whose server nodes carry congestion information</strong> has <strong>no bad endpoints in 110 runs</strong> and cuts latency and energy cost by <strong>29.7%</strong>.</li>
      <li>With the architecture and weights held fixed, adding congestion information alone takes bad endpoints from <strong>72.5% to 7.5%</strong> (40 paired runs).</li>
    </ul>
  </article>
</section>

<section id="work" class="mb-16 scroll-mt-24">
  <div class="flex gap-6 mb-6 border-b border-black/5 dark:border-white/5" role="tablist" aria-label="Work">
    {#each tabs as t, i}
      <button
        id="tab-{t.id}"
        type="button"
        role="tab"
        aria-selected={activeTab === t.id}
        aria-controls="panel-{t.id}"
        tabindex={activeTab === t.id ? 0 : -1}
        class="font-mono text-xs uppercase tracking-widest pb-3 border-b-[1.5px] transition-colors duration-150 cursor-pointer bg-transparent
          {activeTab === t.id
            ? 'text-text-light dark:text-text-dark border-text-light dark:border-text-dark'
            : 'text-subtext-light dark:text-subtext-dark border-transparent hover:text-text-light dark:hover:text-text-dark'}"
        onclick={() => (activeTab = t.id)}
        onkeydown={(e) => onTabKey(e, i)}
      >
        {t.label}
      </button>
    {/each}
  </div>

  {#each tabs as t}
    {#if activeTab === t.id}
      <div id="panel-{t.id}" role="tabpanel" aria-labelledby="tab-{t.id}" class="space-y-4">
        {#each byId(t.id).entries as entry}
          <article class="card group">
            {#if entry.href}
              <a href={entry.href} class="block">
                <div class="flex justify-between items-start gap-4 mb-1">
                  <h3 class="font-sans text-base md:text-[1.05rem] font-semibold leading-snug group-hover:text-subtext-light dark:group-hover:text-subtext-dark transition-colors">{entry.title}</h3>
                  {#if entry.period}<span class="font-mono text-[10.5px] text-subtext-light dark:text-subtext-dark whitespace-nowrap mt-1">{entry.period}</span>{/if}
                </div>
                <p class="font-mono text-[10.5px] text-subtext-light dark:text-subtext-dark mb-3"><em>{entry.role}</em></p>
                {#if entry.tags?.length}
                  <div class="flex flex-wrap gap-1.5 mb-3">
                    {#each entry.tags as tag}<span class="tag {tagColor[tag] ?? 'tag-gray'}">{tag}</span>{/each}
                  </div>
                {/if}
                {#if entry.description}<p class="emph text-sm text-subtext-light dark:text-subtext-dark leading-relaxed">{@html entry.description}</p>{/if}
                {#if entry.bullets}<ul class="emph points text-sm text-subtext-light dark:text-subtext-dark leading-relaxed">{#each entry.bullets as b}<li>{@html b}</li>{/each}</ul>{/if}
                <span class="inline-flex items-center gap-1 mt-3 font-mono text-[10.5px] text-subtext-light dark:text-subtext-dark">
                  Read the write-up
                  <svg aria-hidden="true" width="9" height="9" viewBox="0 0 10 10" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M1 9L9 1M9 1H3M9 1V7" /></svg>
                </span>
              </a>
            {:else}
              <div class="flex justify-between items-start gap-4 mb-1">
                <h3 class="font-sans text-base md:text-[1.05rem] font-semibold leading-snug">{entry.title}</h3>
                {#if entry.period}<span class="font-mono text-[10.5px] text-subtext-light dark:text-subtext-dark whitespace-nowrap mt-1">{entry.period}</span>{/if}
              </div>
              <p class="font-mono text-[10.5px] text-subtext-light dark:text-subtext-dark {entry.description || entry.bullets || entry.tags?.length ? 'mb-3' : ''}"><em>{entry.role}</em>{#if entry.location} · {entry.location.replace(/[()]/g, '').trim()}{/if}</p>
              {#if entry.tags?.length}
                <div class="flex flex-wrap gap-1.5 mb-3">
                  {#each entry.tags as tag}<span class="tag {tagColor[tag] ?? 'tag-gray'}">{tag}</span>{/each}
                </div>
              {/if}
              {#if entry.description}<p class="emph text-sm text-subtext-light dark:text-subtext-dark leading-relaxed">{@html entry.description}</p>{/if}
                {#if entry.bullets}<ul class="emph points text-sm text-subtext-light dark:text-subtext-dark leading-relaxed">{#each entry.bullets as b}<li>{@html b}</li>{/each}</ul>{/if}
            {/if}
          </article>
        {/each}
      </div>
    {/if}
  {/each}
</section>

<section id="background" class="mb-24 scroll-mt-24">
  <h2 class="font-mono text-xs uppercase tracking-widest text-subtext-light dark:text-subtext-dark mb-6">Background</h2>
  <div class="grid gap-3 md:grid-cols-2">
    <article class="card-sm md:col-span-2">
      <div class="flex flex-wrap justify-between items-baseline gap-x-4 gap-y-1">
        <span class="font-sans text-[0.95rem] font-semibold leading-snug">BITS Pilani, Hyderabad Campus · BE Computer Science</span>
        <span class="font-mono text-[10.5px] text-subtext-light dark:text-subtext-dark">CGPA <strong class="text-text-light dark:text-text-dark">8.66</strong> · 2024 – 2028 (expected)</span>
      </div>
    </article>
    <article class="card-sm">
      <div class="flex flex-col gap-1">
        <span class="font-sans text-[0.95rem] font-semibold leading-snug">IASc–INSA–NASI Summer Research Fellowship</span>
        <span class="font-mono text-[10.5px] text-subtext-light dark:text-subtext-dark">2026 · placed at IIT Madras</span>
      </div>
    </article>
    <article class="card-sm">
      <div class="flex flex-col gap-1">
        <span class="font-sans text-[0.95rem] font-semibold leading-snug">IIIT Bangalore SRIP</span>
        <span class="font-mono text-[10.5px] text-subtext-light dark:text-subtext-dark">2026 · selected, declined for IISc</span>
      </div>
    </article>
  </div>
</section>

<style>
  .points { list-style: none; padding: 0; margin: 0; display: grid; gap: 0.4rem; }
  .points li { position: relative; padding-left: 1rem; }
  .points li::before {
    content: ''; position: absolute; left: 0.2rem; top: 0.6em;
    width: 4px; height: 4px; border-radius: 9999px; background: currentColor; opacity: 0.55;
  }

  .card {
    display: block;
    border: 1px solid rgb(0 0 0 / 0.07);
    border-radius: 0.125rem;
    padding: 1.25rem;
    transition: border-color 150ms, transform 150ms;
  }
  .card-sm {
    border: 1px solid rgb(0 0 0 / 0.07);
    border-radius: 0.125rem;
    padding: 1rem;
    transition: border-color 150ms, transform 150ms;
  }
  .card:hover, .card-sm:hover { border-color: rgb(0 0 0 / 0.15); transform: translateY(-1px); }
  :global(.dark) .card, :global(.dark) .card-sm { border-color: rgb(255 255 255 / 0.07); }
  :global(.dark) .card:hover, :global(.dark) .card-sm:hover { border-color: rgb(255 255 255 / 0.15); }

  .pill {
    display: inline-flex; align-items: center; gap: 0.5rem;
    border-radius: 9999px; border: 1px solid rgb(0 0 0 / 0.1);
    padding: 0.375rem 0.75rem; cursor: pointer; background: transparent;
    color: var(--color-subtext-light); transition: color 150ms, border-color 150ms;
  }
  .pill:hover { border-color: rgb(0 0 0 / 0.2); color: var(--color-text-light); }
  :global(.dark) .pill { border-color: rgb(255 255 255 / 0.1); color: var(--color-subtext-dark); }
  :global(.dark) .pill:hover { border-color: rgb(255 255 255 / 0.2); color: var(--color-text-dark); }

  :global(.tag) {
    font-family: var(--font-mono); font-size: 10.5px; line-height: 1.5;
    padding: 0.125rem 0.5rem; border-radius: 0.125rem;
    border-width: 1px; border-style: solid;
  }
</style>
