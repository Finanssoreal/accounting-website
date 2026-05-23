<script>
	import Footer from '$lib/components/landing/Footer.svelte';
	import Navbar from '$lib/components/landing/Navbar.svelte';
	import { FontAwesomeIcon } from '@fortawesome/svelte-fontawesome';
	import '../app.css';
	import { Icons } from '$lib/icons/Icons';

	let { children } = $props();
</script>

<div style="min-height:100vh; background:var(--bg-base); color:var(--text-primary);">
	<Navbar />

	<main id="main-content">
		{@render children()}
	</main>

	<Footer />

	<a
		href="https://wa.me/50212345678text=Hola%2C+quiero+información+sobre+ContaSync"
		class="whatsapp-fab"
		id="whatsapp-fab"
		aria-label="Contactar por WhatsApp"
		target="_blank"
		rel="noopener noreferrer"
	>
		<FontAwesomeIcon icon={Icons.whatsapp} />
	</a>
</div>
