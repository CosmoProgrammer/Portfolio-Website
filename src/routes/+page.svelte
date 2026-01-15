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
  .slice(0, 3);

</script>

<section class="mb-24">
  <h1 class="font-display text-4xl md:text-5xl font-medium mb-8 leading-tight">
    Hi, I'm Anirudh. <br />
  </h1>
  <div class="prose dark:prose-invert prose-lg text-subtext-light dark:text-subtext-dark leading-relaxed font-light">
    <p class="mb-6">
      I'm a second-year CS student at <a href="https://www.bits-pilani.ac.in/hyderabad/" target="_blank" rel="noopener noreferrer" class="text-text-light dark:text-text-dark font-medium hover-underline no-underline">BITS Pilani, Hyderabad Campus</a>. These days, you can find me watching 2 hour video essays on Elder Scrolls lore.
    </p>
  </div>
</section>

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
          <div class="flex items-center gap-3 text-xs font-mono text-subtext-light/60 dark:text-subtext-dark/60">
            <span>{article.date}</span>
            <span>•</span>
            <span>{article.readTime}</span>
          </div>
        </a>
      </article>
    {/each}

    {#if articles.length === 0}
      <p class="text-subtext-light/50 italic text-sm">No articles found yet.</p>
    {/if}
  </div>

  <div class="mt-8">
    <a class="inline-flex items-center gap-1 text-sm font-medium border-b border-black dark:border-white pb-0.5 hover:opacity-60 transition-opacity" href="/blog">
      View Archive <span class="material-icons text-sm" style="font-size: 14px;">arrow_forward</span>
    </a>
  </div>
</section>
