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
      <a href="/lexara" class="logo">Lexara<span class="dot">.</span></a>

      <nav class="desktop-nav">
        <a href="#hero">Home</a>
        <a href="#about">About</a>
        <a href="#practice">Practice Areas</a>
        <a href="#blog">Blog</a>
        <a href="#faq">FAQ</a>
      </nav>

      <div class="nav-actions">
        <a href="#contact" class="cta-btn">Contact Us</a>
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
      <a href="#about" onclick={() => (mobileOpen = false)}>About</a>
      <a href="#practice" onclick={() => (mobileOpen = false)}>Practice Areas</a>
      <a href="#blog" onclick={() => (mobileOpen = false)}>Blog</a>
      <a href="#faq" onclick={() => (mobileOpen = false)}>FAQ</a>
      <a href="#contact" class="mobile-cta" onclick={() => (mobileOpen = false)}>Contact Us</a>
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
      background 0.35s ease,
      padding 0.35s ease,
      box-shadow 0.35s ease;
  }

  header.scrolled {
    background: rgba(20, 15, 12, 0.92);
    backdrop-filter: blur(16px);
    -webkit-backdrop-filter: blur(16px);
    padding: 0.9rem 0;
    box-shadow: 0 4px 24px rgba(0, 0, 0, 0.2);
  }

  .container {
    max-width: 1240px;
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
    font-family: 'Playfair Display', serif;
    font-size: 1.65rem;
    font-weight: 700;
    color: #fff;
    text-decoration: none;
    letter-spacing: -0.01em;
    flex-shrink: 0;
  }

  .dot {
    color: var(--lex-gold, #b08d57);
  }

  .desktop-nav {
    display: flex;
    gap: 2rem;
    align-items: center;
  }

  .desktop-nav a {
    color: rgba(255, 255, 255, 0.75);
    text-decoration: none;
    font-size: 0.92rem;
    font-weight: 500;
    transition: color 0.2s;
    position: relative;
  }

  .desktop-nav a:hover {
    color: #fff;
  }

  .nav-actions {
    display: flex;
    align-items: center;
  }

  .cta-btn {
    border: 1px solid var(--lex-gold, #b08d57);
    color: #fff;
    padding: 0.65rem 1.5rem;
    border-radius: 999px;
    text-decoration: none;
    font-size: 0.88rem;
    font-weight: 600;
    transition:
      background 0.25s,
      color 0.25s;
    flex-shrink: 0;
  }

  .cta-btn:hover {
    background: var(--lex-gold, #b08d57);
    color: #1b1512;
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
    background: rgba(20, 15, 12, 0.98);
    animation: slideDown 0.25s ease;
  }

  .mobile-nav a {
    color: rgba(255, 255, 255, 0.8);
    text-decoration: none;
    font-size: 1rem;
    font-weight: 500;
  }

  .mobile-nav a:hover {
    color: #fff;
  }

  .mobile-cta {
    border: 1px solid var(--lex-gold, #b08d57) !important;
    padding: 0.75rem 1.25rem !important;
    border-radius: 999px;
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
    .nav-actions {
      display: none;
    }
    .menu-toggle {
      display: flex;
    }
  }
</style>
