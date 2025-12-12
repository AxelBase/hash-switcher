<script lang="ts">
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';
</script>

<svelte:head>
  <title>Terms & Conditions | Hash Algorithm Switcher</title>
  <meta name="description" content="Simple, fair, and transparent terms for a completely free, open-source, client-side hashing tool." />
  <meta property="og:title" content="Terms & Conditions | Hash Algorithm Switcher" />
  <meta property="og:description" content="Free to use. No tracking. MIT licensed. Built for everyone." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="terms-page">
  <div class="container py-5 px-4">
    <nav class="d-flex align-items-center mb-4" in:fly={{ y: -10, duration: 600 }}>
      <a href="{base}/" class="text-decoration-none small text-muted">
        <i class="bi bi-house-door me-1"></i>Home
      </a>
      <span class="mx-2 text-muted">/</span>
      <span class="small fw-medium text-muted">Terms & Conditions</span>
    </nav>

    <article class="glass-card prose" in:fly={{ y: 30, duration: 800, delay: 100 }}>
      <header class="text-center mb-5 pb-4 border-bottom border-opacity-25">
        <h1 class="display-5 fw-bold mb-3">Terms & Conditions</h1>
        <p class="h6 text-muted">Last Updated: December 12, 2025</p>
      </header>

      <section class="mb-5 text-center">
        <p class="lead mb-5">
          By using the <strong>Hash Algorithm Switcher</strong>, you agree to these simple, fair terms.
        </p>
      </section>

      <section class="mb-5">
        <h2 class="h3 fw-bold mb-4">1. Nature of the Tool</h2>
        <div class="glass-panel p-4 rounded-4">
          <p class="mb-0">
            <i class="bi bi-code-slash me-2"></i>
            This is <strong>100% client-side open-source software</strong>. No data ever leaves your device.
          </p>
        </div>
      </section>

      <section class="mb-5">
        <h2 class="h3 fw-bold mb-4">2. License to Use</h2>
        <div class="glass-panel p-4 rounded-4 text-center">
          <i class="bi bi-check-circle-fill text-success fs-1 mb-3"></i>
          <p class="fw-bold">Free for personal and commercial use • MIT License</p>
        </div>
      </section>

      <section class="mb-5">
        <h2 class="h3 fw-bold mb-4">3. No Warranty</h2>
        <div class="glass-panel p-4 rounded-4">
          <p>Provided “as is” without warranties. We use standard algorithms but do not guarantee suitability for high-security use.</p>
        </div>
      </section>

      <section class="mb-5">
        <h2 class="h3 fw-bold mb-4">4–8. Liability, Prohibited Uses, etc.</h2>
        <p class="text-center text-muted">
          Standard open-source terms apply: no liability, no illegal use, MIT license, governed by common sense.
        </p>
      </section>

      <section class="text-center py-5">
        <p class="h5 fw-bold mb-4">
          Use responsibly. Hash freely. Stay private.
        </p>
        <a href="{base}/" class="btn btn-outline-primary btn-lg">
          <i class="bi bi-arrow-left me-2"></i>Back to Hash Tool
        </a>
      </section>
    </article>
  </div>
</div>

<style>
  .terms-page {
    min-height: 100vh;
    background: var(--color-bg-base);
  }

  .glass-card {
    background: var(--glass-bg);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border: 1px solid var(--glass-border);
    border-radius: 1rem;
    box-shadow: var(--glass-shadow, 0 8px 32px rgba(0,0,0,0.08));
  }

  .glass-panel {
    background: var(--glass-bg-secondary, rgba(255,255,255,0.05));
    border: 1px solid var(--glass-border);
    border-radius: 1rem;
  }

  .prose {
    color: var(--color-text-main);
    line-height: 1.75;
  }

  .prose h2 {
    color: var(--color-accent);
    border-bottom: 2px solid var(--glass-border);
    padding-bottom: 0.75rem;
  }

  @media (max-width: 768px) {
    .glass-card {
      margin: 0 -1rem;
      border-radius: 0;
      border-left: none;
      border-right: none;
    }
  }
</style>