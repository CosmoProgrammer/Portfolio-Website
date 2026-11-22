<script lang="ts">
  import ContactLinks from '$lib/components/ContactLinks.svelte';

  interface Entry {
    title: string;
    location?: string;
    role: string;
    period?: string;
    description?: string;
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

  const interests = ["Graph neural networks", "Geometric deep learning", "Multi-agent RL", "Training dynamics of deep RL", "Efficient ML systems"];

  const sections: { heading: string; entries: Entry[] }[] = [
    {
      heading: 'Research',
      entries: [
        {
          title: "BITS Pilani, Hyderabad",
          role: "Undergraduate researcher with Prof. Paresh Saxena",
          period: "Apr 2026 – present",
          description: "Multi-agent deep RL for <strong>computation offloading</strong> in satellite-edge networks: why shared learners <strong>lose a policy they've already learnt</strong>, and how <strong>congestion information on a graph</strong> prevents it. This led to the AAMAS submission above (<strong>3,090 runs, 784K episodes</strong>).",
          tags: ["Reinforcement learning", "GNN"],
        },
        {
          title: "IIT Madras",
          role: "IASc–INSA–NASI Summer Research Fellow with Prof. N. R. Vadlamani",
          period: "Nov 2026 – present",
          description: "Integrating <strong>ParaView Catalyst</strong> into the group's Fortran compressible-flow CFD solver, so images and derived fields come straight from the solver's memory instead of the raw and heavy snapshots (about 30 GB each at production scale). Inside the production GPU solver (pitching aerofoil, 2 MPI ranks on 2 GPUs, 10,000 steps), it writes about <strong>1,000× less data</strong> (6.02 GB → 5.6 MB) for a <strong>3.8% runtime cost</strong>.",
          tags: ["HPC", "Scientific computing"],
        },
        {
          title: "IISc Bengaluru (RBCCPS)",
          role: "Research intern with Prof. Pandarasamy Arjunan",
          period: "Jun – Aug 2026",
          description: "Built a <strong>federated multi-task Mamba</strong> backbone (~830K parameters) over <strong>~1,300 buildings</strong>, doing anomaly detection and forecasting together. Sharing across tasks pulled the detector away from the centralised optimum (rank correlation 0.907), while per-task federated learning nearly recovered it (0.965). I traced this to a <strong>bias–variance trade-off rather than gradient conflict</strong> (the task gradients at the shared backbone were near-orthogonal), and wrote a closed-form model of partial parameter sharing, checked by Monte-Carlo simulation. Profiling showed the selective-scan step was launch-bound; a <strong>fused Triton kernel</strong> made each step about <strong>10× faster</strong> (200 → 22 ms) and a full federated run went from <strong>48 h to 3.3 h</strong>.",
          tags: ["Federated learning", "State-space models"],
        },
        {
          title: "BITS Pilani, Hyderabad",
          role: "Undergraduate researcher with Prof. Chittaranjan Hota",
          period: "Oct 2025 – Mar 2026",
          description: "Graph models for <strong>multimodal physiological signals</strong> (EEG, ECG, EMG) from wireless body-area networks, with PhD student Shreea Bose. I built a <strong>prior graph over the channels from physiology</strong> (spectral, spatial, EOG–frontal and respiratory edges); the prior-graph model <strong>beat MLP and fully connected GAT baselines</strong> on the PhysioNet 2018 Challenge data. The work got a <strong>dedicated GPU allocation</strong> from the institute.",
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
          description: "Building the <strong>DPDK/VPP</strong> user-space fast path for a hybrid VyOS router with SAI-programmed ASIC offload. It reaches <strong>24.81 Mpps on one core</strong> with 64-byte packets: batching took vectors per call from 1.01 to 137, about 18× fewer clocks per packet. A per-node <strong>clock-accounting model</strong> I built predicts throughput <strong>within 1%</strong> and punt cost within 4.6%. I found VPP's fixed <strong>500K-session ceiling</strong> in its reflexive ACL path and measured the exception path at 12–19× the fast-path cost, which makes offload admission the main constraint. I also traced periodic packet loss to <strong>server-firmware interrupts</strong> stalling every core for about 137 µs twice a second, and absorbed it by resizing the NIC receive ring, bringing loss down to <strong>0.00006%</strong>.",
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
          description: "A <strong>heterogeneous GNN</strong> that combines NYC taxi trips and subway ridership around Barclays Center to predict event-driven traffic surges. It has <strong>23% lower error</strong> than a traffic-only model (28% during events), catches <strong>all 17 NBA game nights</strong> in the test set about 80 minutes ahead, and also picks up <strong>unscheduled surges</strong> like concerts and New Year's Eve that it was never told about.",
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
  <div class="prose dark:prose-invert text-[0.95rem] md:text-[1rem] text-subtext-light dark:text-subtext-dark leading-relaxed font-light">
    <p class="mb-4">I'm a third-year CS undergrad at <strong>BITS Pilani, Hyderabad</strong>. I first got into Machine Learning in second year, but came across GNNs a bit later while trying to work with graphical data for a project.</p>
    <p class="mb-4">That led me to <strong>geometric deep learning</strong>: the idea that the structure and symmetries in data should help the model, not get engineered away in preprocessing. It's less "here's a bigger model" and more (in my opinion) a better way to think about what a model should know or care about.</p>
    <p class="mb-4">Right now most of my time goes into <strong>multi-agent RL</strong>. With <em>Prof. Paresh Saxena</em> I've been looking at shared deep Q-learners that learn a good offloading policy but then lose it, and at what stops that from happening. I also like working with systems; currently I'm building a <strong>packet-processing fast path</strong> for a router at <strong>Issquared</strong>, and putting <strong>in-situ visualisation</strong> into a CFD solver at <strong>IIT Madras</strong>.</p>
    <p class="mb-4">Next summer I'll be at <strong>Teradata</strong> as a software engineering intern.</p>
  </div>
  <div class="mt-6 flex flex-wrap gap-2">
    {#each interests as interest}
      <span class="font-mono text-xs px-2.5 py-1 rounded-sm border text-subtext-light dark:text-subtext-dark border-black/10 dark:border-white/10">
        {interest}
      </span>
    {/each}
  </div>
</section>

<section class="mb-16">
  <h2 class="font-mono text-xs uppercase tracking-widest text-subtext-light dark:text-subtext-dark mb-6">Education</h2>
  <article class="border border-black/[0.07] dark:border-white/[0.07] rounded-sm p-5 transition-all duration-150 hover:border-black/15 dark:hover:border-white/15 hover:-translate-y-px">
    <p class="text-[0.95rem] leading-snug"><strong>BITS Pilani, Hyderabad Campus</strong> · BE Computer Science · <strong>2024 – 2028</strong> (expected) · CGPA <strong>8.66</strong></p>
  </article>
</section>

<section class="mb-16">
  <h2 class="font-mono text-xs uppercase tracking-widest text-subtext-light dark:text-subtext-dark mb-6">Paper</h2>
  <article class="border border-black/[0.07] dark:border-white/[0.07] rounded-sm p-5 transition-all duration-150 hover:border-black/15 dark:hover:border-white/15 hover:-translate-y-px">
    <p class="font-mono text-xs text-subtext-light dark:text-subtext-dark mb-2"><strong>Under review · AAMAS 2027</strong></p>
    <p class="text-sm text-subtext-light dark:text-subtext-dark mb-1"><strong>Anirudh M</strong>, Chandrasekhar V, Paresh Saxena</p>
    <h3 class="font-display text-lg font-medium leading-snug mb-3"><em>Multi-agent deep RL for computation offloading in satellite-edge networks.</em></h3>
    <p class="text-sm text-subtext-light dark:text-subtext-dark leading-relaxed">Parameter-shared deep Q-learners learn a good offloading policy in all 110 runs, then <strong>lose it in 52.7%</strong> of them, and 44.5% end up costlier than processing every task locally. A <strong>GNN learner whose server nodes carry congestion information</strong> has <strong>no bad endpoints in 110 runs</strong> and cuts latency and energy cost by <strong>29.7%</strong>. With the architecture and weights held fixed, adding congestion information alone takes bad endpoints from 72.5% to 7.5% (40 paired runs).</p>
  </article>
</section>

{#each sections as section}
  <section class="mb-16">
    <h2 class="font-mono text-xs uppercase tracking-widest text-subtext-light dark:text-subtext-dark mb-6">{section.heading}</h2>
    <div class="space-y-4">
      {#each section.entries as entry}
        <article class="border border-black/[0.07] dark:border-white/[0.07] rounded-sm p-5 transition-all duration-150 hover:border-black/15 dark:hover:border-white/15 hover:-translate-y-px">
          <div>
            <h3 class="inline font-display text-lg leading-snug"><strong>{entry.title}</strong>{entry.location ?? ''}</h3>
            <p class="inline font-mono text-[10.5px] text-subtext-light dark:text-subtext-dark"> · <em>{entry.role}</em>{#if entry.period} · <strong>{entry.period}</strong>{/if}</p>
          </div>

          {#if entry.description}
            <p class="mt-3 text-sm text-subtext-light dark:text-subtext-dark leading-relaxed">{@html entry.description}</p>
          {/if}

          {#if entry.tags?.length}
            <div class="flex flex-wrap gap-1.5 mt-3">
              {#each entry.tags as tag}
                <span class="font-mono text-[10.5px] px-2 py-0.5 rounded-sm border {tagColor[tag]}">
                  {tag}
                </span>
              {/each}
            </div>
          {/if}

          {#if entry.href}
            <a href={entry.href} class="hover-underline inline-flex items-center gap-1 mt-3 font-mono text-[10.5px] text-subtext-light dark:text-subtext-dark hover:text-text-light dark:hover:text-text-dark transition-colors">
              Read the write-up
              <svg aria-hidden="true" width="9" height="9" viewBox="0 0 10 10" fill="none" stroke="currentColor" stroke-width="1.5">
                <path d="M1 9L9 1M9 1H3M9 1V7" />
              </svg>
            </a>
          {/if}
        </article>
      {/each}
    </div>
  </section>
{/each}

<section class="mb-16">
  <h2 class="font-mono text-xs uppercase tracking-widest text-subtext-light dark:text-subtext-dark mb-6">Honours</h2>
  <ul class="space-y-2 text-sm text-subtext-light dark:text-subtext-dark" role="list">
    <li><strong>IASc–INSA–NASI Summer Research Fellowship</strong>, 2026 (placed at IIT Madras)</li>
    <li><strong>IIIT Bangalore SRIP</strong>, 2026: selected, declined for IISc</li>
  </ul>
</section>

<section class="mb-24">
  <h2 class="font-mono text-xs uppercase tracking-widest text-subtext-light dark:text-subtext-dark mb-6">Contact</h2>
  <div class="text-sm font-mono text-subtext-light dark:text-subtext-dark">
    <ContactLinks />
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