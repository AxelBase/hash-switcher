<script lang="ts">
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  const posts = [
    {
      href: '/blog/posts/post1',
      title: 'Why Client-Side Hashing Matters in 2025',
      description: 'Understanding the privacy and performance benefits of computing hashes entirely in the browser using the Web Crypto API.'
    },
    {
      href: '/blog/posts/post2',
      title: 'MD5 vs SHA-256: When Speed Beats Security',
      description: 'A practical comparison of MD5 and SHA-256 for checksums, legacy verification, and when each algorithm is still appropriate.'
    },
    {
      href: '/blog/posts/post3',
      title: 'How the Web Crypto API Powers Modern Hash Tools',
      description: 'Deep dive into SubtleCrypto.digest() and why it’s the gold standard for secure, native browser hashing.'
    },
    {
      href: '/blog/posts/post4',
      title: 'SHA-1: Still Alive in Git and Legacy Systems',
      description: 'Why SHA-1 persists in Git commits and internal tools despite being cryptographically broken.'
    },
    {
      href: '/blog/posts/post5',
      title: 'Choosing Between SHA-384 and SHA-512',
      description: 'Performance, output length, and security trade-offs when selecting a high-strength hash algorithm.'
    },
    {
      href: '/blog/posts/post6',
      title: 'Common Mistakes When Comparing Hashes',
      description: 'Case sensitivity, encoding issues, and whitespace traps that cause "hash mismatch" errors.'
    },
    {
      href: '/blog/posts/post7',
      title: 'Hashing Large Text Inputs Without Freezing the Browser',
      description: 'How modern tools handle megabyte-scale inputs efficiently using streaming-aware patterns.'
    }
  ];
</script>

<svelte:head>
  <title>Blog — Hash Insights | Hash Algorithm Switcher</title>
  <meta name="description" content="In-depth technical articles on client-side cryptography, hash algorithms, Web Crypto API, privacy, and performance." />
  <meta property="og:title" content="Hash Insights Blog" />
  <meta property="og:description" content="Deep dives into hashing, privacy, and browser cryptography — all 100% client-side." />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="blog-index">
  <!-- Hero Header -->
  <header class="text-center py-5 mb-5" in:fly={{ y: -30, duration: 800 }}>
    <h1 class="display-5 fw-bold mb-4" style="padding-top: 50px">
      <i class="bi bi-shield-lock-fill text-gradient me-3"></i>
      Hash Insights
    </h1>
    <p class="lead col-lg-8 mx-auto text-muted">
      Technical deep dives, best practices, and real-world insights about cryptographic hashing in the browser — all powered by client-side Web Crypto.
    </p>
  </header>

  <!-- Posts Grid -->
  <div class="container px-4">
    <div class="row g-4 justify-content-center">
      {#each posts as post, i (post.href)}
        <div class="col-md-6 col-lg-4" in:fly={{ y: 40, duration: 600, delay: 100 + i * 80 }}>
          <a href="{base}{post.href}" class="text-decoration-none h-100 d-block">
            <div class="glass-card h-100 p-4 rounded-4 shadow-sm hover-lift transition-all">
              <h3 class="h5 fw-bold mb-3 line-clamp-2">
                {post.title}
              </h3>
              <p class="text-muted small line-clamp-3 flex-grow-1 mb-4">
                {post.description}
              </p>
              <div class="d-flex align-items-center text-primary fw-semibold">
                <span>Read article</span>
                <i class="bi bi-arrow-right ms-2"></i>
              </div>
            </div>
          </a>
        </div>
      {/each}
    </div>
  </div>

  <!-- Optional subtle footer note -->
  <div class="text-center mt-8 text-muted small" style="padding: 50px">
    <p>All articles are written for clarity, accuracy, and privacy-conscious developers.</p>
  </div>
</div>

<style>
  .blog-index {
    min-height: 100vh;
    padding-top: 2rem;
  }

  .hover-lift {
    transition: transform 0.25s ease, box-shadow 0.25s ease;
  }
  .hover-lift:hover {
    transform: translateY(-6px);
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.08) !important;
  }

  .line-clamp-2 {
    display: -webkit-box;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
  .line-clamp-3 {
    display: -webkit-box;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }

  .glass-card {
    background: var(--glass-bg, rgba(255, 255, 255, 0.7));
    backdrop-filter: blur(10px);
    border: 1px solid var(--glass-border, rgba(255, 255, 255, 0.2));
  }

  .text-gradient {
    background: linear-gradient(90deg, #0066cc, #00aaff);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent !important;
  }

  /* Responsive improvements */
  @media (max-width: 768px) {
    .display-5 {
      font-size: 2.5rem;
    }
    .glass-card {
      padding: 1.25rem !important;
    }
  }
</style>