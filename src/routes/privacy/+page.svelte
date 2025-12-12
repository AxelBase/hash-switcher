<script lang="ts">
  import { base } from '$app/paths';
 import { fly } from 'svelte/transition';
</script>

<svelte:head>
  <title>Privacy Policy | Hash Algorithm Switcher</title>
  <meta name="description" content="We collect zero data. All hashing happens in your browser. Your input never leaves your device." />
  <meta property="og:title" content="Privacy Policy | Hash Algorithm Switcher" />
  <meta property="og:description" content="100% client-side hashing. No logs, no tracking, no data collection — ever." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="policy-page">
  <div class="container py-5 px-4">
    <nav class="d-flex align-items-center mb-4" in:fly={{ y: -10, duration: 600 }}>
      <a href="{base}/" class="text-decoration-none small text-muted">
        <i class="bi bi-house-door me-1"></i>Home
      </a>
      <span class="mx-2 text-muted">/</span>
      <span class="small fw-medium text-muted">Privacy Policy</span>
    </nav>

    <article class="glass-card prose" in:fly={{ y: 30, duration: 800, delay: 100 }}>
      <header class="text-center mb-5 pb-4 border-bottom border-opacity-25">
        <h1 class="display-5 fw-bold mb-3">Privacy Policy</h1>
        <p class="h6 text-muted">Effective Date: December 12, 2025</p>
      </header>

      <section class="mb-5">
        <h2 class="h3 fw-bold mb-4">Zero Data Collection</h2>
        <p class="lead mb-4">
          The <strong>Hash Algorithm Switcher</strong> is a completely client-side web tool that lets you generate MD5, SHA-1, SHA-256, SHA-384, and SHA-512 hashes directly in your browser.
        </p>
        <p class="mb-4">
          <strong>This tool does not collect, store, transmit, or process any personal data — period.</strong> Every hash is computed locally using the browser's native Web Crypto API and pure JavaScript. Your input never leaves your device.
        </p>
      </section>

      <section class="mb-5">
        <h2 class="h3 fw-bold mb-4">What We Don't Collect</h2>
        <div class="row g-4">
          <div class="col-md-6">
            <div class="glass-panel p-4 rounded-4 d-flex gap-3">
              <i class="bi bi-x-circle-fill text-danger fs-4 mt-1 flex-shrink-0"></i>
              <div>
                <h5 class="fw-bold mb-2">No Network Tracking</h5>
                <ul class="small mb-0 text-muted">
                  <li><strong>No IP addresses</strong> recorded</li>
                  <li><strong>No browser fingerprinting</strong></li>
                  <li><strong>No analytics</strong> of any kind</li>
                </ul>
              </div>
            </div>
          </div>
          <div class="col-md-6">
            <div class="glass-panel p-4 rounded-4 d-flex gap-3">
              <i class="bi bi-shield-check text-success fs-4 mt-1 flex-shrink-0"></i>
              <div>
                <h5 class="fw-bold mb-2">No Storage Tracking</h5>
                <ul class="small mb-0 text-muted">
                  <li><strong>No cookies</strong> or localStorage</li>
                  <li><strong>No IndexedDB</strong> or session storage</li>
                  <li><strong>No third-party scripts</strong></li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section class="mb-5">
        <h2 class="h3 fw-bold mb-4">How It Works</h2>
        <div class="row g-4">
          <div class="col-md-6">
            <div class="glass-panel p-4 rounded-4">
              <h6 class="fw-bold text-primary mb-3"><i class="bi bi-lightning-charge me-2"></i>Instant Processing</h6>
              <ul class="small text-muted mb-0">
                <li>All computation happens in your browser</li>
                <li>Result shown only to you</li>
                <li>Nothing is uploaded or shared</li>
              </ul>
            </div>
          </div>
          <div class="col-md-6">
            <div class="glass-panel p-4 rounded-4">
              <h6 class="fw-bold text-primary mb-3"><i class="bi bi-arrow-clockwise me-2"></i>Session Reset</h6>
              <ul class="small text-muted mb-0">
                <li>Refresh = everything deleted</li>
                <li>Close tab = all data gone</li>
                <li>No persistent storage</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <section class="mb-5">
        <h2 class="h3 fw-bold mb-4">Third-Party Resources</h2>
        <div class="glass-panel p-4 rounded-4">
          <p class="mb-0 small text-muted">
            <i class="bi bi-info-circle me-2"></i>
            Only Bootstrap 5.3 from jsDelivr CDN is loaded for styling. These files contain <strong>no tracking</strong> and do <strong>not set cookies</strong>.
          </p>
        </div>
      </section>

      <section class="text-center py-5">
        <p class="h5 fw-bold mb-4">
          Your privacy is not a feature — it's the entire foundation of this tool.
        </p>
        <a href="{base}/" class="btn btn-outline-primary btn-lg">
          <i class="bi bi-arrow-left me-2"></i>Back to Hash Tool
        </a>
      </section>
    </article>
  </div>
</div>

<style>
  .policy-page {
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

  .prose h2{
    color: var(--color-accent);
    margin-top: 3rem;
    margin-bottom: 1.5rem;
  }

  .prose h2 {
    border-bottom: 2px solid var(--glass-border);
    padding-bottom: 0.75rem;
  }

  .text-primary { color: var(--color-accent) !important; }
  .text-success { color: var(--color-success, #28a745) !important; }
  .text-danger { color: var(--color-danger, #dc3545) !important; }

  @media (max-width: 768px) {
    .glass-card {
      margin: 0 -1rem;
      border-radius: 0;
      border-left: none;
      border-right: none;
    }
  }
</style>