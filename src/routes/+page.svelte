<script>
    import { base } from '$app/paths';
    import { computeHash } from '$lib/hashLogic.js';
    import { fade, fly, slide } from 'svelte/transition';

    let selectedAlgo = 'SHA-256';
    let inputText = '';
    let result = '';
    let error = '';
    let copySuccess = false;

    async function generateHash() {
        error = '';
        result = '';
        copySuccess = false;
        if (!inputText.trim()) {
            error = 'Please enter text to hash.';
            return;
        }
        try {
            result = await computeHash(inputText, selectedAlgo);
        } catch (e) {
            error = e.message;
        }
    }

    async function copyToClipboard() {
        if (!result) return;
        try {
            await navigator.clipboard.writeText(result);
            copySuccess = true;
            setTimeout(() => (copySuccess = false), 2000);
        } catch (err) {
            error = 'Failed to copy to clipboard.';
        }
    }
</script>

<svelte:head>
  <title>Hash Algorithm Switcher — MD5, SHA-256, SHA-512 — 100% Client-Side</title>
  <meta name="description" content="Free, instant, private cryptographic hash generator. MD5, SHA-1, SHA-256, SHA-384, SHA-512 — all computed in your browser. No data leaves your device." />
  <meta name="keywords" content="hash generator, sha256 online, md5 hash, client-side hashing, web crypto api, privacy first hash tool" />
  
  <meta property="og:title" content="Hash Algorithm Switcher — Instant & Private Hashing" />
  <meta property="og:description" content="Generate secure hashes directly in your browser. No servers. No tracking. No data collection." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://axelbase.github.io/hash-switcher/" />
  <meta property="og:image" content="https://axelbase.github.io/hash-switcher/og-image.jpg" />

  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Hash Algorithm Switcher — Private Browser Hashing" />
  <meta name="twitter:description" content="Instant MD5, SHA-256 & SHA-512 hashes. 100% client-side. Zero data collection." />
</svelte:head>

