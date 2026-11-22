<script lang="ts">
  import ArticleCard from '$lib/components/ArticleCard.svelte';
  interface Frontmatter {
    title: string;
    subtitle?: string;
    date: string;
    readTime?: string;
  }

  interface Article {
    title: string;
    excerpt: string;
    date: string;
    readTime: string;
    url: string;
    timestamp: number;
  }

  const modules = import.meta.glob<{ metadata: Frontmatter }>('/src/routes/blog/*/+page.md', { eager: true });

  let articles: Article[] = Object.entries(modules).map(([path, mod]) => {
    const slug = path.split('/')[4];
    const meta = mod.metadata;
    const cleanDate = meta.date.replace(/(\d+)(st|nd|rd|th)/, '$1');
    const dateObj = new Date(cleanDate);

    return {
      title: meta.title,
      excerpt: meta.subtitle || 'No description available.',
      date: meta.date,
      readTime: meta.readTime || '5 min read',
      url: `/blog/${slug}`,
      timestamp: dateObj.getTime()
    };
  })
  .sort((a, b) => b.timestamp - a.timestamp)
  .slice(0, 3);

</script>

<svelte:head>
  <title>Anirudh M</title>
  <meta name="description" content="Third-year CS student at BITS Pilani, Hyderabad, working on graph ML and reinforcement learning." />
  <link rel="canonical" href="https://voidemerald.vercel.app/" />
</svelte:head>

<section class="mb-24">
  <h1 class="font-display text-4xl md:text-5xl font-medium mb-8 leading-tight">
    Hi! I'm Anirudh.
  </h1>
  <div class="emph prose dark:prose-invert prose-lg text-subtext-light dark:text-subtext-dark leading-relaxed font-light">
    <p class="mb-6">
      I'm a third-year Computer Science student at <a href="https://www.bits-pilani.ac.in/hyderabad/" target="_blank" rel="noopener noreferrer" class="text-text-light dark:text-text-dark font-medium hover-underline no-underline whitespace-nowrap">BITS Pilani, Hyderabad Campus</a>. My research interests include <strong>graph ML</strong> and <strong>reinforcement learning</strong>. When bored, you can find me watching 2-hour video essays on Elder Scrolls lore.
    </p>
  </div>
</section>

<section class="mb-20">
  <h2 class="font-mono text-xs uppercase tracking-widest text-subtext-light dark:text-subtext-dark mb-8">News</h2>
  <ul class="space-y-5" role="list">
    <li class="grid grid-cols-[4.75rem_1fr] sm:grid-cols-[5.5rem_1fr] gap-x-4 items-baseline">
      <span class="font-mono text-xs text-subtext-light dark:text-subtext-dark">Nov 2026</span>
      <p class="emph text-[0.95rem] text-subtext-light dark:text-subtext-dark leading-relaxed font-light">Started my <strong>IASc–INSA–NASI Summer Research Fellowship</strong> with <em>Prof. N. R. Vadlamani</em> at <a href="https://www.iitm.ac.in/" class="text-text-light dark:text-text-dark font-medium hover-underline no-underline whitespace-nowrap" target="_blank" rel="noopener noreferrer">IIT Madras</a>, putting in-situ visualisation into the group's CFD solver.</p>
    </li>
    <li class="grid grid-cols-[4.75rem_1fr] sm:grid-cols-[5.5rem_1fr] gap-x-4 items-baseline">
      <span class="font-mono text-xs text-subtext-light dark:text-subtext-dark">Oct 2026</span>
      <p class="emph text-[0.95rem] text-subtext-light dark:text-subtext-dark leading-relaxed font-light">Submitted my first paper, as first author, to <strong>AAMAS 2027</strong> (with <em>Chandrasekhar V</em> and <em>Prof. Paresh Saxena</em>).</p>
    </li>
    <li class="grid grid-cols-[4.75rem_1fr] sm:grid-cols-[5.5rem_1fr] gap-x-4 items-baseline">
      <span class="font-mono text-xs text-subtext-light dark:text-subtext-dark">Aug 2026</span>
      <p class="emph text-[0.95rem] text-subtext-light dark:text-subtext-dark leading-relaxed font-light">Began collaborating with <a href="https://www.issquaredinc.com/" class="text-text-light dark:text-text-dark font-medium hover-underline no-underline whitespace-nowrap" target="_blank" rel="noopener noreferrer">Issquared Inc.</a> on the packet-processing fast path of a high-throughput router.</p>
    </li>
    <li class="grid grid-cols-[4.75rem_1fr] sm:grid-cols-[5.5rem_1fr] gap-x-4 items-baseline">
      <span class="font-mono text-xs text-subtext-light dark:text-subtext-dark">Aug 2026</span>
      <p class="emph text-[0.95rem] text-subtext-light dark:text-subtext-dark leading-relaxed font-light">I'll be interning at <a href="https://www.teradata.com/" class="text-text-light dark:text-text-dark font-medium hover-underline no-underline whitespace-nowrap" target="_blank" rel="noopener noreferrer">Teradata</a> in summer 2027.</p>
    </li>
    <li class="grid grid-cols-[4.75rem_1fr] sm:grid-cols-[5.5rem_1fr] gap-x-4 items-baseline">
      <span class="font-mono text-xs text-subtext-light dark:text-subtext-dark">Jun 2026</span>
      <p class="emph text-[0.95rem] text-subtext-light dark:text-subtext-dark leading-relaxed font-light">Spent the summer at <a href="https://iisc.ac.in/" class="text-text-light dark:text-text-dark font-medium hover-underline no-underline whitespace-nowrap" target="_blank" rel="noopener noreferrer">IISc Bengaluru (RBCCPS)</a> with <em>Prof. Pandarasamy Arjunan</em>, on federated multi-task learning for building energy data.</p>
    </li>
  </ul>
</section>

<section class="mb-20">
  <h2 class="font-mono text-xs uppercase tracking-widest text-subtext-light dark:text-subtext-dark mb-8">Latest Writing</h2>
  
  <div class="space-y-4">
    {#each articles as article}
      <ArticleCard {...article} />
    {/each}

    {#if articles.length === 0}
      <p class="text-subtext-light dark:text-subtext-dark italic text-sm">No articles found yet.</p>
    {/if}
  </div>

  <div class="mt-8">
    <a class="inline-flex items-center gap-1 text-sm font-medium border-b border-black dark:border-white pb-0.5 hover:opacity-70 transition-opacity" href="/blog">
      View Archive <span class="material-icons text-sm" style="font-size: 14px;">arrow_forward</span>
    </a>
  </div>
</section>
