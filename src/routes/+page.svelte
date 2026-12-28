<script>
	import OgMeta from '$lib/components/OgMeta.svelte';
</script>

<OgMeta title="The Wild Plot" description="Hand-drawn stories from real data about the lives we actually live." />

<main class="home">
	<section class="hero">
		<h1 class="hero-title">The Wild Plot</h1>
		<a href="/visual-essays" class="hero-btn">Explore</a>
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

	.hero-btn {
		position: relative;
		z-index: 1;
		margin-top: 48px;
		display: inline-flex;
		align-items: center;
		padding: 12px 36px;
		font-family: var(--font-body);
		font-size: 0.875rem;
		font-weight: 700;
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: #b5523b;
		border: 1.5px solid #b5523b;
		border-radius: var(--radius-pill);
		background: transparent;
		transition: background 0.2s ease, color 0.2s ease;
	}

	.hero-btn:hover {
		background: #b5523b;
		color: var(--bg);
	}

	.tagline {
		position: relative;
		z-index: 1;
		margin-top: 48px;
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
		margin-top: 48px;
	}

	@media (max-width: 640px) {
		.hero {
			min-height: auto;
			background-size: 140% auto;
			background-position: center top;
			background-color: var(--bg);
			justify-content: flex-start;
			padding: 135vw var(--gutter, 24px) 40px;
		}

		.hero-title {
			font-size: clamp(4rem, 18vw, 8rem);
			-webkit-text-stroke: 1px #23304a;
			letter-spacing: normal;
			color: #23304a;
		}

		.hero-btn {
			margin-top: 20px;
		}

		.tagline {
			margin-top: 20px;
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
