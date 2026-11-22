<script lang="ts">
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

</script>

<svelte:head>
  <title>Blog · Anirudh M</title>
  <meta name="description" content="Write-ups on graph ML projects." />
  <link rel="canonical" href="https://voidemerald.vercel.app/blog" />
</svelte:head>

<section class="mb-20">
  <h2 class="font-mono text-xs uppercase tracking-widest text-subtext-light dark:text-subtext-dark mb-8">Latest Writing</h2>
  <div class="space-y-10">
    {#each articles as article}
      <article class="group cursor-pointer">
        <a class="block" href={article.url}>
          <h3 class="font-display text-xl font-medium mb-2 group-hover:text-subtext-light dark:group-hover:text-subtext-dark transition-colors">
            {article.title}
          </h3>
          <p class="text-subtext-light dark:text-subtext-dark mb-3 line-clamp-2">
            {article.excerpt}
          </p>
          <div class="flex items-center gap-3 text-xs font-mono text-subtext-light dark:text-subtext-dark">
            <span>{article.date}</span>
            <span>•</span>
            <span>{article.readTime}</span>
          </div>
        </a>
      </article>
    {/each}

    {#if articles.length === 0}
      <p class="text-subtext-light dark:text-subtext-dark italic text-sm">No articles found yet.</p>
    {/if}
  </div>

</section>
