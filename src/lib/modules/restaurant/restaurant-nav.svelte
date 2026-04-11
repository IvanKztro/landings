<script lang="ts">
  import { onMount } from 'svelte';

  let scrolled = $state(false);
  let mobileOpen = $state(false);

  onMount(() => {
    const onScroll = () => {
      scrolled = window.scrollY > 60;
    };
    window.addEventListener('scroll', onScroll, { passive: true });
    return () => window.removeEventListener('scroll', onScroll);
  });
</script>

<header class:scrolled>
  <div class="container">
    <div class="nav-inner">
      <a href="/restaurant" class="logo">
        <span class="logo-script">Italianó</span>
      </a>

      <nav class="desktop-nav">
        <a href="#hero">Home</a>
        <a href="#story">Our Story</a>
        <a href="#menu">Menu</a>
        <a href="#wine">Wine</a>
        <a href="#blog">Journal</a>
        <a href="#booking">Reservations</a>
      </nav>

      <a href="#booking" class="cta-btn">Book a Table</a>

      <button class="menu-toggle" onclick={() => (mobileOpen = !mobileOpen)} aria-label="Toggle menu">
        <span class:open={mobileOpen}></span>
        <span class:open={mobileOpen}></span>
        <span class:open={mobileOpen}></span>
      </button>
    </div>
  </div>

  {#if mobileOpen}
    <div class="mobile-nav">
      <a href="#hero" onclick={() => (mobileOpen = false)}>Home</a>
      <a href="#story" onclick={() => (mobileOpen = false)}>Our Story</a>
      <a href="#menu" onclick={() => (mobileOpen = false)}>Menu</a>
      <a href="#wine" onclick={() => (mobileOpen = false)}>Wine</a>
      <a href="#blog" onclick={() => (mobileOpen = false)}>Journal</a>
      <a href="#booking" class="mobile-cta" onclick={() => (mobileOpen = false)}>Book a Table</a>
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
    padding: 1.5rem 0;
    transition:
      background 0.4s ease,
      padding 0.35s ease,
      backdrop-filter 0.4s ease,
      box-shadow 0.35s ease;
    background: transparent;
  }

  header.scrolled {
    background: rgba(10, 8, 5, 0.92);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    padding: 1rem 0;
    box-shadow: 0 1px 0 rgba(201, 169, 110, 0.12);
  }

  .container {
    max-width: 1280px;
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
    text-decoration: none;
    flex-shrink: 0;
  }

  .logo-script {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: 1.85rem;
    font-weight: 600;
    font-style: italic;
    color: #fff;
    letter-spacing: 0.01em;
  }

  .desktop-nav {
    display: flex;
    gap: 2rem;
    align-items: center;
  }

  .desktop-nav a {
    color: rgba(255, 255, 255, 0.7);
    text-decoration: none;
    font-size: 0.82rem;
    font-weight: 500;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    transition: color 0.2s;
    position: relative;
  }

  .desktop-nav a::after {
    content: '';
    position: absolute;
    bottom: -3px;
    left: 0;
    right: 0;
    height: 1px;
    background: var(--rest-gold, #c9a96e);
    transform: scaleX(0);
    transition: transform 0.25s ease;
    transform-origin: left;
  }

  .desktop-nav a:hover {
    color: #fff;
  }

  .desktop-nav a:hover::after {
    transform: scaleX(1);
  }

  .cta-btn {
    background: transparent;
    color: var(--rest-gold, #c9a96e);
    border: 1px solid var(--rest-gold, #c9a96e);
    padding: 0.55rem 1.4rem;
    text-decoration: none;
    font-size: 0.78rem;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    transition:
      background 0.25s,
      color 0.25s,
      transform 0.2s;
    flex-shrink: 0;
  }

  .cta-btn:hover {
    background: var(--rest-gold, #c9a96e);
    color: #0e0c09;
    transform: translateY(-1px);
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
    width: 24px;
    height: 1.5px;
    background: #fff;
    border-radius: 2px;
    transition:
      transform 0.28s ease,
      opacity 0.28s ease;
    transform-origin: center;
  }

  .menu-toggle span:nth-child(1).open { transform: rotate(45deg) translate(4.5px, 4.5px); }
  .menu-toggle span:nth-child(2).open { opacity: 0; }
  .menu-toggle span:nth-child(3).open { transform: rotate(-45deg) translate(4.5px, -4.5px); }

  .mobile-nav {
    display: flex;
    flex-direction: column;
    padding: 1.25rem 2rem 2rem;
    gap: 1.1rem;
    background: rgba(10, 8, 5, 0.97);
    border-top: 1px solid rgba(201, 169, 110, 0.15);
    animation: slideDown 0.28s ease;
  }

  .mobile-nav a {
    color: rgba(255, 255, 255, 0.75);
    text-decoration: none;
    font-size: 0.88rem;
    font-weight: 500;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    transition: color 0.2s;
  }

  .mobile-nav a:hover { color: #fff; }

  .mobile-cta {
    border: 1px solid var(--rest-gold, #c9a96e) !important;
    color: var(--rest-gold, #c9a96e) !important;
    padding: 0.8rem 1.25rem !important;
    text-align: center;
    margin-top: 0.5rem;
  }

  @keyframes slideDown {
    from { opacity: 0; transform: translateY(-8px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  @media (max-width: 960px) {
    .desktop-nav { display: none; }
    .cta-btn { display: none; }
    .menu-toggle { display: flex; }
  }
</style>
