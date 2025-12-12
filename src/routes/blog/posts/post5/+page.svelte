<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Choosing Between SHA-384 and SHA-512 | Hash Algorithm Switcher</title>
  <meta name="description" content="Comparing SHA-384 and SHA-512 for high-security needs, including performance differences and ideal use cases." />
  <meta property="og:title" content="Choosing Between SHA-384 and SHA-512" />
  <meta property="og:description" content="When more bits mean better security without sacrificing speed." />
  <meta property="og:url" content="{base}/blog/posts/post5" />
  <meta property="og:type" content="article" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/blog">Blog</a>
    <span>/</span>
    <p>SHA-384 vs SHA-512</p>
  </div>

  <article class="prose">
    <h1>Choosing Between SHA-384 and SHA-512</h1>
    <p class="post-meta">Published: May 10, 2025</p>

    <p>Both SHA-384 and SHA-512 belong to the SHA-2 family, offering robust security for sensitive applications. The choice between them comes down to output size, performance, and specific requirements.</p>

    <p>SHA-512 produces a 512-bit hash, providing the highest security margin against future attacks. SHA-384 offers a 384-bit output, which is still considered extremely secure for most purposes while being slightly faster to compute.</p>

    <h2>Security Considerations</h2>
    <p>With 256-bit security strength each, both resist all known attacks. SHA-512's longer output makes it preferable for long-term storage of hashes where maximum collision resistance is needed, like in digital forensics or blockchain applications.</p>

    <p>SHA-384 strikes a balance, often used in protocols like TLS where smaller hash sizes reduce bandwidth without compromising safety.</p>

    <h2>Performance Trade-Offs</h2>
    <p>On modern hardware, SHA-384 is about ten percent faster than SHA-512 due to its truncated output. For large files or high-volume operations, this difference can add up. However, for typical text inputs, both complete in microseconds.</p>

    <h2>Ideal Use Cases</h2>
    <p>Choose SHA-512 for maximum security in password storage, code signing, or when future-proofing against theoretical advances in computing power.</p>

    <p>Opt for SHA-384 in network protocols, JWT tokens, or scenarios where hash size impacts transmission efficiency.</p>

    <p>Both algorithms are natively supported in the Web Crypto API, making them easy to use in browser-based tools without performance penalties.</p>

    <p>Ultimately, unless you have specific constraints, SHA-512 provides that extra layer of assurance without meaningful downsides.</p>

    <p class="italic-note">More bits, more peace of mind.</p>
  </article>
</div>

<style>
/* --- Reusable Post Styling (Uses CSS Variables) --- */
.prose { 
  max-width: 800px; 
  padding: 3rem; 
  margin: 0 auto; 
  line-height: 1.8; 
  color: var(--color-text-main); 
}
.breadcrumbs { 
  display: flex; 
  align-items: center; 
  gap: 0.5rem; 
  margin-bottom: 2rem; 
  font-size: 0.95rem; 
  color: var(--color-text-muted); 
}
.breadcrumbs a { 
  color: var(--color-accent); 
  text-decoration: none; 
  transition: color 0.2s;
}
.breadcrumbs a:hover { 
  text-decoration: underline; 
  color: var(--color-accent-hover);
}
.prose h1 { 
  font-size: 2.6rem; 
  margin-bottom: 0.5rem; 
  color: var(--color-text-main); 
}
.prose h2 { 
  margin-top: 2.8rem; 
  font-size: 1.8rem; 
  color: var(--color-accent); 
  border-bottom: 2px solid var(--glass-border); 
  padding-bottom: 0.5rem; 
}
.post-meta { 
  color: var(--color-text-muted); 
  font-size: 0.95rem; 
  margin-bottom: 2rem; 
}
.italic-note { 
  font-style: italic; 
  text-align: center; 
  color: var(--color-text-muted); 
  margin-top: 3.5rem; 
  font-size: 1.15rem; 
}
@media (max-width: 768px) {
    .prose { padding: 2rem 1rem; }
}
</style>