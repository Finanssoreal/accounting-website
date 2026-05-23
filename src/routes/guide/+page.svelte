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

	const steps = [
		{
			num: '01',
			title: 'Crea tu cuenta',
			desc: 'Registrate en segundos. Sin configuraciones complicadas solo tu correo y contraseña. Suscribete a tu plan idea con nuestra pasarela de pago QPayPro',
			icon: Icons.circleUser
		},
		{
			num: '02',
			title: 'Gestiona tus contribuyentes',
			desc: 'Automatización al crear el contribuyente como la importación de facturas y la categorización.',
			icon: Icons.cubes
		},
		{
			num: '03',
			title: 'Automatizado',
			desc: 'Automatización al crear el contribuyente como la importación de facturas y la categorización de la factura por su contexto para una declaración precisa y clara.',
			icon: Icons.adressBook
		},
		{
			num: '04',
			title: 'Maneja tu historial',
			desc: 'Accede a periodos antiguos para ver sus respectivas declaraciónes.',
			icon: Icons.timeLine
		}
	];

	const brands = [
		'Feel',
		'Excel',
		'Agencia virtual',
		'SAT',
		'RTU',
		'PDF',
		'ZIP',
		'POS',
		'Qpaypro',
		'Suscripciones mensuales',
		'Feel',
		'Excel',
		'Agencia virtual',
		'SAT',
		'RTU',
		'PDF',
		'ZIP',
		'POS',
		'Qpaypro',
		'Suscripciones mensuales'
	];
</script>

<svelte:head>
	<title>ContaSync · Cómo funciona</title>
</svelte:head>

<section id="guide" class="guide-section">
	<div class="guide-blob" aria-hidden="true"></div>

	<div class="guide-container">
		<div class="section-header reveal">
			<span class="section-label"><FontAwesomeIcon icon={Icons.bolt} /> Cómo funciona</span>
			<h2 class="section-title">
				De cero a contabilidad<br />
				<span class="gradient-text">en 4 pasos simples</span>
			</h2>
			<p class="section-sub">
				Sin instalaciones, sin consultores, sin complicaciones. Empieza hoy y ten tus libros
				al día esta misma semana.
			</p>
		</div>

		<div class="steps-grid">
			{#each steps as step, i}
				<div class="step-item reveal" style="animation-delay:{i * 0.15}s">
					{#if i < steps.length - 1}
						<div class="step-connector" aria-hidden="true"></div>
					{/if}

					<div class="step-number">{step.num}</div>

					<div class="step-icon">
						<FontAwesomeIcon icon={step.icon} />
					</div>

					<div class="step-text">
						<h3 class="step-title">{step.title}</h3>
						<p class="step-desc">{step.desc}</p>
					</div>
				</div>
			{/each}
		</div>

		<div class="integrations-section reveal">
			<p class="integrations-label">Se integra con las herramientas que ya usas</p>
			<div class="ticker-wrap integrations-ticker">
				<div class="ticker-content">
					{#each brands as brand}
						<span class="brand-chip">{brand}</span>
					{/each}
				</div>
			</div>
		</div>
	</div>
</section>

<style>
	.guide-section {
		position: relative;
		padding: 7rem 2rem;
		overflow: hidden;
	}

	.guide-blob {
		position: absolute;
		width: 600px;
		height: 600px;
		border-radius: 50%;
		background: radial-gradient(circle, rgba(0, 240, 200, 0.1) 0%, transparent 65%);
		filter: blur(70px);
		left: -200px;
		bottom: -100px;
		pointer-events: none;
		z-index: 0;
	}

	.guide-container {
		position: relative;
		z-index: 1;
		max-width: 1280px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 5rem;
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

	.steps-grid {
		display: grid;
		grid-template-columns: repeat(4, 1fr);
		gap: 2rem;
		width: 100%;
		position: relative;
	}

	.step-item {
		display: flex;
		flex-direction: column;
		align-items: center;
		text-align: center;
		gap: 1.25rem;
		position: relative;
		padding: 2.5rem 1.5rem;
		background: var(--bg-card);
		border: 1px solid var(--border-subtle);
		border-radius: var(--radius-card);
		backdrop-filter: blur(20px);
		transition:
			border-color 0.3s,
			transform 0.3s;
	}

	.step-item:hover {
		border-color: rgba(0, 240, 200, 0.25);
		transform: translateY(-4px);
	}

	.step-connector {
		display: none;
		position: absolute;
		top: 3rem;
		right: -1.5rem;
		width: 3rem;
		height: 1px;
		background: linear-gradient(90deg, var(--accent-cyan), var(--accent-violet));
		opacity: 0.4;
		z-index: 2;
	}

	@media (min-width: 900px) {
		.step-connector {
			display: block;
		}
	}

	.step-number {
		font-family: var(--font-display);
		font-size: 2.25rem;
		font-weight: 800;
		background: linear-gradient(135deg, var(--accent-cyan), var(--accent-violet));
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
		line-height: 1;
	}

	.step-icon {
		filter: drop-shadow(0 4px 24px rgba(0, 240, 200, 0.2));
		transition: transform 0.3s ease;
		height: 3rem;
		width: 3rem;
	}

	.step-icon :global(svg) {
		width: 100%;
		height: 100%;
		color: var(--accent-light-blue);
	}

	.step-item:hover .step-icon {
		transform: scale(1.08) translateY(-4px);
	}

	.step-title {
		font-size: 1.1rem;
		font-weight: 600;
		color: var(--text-primary);
	}

	.step-desc {
		font-size: 0.875rem;
		color: var(--text-secondary);
		line-height: 1.65;
	}

	.integrations-section {
		width: 100%;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1.25rem;
	}

	.integrations-label {
		font-size: 0.875rem;
		color: var(--text-muted);
		letter-spacing: 0.04em;
		text-transform: uppercase;
		font-weight: 500;
	}

	.integrations-ticker {
		width: 100%;
		mask-image: linear-gradient(90deg, transparent, black 10%, black 90%, transparent);
		-webkit-mask-image: linear-gradient(90deg, transparent, black 10%, black 90%, transparent);
	}

	.brand-chip {
		display: inline-flex;
		align-items: center;
		padding: 0.5rem 1.25rem;
		margin: 0 0.5rem;
		border-radius: 9999px;
		border: 1px solid var(--border-subtle);
		font-size: 0.875rem;
		font-weight: 500;
		color: var(--text-secondary);
		white-space: nowrap;
		background: rgba(255, 255, 255, 0.03);
		transition: border-color 0.2s;
	}

	.brand-chip:hover {
		border-color: var(--accent-cyan);
		color: var(--accent-cyan);
	}

	@media (max-width: 900px) {
		.steps-grid {
			grid-template-columns: repeat(2, 1fr);
		}
	}

	@media (max-width: 540px) {
		.steps-grid {
			grid-template-columns: 1fr;
		}
		.guide-section {
			padding: 5rem 1.25rem;
		}
	}
</style>
