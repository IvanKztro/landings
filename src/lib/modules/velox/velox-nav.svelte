<script lang="ts">
  import { onMount } from 'svelte';

  let scrolled = $state(false);
  let mobileOpen = $state(false);

  onMount(() => {
    const onScroll = () => { scrolled = window.scrollY > 60; };
    window.addEventListener('scroll', onScroll, { passive: true });
    return () => window.removeEventListener('scroll', onScroll);
  });
</script>

<header class:scrolled>
  <div class="container">
    <div class="nav-inner">
      <a href="/velox" class="logo">Velox<span>.</span></a>

      <nav class="desktop-nav">
        <a href="#services">Services</a>
        <a href="#process">Process</a>
        <a href="#testimonials">Results</a>
        <a href="#faq">FAQ</a>
      </nav>

      <a href="#contact" class="cta-btn">Book A Call &nbsp;→</a>

      <button class="menu-toggle" onclick={() => mobileOpen = !mobileOpen} aria-label="Menu">
        <span class:open={mobileOpen}></span>
        <span class:open={mobileOpen}></span>
        <span class:open={mobileOpen}></span>
      </button>
    </div>
  </div>

  {#if mobileOpen}
    <div class="mobile-nav">
      <a href="#services" onclick={() => mobileOpen = false}>Services</a>
      <a href="#process" onclick={() => mobileOpen = false}>Process</a>
      <a href="#testimonials" onclick={() => mobileOpen = false}>Results</a>
      <a href="#faq" onclick={() => mobileOpen = false}>FAQ</a>
      <a href="#contact" class="mobile-cta" onclick={() => mobileOpen = false}>Book A Call →</a>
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
    padding: 1.75rem 0;
    transition: background 0.3s ease, padding 0.3s ease, border-color 0.3s ease;
    border-bottom: 1px solid transparent;
  }

  header.scrolled {
    background: rgba(6, 6, 6, 0.88);
    backdrop-filter: blur(24px);
    -webkit-backdrop-filter: blur(24px);
    padding: 1.1rem 0;
    border-bottom-color: rgba(255, 255, 255, 0.06);
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 2rem;
  }

  .nav-inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 2rem;
  }

  .logo {
    font-size: 1.6rem;
    font-weight: 800;
    color: #fff;
    text-decoration: none;
    letter-spacing: -0.03em;
    flex-shrink: 0;
  }

  .logo span {
    color: #6366f1;
  }

  .desktop-nav {
    display: flex;
    gap: 2.5rem;
  }

  .desktop-nav a {
    color: rgba(255, 255, 255, 0.55);
    text-decoration: none;
    font-size: 0.9375rem;
    font-weight: 500;
    transition: color 0.2s;
    letter-spacing: 0.01em;
  }

  .desktop-nav a:hover {
    color: #fff;
  }

  .cta-btn {
    background: #6366f1;
    color: #fff;
    padding: 0.6rem 1.4rem;
    border-radius: 100px;
    text-decoration: none;
    font-size: 0.875rem;
    font-weight: 600;
    transition: background 0.2s, transform 0.2s, box-shadow 0.2s;
    flex-shrink: 0;
    letter-spacing: 0.01em;
  }

  .cta-btn:hover {
    background: #818cf8;
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(99, 102, 241, 0.35);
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
    transition: transform 0.25s, opacity 0.25s;
    transform-origin: center;
  }

  .menu-toggle span:nth-child(1).open { transform: rotate(45deg) translate(5px, 5px); }
  .menu-toggle span:nth-child(2).open { opacity: 0; }
  .menu-toggle span:nth-child(3).open { transform: rotate(-45deg) translate(5px, -5px); }

  .mobile-nav {
    display: flex;
    flex-direction: column;
    padding: 1.5rem 2rem 2rem;
    gap: 1.25rem;
    background: rgba(6, 6, 6, 0.96);
    border-top: 1px solid rgba(255, 255, 255, 0.06);
    animation: slideDown 0.25s ease;
  }

  .mobile-nav a {
    color: rgba(255, 255, 255, 0.7);
    text-decoration: none;
    font-size: 1.1rem;
    font-weight: 500;
    transition: color 0.2s;
  }

  .mobile-nav a:hover { color: #fff; }

  .mobile-cta {
    background: #6366f1 !important;
    color: #fff !important;
    padding: 0.75rem 1.5rem;
    border-radius: 100px;
    text-align: center;
    font-weight: 600 !important;
    margin-top: 0.5rem;
  }

  @keyframes slideDown {
    from { opacity: 0; transform: translateY(-8px); }
    to { opacity: 1; transform: translateY(0); }
  }

  @media (max-width: 768px) {
    .desktop-nav { display: none; }
    .cta-btn { display: none; }
    .menu-toggle { display: flex; }
  }
</style>
