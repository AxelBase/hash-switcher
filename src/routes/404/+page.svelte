<script lang="ts">
  import { base } from '$app/paths';
  import { page } from '$app/stores';
  import { fly } from 'svelte/transition';
</script>

<svelte:head>
  <title>404 – Page Not Found | Hash Algorithm Switcher</title>
  <meta name="description" content="The page you’re looking for doesn’t exist. Return home to continue hashing safely in your browser." />
  <meta property="og:title" content="404 – Page Not Found | Hash Algorithm Switcher" />
  <meta property="og:description" content="Oops! That hash doesn’t resolve. Let’s get you back on track." />
  <meta property="og:url" content="{base}/404" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="robots" content="noindex" />
</svelte:head>

<div class="error-page min-vh-100 d-flex align-items-center">
  <div class="container py-5">
    <div class="row justify-content-center">
      <div class="col-lg-8 col-xl-7">
        <article class="glass-card text-center p-5 p-md-7 rounded-4" in:fly={{ y: 40, duration: 900 }}>
          <!-- Big 404 -->
          <h1 class="display-1 fw-black mb-4 text-gradient">
            404
          </h1>

          <!-- Main message -->
          <h2 class="h2 fw-bold mb-4" style="color: var(--color-text-main);">
            Oops! Page not found.
          </h2>

          <p class="lead text-muted mb-5 max-w-500 mx-auto">
            The URL you requested doesn’t exist. It might have been moved, renamed, or you may have mistyped it.
          </p>

          <!-- Action buttons -->
          <div class="d-flex flex-column flex-md-row gap-3 justify-content-center mb-5">
            <a href="{base}/" class="btn btn-primary btn-lg px-5">
              Back to Hash Tool
            </a>
            <a href="{base}/blog" class="btn btn-outline-primary btn-lg px-5">
              Read Blog
            </a>
          </div>

          <!-- Quick links -->
          <div class="mb-5">
            <p class="h5 fw-semibold mb-3" style="color: var(--color-text-main);">
              Quick navigation
            </p>
            <div class="d-flex flex-column flex-md-row justify-content-center gap-4 flex-wrap">
              <a href="{base}/" class="quick-link">Home / Hasher</a>
              <a href="{base}/blog" class="quick-link">Blog</a>
              <a href="{base}/privacy" class="quick-link">Privacy Policy</a>
              <a href="{base}/terms" class="quick-link">Terms</a>
            </div>
          </div>

          <!-- Fun note -->
          <p class="italic-note lead mt-5">
            <strong>Pro tip:</strong> Hashes are unique — URLs should be too!<br>
            Double-check the address or start fresh from the homepage.
          </p>
        </article>
      </div>
    </div>
  </div>
</div>

<style>
  .error-page {
    background: var(--color-bg-base);
    min-height: 100vh;
  }

  .glass-card {
    background: var(--glass-bg);
    backdrop-filter: blur(16px);
    -webkit-backdrop-filter: blur(16px);
    border: 1px solid var(--glass-border);
    box-shadow: var(--glass-shadow, 0 12px 48px rgba(0,0,0,0.1));
  }

  .display-1 {
    font-size: 10rem;
    font-weight: 900;
    letter-spacing: -0.06em;
    line-height: 1;
  }

  .text-gradient {
    background: linear-gradient(135deg, var(--color-accent, #0066cc), var(--color-accent-hover, #00aaff));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .quick-link {
    color: var(--color-text-muted);
    text-decoration: none;
    font-weight: 500;
    transition: all 0.2s ease;
  }

  .quick-link:hover {
    color: var(--color-accent);
    text-decoration: underline;
  }

  .italic-note {
    font-style: italic;
    color: var(--color-text-muted);
    font-size: 1.15rem;
  }

  .max-w-500 {
    max-width: 500px;
  }

  /* Responsive */
  @media (max-width: 768px) {
    .display-1 {
      font-size: 7rem;
    }
    .glass-card {
      margin: 0 -1rem;
      border-radius: 0;
      border-left: none;
      border-right: none;
    }
  }

  @media (max-width: 576px) {
    .display-1 {
      font-size: 5.5rem;
    }
    .btn-lg {
      width: 100%;
    }
  }
</style>