<script>
	import OgMeta from '$lib/components/OgMeta.svelte';
</script>

<OgMeta title="The Wild Plot" description="Hand-drawn stories from real data about the lives we actually live." />

<main class="home">
	<section class="hero">
		<h1 class="hero-title">The Wild Plot</h1>
		<p class="tagline">Hand-drawn stories from real data about the lives we actually live.</p>
		<div class="hero-rule"></div>
	</section>
</main>

<style>
	.hero {
		position: relative;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		min-height: 150vh;
		padding: 0 var(--gutter, 24px);
		text-align: center;
		background: url('/art/homepage-hero-trees1.png') center 15% / 90% auto no-repeat;
		background-color: var(--bg);
	}

	.hero-title {
		position: relative;
		z-index: 1;
		font-family: var(--font-display);
		font-size: clamp(4.5rem, 14vw, 12rem);
		line-height: 1;
		letter-spacing: 0.05em;
		color: #23304a;
		-webkit-text-stroke: 4px var(--bg);
		paint-order: stroke fill;
	}

	.tagline {
		position: relative;
		z-index: 1;
		margin-top: 24px;
		font-family: var(--font-display);
		font-size: clamp(1.25rem, 3vw, 1.75rem);
		line-height: 1.4;
		color: #23304a;
		-webkit-text-stroke: 3px var(--bg);
		paint-order: stroke fill;
		font-weight: 700;
		max-width: 540px;
		letter-spacing: 0.05em;
	}

	.hero-rule {
		position: relative;
		z-index: 1;
		width: 48px;
		height: 1px;
		background: var(--text-muted);
		margin-top: 40px;
	}

	.container {
		max-width: var(--max-width);
		margin: 0 auto;
		padding: 0 var(--gutter, 24px);
	}

	.section-eyebrow {
		display: block;
		margin-top: 80px;
		margin-bottom: 32px;
		font-size: 0.75rem;
		font-weight: 500;
		text-transform: uppercase;
		letter-spacing: 0.14em;
		color: var(--text-light);
	}

	@media (max-width: 640px) {
		.hero {
			min-height: auto;
			background-size: 100% auto;
			background-position: center top;
			background-color: var(--bg);
			justify-content: flex-start;
			padding: 90vw var(--gutter, 24px) 40px;
		}

		.hero-title {
			font-size: 7rem;
			-webkit-text-stroke: 0;
			letter-spacing: normal;
			color: #23304a;
		}

		.tagline {
			margin-top: 16px;
			-webkit-text-stroke: 0;
			font-size: 1.1rem;
			font-family: var(--font-body);
			font-weight: 400;
			letter-spacing: normal;
			padding: 0 24px;
		}

		.hero-rule {
			display: none;
		}
	}
</style>
