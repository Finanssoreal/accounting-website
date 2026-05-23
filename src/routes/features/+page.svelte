<script>
	import { Icons } from '$lib/icons/Icons';
	import { FontAwesomeIcon } from '@fortawesome/svelte-fontawesome';
	import { onMount } from 'svelte';
	onMount(() => {
		const observer = new IntersectionObserver(
			(entries) => {
				entries.forEach((entry) => {
					if (entry.isIntersecting) {
						entry.target.classList.add('visible');
						observer.unobserve(entry.target);
					}
				});
			},
			{ threshold: 0.1, rootMargin: '0px 0px -60px 0px' }
		);

		const revealEls = document.querySelectorAll('.reveal, .reveal-left, .reveal-right');
		revealEls.forEach((el) => observer.observe(el));

		return () => observer.disconnect();
	});

	const features = [
		{
			icon: Icons.tableCol,
			title: 'Sincronización Facturas Electrónicas',
			desc: 'Importa compras y ventas sin errores manuales.',
			accent: 'var(--accent-cyan)',
			tags: ['XML', 'PDF', 'ZIP']
		},
		{
			icon: Icons.signal,
			title: 'Filtro Inteligente',
			desc: 'Clasificación automática de movimientos entre bienes y servicios por categoria para reportes rápidos.',
			accent: 'var(--accent-violet)',
			tags: ['PDF', 'XML', 'CSV']
		},
		{
			icon: Icons.clock,
			title: 'Seguridad',
			desc: 'Protección de datos con altos estándares de resguardo y cifrado de grado bancario.',
			accent: '#f472b6',
			tags: ['AWS IAM', 'AWS IAM IDENTIFY CENTER']
		},
		{
			icon: Icons.circleCheck,
			title: 'Cumplimiento Fiscal',
			desc: 'Creamos tus contribuyentes con solo subir el RTU.',
			accent: '#34d399',
			tags: ['ISR', 'IVA', 'Establecimientos', 'Tipo de establecimiento']
		}
	];
</script>

<svelte:head>
	<title>ContaSync · Características</title>
</svelte:head>

<section id="features" class="section">
	<div class="features-blob" aria-hidden="true"></div>

	<div class="section-container">
		<div class="section-header reveal">
			<span class="section-label"><FontAwesomeIcon icon={Icons.star} /> Características</span>
			<h2 class="section-title">
				Todo lo que necesitas para<br />
				<span class="gradient-text">dominar tus finanzas</span>
			</h2>
			<p class="section-sub">
				Una suite completa diseñada para contadores modernos. Sin configuración compleja,
				sin curva de aprendizaje.
			</p>
		</div>

		<div class="features-grid">
			{#each features as feature, i}
				<article
					class="feature-card glass-card reveal"
					style="animation-delay:{i * 0.1}s; --card-accent:{feature.accent}"
				>
					<div class="feature-icon">
						<FontAwesomeIcon icon={feature.icon} />
					</div>

					<div class="feature-content">
						<h3 class="feature-title">{feature.title}</h3>
						<p class="feature-desc">{feature.desc}</p>
						<div class="feature-tags">
							{#each feature.tags as tag}
								<span class="feature-tag">{tag}</span>
							{/each}
						</div>
					</div>

					<div class="card-glow" aria-hidden="true"></div>
				</article>
			{/each}
		</div>

		<div class="features-cta reveal">
			<p style="color:var(--text-secondary); font-size:0.9375rem;">
				¿Necesitas algo específico?
			</p>
			<a href="/contact" class="btn-outline"
				>Habla con nosotros <FontAwesomeIcon icon={Icons.arrowRight} /></a
			>
		</div>
	</div>
</section>

<style>
	.section {
		position: relative;
		padding: 7rem 2rem;
		overflow: hidden;
	}

	.features-blob {
		position: absolute;
		width: 700px;
		height: 700px;
		border-radius: 50%;
		background: radial-gradient(circle, rgba(120, 80, 255, 0.12) 0%, transparent 65%);
		filter: blur(60px);
		right: -200px;
		top: -100px;
		pointer-events: none;
		z-index: 0;
	}

	.section-container {
		position: relative;
		z-index: 1;
		max-width: 1280px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 4rem;
	}

	.section-header {
		text-align: center;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1.25rem;
		max-width: 680px;
	}

	.section-title {
		font-size: clamp(2rem, 4.5vw, 3.25rem);
		font-weight: 700;
		letter-spacing: -0.025em;
		line-height: 1.1;
	}

	.section-sub {
		font-size: 1.0625rem;
		color: var(--text-secondary);
		line-height: 1.7;
	}

	.features-grid {
		display: grid;
		grid-template-columns: repeat(2, 1fr);
		gap: 1.5rem;
		width: 100%;
	}

	.feature-card {
		position: relative;
		padding: 2rem;
		display: flex;
		flex-direction: column;
		gap: 1.25rem;
		overflow: hidden;
		transition:
			transform 0.3s ease,
			box-shadow 0.3s ease;
	}

	.feature-card:hover {
		transform: translateY(-6px);
		box-shadow: 0 20px 60px rgba(0, 0, 0, 0.4);
	}

	.card-glow {
		position: absolute;
		inset: 0;
		background: radial-gradient(
			circle at 80% 20%,
			color-mix(in srgb, var(--card-accent) 15%, transparent),
			transparent 60%
		);
		pointer-events: none;
		opacity: 0;
		transition: opacity 0.3s ease;
	}

	.feature-card:hover .card-glow {
		opacity: 1;
	}

	.feature-icon {
		width: 2.5rem;
		height: 2.5rem;
		padding: 0.5rem;
		border-radius: 0.875rem;
		background: color-mix(in srgb, var(--card-accent) 15%, transparent);
		border: 1px solid color-mix(in srgb, var(--card-accent) 30%, transparent);
		display: flex;
		align-items: center;
		justify-content: center;
		color: var(--card-accent);
		flex-shrink: 0;
		transition: transform 0.3s ease;
	}

	.feature-icon :global(svg) {
		width: 100%;
		height: 100%;
	}

	.feature-card:hover .feature-icon {
		transform: scale(1.1) rotate(-3deg);
	}

	.feature-content {
		display: flex;
		flex-direction: column;
		gap: 0.625rem;
	}

	.feature-title {
		font-size: 1.125rem;
		font-weight: 600;
		color: var(--text-primary);
	}

	.feature-desc {
		font-size: 0.9rem;
		color: var(--text-secondary);
		line-height: 1.65;
	}

	.feature-tags {
		display: flex;
		gap: 0.5rem;
		flex-wrap: wrap;
		margin-top: 0.25rem;
	}

	.feature-tag {
		padding: 0.25rem 0.75rem;
		border-radius: 9999px;
		font-size: 0.75rem;
		font-weight: 600;
		background: color-mix(in srgb, var(--card-accent) 12%, transparent);
		color: var(--card-accent);
		border: 1px solid color-mix(in srgb, var(--card-accent) 25%, transparent);
	}

	.features-cta {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1rem;
	}

	@media (max-width: 1024px) {
		.features-grid {
			grid-template-columns: repeat(2, 1fr);
		}
	}

	@media (max-width: 640px) {
		.features-grid {
			grid-template-columns: 1fr;
		}
		.section {
			padding: 5rem 1.25rem;
		}
	}
</style>
