<script lang="ts">
  import '../app.css';
  import { base } from '$app/paths';
  import { slide, fly } from 'svelte/transition';

  // --- Buy Me A Coffee Logic ---
  const paypalUsername = 'AxelLab427'; // UPDATE THIS
  const donationAmounts = [1, 3, 5, 10];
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
          <button class="btn btn-coffee d-flex align-items-center gap-2" on:click={toggleDropdown}>
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="coffee-icon">
              <path d="M2,21H20V19H2M20,8H18V5H20M20,3H4V13A4,4,0,0,0,8,17H14A4,4,0,0,0,18,13V10H20A2,2,0,0,0,22,8V5C22,3.89 21.1,3 20,3Z"/>
            </svg>
            <span class="d-none d-sm-inline">Buy me a coffee</span>
          </button>
          {#if isDropdownOpen}
            <div class="dropdown-menu-custom glass" transition:slide={{ duration: 200 }}>
              {#each donationAmounts as amount}
                <a href="https://paypal.me/{paypalUsername}/{amount}" target="_blank" class="donation-link">
                  ${amount}
                </a>
              {/each}
            </div>
          {/if}
        </div>

        <button class="btn btn-outline-secondary btn-icon rounded-circle" on:click={toggleTheme} aria-label="Toggle Dark Mode">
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

    <button class="navbar-toggler d-lg-none border-0 bg-transparent" aria-label="button" type="button" data-bs-toggle="collapse" data-bs-target="#mobileNav">
      <i class="bi bi-grid-fill fs-2 text-gradient"></i>
    </button>
  </nav>
</header>

<main>
    <slot />
</main>

<footer class="glass border-top py-4 mt-auto position-relative" style="z-index: 10;">
  <div class="container d-flex flex-column flex-sm-row justify-content-between align-items-center small text-muted">
    <span>&copy; {new Date().getFullYear()} AxelBase Hash Switcher</span>
    <div class="d-flex gap-3 mt-2 mt-sm-0">
        <a href="{base}/algorithms" class="footer-link">Algorithms</a>
        <a href="{base}/privacy" class="footer-link">Privacy</a>
        <a href="{base}/terms" class="footer-link">Terms</a>
    </div>
  </div>
</footer>

<style>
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
  
  .btn-coffee { 
    background: #ffdd00; 
    color: #3d3d3d; 
    font-weight: 700; 
    border: none; 
    padding: 0.4rem 1.2rem; 
    box-shadow: 0 4px 10px rgba(255,221,0,0.3); 
    font-size: 0.9rem; 
  }
  .btn-coffee:hover { background: #ffe54c; transform: translateY(-2px); box-shadow: 0 6px 15px rgba(255,221,0,0.4) !important; }
  
  .coffee-icon { width: 18px; height: 18px; animation: steam 2s infinite ease-out; }
  
  .dropdown-menu-custom { 
    position: absolute; 
    top: 115%; 
    left: 0; 
    min-width: 120px; 
    padding: 0.5rem; 
    border-radius: 16px; 
    display: flex; 
    flex-direction: column; 
  }
  
  .donation-link { 
    display: block; 
    padding: 8px; 
    text-align: center; 
    border-radius: 10px; 
    font-weight: bold; 
    color: var(--color-accent); 
    background: rgba(255,255,255,0.4); 
    margin-bottom: 4px;
    transition: all 0.2s; 
  }
  .donation-link:hover { background: #fff; transform: scale(1.05); }
  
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