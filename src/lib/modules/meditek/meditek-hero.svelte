<script lang="ts">
  import { onMount } from 'svelte';

  let visible = $state(false);
  onMount(() => {
    requestAnimationFrame(() => {
      visible = true;
    });
  });

  const labImg =
    'https://images.unsplash.com/photo-1576086213369-97a306d36557?auto=format&fit=crop&w=900&q=80';
</script>

<section id="hero" class="hero">
  <div class="hero-bg" aria-hidden="true"></div>
  <div class="hero-overlay" aria-hidden="true"></div>

  <div class="container">
    <div class="hero-grid">
      <div class="hero-copy">
        <p class="eyebrow" class:visible>Certified laboratory excellence</p>
        <h1 class="hero-title" class:visible>
          High-Quality<br />
          <span class="accent">Laboratory</span> Services
        </h1>
        <p class="hero-sub" class:visible>
          Advanced diagnostics, rigorous quality control, and fast turnaround — Meditek delivers
          reliable results your patients and partners can trust.
        </p>
        <div class="hero-actions" class:visible>
          <a href="#contact" class="btn-primary">Learn More</a>
          <a href="#features" class="btn-ghost">Our Services</a>
        </div>
      </div>

      <div class="hero-visual" class:visible>
        <div class="hex-frame">
          <div class="hex-border"></div>
          <div class="hex-inner">
            <img src={labImg} width="560" height="640" alt="Scientists working in a modern laboratory" loading="eager" />
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<style>
  .hero {
    position: relative;
    min-height: min(100vh, 900px);
    display: flex;
    align-items: center;
    padding: 7.5rem 0 4.5rem;
    overflow: hidden;
    background: var(--meditek-navy, #0a1628);
  }

  .hero-bg {
    position: absolute;
    inset: 0;
    background-image: url('https://images.unsplash.com/photo-1582719471384-894fbb16e074?auto=format&fit=crop&w=1920&q=60');
    background-size: cover;
    background-position: center;
    opacity: 0.14;
  }

  .hero-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(105deg, rgba(10, 22, 40, 0.97) 0%, rgba(10, 22, 40, 0.88) 45%, rgba(10, 22, 40, 0.55) 100%);
  }

  .container {
    position: relative;
    z-index: 1;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1.5rem;
    width: 100%;
  }

  .hero-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3rem 4rem;
    align-items: center;
  }

  .eyebrow {
    font-size: 0.8rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.12em;
    color: var(--meditek-emerald, #10b981);
    margin-bottom: 1rem;
    opacity: 0;
    transform: translateY(16px);
    transition:
      opacity 0.65s ease 0.05s,
      transform 0.65s ease 0.05s;
  }

  .eyebrow.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .hero-title {
    font-size: clamp(2.25rem, 4.5vw, 3.35rem);
    font-weight: 800;
    line-height: 1.08;
    letter-spacing: -0.03em;
    color: #fff;
    margin: 0 0 1.25rem;
    opacity: 0;
    transform: translateY(24px);
    transition:
      opacity 0.7s ease 0.12s,
      transform 0.7s ease 0.12s;
  }

  .hero-title.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .accent {
    color: var(--meditek-emerald-light, #34d399);
  }

  .hero-sub {
    font-size: clamp(0.95rem, 1.5vw, 1.05rem);
    color: rgba(255, 255, 255, 0.62);
    line-height: 1.75;
    max-width: 32rem;
    margin-bottom: 2rem;
    opacity: 0;
    transform: translateY(20px);
    transition:
      opacity 0.7s ease 0.22s,
      transform 0.7s ease 0.22s;
  }

  .hero-sub.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .hero-actions {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
    opacity: 0;
    transform: translateY(18px);
    transition:
      opacity 0.7s ease 0.32s,
      transform 0.7s ease 0.32s;
  }

  .hero-actions.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .btn-primary {
    background: var(--meditek-emerald, #10b981);
    color: #fff;
    padding: 0.8rem 1.75rem;
    border-radius: 6px;
    text-decoration: none;
    font-size: 0.95rem;
    font-weight: 600;
    transition:
      background 0.2s,
      transform 0.2s,
      box-shadow 0.2s;
    box-shadow: 0 4px 18px rgba(16, 185, 129, 0.35);
  }

  .btn-primary:hover {
    background: var(--meditek-emerald-hover, #059669);
    transform: translateY(-2px);
    box-shadow: 0 8px 28px rgba(16, 185, 129, 0.45);
  }

  .btn-ghost {
    border: 1px solid rgba(255, 255, 255, 0.22);
    color: rgba(255, 255, 255, 0.88);
    padding: 0.8rem 1.5rem;
    border-radius: 6px;
    text-decoration: none;
    font-size: 0.95rem;
    font-weight: 500;
    transition:
      background 0.2s,
      border-color 0.2s;
  }

  .btn-ghost:hover {
    background: rgba(255, 255, 255, 0.06);
    border-color: rgba(255, 255, 255, 0.35);
  }

  .hero-visual {
    display: flex;
    justify-content: center;
    opacity: 0;
    transform: translateY(20px) scale(0.98);
    transition:
      opacity 0.85s ease 0.2s,
      transform 0.85s ease 0.2s;
  }

  .hero-visual.visible {
    opacity: 1;
    transform: translateY(0) scale(1);
  }

  .hex-frame {
    position: relative;
    width: min(100%, 420px);
    aspect-ratio: 1 / 1.12;
  }

  .hex-border {
    position: absolute;
    inset: -4px;
    background: linear-gradient(145deg, rgba(16, 185, 129, 0.65), rgba(16, 185, 129, 0.15));
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
  }

  .hex-inner {
    position: absolute;
    inset: 0;
    overflow: hidden;
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
    background: #0a1628;
  }

  .hex-inner img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center;
  }

  @media (max-width: 900px) {
    .hero-grid {
      grid-template-columns: 1fr;
      text-align: center;
    }

    .hero-copy {
      order: 1;
    }

    .hero-visual {
      order: 0;
    }

    .hero-sub {
      margin-left: auto;
      margin-right: auto;
    }

    .hero-actions {
      justify-content: center;
    }

    .hex-frame {
      width: min(100%, 340px);
      margin: 0 auto 1rem;
    }
  }

  @media (max-width: 480px) {
    .hero {
      padding: 6.5rem 0 3rem;
      min-height: auto;
    }
  }
</style>
