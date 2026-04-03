<script lang="ts">
  import { onMount } from 'svelte';

  let scrolled = $state(false);
  let mobileOpen = $state(false);

  onMount(() => {
    const onScroll = () => {
      scrolled = window.scrollY > 48;
    };
    window.addEventListener('scroll', onScroll, { passive: true });
    return () => window.removeEventListener('scroll', onScroll);
  });
</script>

<header class:scrolled>
  <div class="container">
    <div class="nav-inner">
      <a href="/meditek" class="logo">Meditek</a>

      <nav class="desktop-nav">
        <a href="#hero">Home</a>
        <a href="#features">Services</a>
        <a href="#about">About</a>
        <a href="#process">Process</a>
        <a href="#blog">Blog</a>
        <a href="#contact">Contact</a>
      </nav>

      <div class="nav-actions">
        <button type="button" class="search-btn" aria-label="Search">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
            <circle cx="11" cy="11" r="7" />
            <path d="M20 20l-3-3" stroke-linecap="round" />
          </svg>
        </button>
        <a href="#contact" class="cta-btn">Get a Quote</a>
      </div>

      <button class="menu-toggle" onclick={() => (mobileOpen = !mobileOpen)} aria-label="Menu">
        <span class:open={mobileOpen}></span>
        <span class:open={mobileOpen}></span>
        <span class:open={mobileOpen}></span>
      </button>
    </div>
  </div>

  {#if mobileOpen}
    <div class="mobile-nav">
      <a href="#hero" onclick={() => (mobileOpen = false)}>Home</a>
      <a href="#features" onclick={() => (mobileOpen = false)}>Services</a>
      <a href="#about" onclick={() => (mobileOpen = false)}>About</a>
      <a href="#process" onclick={() => (mobileOpen = false)}>Process</a>
      <a href="#blog" onclick={() => (mobileOpen = false)}>Blog</a>
      <a href="#contact" onclick={() => (mobileOpen = false)}>Contact</a>
      <a href="#contact" class="mobile-cta" onclick={() => (mobileOpen = false)}>Get a Quote</a>
    </div>
  {/if}
</header>

<style>
  header {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    z-index: 100;
    padding: 1.25rem 0;
    transition:
      background 0.35s ease,
      padding 0.35s ease,
      border-color 0.35s ease,
      box-shadow 0.35s ease;
    border-bottom: 1px solid transparent;
    background: transparent;
  }

  header.scrolled {
    background: rgba(10, 22, 40, 0.94);
    backdrop-filter: blur(16px);
    -webkit-backdrop-filter: blur(16px);
    padding: 0.85rem 0;
    border-bottom-color: rgba(255, 255, 255, 0.06);
    box-shadow: 0 4px 24px rgba(0, 0, 0, 0.12);
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .nav-inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1.5rem;
  }

  .logo {
    font-size: 1.5rem;
    font-weight: 800;
    color: #fff;
    text-decoration: none;
    letter-spacing: -0.03em;
    flex-shrink: 0;
  }

  .desktop-nav {
    display: flex;
    gap: 1.75rem;
    align-items: center;
  }

  .desktop-nav a {
    color: rgba(255, 255, 255, 0.72);
    text-decoration: none;
    font-size: 0.9rem;
    font-weight: 500;
    transition: color 0.2s;
  }

  .desktop-nav a:hover {
    color: #fff;
  }

  .nav-actions {
    display: flex;
    align-items: center;
    gap: 0.75rem;
  }

  .search-btn {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 40px;
    height: 40px;
    border: none;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.08);
    color: rgba(255, 255, 255, 0.85);
    cursor: pointer;
    transition: background 0.2s, color 0.2s;
  }

  .search-btn:hover {
    background: rgba(255, 255, 255, 0.14);
    color: #fff;
  }

  .search-btn :global(svg) {
    width: 18px;
    height: 18px;
  }

  .cta-btn {
    background: var(--meditek-emerald, #10b981);
    color: #fff;
    padding: 0.55rem 1.35rem;
    border-radius: 6px;
    text-decoration: none;
    font-size: 0.875rem;
    font-weight: 600;
    transition:
      background 0.2s,
      transform 0.2s,
      box-shadow 0.2s;
    flex-shrink: 0;
    box-shadow: 0 4px 14px rgba(16, 185, 129, 0.35);
  }

  .cta-btn:hover {
    background: var(--meditek-emerald-hover, #059669);
    transform: translateY(-1px);
    box-shadow: 0 6px 20px rgba(16, 185, 129, 0.45);
  }

  .menu-toggle {
    display: none;
    flex-direction: column;
    gap: 5px;
    background: none;
    border: none;
    cursor: pointer;
    padding: 4px;
  }

  .menu-toggle span {
    display: block;
    width: 22px;
    height: 2px;
    background: #fff;
    border-radius: 2px;
    transition:
      transform 0.25s,
      opacity 0.25s;
    transform-origin: center;
  }

  .menu-toggle span:nth-child(1).open {
    transform: rotate(45deg) translate(5px, 5px);
  }
  .menu-toggle span:nth-child(2).open {
    opacity: 0;
  }
  .menu-toggle span:nth-child(3).open {
    transform: rotate(-45deg) translate(5px, -5px);
  }

  .mobile-nav {
    display: flex;
    flex-direction: column;
    padding: 1rem 1.5rem 1.5rem;
    gap: 1rem;
    background: rgba(10, 22, 40, 0.98);
    border-top: 1px solid rgba(255, 255, 255, 0.06);
    animation: slideDown 0.25s ease;
  }

  .mobile-nav a {
    color: rgba(255, 255, 255, 0.78);
    text-decoration: none;
    font-size: 1rem;
    font-weight: 500;
  }

  .mobile-nav a:hover {
    color: #fff;
  }

  .mobile-cta {
    background: var(--meditek-emerald, #10b981) !important;
    color: #fff !important;
    padding: 0.75rem 1.25rem !important;
    border-radius: 6px;
    text-align: center;
    font-weight: 600 !important;
    margin-top: 0.25rem;
  }

  @keyframes slideDown {
    from {
      opacity: 0;
      transform: translateY(-8px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  @media (max-width: 900px) {
    .desktop-nav {
      display: none;
    }
    .nav-actions .cta-btn {
      display: none;
    }
    .menu-toggle {
      display: flex;
    }
  }

  @media (max-width: 480px) {
    .search-btn {
      display: none;
    }
  }
</style>
