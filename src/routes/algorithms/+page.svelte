<script>
    import { base } from '$app/paths';
    import { fly } from 'svelte/transition';
</script>

<div class="container py-5 mt-5">
    <div class="text-center mb-5" in:fly={{ y: -20, duration: 800 }}>
        <h1 class="display-5 fw-bold text-gradient">Supported Algorithms</h1>
        <p class="text-muted lead">Technical details of the hashes supported by AxelBase.</p>
    </div>

    <div class="row g-4">
        <div class="col-md-6 col-lg-4" in:fly={{ y: 30, duration: 600, delay: 0 }}>
            <div class="glass-card h-100 d-flex flex-column">
                <div class="d-flex justify-content-between align-items-start mb-3">
                    <h5 class="fw-bold">MD5</h5>
                    <span class="badge bg-warning text-dark rounded-pill">Legacy</span>
                </div>
                <p class="flex-grow-1 text-muted small">Message-Digest Algorithm 5. Produces a 128-bit hash. Very fast, but susceptible to collision attacks. Not recommended for password storage.</p>
                <div class="mt-2 text-end text-muted small fst-italic">128-bit</div>
            </div>
        </div>

        <div class="col-md-6 col-lg-4" in:fly={{ y: 30, duration: 600, delay: 100 }}>
            <div class="glass-card h-100 d-flex flex-column">
                <div class="d-flex justify-content-between align-items-start mb-3">
                    <h5 class="fw-bold">SHA-1</h5>
                    <span class="badge bg-danger rounded-pill">Deprecated</span>
                </div>
                <p class="flex-grow-1 text-muted small">Secure Hash Algorithm 1. Produces a 160-bit hash. Once a standard, now considered insecure against well-funded attackers.</p>
                <div class="mt-2 text-end text-muted small fst-italic">160-bit</div>
            </div>
        </div>

        <div class="col-md-6 col-lg-4" in:fly={{ y: 30, duration: 600, delay: 200 }}>
            <div class="glass-card h-100 d-flex flex-column border-success border-2">
                <div class="d-flex justify-content-between align-items-start mb-3">
                    <h5 class="fw-bold text-success">SHA-256</h5>
                    <span class="badge bg-success rounded-pill">Standard</span>
                </div>
                <p class="flex-grow-1 text-muted small">Part of the SHA-2 family. Produces a 256-bit hash. The current industry standard for general purpose integrity and security.</p>
                <div class="mt-2 text-end text-muted small fst-italic">256-bit</div>
            </div>
        </div>

        <div class="col-md-6" in:fly={{ y: 30, duration: 600, delay: 300 }}>
            <div class="glass-card h-100 d-flex flex-column">
                <div class="d-flex justify-content-between align-items-start mb-3">
                    <h5 class="fw-bold text-primary">SHA-384</h5>
                    <span class="badge bg-primary rounded-pill">High Security</span>
                </div>
                <p class="flex-grow-1 text-muted small">Produces a 384-bit hash. It is effectively a truncated version of SHA-512, offering resistance against length extension attacks.</p>
                <div class="mt-2 text-end text-muted small fst-italic">384-bit</div>
            </div>
        </div>

        <div class="col-md-6" in:fly={{ y: 30, duration: 600, delay: 400 }}>
            <div class="glass-card h-100 d-flex flex-column">
                <div class="d-flex justify-content-between align-items-start mb-3">
                    <h5 class="fw-bold text-primary">SHA-512</h5>
                    <span class="badge bg-primary rounded-pill">Max Security</span>
                </div>
                <p class="flex-grow-1 text-muted small">Produces a 512-bit hash. Optimized for 64-bit processors and provides the highest level of security in the SHA-2 family.</p>
                <div class="mt-2 text-end text-muted small fst-italic">512-bit</div>
            </div>
        </div>
    </div>
    
    <div class="text-center mt-5">
        <a href="{base}/" class="btn btn-outline-secondary rounded-pill px-4">
            <i class="bi bi-arrow-left me-1"></i> Back to Calculator
        </a>
    </div>
</div>