<script>
	export let title = '';
	export let subtitle = '';
	export let open = false;

	function toggle() {
		open = !open;
	}
</script>

<div class="collapsible-card">
	<button 
		class="collapsible-header"
		onclick={toggle}
		aria-expanded={open}
	>
		<div class="collapsible-header-text">
			<span class="collapsible-title">{title}</span>
			{#if subtitle && !open}
				<p class="collapsible-subtitle">{subtitle}</p>
			{/if}
		</div>
		<svg 
			class="collapsible-chevron" 
			class:open
			xmlns="http://www.w3.org/2000/svg" 
			width="20" 
			height="20" 
			viewBox="0 0 24 24" 
			fill="none" 
			stroke="currentColor" 
			stroke-width="2" 
			stroke-linecap="round" 
			stroke-linejoin="round"
		>
			<polyline points="6 9 12 15 18 9"></polyline>
		</svg>
	</button>
	
	<div class="collapsible-content" class:open>
		<div class="collapsible-inner">
			<slot />
		</div>
	</div>
</div>

<style>
	.collapsible-card {
		margin: 1.5rem 0;
		border-radius: 0.75rem;
		border: 1px solid #e5e7eb;
		background: #f9fafb;
		overflow: hidden;
		transition: box-shadow 0.2s ease;
	}

	:global(.dark) .collapsible-card {
		border-color: #374151;
		background: #1f2937;
	}

	.collapsible-card:hover {
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
	}

	:global(.dark) .collapsible-card:hover {
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
	}

	.collapsible-header {
		width: 100%;
		display: flex;
		align-items: flex-start;
		justify-content: space-between;
		gap: 1rem;
		padding: 1rem 1.25rem;
		background: transparent;
		border: none;
		cursor: pointer;
		text-align: left;
		transition: background-color 0.2s ease;
	}

	.collapsible-header:hover {
		background: #f3f4f6;
	}

	.collapsible-header:focus-visible {
		outline-offset: -3px;
	}

	:global(.dark) .collapsible-header:hover {
		background: #374151;
	}

	.collapsible-header-text {
		flex: 1;
		min-width: 0;
	}

	.collapsible-title {
		font-size: 1.25rem;
		font-weight: 600;
		color: #111827;
		display: block;
	}

	:global(.dark) .collapsible-title {
		color: #fff;
	}

	.collapsible-subtitle {
		margin: 0.5rem 0 0 0;
		font-size: 0.95rem;
		color: #6b7280;
		line-height: 1.5;
	}

	:global(.dark) .collapsible-subtitle {
		color: #9ca3af;
	}

	.collapsible-chevron {
		flex-shrink: 0;
		margin-top: 0.25rem;
		color: #6b7280;
		transition: transform 0.3s ease;
	}

	:global(.dark) .collapsible-chevron {
		color: #9ca3af;
	}

	.collapsible-chevron.open {
		transform: rotate(180deg);
	}

	.collapsible-content {
		display: grid;
		grid-template-rows: 0fr;
		transition: grid-template-rows 0.3s ease;
	}

	.collapsible-content.open {
		grid-template-rows: 1fr;
	}

	.collapsible-inner {
		overflow: hidden;
		padding: 0 1.25rem;
	}

	.collapsible-content.open .collapsible-inner {
		padding: 0 1.25rem 1.25rem;
	}
</style>
