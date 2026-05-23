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

	const faqs = [
		{
			q: '¿Necesito conocimientos contables para usar ContaSync?',
			a: 'No. ContaSync está diseñado para que cualquier dueño de negocio pueda usarlo. Se automatiza las categorizaciones y clasificaciones.'
		},
		{
			q: '¿Puedo migrar mis datos desde otro sistema contable?',
			a: 'Sí. Ofrecemos migración de archivos Excel/CSV o ZIP.'
		},
		{
			q: '¿Puedo cancelar en cualquier momento?',
			a: 'Sí, absolutamente. No hay penalizaciones por cancelación anticipada.'
		},
		{
			q: '¿Tienen soporte técnico?',
			a: 'Sí. Ofrecemos atención por chat y email.'
		},
		{
			q: '¿Qué pasarelas están soportados para la conciliación automática?',
			a: 'Usando la pasarela de Qpaypro nos aseguramos de manejar las suscripciónes de forma fácil, segura y automática.'
		}
	];
</script>

<svelte:head>
	<title>ContaSync · Preguntas y respuestas</title>
</svelte:head>

<section id="faq" class="faq-section">
	<div class="faq-blob" aria-hidden="true"></div>

	<div class="faq-container">
		<!-- Header -->
		<div class="section-header reveal">
			<span class="section-label"><FontAwesomeIcon icon={Icons.circleQuestion} /> FAQ</span>
			<h2 class="section-title">Preguntas frecuentes</h2>
			<p class="section-sub">
				¿No encuentras lo que buscas?
				<a href="/contact" style="color:var(--accent-cyan); text-decoration:underline;"
					>Escríbenos</a
				> y te respondemos en minutos.
			</p>
		</div>

		<div class="faq-list reveal">
			{#each faqs as item, i}
				<details class="faq-item" id="faq-{i}">
					<summary>
						<span>{item.q}</span>
						<span class="faq-icon" aria-hidden="true">
							<FontAwesomeIcon icon={Icons.plus} />
						</span>
					</summary>
					<div class="faq-body">{item.a}</div>
				</details>
			{/each}
		</div>

		<div class="faq-cta reveal glass-card">
			<div class="faq-cta-icon">
				<FontAwesomeIcon
					icon={Icons.comment}
					style="color: var(--accent-light-blue); height: 2rem; width: 2rem;"
				/>
			</div>
			<div>
				<h3
					style="font-family:var(--font-display); font-size:1.1rem; font-weight:600; margin-bottom:0.375rem;"
				>
					¿Aún tienes dudas?
				</h3>
				<p style="color:var(--text-secondary); font-size:0.9rem; line-height:1.6;">
					Mandanos un correo y te responderemos.
				</p>
			</div>
			<a href="/contact" class="btn-primary" style="flex-shrink:0; white-space:nowrap;">
				Hablar con expertos
			</a>
		</div>
	</div>
</section>

<style>
	.faq-section {
		position: relative;
		padding: 7rem 2rem;
		overflow: hidden;
	}

	.faq-blob {
		position: absolute;
		width: 600px;
		height: 600px;
		border-radius: 50%;
		background: radial-gradient(circle, rgba(120, 80, 255, 0.09) 0%, transparent 65%);
		filter: blur(70px);
		left: -150px;
		top: 50%;
		transform: translateY(-50%);
		pointer-events: none;
		z-index: 0;
	}

	.faq-container {
		position: relative;
		z-index: 1;
		max-width: 800px;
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
		max-width: 580px;
	}

	.section-title {
		font-size: clamp(2rem, 4.5vw, 3rem);
		font-weight: 700;
		letter-spacing: -0.025em;
		line-height: 1.1;
	}

	.section-sub {
		font-size: 1.0625rem;
		color: var(--text-secondary);
		line-height: 1.7;
	}

	.faq-list {
		width: 100%;
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
	}

	.faq-cta {
		width: 100%;
		padding: 2rem 2.25rem;
		display: flex;
		align-items: center;
		gap: 1.5rem;
		background: linear-gradient(135deg, rgba(0, 240, 200, 0.04), rgba(120, 80, 255, 0.04));
		border-color: rgba(0, 240, 200, 0.12);
	}

	.faq-cta-icon {
		width: 4rem;
		height: 4rem;
		border-radius: 1rem;
		background: linear-gradient(135deg, rgba(0, 240, 200, 0.15), rgba(120, 80, 255, 0.15));
		display: flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
	}

	@media (max-width: 640px) {
		.faq-cta {
			flex-direction: column;
			align-items: flex-start;
		}
		.faq-section {
			padding: 5rem 1.25rem;
		}
	}
</style>
