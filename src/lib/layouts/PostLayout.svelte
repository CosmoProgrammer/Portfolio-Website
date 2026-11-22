<script>
	import { page } from '$app/stores';

	export let title = '';
	export let subtitle = '';
	export let date = '';
</script>

<svelte:head>
	<title>{title} · Anirudh M</title>
	<meta name="description" content={subtitle} />
	<link rel="canonical" href={'https://voidemerald.vercel.app' + $page.url.pathname} />
</svelte:head>

<article class="max-w-3xl mx-auto px-2 md:px-4 py-8 text-gray-700 dark:text-gray-300">
	<header class="mb-12 pb-6 border-b border-gray-200 dark:border-gray-700">
		{#if title}
			<h1 class="text-3xl md:text-4xl font-bold text-gray-900 dark:text-white mb-2 leading-tight">{title}</h1>
		{/if}
		{#if subtitle}
			<h2 class="text-base md:text-lg font-normal text-gray-500 dark:text-gray-400 mb-2 leading-tight">{subtitle}</h2>
		{/if}
		{#if date}
			<time class="text-gray-500 dark:text-gray-400">{date}</time>
		{/if}
	</header>
	
	<div class="post-content">
		<slot />
	</div>
</article>

<style>
	.post-content :global(h2) {
		font-size: 1.5rem;
		font-weight: 600;
		margin-top: 2.5rem;
		margin-bottom: 1rem;
		padding-bottom: 0.5rem;
		border-bottom: 1px solid #e5e7eb;
	}

	:global(.dark) .post-content :global(h2) {
		color: #fff;
		border-bottom-color: #374151;
	}

	.post-content :global(h3) {
		font-size: 1.25rem;
		font-weight: 600;
		margin-top: 2rem;
		margin-bottom: 0.75rem;
	}

	:global(.dark) .post-content :global(h3) {
		color: #fff;
	}

	.post-content :global(h4) {
		font-size: 1.125rem;
		font-weight: 600;
		margin-top: 1.5rem;
		margin-bottom: 0.5rem;
	}

	:global(.dark) .post-content :global(h4) {
		color: #f3f4f6;
	}

	.post-content :global(h5),
	.post-content :global(h6) {
		font-size: 1rem;
		font-weight: 600;
		margin-top: 1rem;
		margin-bottom: 0.5rem;
	}

	:global(.dark) .post-content :global(h5),
	:global(.dark) .post-content :global(h6) {
		color: #e5e7eb;
	}

	.post-content :global(p) {
		margin: 1rem 0;
		line-height: 1.75;
	}

	.post-content :global(a) {
		color: #111827;
		text-decoration: none;
		font-weight: 500;
		position: relative;
		display: inline;
		background-image: linear-gradient(currentColor, currentColor);
		background-size: 0% 1px;
		background-repeat: no-repeat;
		background-position: left bottom;
		transition: background-size 0.3s ease;
	}

	.post-content :global(a:hover) {
		text-decoration: none;
		background-size: 100% 1px;
	}

	:global(.dark) .post-content :global(a) {
		color: #fff;
	}

	.post-content :global(ul) {
		margin: 1rem 0;
		padding-left: 1.5rem;
		list-style-type: disc;
	}

	.post-content :global(ol) {
		margin: 1rem 0;
		padding-left: 1.5rem;
		list-style-type: decimal;
	}

	.post-content :global(li) {
		margin: 0.5rem 0;
		display: list-item;
	}

	.post-content :global(ul ul) {
		list-style-type: circle;
	}

	.post-content :global(ul ul ul) {
		list-style-type: square;
	}

	.post-content :global(blockquote) {
		margin: 1.5rem 0;
		padding: 0.5rem 1rem;
		border-left: 4px solid #3b82f6;
		background: #eff6ff;
		border-radius: 0 0.5rem 0.5rem 0;
		font-style: italic;
		color: #4b5563;
	}

	:global(.dark) .post-content :global(blockquote) {
		background: rgba(59, 130, 246, 0.1);
		color: #d1d5db;
	}

	.post-content :global(blockquote p) {
		margin: 0;
	}

	.post-content :global(code) {
		background: #f3f4f6;
		padding: 0.125rem 0.375rem;
		border-radius: 0.25rem;
		font-size: 0.875em;
		font-family: ui-monospace, monospace;
	}

	:global(.dark) .post-content :global(code) {
		background: #1f2937;
	}

	.post-content :global(pre) {
		background: #f3f4f6;
		padding: 1rem;
		border-radius: 0.5rem;
		overflow-x: auto;
		margin: 1.5rem 0;
		border: 1px solid #e5e7eb;
	}

	:global(.dark) .post-content :global(pre) {
		background: #1f2937;
		border-color: #374151;
	}

	.post-content :global(pre code) {
		background: none;
		padding: 0;
		font-size: 0.875rem;
		line-height: 1.5;
	}

	.post-content :global(table) {
		width: 100%;
		border-collapse: collapse;
		margin: 1.5rem 0;
		font-size: 0.875rem;
		display: block;
		overflow-x: auto;
	}

	.post-content :global(th),
	.post-content :global(td) {
		padding: 0.75rem 1rem;
		text-align: left;
		border: 1px solid #e5e7eb;
	}

	:global(.dark) .post-content :global(th),
	:global(.dark) .post-content :global(td) {
		border-color: #374151;
	}

	.post-content :global(th) {
		background: #f3f4f6;
		font-weight: 600;
	}

	:global(.dark) .post-content :global(th) {
		background: #1f2937;
		color: #fff;
	}

	.post-content :global(tr:nth-child(even)) {
		background: #f9fafb;
	}

	:global(.dark) .post-content :global(tr:nth-child(even)) {
		background: rgba(31, 41, 55, 0.5);
	}

	.post-content :global(strong) {
		font-weight: 600;
	}

	:global(.dark) .post-content :global(strong) {
		color: #fff;
	}

	.post-content :global(hr) {
		border: none;
		border-top: 1px solid #e5e7eb;
		margin: 2rem 0;
	}

	:global(.dark) .post-content :global(hr) {
		border-top-color: #374151;
	}

	.post-content :global(img) {
		max-width: 100%;
		height: auto;
		border-radius: 0.5rem;
		margin: 1.5rem 0;
	}
</style>
