<script>
	import { onMount } from 'svelte';

	let scrolled = false;
	let menuOpen = false;
	let scrollProgress = 0;

	const navLinks = [
		{ label: 'Características', href: '/features' },
		{ label: 'Cómo funciona', href: '/guide' },
		{ label: 'Precios', href: '/pricing' },
		{ label: 'FAQ', href: '/faq' },
		{ label: 'Contacto', href: '/contact' }
	];

	function handleScroll() {
		scrolled = window.scrollY > 20;
		const docHeight = document.documentElement.scrollHeight - window.innerHeight;
		scrollProgress = docHeight > 0 ? (window.scrollY / docHeight) * 100 : 0;
		const bar = document.getElementById('scroll-progress');
		if (bar) bar.style.width = scrollProgress + '%';
	}

	function closeMenu() {
		menuOpen = false;
	}

	onMount(() => {
		window.addEventListener('scroll', handleScroll, { passive: true });
		return () => window.removeEventListener('scroll', handleScroll);
	});
</script>

<div id="scroll-progress"></div>

<nav class="navbar-wrapper" class:scrolled aria-label="Navegación principal">
	<div class="nav-inner">
		<a href="/" class="nav-logo" aria-label="ContaSync - Inicio">
			<img alt="logo" src="/images/logo.png" style="width: auto; height: 3rem;" />
			<span class="logo-text">Conta<span class="gradient-text">Sync</span></span>
		</a>

		<ul class="nav-links" role="list">
			{#each navLinks as link}
				<li>
					<a href={link.href} class="nav-link">{link.label}</a>
				</li>
			{/each}
		</ul>

		<div class="nav-cta">
			<a href="/pricing" class="btn-primary btn-sm-nav">Ver planes</a>
		</div>

		<button
			class="hamburger"
			id="menu-toggle"
			aria-label="Abrir menú"
			aria-expanded={menuOpen}
			on:click={() => (menuOpen = !menuOpen)}
		>
			<span class="bar" class:open={menuOpen}></span>
			<span class="bar" class:open={menuOpen}></span>
			<span class="bar" class:open={menuOpen}></span>
		</button>
	</div>
</nav>

<div class="mobile-menu" class:open={menuOpen} role="dialog" aria-modal="true">
	<button class="mobile-close" aria-label="Cerrar menú" on:click={closeMenu}></button>
	<nav>
		<ul
			style="list-style:none; display:flex; flex-direction:column; align-items:center; gap:1.75rem;"
		>
			{#each navLinks as link}
				<li>
					<a href={link.href} class="mobile-nav-link" on:click={closeMenu}>
						{link.label}
					</a>
				</li>
			{/each}
		</ul>
	</nav>
	<div
		style="display:flex; flex-direction:column; gap:1rem; margin-top:2rem; width:100%; max-width:280px; padding: 0 1.5rem;"
	>
		<a href="/pricing" class="btn-outline" style="justify-content: center;" on:click={closeMenu}
			>Ver planes</a
		>
	</div>
</div>

<style>
	.navbar-wrapper {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		z-index: 900;
		padding: 1rem 0;
		transition:
			background 0.3s ease,
			backdrop-filter 0.3s ease,
			box-shadow 0.3s ease;
	}

	.navbar-wrapper.scrolled {
		background: rgba(10, 10, 10, 0.85);
		backdrop-filter: blur(8px);
		-webkit-backdrop-filter: blur(8px);
		box-shadow: 0 1px 0 rgba(255, 255, 255, 0.06);
	}

	.nav-inner {
		max-width: 1280px;
		margin: 0 auto;
		padding: 0 2rem;
		display: flex;
		align-items: center;
		gap: 2rem;
	}

	.nav-logo {
		display: flex;
		align-items: center;
		gap: 0.625rem;
		font-family: var(--font-display);
		font-size: 1.25rem;
		font-weight: 700;
		color: var(--text-primary);
		text-decoration: none;
	}

	.logo-text {
		letter-spacing: -0.02em;
	}

	.nav-links {
		display: flex;
		align-items: center;
		gap: 0.25rem;
		list-style: none;
		margin-left: auto;
	}

	.nav-link {
		padding: 0.5rem 0.875rem;
		border-radius: 0.5rem;
		font-size: 0.875rem;
		font-weight: 450;
		color: var(--text-secondary);
		transition:
			color 0.2s,
			background 0.2s;
		text-decoration: none;
	}

	.nav-link:hover {
		color: var(--text-primary);
		background: rgba(255, 255, 255, 0.05);
	}

	.nav-cta {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		flex-shrink: 0;
	}

	.btn-sm-nav {
		padding: 0.5rem 1.25rem;
		font-size: 0.875rem;
	}

	.hamburger {
		display: none;
		flex-direction: column;
		gap: 5px;
		padding: 0.5rem;
		margin-left: auto;
		cursor: pointer;
		background: none;
		border: none;
	}

	.bar {
		display: block;
		width: 24px;
		height: 2px;
		background: var(--text-primary);
		border-radius: 2px;
		transition:
			transform 0.3s ease,
			opacity 0.3s ease;
	}

	.bar:nth-child(1).open {
		transform: translateY(7px) rotate(45deg);
	}
	.bar:nth-child(2).open {
		opacity: 0;
	}
	.bar:nth-child(3).open {
		transform: translateY(-7px) rotate(-45deg);
	}

	.mobile-close {
		position: absolute;
		top: 1.5rem;
		right: 1.5rem;
		font-size: 1.5rem;
		color: var(--text-secondary);
		cursor: pointer;
		background: none;
		border: none;
		padding: 0.5rem;
	}

	.mobile-nav-link {
		font-family: var(--font-display);
		font-size: 1.5rem;
		font-weight: 600;
		color: var(--text-primary);
		text-decoration: none;
		transition: color 0.2s;
	}

	.mobile-nav-link:hover {
		color: var(--accent-cyan);
	}

	@media (max-width: 900px) {
		.nav-links,
		.nav-cta {
			display: none;
		}
		.hamburger {
			display: flex;
		}
	}
</style>
