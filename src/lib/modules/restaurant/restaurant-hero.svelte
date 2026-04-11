<script lang="ts">
  import { onMount } from 'svelte';

  let visible = $state(false);
  let parallaxY = $state(0);

  onMount(() => {
    requestAnimationFrame(() => {
      visible = true;
    });

    const onScroll = () => {
      parallaxY = window.scrollY * 0.35;
    };
    window.addEventListener('scroll', onScroll, { passive: true });
    return () => window.removeEventListener('scroll', onScroll);
  });
</script>

<section id="hero" class="hero">
  <div
    class="hero-bg"
    style="transform: translateY({parallaxY}px)"
    aria-hidden="true"
  ></div>
  <div class="hero-overlay" aria-hidden="true"></div>

  <div class="hero-content" class:visible>
    <p class="hero-eyebrow">Est. 1987 · Firenze, Italia</p>
    <div class="ornament" aria-hidden="true">
      <span class="line"></span>
      <span class="diamond"></span>
      <span class="line"></span>
    </div>
    <h1 class="hero-title">
      <span class="hero-title-sm">Italiano</span>
      <span class="hero-title-lg">Ristorante</span>
    </h1>
    <p class="hero-sub">
      An authentic taste of Italy — where every dish tells a story<br />
      of tradition, passion, and the finest ingredients.
    </p>
    <div class="hero-actions">
      <a href="#menu" class="btn-primary">View Our Menu</a>
      <a href="#story" class="btn-ghost">Our Story</a>
    </div>
  </div>

  <div class="hero-scroll" class:visible aria-hidden="true">
    <span class="scroll-label">Scroll</span>
    <span class="scroll-line"></span>
  </div>

  <div class="hero-badges" class:visible>
    <div class="badge">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><path d="M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.519 4.674a1 1 0 00.95.69h4.915c.969 0 1.371 1.24.588 1.81l-3.976 2.888a1 1 0 00-.363 1.118l1.518 4.674c.3.922-.755 1.688-1.538 1.118l-3.976-2.888a1 1 0 00-1.176 0l-3.976 2.888c-.783.57-1.838-.197-1.538-1.118l1.518-4.674a1 1 0 00-.363-1.118l-3.976-2.888c-.784-.57-.38-1.81.588-1.81h4.914a1 1 0 00.951-.69l1.519-4.674z"/></svg>
      <span>Michelin Starred</span>
    </div>
    <div class="badge-sep" aria-hidden="true">·</div>
    <div class="badge">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
      <span>Farm to Table</span>
    </div>
    <div class="badge-sep" aria-hidden="true">·</div>
    <div class="badge">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" d="M15.362 5.214A8.252 8.252 0 0112 21 8.25 8.25 0 016.038 7.048 8.287 8.287 0 009 9.6a8.983 8.983 0 013.361-6.867 8.21 8.21 0 003 2.48z"/></svg>
      <span>Award Winning</span>
    </div>
  </div>
</section>

