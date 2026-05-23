<script>
	import { Icons } from '$lib/icons/Icons';
	import { FontAwesomeIcon } from '@fortawesome/svelte-fontawesome';

	const currentYear = new Date().getFullYear();
</script>

<footer class="footer">
	<div class="footer-brand">
		<a href="/" class="footer-logo" aria-label="FinanssoReal">
			<img alt="logo" src="/images/logo.png" style="width: auto; height: 32px;" />
			<span
				style="font-family:var(--font-display); font-weight:700; font-size:1.125rem; letter-spacing:-0.02em;"
			>
				Conta<span class="gradient-text">Sync</span>
			</span>
		</a>
		<p class="footer-tagline">
			La plataforma contable más avanzada. Automatiza. Cumple. Crece.
		</p>
		<div class="footer-badges">
			<span class="footer-badge">
				<FontAwesomeIcon icon={Icons.shield} style="color: var(--accent-cyan);" />
				AWS IAM
			</span>
			<span class="footer-badge">
				<FontAwesomeIcon icon={Icons.lock} style="color: var(--accent-cyan);" />
				AWS IAM IDENTIFY CENTER
			</span>
		</div>
	</div>
	<div class="footer-bottom">
		<div class="footer-bottom-inner">
			<p class="footer-copy">
				© {currentYear} ContaSync. Todos los derechos reservados.
			</p>
			<div class="footer-bottom-links">
				<a href="/" class="footer-link">Privacidad</a>
				<span class="footer-sep">·</span>
				<a href="/" class="footer-link">Términos</a>
				<span class="footer-sep">·</span>
				<a href="/" class="footer-link">Cookies</a>
			</div>
		</div>
	</div>
</footer>

<style>
	.footer {
		position: relative;
		background: var(--bg-surface);
		border-top: 1px solid var(--border-subtle);
	}

	.footer-brand {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1rem;
		padding: 2rem;
	}

	.footer-logo {
		display: flex;
		align-items: center;
		gap: 0.625rem;
		text-decoration: none;
		color: var(--text-primary);
	}

	.footer-tagline {
		font-size: 0.9rem;
		color: var(--text-secondary);
		line-height: 1.6;
		max-width: 280px;
	}

	.footer-badges {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem;
	}

	.footer-badge {
		display: inline-flex;
		align-items: center;
		gap: 0.375rem;
		padding: 0.3rem 0.75rem;
		border-radius: 9999px;
		border: 1px solid rgba(0, 240, 200, 0.2);
		background: rgba(0, 240, 200, 0.06);
		color: var(--text-secondary);
		font-size: 0.75rem;
		font-weight: 500;
	}

	.footer-link {
		font-size: 0.875rem;
		color: var(--text-secondary);
		text-decoration: none;
		transition: color 0.2s;
	}

	.footer-link:hover {
		color: var(--accent-cyan);
	}

	.footer-bottom {
		border-top: 1px solid var(--border-subtle);
		padding: 1.5rem 2rem;
	}

	.footer-bottom-inner {
		max-width: 1280px;
		margin: 0 auto;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
		flex-wrap: wrap;
	}

	.footer-copy {
		font-size: 0.8125rem;
		color: var(--text-muted);
	}

	.footer-bottom-links {
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}

	.footer-sep {
		color: var(--text-muted);
	}

	@media (max-width: 1024px) {
		.footer-brand {
			grid-column: 1 / -1;
			max-width: 360px;
		}
	}

	@media (max-width: 640px) {
		.footer-brand {
			grid-column: 1 / -1;
		}
	}
</style>
