<script lang="ts">
  import '../app.css';
  import { base } from '$app/paths';
  import { slide, fly } from 'svelte/transition';

  // --- Buy Me A Coffee + Bitcoin Logic ---
  let isDropdownOpen = false;

  function toggleDropdown() {
    isDropdownOpen = !isDropdownOpen;
  }

  function closeDropdown() {
    isDropdownOpen = false;
  }

  function clickOutside(node: HTMLElement) {
    const handleClick = (event: MouseEvent) => {
      if (node && !node.contains(event.target as Node)) {
        node.dispatchEvent(new CustomEvent('click_outside'));
      }
    };
    document.addEventListener('click', handleClick, true);
    return {
      destroy() {
        document.removeEventListener('click', handleClick, true);
      }
    };
  }

  // --- Dark Mode Logic ---
  function toggleTheme() {
    const body = document.body;
    const current = body.getAttribute('data-bs-theme');
    const next = current === 'dark' ? 'light' : 'dark';
    body.setAttribute('data-bs-theme', next);
  }

  const currentYear = new Date().getFullYear();
</script>

<header class="fixed-top p-3 w-100" style="pointer-events: none; z-index: 1040;">
  <nav class="container glass rounded-pill px-4 py-2 d-flex justify-content-between align-items-center shadow-sm"
       style="pointer-events: auto; max-width: 1200px;">

    <div class="d-flex align-items-center gap-3">
      <a href="{base}/" class="d-flex align-items-center gap-2 logo-group text-decoration-none">
        <img src="{base}/AxelLab-Logo.ico" alt="AxelBase" class="navbar-brand-logo" />
        <span class="fw-bold fs-5 tracking-tight" style="color: var(--color-text-main);">AxelBase</span>
      </a>

      <div class="d-flex align-items-center gap-2 ms-2 ms-md-3">
        <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
          <button
            class="bmac-button d-flex align-items-center gap-2 text-white border-0 px-4 py-2 rounded-pill shadow-sm"
            on:click={toggleDropdown}
            aria-label="Support options"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
              <path d="M2,21V19H20V21H2M20,8V5H4V8H20M20,10H4V13C4,14.38 4.5,15.63 5.31,16.58L11.64,19H12.36L18.69,16.58C19.5,15.63 20,14.38 20,13V10M16,2H8V4H16V2Z" />
            </svg>
            <span class="d-none d-sm-inline fw-semibold">Buy me a Coffee</span>
          </button>

          {#if isDropdownOpen}
            <div
              class="bmac-dropdown glass mt-2"
              transition:fly={{ y: -10, duration: 250 }}
            >
              <a
                href="https://buymeacoffee.com/axelbase"
                target="_blank"
                rel="noopener"
                on:click={closeDropdown}
              >
                <span class="amount">$3</span> One Coffee
              </a>
              <a
                href="https://buymeacoffee.com/axelbase"
                target="_blank"
                rel="noopener"
                on:click={closeDropdown}
              >
                <span class="amount">$5</span> Two Coffees
              </a>
              <a
                href="https://buymeacoffee.com/axelbase"
                target="_blank"
                rel="noopener"
                on:click={closeDropdown}
              >
                <span class="amount">$10</span> Three Coffees
              </a>

              <a
                href="https://buymeacoffee.com/axelbase"
                target="_blank"
                rel="noopener"
                on:click={closeDropdown}
                class="custom-amount"
              >
                Custom Amount
              </a>

              <a
                href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase&message=Buy%20me%20a%20coffee"
                on:click={closeDropdown}
                class="custom-amount"
              >
                Buy via Crypto (Bitcoin)
              </a>
            </div>
          {/if}
        </div>

        <button
          class="btn btn-outline-secondary btn-icon rounded-circle"
          on:click={toggleTheme}
          aria-label="Toggle Dark Mode"
        >
          <i class="bi bi-moon-stars-fill theme-icon"></i>
        </button>
      </div>
    </div>

    <ul class="nav d-none d-lg-flex align-items-center gap-1 m-0">
      <li class="nav-item"><a class="nav-link-custom" href="{base}/">Home</a></li>
      <li class="nav-item"><a class="nav-link-custom" href="{base}/#about">About</a></li>
      <li class="nav-item"><a class="nav-link-custom" href="{base}/#how-to">How to use</a></li>
      <li class="nav-item"><a class="nav-link-custom" href="{base}/#faq">FAQ</a></li>
      <li class="nav-item ms-2">
        <a class="btn btn-primary rounded-pill px-4" href="{base}/blog">Blog</a>
      </li>
    </ul>

    <button
      class="navbar-toggler d-lg-none border-0 bg-transparent"
      aria-label="button"
      type="button"
      data-bs-toggle="collapse"
      data-bs-target="#mobileNav"
    >
      <i class="bi bi-grid-fill fs-2 text-gradient"></i>
    </button>
  </nav>
</header>

<main>
  <slot />
</main>

<footer class="glass border-top py-4 mt-auto position-relative" style="z-index: 10;">
  <div class="container d-flex flex-column flex-sm-row justify-content-between align-items-center small text-muted">
    <span>© {currentYear} AxelBase Hash Switcher</span>
    <div class="d-flex gap-3 mt-2 mt-sm-0">
      <a href="{base}/algorithms" class="footer-link">Algorithms</a>
      <a href="{base}/privacy" class="footer-link">Privacy</a>
      <a href="{base}/terms" class="footer-link">Terms</a>
    </div>
  </div>
</footer>

<style>
  /* Keeping most of File 1's BMAC styling + adapting to glass/dark mode */
  .bmac-button {
    background: var(--color-accent);
    font-size: 0.95rem;
    transition: all 0.3s ease;
    box-shadow: 0 4px 12px rgba(30, 89, 69, 0.25);
  }

  .bmac-button:hover {
    background: var(--color-accent-hover);
    transform: translateY(-1px);
    box-shadow: 0 6px 18px rgba(30, 89, 69, 0.35);
  }

  .bmac-dropdown {
    position: absolute;
    top: 100%;
    left: 50%;
    transform: translateX(-50%);
    width: 240px;
    border-radius: 16px;
    overflow: hidden;
    z-index: 1000;
    /* Glass effect inherited from parent class */
  }

  .bmac-dropdown a {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 20px;
    color: var(--color-text-main);
    text-decoration: none;
    font-size: 0.98rem;
    transition: all 0.2s ease;
  }

  .bmac-dropdown a:hover {
    background: rgba(255,255,255,0.25);
    color: var(--color-accent);
    padding-left: 28px;
  }

  .bmac-dropdown .amount {
    font-weight: 700;
    color: var(--color-accent);
    font-size: 1.1rem;
  }

  .bmac-dropdown .custom-amount {
    font-weight: 600;
    color: var(--color-accent);
    border-top: 1px solid rgba(255,255,255,0.12);
    justify-content: center !important;
  }

  /* Rest of your original File 2 styles remain unchanged */
  .navbar-brand-logo { height: 32px; width: auto; transition: transform 0.3s ease; }
  .logo-group:hover .navbar-brand-logo { transform: rotate(10deg) scale(1.1); }

  .nav-link-custom {
    position: relative;
    padding: 0.5rem 1rem;
    color: var(--color-text-muted);
    font-weight: 600;
    transition: color 0.3s;
  }
  .nav-link-custom::after {
    content: '';
    position: absolute;
    width: 0;
    height: 2px;
    bottom: 5px;
    left: 50%;
    background-color: var(--color-accent);
    transition: all 0.3s ease;
    transform: translateX(-50%);
    border-radius: 2px;
  }
  .nav-link-custom:hover { color: var(--color-accent); }
  .nav-link-custom:hover::after { width: 60%; }

  .footer-link { color: var(--color-text-muted); transition: color 0.2s; }
  .footer-link:hover { color: var(--color-accent); text-decoration: underline; }

  .btn-icon {
    width: 40px;
    height: 40px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-color: var(--glass-border);
    color: var(--color-text-main);
  }

  :global([data-bs-theme="dark"]) .theme-icon {
    transform: rotate(360deg);
  }
  .theme-icon { transition: transform 0.5s ease; }

  @keyframes steam { 0% { opacity: 0.8; transform: translateY(0); } 100% { opacity: 0; transform: translateY(-5px); } }
</style>