<div class="container py-5 mt-5">
    
    <div class="row justify-content-center">
        <div class="col-lg-8">
            
            <div class="text-center mb-5" in:fade={{ duration: 800, delay: 100 }}>
                <h1 class="display-4 fw-bold mb-2">
                    <span class="text-gradient">Hash Switcher</span>
                </h1>
                <p class="lead text-muted">Generate cryptographic hashes securely in your browser.</p>
            </div>

            <div class="glass-card mb-5" in:fly={{ y: 50, duration: 800 }}>
                <div class="mb-4">
                    <label for="algoSelect" class="form-label fw-bold small text-uppercase text-muted">Algorithm</label>
                    <select id="algoSelect" class="form-select form-select-lg" bind:value={selectedAlgo}>
                        <option>MD5</option>
                        <option>SHA-1</option>
                        <option>SHA-256</option>
                        <option>SHA-384</option>
                        <option>SHA-512</option>
                    </select>
                </div>

                <div class="mb-4">
                    <label for="inputText" class="form-label fw-bold small text-uppercase text-muted">Input Text</label>
                    <textarea id="inputText" class="form-control" rows="4" placeholder="Enter text to hash..." bind:value={inputText}></textarea>
                </div>

                <div class="d-grid">
                    <button class="btn btn-primary btn-lg rounded-pill" on:click={generateHash}>
                        Generate Hash
                    </button>
                </div>

                {#if error}
                    <div class="alert alert-danger mt-3 rounded-4 border-0 shadow-sm" role="alert" transition:slide>
                        <i class="bi bi-exclamation-circle-fill me-2"></i> {error}
                    </div>
                {/if}

                {#if result}
                    <div class="mt-4 pt-4 border-top border-light-subtle" transition:slide>
                        <div class="d-flex justify-content-between align-items-center mb-2">
                            <span class="badge rounded-pill bg-success-subtle text-success border border-success-subtle px-3 py-2">
                                {selectedAlgo}
                            </span>
                            <button class="btn btn-sm btn-outline-secondary rounded-pill" on:click={copyToClipboard}>
                                {#if copySuccess}
                                    <i class="bi bi-check2-circle text-success"></i> Copied
                                {:else}
                                    <i class="bi bi-clipboard"></i> Copy
                                {/if}
                            </button>
                        </div>
                        <div class="position-relative">
                             <pre class="form-control bg-light-subtle border-0 p-3 text-break" 
                                  style="font-family: 'SFMono-Regular', Consolas, monospace; font-size: 0.9rem;">{result}</pre>
                        </div>
                    </div>
                {/if}
            </div>
        </div>
    </div>

    <div class="row justify-content-center">
        <div class="col-lg-10">
            
<!-- ABOUT SECTION -->
<section id="about" class="mb-5 scroll-margin-offset" in:fly={{ y: 50, duration: 800, delay: 200 }}>
  <div class="glass-card">
    <h2 class="mb-4"><i class="bi bi-shield-lock-fill text-gradient me-2"></i>About Hash Algorithm Switcher</h2>

    <p>The Hash Algorithm Switcher is a fast, free, and completely client-side web tool that lets you generate MD5, SHA-1, SHA-256, SHA-384, and SHA-512 hashes instantly — without ever sending your data anywhere.</p>

    <p>Built with privacy-first, every calculation runs directly in your browser using the native Web Crypto API (for SHA-2 family) and a trusted pure-JavaScript MD5 implementation. This means:</p>
    <ul class="list-styled">
      <li><strong>No servers</strong> — your input never leaves your device</li>
      <li><strong>No logs</strong> — nothing is recorded or stored</li>
      <li><strong>No cookies or tracking</strong> — not even anonymous analytics</li>
      <li><strong>No accounts required</strong> — just open and use</li>
    </ul>

    <p>Whether you're a developer verifying file integrity, a security researcher comparing checksums, a student learning cryptography, or just someone who needs a quick hash without privacy concerns — this tool was made for you.</p>

    <p>We deliberately support legacy algorithms like MD5 and SHA-1 alongside modern ones because real-world workflows still depend on them. You’ll always know exactly which algorithm is being used, and you can copy results with one click.</p>

    <p>The entire application is open-source, statically generated, and hosted on GitHub Pages. You can fork it, deploy your own version, or even run it offline — because privacy shouldn’t require trust in a third party.</p>

    <p class="mt-4"><strong>Speed. Privacy. Control.</strong> That’s what client-side hashing is all about — and that’s exactly what we deliver.</p>
  </div>
</section>
<!-- HOW TO USE SECTION -->
<section id="how-to" class="mb-5 scroll-margin-offset" in:fly={{ y: 50, duration: 800, delay: 300 }}>
  <div class="glass-card">
    <h2 class="mb-4"><i class="bi bi-lightning-charge-fill text-gradient me-2"></i>How to Use Hash Algorithm Switcher</h2>

    <p>Using the tool takes seconds and requires no setup. Here’s everything you need to know:</p>

    <div class="row g-4 text-center mt-4">
      <div class="col-md-3">
        <div class="step-circle mx-auto mb-3">1</div>
        <h6 class="fw-bold">Choose Your Algorithm</h6>
        <p class="small text-muted">Select from MD5, SHA-1, SHA-256 (default), SHA-384, or SHA-512 using the dropdown.</p>
      </div>
      <div class="col-md-3">
        <div class="step-circle mx-auto mb-3">2</div>
        <h6 class="fw-bold">Enter Your Text</h6>
        <p class="small text-muted">Type or paste any string — passwords, file contents, API tokens, commit messages — anything.</p>
      </div>
      <div class="col-md-3">
        <div class="step-circle mx-auto mb-3">3</div>
        <h6 class="fw-bold">Click Generate</h6>
        <p class="small text-muted">The hash is computed instantly using your browser’s cryptographic engine.</p>
      </div>
      <div class="col-md-3">
        <div class="step-circle mx-auto mb-3">4</div>
        <h6 class="fw-bold">Copy Result</h6>
        <p class="small text-muted">One click copies the full lowercase hex hash to your clipboard.</p>
      </div>
    </div>

    <h5 class="mt-5 mb-3">Pro Tips</h5>
    <ul class="list-styled">
      <li><strong>Large inputs?</strong> No problem — the Web Crypto API handles megabytes efficiently without freezing your tab.</li>
      <li><strong>Need uppercase?</strong> Just paste the result into your editor and convert case — we default to lowercase for maximum compatibility.</li>
      <li><strong>Verifying files?</strong> Copy the file content (or its hex dump) into the box, or use a browser extension to extract text.</li>
      <li><strong>Works offline</strong> — bookmark the page or save it locally for air-gapped environments.</li>
    </ul>

    <p class="mt-4">That’s literally it. No registration, no rate limits, no data collection — just pure, instant hashing whenever you need it.</p>
  </div>
</section>
<!-- FAQ SECTION -->
<section id="faq" class="mb-5 scroll-margin-offset" in:fly={{ y: 50, duration: 800, delay: 400 }}>
  <div class="glass-card">
    <h2 class="mb-4"><i class="bi bi-patch-question-fill text-gradient me-2"></i>Frequently Asked Questions</h2>

    <div class="accordion accordion-flush" id="faqAccordion">
      <div class="accordion-item bg-transparent">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed bg-transparent shadow-none fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#q1">
            Is my input really private?
          </button>
        </h2>
        <div id="q1" class="accordion-collapse collapse">
          <div class="accordion-body text-muted">
            <strong>Yes — 100%.</strong> Nothing is sent over the network. All hashing happens locally using your browser’s Web Crypto API and JavaScript. Even if you’re on public Wi-Fi, your data never leaves your device.
          </div>
        </div>
      </div>

      <div class="accordion-item bg-transparent">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed bg-transparent shadow-none fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#q2">
            Why include insecure algorithms like MD5 and SHA-1?
          </button>
        </h2>
        <div id="q2" class="accordion-collapse collapse">
          <div class="accordion-body text-muted">
            Because they’re still widely used for non-security purposes: checksums, cache keys, Git commits, legacy verification, and educational demos. We clearly label their security status so you can make informed decisions.
          </div>
        </div>
      </div>

      <div class="accordion-item bg-transparent">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed bg-transparent shadow-none fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#q3">
            Can I trust the hash output to be correct?
          </button>
        </h2>
        <div id="q3" class="accordion-collapse collapse">
          <div class="accordion-body text-muted">
            Absolutely. SHA-256/384/512 use the browser’s native, battle-tested Web Crypto implementation. MD5 uses a well-known public-domain code that has been verified against official test vectors for decades.
          </div>
        </div>
      </div>

      <div class="accordion-item bg-transparent">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed bg-transparent shadow-none fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#q4">
            Does it work on mobile?
          </button>
        </h2>
        <div id="q4" class="accordion-collapse collapse">
          <div class="accordion-body text-muted">
            Yes! Fully responsive design works on phones, tablets, and desktop browsers. The Web Crypto API is supported in all modern mobile browsers.
          </div>
        </div>
      </div>

      <div class="accordion-item bg-transparent">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed bg-transparent shadow-none fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#q5">
            Can I use this in my own projects?
          </button>
        </h2>
        <div id="q5" class="accordion-collapse collapse">
          <div class="accordion-body text-muted">
            Of course! The entire project is open-source under the MIT License. Fork it, embed it, or deploy your own copy — no attribution required (though always appreciated).
          </div>
        </div>
      </div>
    </div>
  </div>
</section>
        </div>
    </div>
</div>

<style>
    .scroll-margin-offset { scroll-margin-top: 120px; }
    
    .step-circle {
        width: 50px;
        height: 50px;
        background: linear-gradient(135deg, var(--color-accent), #4db6ac);
        color: white;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        font-weight: bold;
        font-size: 1.2rem;
        box-shadow: 0 5px 15px rgba(30, 89, 69, 0.3);
    }
    
    .accordion-button:not(.collapsed) {
        color: var(--color-accent);
        background-color: rgba(30, 89, 69, 0.05);
        border-radius: 10px;
    }
</style>