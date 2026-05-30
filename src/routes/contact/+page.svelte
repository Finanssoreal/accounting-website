<script lang="ts">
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

	type FormState = 'idle' | 'sending' | 'sent' | 'error';
	let formState = $state<FormState>('idle');
	let name = $state('');
	let email = $state('');
	let company = $state('');
	let message = $state('');
	let plan = $state('profesional');

	async function handleSubmit(e: Event) {
		e.preventDefault();
		formState = 'sending';
		await new Promise((r) => setTimeout(r, 1800));
		formState = 'sent';
	}

	function resetForm() {
		name = '';
		email = '';
		company = '';
		message = '';
		plan = 'profesional';
		formState = 'idle';
	}

	const contactMethods = [
		{
			icon: Icons.phone,
			label: 'Teléfono',
			value: '+502 1234-5678',
			href: 'tel:+50212345678'
		},
		{
			icon: Icons.mail,
			label: 'Email',
			value: 'example@example.com',
			href: 'mailto:example@example.com'
		}
	];
</script>

<svelte:head>
	<title>ContaSync · Contacto</title>
</svelte:head>

<section id="contact" class="contact-section">
	<div class="contact-blob-1" aria-hidden="true"></div>
	<div class="contact-blob-2" aria-hidden="true"></div>

	<div class="contact-container">
		<div class="section-header reveal">
			<span class="section-label"><FontAwesomeIcon icon={Icons.mail} /> Contacto</span>
			<h2 class="section-title">
				¿Listo para transformar<br />
				<span class="gradient-text">tu contabilidad?</span>
			</h2>
			<p class="section-sub">
				Cuéntanos sobre tu negocio y te ayudamos a encontrar el plan ideal.
			</p>
		</div>

		<div class="contact-grid">
			<div class="contact-info reveal-left">
				<div class="contact-methods">
					{#each contactMethods as m}
						<a href={m.href} class="contact-method glass-card">
							<div class="method-icon"><FontAwesomeIcon icon={m.icon} /></div>
							<div>
								<div class="method-label">{m.label}</div>
								<div class="method-value">{m.value}</div>
							</div>
						</a>
					{/each}
				</div>

				<a
					href="https://wa.me/50212345678?text=Hola%2C+quiero+saber+más+sobre+FinanssoReal"
					target="_blank"
					rel="noopener noreferrer"
					class="wa-cta"
				>
					<FontAwesomeIcon icon={Icons.whatsapp} style="width: 2rem; height: 2rem;" />
					<span>Chatea por WhatsApp</span>
					<FontAwesomeIcon icon={Icons.arrowRight} />
				</a>
			</div>

			<div class="contact-form-wrap reveal-right">
				{#if formState === 'sent'}
					<div class="form-success glass-card">
						<div class="success-icon">
							<FontAwesomeIcon
								icon={Icons.circleCheck}
								style="width: 3rem; height: auto; color: var(--accent-cyan);"
							/>
						</div>
						<h3>¡Mensaje enviado!</h3>
						<p>Te contactaremos pronto. Revisa tu bandeja de entrada.</p>
						<button class="btn-outline" onclick={resetForm}>Enviar otro mensaje</button>
					</div>
				{:else}
					<form class="contact-form glass-card" onsubmit={handleSubmit} novalidate>
						<h3 class="form-title">Solicitar información</h3>

						<div class="form-row">
							<div class="form-group">
								<label for="contact-name">Nombre completo *</label>
								<input
									id="contact-name"
									type="text"
									bind:value={name}
									placeholder="John Doe"
									required
									autocomplete="name"
								/>
							</div>
							<div class="form-group">
								<label for="contact-email">Email de trabajo *</label>
								<input
									id="contact-email"
									type="email"
									bind:value={email}
									placeholder="johndoe@example.com"
									required
									autocomplete="email"
								/>
							</div>
						</div>

						<div class="form-group">
							<label for="contact-company">Empresa</label>
							<input
								id="contact-company"
								type="text"
								bind:value={company}
								placeholder="Mi Empresa"
								autocomplete="organization"
							/>
						</div>

						<div class="form-group">
							<label for="contact-plan">Plan de interés</label>
							<select id="contact-plan" bind:value={plan}>
								<option value="basico">Básico – Q149/mes</option>
								<option value="profesional">Profesional – Q499/mes</option>
								<option value="empresarial">Empresarial - Q999/mes</option>
							</select>
						</div>

						<div class="form-group">
							<label for="contact-message">Cuéntanos sobre tu empresa</label>
							<textarea
								id="contact-message"
								bind:value={message}
								rows="4"
								placeholder="¿Cuántas facturas generan al mes?"
							></textarea>
						</div>

						<button
							type="submit"
							class="btn-primary form-submit"
							disabled={formState === 'sending'}
						>
							{#if formState === 'sending'}
								Enviando <FontAwesomeIcon icon={Icons.spinner} class="spin" />
							{:else}
								Enviar mensaje <FontAwesomeIcon icon={Icons.arrowRight} />
							{/if}
						</button>
					</form>
				{/if}
			</div>
		</div>
	</div>
</section>

<style>
	.contact-section {
		position: relative;
		padding: 7rem 2rem;
		overflow: hidden;
	}

	.contact-blob-1 {
		position: absolute;
		width: 500px;
		height: 500px;
		border-radius: 50%;
		background: radial-gradient(circle, rgba(0, 240, 200, 0.12) 0%, transparent 65%);
		filter: blur(70px);
		left: -100px;
		top: 0;
		pointer-events: none;
		z-index: 0;
	}

	.contact-blob-2 {
		position: absolute;
		width: 400px;
		height: 400px;
		border-radius: 50%;
		background: radial-gradient(circle, rgba(120, 80, 255, 0.1) 0%, transparent 65%);
		filter: blur(60px);
		right: -80px;
		bottom: 0;
		pointer-events: none;
		z-index: 0;
	}

	.contact-container {
		position: relative;
		z-index: 1;
		max-width: 1200px;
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

	.contact-grid {
		display: grid;
		grid-template-columns: 1fr 1.4fr;
		gap: 3rem;
		width: 100%;
		align-items: start;
	}

	.contact-info {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
	}

	.contact-methods {
		display: flex;
		flex-direction: column;
		gap: 0.875rem;
	}

	.contact-method {
		display: flex;
		align-items: center;
		gap: 1rem;
		padding: 1.125rem 1.25rem;
		text-decoration: none;
		transition:
			border-color 0.2s,
			transform 0.2s;
	}

	.contact-method:hover {
		border-color: rgba(0, 240, 200, 0.25);
		transform: translateX(4px);
	}

	.method-icon {
		width: 2.75rem;
		height: 2.75rem;
		border-radius: 0.75rem;
		background: rgba(0, 240, 200, 0.1);
		display: flex;
		align-items: center;
		justify-content: center;
		color: var(--accent-cyan);
		flex-shrink: 0;
	}

	.method-label {
		font-size: 0.75rem;
		color: var(--text-muted);
		text-transform: uppercase;
		letter-spacing: 0.05em;
		font-weight: 600;
	}

	.method-value {
		font-family: var(--font-display);
		font-size: 0.9rem;
		font-weight: 500;
		color: var(--text-primary);
	}

	.wa-cta {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		padding: 1rem 1.5rem;
		border-radius: 9999px;
		background: #25d366;
		color: white;
		font-family: var(--font-display);
		font-weight: 600;
		font-size: 0.9375rem;
		text-decoration: none;
		transition:
			transform 0.2s,
			box-shadow 0.2s;
		box-shadow: 0 4px 20px rgba(37, 211, 102, 0.3);
	}

	.wa-cta:hover {
		transform: translateY(-3px);
		box-shadow: 0 8px 32px rgba(37, 211, 102, 0.5);
	}

	.contact-form {
		padding: 2.5rem;
		display: flex;
		flex-direction: column;
		gap: 1.25rem;
	}

	.form-title {
		font-size: 1.375rem;
		font-weight: 700;
		color: var(--text-primary);
		margin-bottom: 0.25rem;
	}

	.form-row {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 1rem;
	}

	.form-group {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
	}

	.form-group label {
		font-size: 0.8125rem;
		font-weight: 500;
		color: var(--text-secondary);
		letter-spacing: 0.01em;
	}

	.form-group input,
	.form-group select,
	.form-group textarea {
		background: rgba(255, 255, 255, 0.04);
		border: 1px solid var(--border-subtle);
		border-radius: 0.75rem;
		padding: 0.75rem 1rem;
		color: var(--text-primary);
		font-family: var(--font-body);
		font-size: 0.9375rem;
		outline: none;
		transition:
			border-color 0.2s,
			box-shadow 0.2s;
		resize: vertical;
		width: 100%;
	}

	.form-group input::placeholder,
	.form-group textarea::placeholder {
		color: var(--text-muted);
	}

	.form-group input:focus,
	.form-group select:focus,
	.form-group textarea:focus {
		border-color: var(--accent-cyan);
		box-shadow: 0 0 0 3px rgba(0, 240, 200, 0.12);
	}

	.form-group select option {
		background: #1a1a1a;
		color: var(--text-primary);
	}

	.form-submit {
		width: 100%;
		justify-content: center;
		padding: 0.875rem;
		font-size: 1rem;
		margin-top: 0.5rem;
	}

	.form-submit:disabled {
		opacity: 0.7;
		cursor: not-allowed;
	}

	.form-success {
		padding: 3rem 2.5rem;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1rem;
		text-align: center;
	}

	.success-icon {
		width: 5rem;
		height: 5rem;
		border-radius: 50%;
		background: rgba(0, 240, 200, 0.1);
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.form-success h3 {
		font-size: 1.5rem;
		font-weight: 700;
		color: var(--text-primary);
	}

	.form-success p {
		color: var(--text-secondary);
		max-width: 320px;
	}

	@media (max-width: 900px) {
		.contact-grid {
			grid-template-columns: 1fr;
		}
		.contact-section {
			padding: 5rem 1.25rem;
		}
	}

	@media (max-width: 480px) {
		.form-row {
			grid-template-columns: 1fr;
		}
		.contact-form {
			padding: 1.75rem;
		}
	}
</style>
