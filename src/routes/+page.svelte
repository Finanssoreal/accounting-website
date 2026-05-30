<script>
	import { onMount } from 'svelte';
	import { FontAwesomeIcon } from '@fortawesome/svelte-fontawesome';
	import { Icons } from '$lib/icons/Icons';

	let mounted = false;
	onMount(() => {
		mounted = true;
	});

	const stats = [
		{ value: '95%', label: 'Menos errores manuales' },
		{ value: '24/7', label: 'Disponibilidad continua' },
		{ value: 'Facturas Electrónicas', label: 'Integración segura' }
	];
</script>

<svelte:head>
	<title>ContaSync · Contabilidad inteligente</title>
</svelte:head>

<div class="noise-overlay" aria-hidden="true"></div>

<section id="hero" class="hero-section">
	<div class="atmo atmo-1" aria-hidden="true"></div>
	<div class="atmo atmo-2" aria-hidden="true"></div>
	<div class="atmo atmo-3" aria-hidden="true"></div>

	<div class="grid-bg" aria-hidden="true"></div>

	<div class="hero-container">
		<div class="hero-content-left">
			<div class="badge-wrap fade-in-up" style="animation-delay:0.1s" class:visible={mounted}>
				<span class="section-label">
					<span
						style="width:6px;height:6px;border-radius:50%;background:var(--accent-cyan);display:inline-block;animation:pulse-glow 2s infinite;"
					></span>
					Próximamente · Sistema contable
				</span>
			</div>

			<h1 class="hero-title fade-in-up" style="animation-delay:0.25s">
				Automatiza tu<br />
				contabilidad<br />
				<span class="gradient-text">sin esfuerzo</span>
			</h1>

			<p class="hero-sub fade-in-up" style="animation-delay:0.4s">
				ContaSync centraliza ingresos, gastos y reportes fiscales en una sola plataforma.
				Cierra tus libros en minutos, no en días.
			</p>

			<div class="hero-actions fade-in-up" style="animation-delay:0.55s">
				<a href="/contact" class="btn-primary btn-lg">
					Contactar
					<FontAwesomeIcon icon={Icons.arrowRight} />
				</a>
			</div>

			<div class="hero-stats fade-in-up" style="animation-delay:0.85s">
				{#each stats as s}
					<div class="stat-item glass-card">
						<span class="stat-value gradient-text">{s.value}</span>
						<span class="stat-label">{s.label}</span>
					</div>
				{/each}
			</div>
		</div>

		<div class="hero-video-right float fade-in-up" style="animation-delay:1s">
			<div class="mockup-window glass-card">
				<div class="mockup-header">
					<span class="dot red"></span>
					<span class="dot yellow"></span>
					<span class="dot green"></span>
					<span class="mockup-title">Oficina contable · ContaSync</span>
				</div>
				<div class="video-container">
					<video autoplay muted loop playsinline class="hero-video">
						<source src="/video/hero_video.mp4" type="video/mp4" />
						Su navegador no soporta el tag de video.
					</video>
				</div>
			</div>
			<div class="floating-badge badge-top-right hero-badge pulse-glow">
				<FontAwesomeIcon icon={Icons.shield} />
				<span>Evita procesos manuales</span>
			</div>
			<div class="floating-badge badge-bottom-left hero-badge">
				<FontAwesomeIcon icon={Icons.tableCol} />
				<span>Ahorra tiempo con la automatización</span>
			</div>
			<div class="floating-badge badge-bottom-right hero-badge">
				<img src="/images/excel.svg" alt="excel-icon" width="24" height="24" />

				<span>Declara rápido</span>
			</div>
		</div>
	</div>
</section>

<style>
	.hero-section {
		position: relative;
		min-height: 100vh;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		overflow: hidden;
		padding: 8rem 2rem 4rem;
	}

	.atmo {
		position: absolute;
		border-radius: 50%;
		pointer-events: none;
		filter: blur(80px);
		z-index: 0;
	}

	.atmo-1 {
		width: 600px;
		height: 600px;
		background: radial-gradient(circle, rgba(0, 240, 200, 0.18) 0%, transparent 70%);
		top: -100px;
		left: -150px;
	}

	.atmo-2 {
		width: 500px;
		height: 500px;
		background: radial-gradient(circle, rgba(120, 80, 255, 0.22) 0%, transparent 70%);
		top: 10%;
		right: -100px;
	}

	.atmo-3 {
		width: 400px;
		height: 400px;
		background: radial-gradient(circle, rgba(0, 240, 200, 0.1) 0%, transparent 70%);
		bottom: 5%;
		left: 30%;
	}

	.grid-bg {
		position: absolute;
		inset: 0;
		z-index: 0;
		opacity: 0.035;
		background-image:
			linear-gradient(rgba(255, 255, 255, 0.5) 1px, transparent 1px),
			linear-gradient(90deg, rgba(255, 255, 255, 0.5) 1px, transparent 1px);
		background-size: 48px 48px;
	}

	.hero-container {
		position: relative;
		z-index: 10;
		max-width: 1200px;
		width: 100%;
		margin: 0 auto;
		display: grid;
		grid-template-columns: 1fr;
		align-items: center;
		text-align: center;
		gap: 3rem;
		padding: 0 1rem;
	}

	@media (min-width: 1024px) {
		.hero-container {
			grid-template-columns: 1.1fr 0.9fr;
			text-align: left;
			gap: 4rem;
			padding: 0;
		}
	}

	.hero-content-left {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1.75rem;
		width: 100%;
	}

	@media (min-width: 1024px) {
		.hero-content-left {
			align-items: flex-start;
		}
	}

	.hero-title {
		font-size: clamp(3rem, 8vw, 6rem);
		font-weight: 700;
		letter-spacing: -0.03em;
		line-height: 1.05;
	}

	@media (min-width: 1024px) {
		.hero-title {
			font-size: clamp(3rem, 4.5vw, 4.25rem);
		}
	}

	.hero-sub {
		max-width: 560px;
		font-size: 1.125rem;
		color: var(--text-secondary);
		line-height: 1.7;
	}

	.hero-actions {
		display: flex;
		gap: 1rem;
		flex-wrap: wrap;
		justify-content: center;
	}

	@media (min-width: 1024px) {
		.hero-actions {
			justify-content: flex-start;
		}
	}

	.btn-lg {
		padding: 0.875rem 2.25rem;
		font-size: 1rem;
	}

	.hero-stats {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 1rem;
		width: 100%;
		max-width: 800px;
	}

	.stat-item {
		padding: 1.25rem 1rem;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.25rem;
		text-align: center;
	}

	.stat-value {
		font-family: var(--font-display);
		font-size: 1.75rem;
		font-weight: 700;
	}

	.stat-label {
		font-size: 0.8125rem;
		color: var(--text-muted);
	}

	.hero-video-right {
		width: 100%;
		max-width: 600px;
		position: relative;
		margin: 0 auto;
	}

	.mockup-window {
		width: 100%;
		overflow: hidden;
		padding: 0;
		border-radius: 1rem;
	}

	.mockup-header {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		padding: 0.75rem 1rem;
		background: rgba(255, 255, 255, 0.03);
		border-bottom: 1px solid var(--border-subtle);
	}

	.dot {
		width: 12px;
		height: 12px;
		border-radius: 50%;
		display: inline-block;
	}

	.red {
		background: #ff5f57;
	}
	.yellow {
		background: #febc2e;
	}
	.green {
		background: #28c840;
	}

	.mockup-title {
		margin-left: 0.5rem;
		font-size: 0.75rem;
		color: var(--text-muted);
		font-family: var(--font-display);
	}

	.video-container {
		position: relative;
		width: 100%;
		aspect-ratio: 16 / 9;
		overflow: hidden;
		background: #000;
	}

	.hero-video {
		width: 100%;
		height: 100%;
		object-fit: cover;
		display: block;
	}

	.floating-badge {
		position: absolute;
		display: flex;
		align-items: center;
		gap: 0.5rem;
		padding: 0.625rem 1rem;
		font-size: 0.8rem;
		font-weight: 600;
		white-space: nowrap;
		border-radius: 2rem;
		z-index: 20;
	}

	.badge-top-right {
		top: -1.25rem;
		right: 1.5rem;
		color: var(--accent-cyan);
		animation: float 3s ease-in-out infinite;
	}

	.badge-bottom-left {
		bottom: -1rem;
		left: -1rem;
		color: var(--accent-cyan);
		animation: float 4s ease-in-out infinite reverse;
	}

	.badge-bottom-right {
		bottom: -1.25rem;
		right: -1.25rem;
		color: var(--accent-cyan);
		animation: float 4s ease-in-out infinite reverse;
	}

	@media (max-width: 768px) {
		.hero-stats {
			grid-template-columns: repeat(2, 1fr);
		}
		.floating-badge {
			display: none;
		}
	}

	@media (max-width: 480px) {
		.hero-title {
			font-size: 2.75rem;
		}
		.hero-stats {
			grid-template-columns: repeat(2, 1fr);
		}
	}
</style>
