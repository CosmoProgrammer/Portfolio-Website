<script lang="ts">
  let { title, excerpt, date, readTime, url }: {
    title: string;
    excerpt: string;
    date: string;
    readTime: string;
    url: string;
  } = $props();
</script>

<article class="article-card group">
  <a class="block" href={url}>
    <div class="flex flex-wrap items-center gap-x-3 gap-y-1 mb-3 font-mono text-[10.5px] uppercase tracking-widest text-subtext-light dark:text-subtext-dark">
      <span>{date}</span>
      <span aria-hidden="true">·</span>
      <span>{readTime}</span>
    </div>
    <h3 class="font-sans text-base md:text-lg font-semibold leading-snug mb-2 group-hover:text-subtext-light dark:group-hover:text-subtext-dark transition-colors">
      {title}
    </h3>
    <p class="text-sm text-subtext-light dark:text-subtext-dark leading-relaxed line-clamp-2">
      {excerpt}
    </p>
    <span class="inline-flex items-center gap-1 mt-4 font-mono text-[10.5px] text-subtext-light dark:text-subtext-dark group-hover:text-text-light dark:group-hover:text-text-dark transition-colors">
      Read
      <svg aria-hidden="true" width="9" height="9" viewBox="0 0 10 10" fill="none" stroke="currentColor" stroke-width="1.5" class="transition-transform duration-150 group-hover:translate-x-0.5 group-hover:-translate-y-0.5"><path d="M1 9L9 1M9 1H3M9 1V7" /></svg>
    </span>
  </a>
</article>

<style>
  .article-card {
    border: 1px solid rgb(0 0 0 / 0.07);
    border-radius: 0.125rem;
    padding: 1.25rem;
    transition: border-color 150ms, transform 150ms;
  }
  .article-card:hover { border-color: rgb(0 0 0 / 0.15); transform: translateY(-1px); }
  :global(.dark) .article-card { border-color: rgb(255 255 255 / 0.07); }
  :global(.dark) .article-card:hover { border-color: rgb(255 255 255 / 0.15); }
</style>
