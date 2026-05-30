<script lang="ts">
	import { Icons } from '$lib/icons/Icons';
	import { FontAwesomeIcon } from '@fortawesome/svelte-fontawesome';
	let billing = $state<'mensual' | 'anual'>('mensual');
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

	interface Plan {
		id: string;
		name: string;
		desc: string;
		priceMonthly: number | null;
		priceAnnual: number | null;
		badge: string | null;
		featured: boolean;
		cta: string;
		ctaHref: string;
		features: string[];
		missing: string[];
	}

	const plans: Plan[] = [
		{
			id: 'basico',
			name: 'Básico',
			desc: 'Ideal para contadores independientes que inician su práctica.',
			priceMonthly: 149,
			priceAnnual: 1500,
			badge: null,
			featured: false,
			cta: 'Empezar ahora',
			ctaHref: '/contact',
			features: [
				'1,000 análisis/mes',
				'Hasta 10 contribuyentes',
				'Filtrádo básico',
				'Plantillas básicas',
				'Exportación a PDF/Excel'
			],
			missing: []
		},
		{
			id: 'profesional',
			name: 'Profesional',
			desc: 'Perfecto para despachos contables pequeños y medianos.',
			priceMonthly: 499,
			priceAnnual: 3000,
			badge: 'Más recomendado',
			featured: true,
			cta: 'Empezar ahora',
			ctaHref: '/contact',
			features: [
				'5,000 análisis/mes',
				'Hasta 50 contribuyentes',
				'Filtrado avanzado',
				'Reportes detallados',
				'Exportación masiva'
			],
			missing: []
		},
		{
			id: 'empresarial',
			name: 'Empresarial',
			desc: 'Solución completa para firmas contables grandes',
			priceMonthly: 999,
			priceAnnual: 5000,
			badge: null,
			featured: false,
			cta: 'Contactar ventas',
			ctaHref: '/contact',
			features: [
				'10,000 análisis/mes',
				'Hasta 100 contribuyentes',
				'Filtrado avanzado',
				'Facturación integrada',
				'Dashboard ejecutivo'
			],
			missing: []
		}
	];

	function activePrice(plan: Plan): number | null {
		if (!plan.priceMonthly) return null;
		return billing === 'mensual' ? plan.priceMonthly : plan.priceAnnual;
	}

	function savings(plan: Plan): number {
		if (!plan.priceMonthly || !plan.priceAnnual) return 0;
		return Math.round(((plan.priceMonthly - plan.priceAnnual) / plan.priceMonthly) * 100);
	}
</script>

<svelte:head>
	<title>ContaSync · Precios</title>
</svelte:head>