<style>
  .hero {
    position: relative;
    height: 100vh;
    min-height: 620px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    text-align: center;
  }

  .hero-bg {
    position: absolute;
    inset: -10% 0;
    background-image: url('https://images.unsplash.com/photo-1414235077428-338989a2e8c0?auto=format&fit=crop&w=1920&q=80');
    background-size: cover;
    background-position: center;
    will-change: transform;
  }

  .hero-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(
      to bottom,
      rgba(10, 8, 5, 0.55) 0%,
      rgba(10, 8, 5, 0.62) 50%,
      rgba(10, 8, 5, 0.85) 100%
    );
  }

  .hero-content {
    position: relative;
    z-index: 1;
    opacity: 0;
    transform: translateY(28px);
    transition: opacity 1.1s ease 0.1s, transform 1.1s ease 0.1s;
    padding: 0 1.5rem;
  }

  .hero-content.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .hero-eyebrow {
    font-size: 0.75rem;
    font-weight: 500;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--rest-gold, #c9a96e);
    margin-bottom: 1.25rem;
  }

  .ornament {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.75rem;
    margin-bottom: 1.25rem;
  }

  .ornament .line {
    width: 48px;
    height: 1px;
    background: rgba(201, 169, 110, 0.5);
  }

  .ornament .diamond {
    width: 6px;
    height: 6px;
    background: var(--rest-gold, #c9a96e);
    transform: rotate(45deg);
  }

  .hero-title {
    display: flex;
    flex-direction: column;
    align-items: center;
    margin: 0 0 1.5rem;
    color: #fff;
    line-height: 1;
    gap: 0.1em;
  }

  .hero-title-sm {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: clamp(1.5rem, 4vw, 2.5rem);
    font-weight: 400;
    font-style: italic;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: rgba(255, 255, 255, 0.85);
  }

  .hero-title-lg {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: clamp(3rem, 10vw, 7.5rem);
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    line-height: 0.9;
  }

  .hero-sub {
    font-size: clamp(0.88rem, 1.5vw, 1rem);
    color: rgba(255, 255, 255, 0.6);
    line-height: 1.8;
    margin-bottom: 2.5rem;
    font-weight: 300;
    letter-spacing: 0.02em;
  }

  .hero-actions {
    display: flex;
    gap: 1.25rem;
    justify-content: center;
    flex-wrap: wrap;
  }

  .btn-primary {
    background: var(--rest-gold, #c9a96e);
    color: #0e0c09;
    padding: 0.85rem 2.25rem;
    text-decoration: none;
    font-size: 0.8rem;
    font-weight: 700;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    transition: background 0.25s, transform 0.2s, box-shadow 0.25s;
    box-shadow: 0 4px 24px rgba(201, 169, 110, 0.3);
  }

  .btn-primary:hover {
    background: var(--rest-gold-light, #e8c87a);
    transform: translateY(-2px);
    box-shadow: 0 8px 32px rgba(201, 169, 110, 0.4);
  }

  .btn-ghost {
    border: 1px solid rgba(255, 255, 255, 0.3);
    color: rgba(255, 255, 255, 0.85);
    padding: 0.85rem 2rem;
    text-decoration: none;
    font-size: 0.8rem;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    transition: border-color 0.25s, background 0.25s, color 0.25s;
  }

  .btn-ghost:hover {
    border-color: rgba(255, 255, 255, 0.65);
    background: rgba(255, 255, 255, 0.06);
    color: #fff;
  }

  .hero-scroll {
    position: absolute;
    bottom: 2.5rem;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.6rem;
    opacity: 0;
    transition: opacity 1s ease 1.2s;
    z-index: 1;
  }

  .hero-scroll.visible { opacity: 1; }

  .scroll-label {
    font-size: 0.65rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: rgba(255, 255, 255, 0.45);
  }

  .scroll-line {
    width: 1px;
    height: 48px;
    background: linear-gradient(to bottom, rgba(201, 169, 110, 0.6), transparent);
    animation: scrollPulse 2s ease-in-out infinite;
  }

  @keyframes scrollPulse {
    0%, 100% { opacity: 0.4; transform: scaleY(1); }
    50%       { opacity: 1;   transform: scaleY(1.15); }
  }

  .hero-badges {
    position: absolute;
    bottom: 2.5rem;
    right: 2rem;
    display: flex;
    align-items: center;
    gap: 0.75rem;
    opacity: 0;
    transition: opacity 1s ease 1.4s;
    z-index: 1;
  }

  .hero-badges.visible { opacity: 1; }

  .badge {
    display: flex;
    align-items: center;
    gap: 0.4rem;
    color: rgba(255, 255, 255, 0.5);
    font-size: 0.68rem;
    letter-spacing: 0.08em;
    text-transform: uppercase;
  }

  .badge svg {
    width: 14px;
    height: 14px;
    color: var(--rest-gold, #c9a96e);
  }

  .badge-sep {
    color: rgba(255, 255, 255, 0.2);
  }

  @media (max-width: 768px) {
    .hero-badges { display: none; }
    .hero-scroll { bottom: 1.5rem; }
  }

  @media (max-width: 480px) {
    .hero-scroll { display: none; }
  }
</style>