<section id="pricing" class="pricing-section">
	<div class="pricing-blob" aria-hidden="true"></div>

	<div class="pricing-container">
		<!-- Header -->
		<div class="section-header reveal">
			<span class="section-label">
				<FontAwesomeIcon icon={Icons.creditCard} />
				Precios</span
			>
			<h2 class="section-title">
				Planes transparentes,<br />
				<span class="gradient-text">sin sorpresas</span>
			</h2>
		</div>

		<!-- Billing toggle -->
		<div class="billing-toggle reveal">
			<span class:active-label={billing === 'mensual'}>Mensual</span>
			<button
				class="toggle-track"
				id="billing-toggle"
				aria-label="Cambiar periodo de facturación"
				onclick={() => (billing = billing === 'mensual' ? 'anual' : 'mensual')}
			>
				<span class="toggle-thumb" class:annual={billing === 'anual'}></span>
			</button>
			<span class:active-label={billing === 'anual'}>
				Anual
				<span class="savings-badge">Ahorra hasta 30%</span>
			</span>
		</div>

		<!-- Plans -->
		<div class="plans-grid reveal">
			{#each plans as plan}
				<div
					class="plan-card glass-card"
					class:pricing-card-featured={plan.featured}
					id="plan-{plan.id}"
				>
					<!-- Badge -->
					{#if plan.badge}
						<div class="plan-badge">{plan.badge}</div>
					{/if}

					<!-- Header -->
					<div class="plan-head">
						<h3 class="plan-name">{plan.name}</h3>
						<p class="plan-desc">{plan.desc}</p>
					</div>

					<!-- Price -->
					<div class="plan-price">
						{#if activePrice(plan) !== null}
							<span class="price-currency">GT Q</span>
							<span class="price-amount">{activePrice(plan)}</span>
							<span class="price-period">/ mes</span>
						{:else}
							<span class="price-custom">A medida</span>
						{/if}
						{#if billing === 'anual' && plan.priceAnnual}
							<span class="price-note"
								>facturado anualmente · ahorras {savings(plan)}%</span
							>
						{/if}
					</div>

					<!-- CTA -->
					<a
						href={plan.ctaHref}
						class={plan.featured ? 'btn-primary plan-cta' : 'btn-outline plan-cta'}
						style={plan.featured ? '' : ''}
					>
						{plan.cta}
					</a>

					<!-- Divider -->
					<div class="plan-divider"></div>

					<!-- Features -->
					<ul class="plan-features">
						{#each plan.features as feat}
							<li class="plan-feat">
								<FontAwesomeIcon icon={Icons.check} />
								{feat}
							</li>
						{/each}
						{#each plan.missing as miss}
							<li class="plan-feat missing">
								<FontAwesomeIcon icon={Icons.xmark} />
								{miss}
							</li>
						{/each}
					</ul>
				</div>
			{/each}
		</div>

		<!-- Money-back -->
		<div class="money-back reveal">
			<FontAwesomeIcon icon={Icons.shield} />
			<span>Cancela en cualquier momento</span>
		</div>
	</div>
</section>

<style>
	.pricing-section {
		position: relative;
		padding: 7rem 2rem;
		overflow: hidden;
	}

	.pricing-blob {
		position: absolute;
		width: 800px;
		height: 800px;
		border-radius: 50%;
		background: radial-gradient(circle, rgba(120, 80, 255, 0.1) 0%, transparent 65%);
		filter: blur(80px);
		left: 50%;
		top: 50%;
		transform: translate(-50%, -50%);
		pointer-events: none;
		z-index: 0;
	}

	.pricing-container {
		position: relative;
		z-index: 1;
		max-width: 1200px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 3.5rem;
	}

	.section-header {
		text-align: center;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1.25rem;
		max-width: 640px;
	}

	.section-title {
		font-size: clamp(2rem, 4.5vw, 3.25rem);
		font-weight: 700;
		letter-spacing: -0.025em;
		line-height: 1.1;
	}

	.billing-toggle {
		display: flex;
		align-items: center;
		gap: 1rem;
		font-family: var(--font-display);
		font-size: 0.9375rem;
		color: var(--text-secondary);
	}

	.active-label {
		color: var(--text-primary);
		font-weight: 600;
	}

	.toggle-track {
		position: relative;
		width: 52px;
		height: 28px;
		border-radius: 14px;
		background: rgba(255, 255, 255, 0.1);
		border: 1px solid var(--border-bright);
		cursor: pointer;
		transition: background 0.3s;
		flex-shrink: 0;
	}

	.toggle-track:focus-visible {
		outline: 2px solid var(--accent-cyan);
		outline-offset: 2px;
	}

	.toggle-thumb {
		position: absolute;
		top: 3px;
		left: 3px;
		width: 20px;
		height: 20px;
		border-radius: 50%;
		background: linear-gradient(135deg, var(--accent-cyan), var(--accent-violet));
		transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1);
		box-shadow: 0 0 10px rgba(0, 240, 200, 0.4);
	}

	.toggle-thumb.annual {
		transform: translateX(24px);
	}

	.savings-badge {
		display: inline-flex;
		padding: 0.2rem 0.6rem;
		border-radius: 9999px;
		background: rgba(0, 240, 200, 0.15);
		color: var(--accent-cyan);
		font-size: 0.75rem;
		font-weight: 600;
		margin-left: 0.5rem;
	}

	.plans-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 1.5rem;
		width: 100%;
		align-items: stretch;
	}

	.plan-card {
		position: relative;
		padding: 2.25rem 2rem;
		display: flex;
		flex-direction: column;
		gap: 1.25rem;
		transition: transform 0.3s ease;
	}

	.plan-card:hover {
		transform: translateY(-6px);
	}

	.plan-badge {
		position: absolute;
		top: -0.875rem;
		left: 50%;
		transform: translateX(-50%);
		padding: 0.3rem 1.25rem;
		border-radius: 9999px;
		background: linear-gradient(135deg, var(--accent-cyan), var(--accent-violet));
		color: #0a0a0a;
		font-family: var(--font-display);
		font-size: 0.8rem;
		font-weight: 700;
		white-space: nowrap;
		letter-spacing: 0.02em;
	}

	.plan-head {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
	}

	.plan-name {
		font-size: 1.375rem;
		font-weight: 700;
		color: var(--text-primary);
	}

	.plan-desc {
		font-size: 0.875rem;
		color: var(--text-secondary);
		line-height: 1.5;
	}

	.plan-price {
		display: flex;
		align-items: baseline;
		gap: 0.25rem;
		flex-wrap: wrap;
	}

	.price-currency {
		font-size: 1rem;
		color: var(--text-secondary);
		font-family: var(--font-display);
		align-self: flex-start;
		margin-top: 6px;
	}

	.price-amount {
		font-family: var(--font-display);
		font-size: 3rem;
		font-weight: 800;
		background: linear-gradient(135deg, var(--accent-cyan), var(--accent-violet));
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
		line-height: 1;
	}

	.price-period {
		font-size: 0.875rem;
		color: var(--text-secondary);
	}

	.price-custom {
		font-family: var(--font-display);
		font-size: 2rem;
		font-weight: 700;
		color: var(--text-primary);
	}

	.price-note {
		width: 100%;
		font-size: 0.75rem;
		color: var(--text-muted);
		margin-top: 0.25rem;
	}

	.plan-cta {
		width: 100%;
		justify-content: center;
		text-align: center;
	}

	.plan-divider {
		height: 1px;
		background: var(--border-subtle);
	}

	.plan-features {
		list-style: none;
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
	}

	.plan-feat {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		font-size: 0.9rem;
		color: var(--text-secondary);
	}

	.plan-feat :global(svg) {
		color: var(--accent-cyan);
	}

	.plan-feat.missing {
		opacity: 0.4;
	}

	.plan-feat.plan-feat.missing :global(svg) {
		color: var(--text-muted);
	}

	.money-back {
		display: flex;
		align-items: center;
		gap: 0.625rem;
		font-size: 0.875rem;
		color: var(--text-secondary);
	}

	.money-back :global(svg) {
		color: var(--accent-cyan);
	}

	@media (max-width: 1024px) {
		.plans-grid {
			grid-template-columns: 1fr;
			max-width: 480px;
		}
	}

	@media (max-width: 540px) {
		.pricing-section {
			padding: 5rem 1.25rem;
		}
	}
</style>
