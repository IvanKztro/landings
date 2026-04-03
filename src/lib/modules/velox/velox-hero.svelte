<script lang="ts">
  import { onMount } from 'svelte';

  let visible = $state(false);
  onMount(() => {
    requestAnimationFrame(() => { visible = true; });
  });
</script>

<section class="hero">
  <!-- Background grid -->
  <div class="grid-bg"></div>
  <!-- Glow blobs -->
  <div class="blob blob-1"></div>
  <div class="blob blob-2"></div>

  <div class="container">
    <div class="hero-badge" class:visible>
      <span class="badge-dot"></span>
      <span>Trusted by 200+ B2B Companies</span>
    </div>

    <h1 class="hero-title" class:visible>
      <span class="line">Your VELOX Partner</span>
      <span class="line accent">for Explosive</span>
      <span class="line">Sales Growth.</span>
    </h1>

    <p class="hero-sub" class:visible>
      We build intelligent sales automation systems that turn cold outreach<br class="br" />
      into closed deals — faster, smarter, and at scale.
    </p>

    <div class="hero-actions" class:visible>
      <a href="#contact" class="btn-primary">Book A Call &nbsp;→</a>
      <a href="#services" class="btn-ghost">See Our Work</a>
    </div>

    <div class="hero-stats" class:visible>
      <div class="stat">
        <p class="stat-num">3x</p>
        <p class="stat-lbl">More Meetings Booked</p>
      </div>
      <div class="stat-sep"></div>
      <div class="stat">
        <p class="stat-num">40%</p>
        <p class="stat-lbl">Shorter Sales Cycles</p>
      </div>
      <div class="stat-sep"></div>
      <div class="stat">
        <p class="stat-num">$2M+</p>
        <p class="stat-lbl">Revenue Generated</p>
      </div>

      <div class="rating">
        <div class="stars">★★★★★</div>
        <p class="rating-text"><strong>4.9</strong> / 100+ clients</p>
      </div>
    </div>
  </div>
</section>

<style>
  .hero {
    position: relative;
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding: 10rem 0 6rem;
    overflow: hidden;
  }

  /* Grid background */
  .grid-bg {
    position: absolute;
    inset: 0;
    background-image:
      linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px);
    background-size: 60px 60px;
    mask-image: radial-gradient(ellipse 80% 70% at 50% 0%, black 30%, transparent 100%);
  }

  /* Glow blobs */
  .blob {
    position: absolute;
    border-radius: 50%;
    filter: blur(120px);
    pointer-events: none;
  }

  .blob-1 {
    width: 700px;
    height: 700px;
    background: rgba(99, 102, 241, 0.18);
    top: -200px;
    left: -200px;
  }

  .blob-2 {
    width: 500px;
    height: 500px;
    background: rgba(139, 92, 246, 0.12);
    bottom: -100px;
    right: -100px;
  }

  .container {
    position: relative;
    z-index: 1;
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 2rem;
  }

  /* Badge */
  .hero-badge {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    background: rgba(99, 102, 241, 0.12);
    border: 1px solid rgba(99, 102, 241, 0.3);
    padding: 0.4rem 1rem;
    border-radius: 100px;
    font-size: 0.8rem;
    font-weight: 500;
    color: rgba(255,255,255,0.75);
    letter-spacing: 0.02em;
    margin-bottom: 2rem;
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease 0.1s, transform 0.6s ease 0.1s;
  }

  .hero-badge.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .badge-dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: #6366f1;
    box-shadow: 0 0 8px rgba(99, 102, 241, 0.8);
    animation: pulse 2s infinite;
  }

  @keyframes pulse {
    0%, 100% { box-shadow: 0 0 8px rgba(99,102,241,0.8); }
    50% { box-shadow: 0 0 16px rgba(99,102,241,1); }
  }

  /* Title */
  .hero-title {
    font-size: clamp(3rem, 7vw, 6rem);
    font-weight: 800;
    line-height: 1.05;
    letter-spacing: -0.03em;
    margin: 0 0 1.75rem;
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.7s ease 0.25s, transform 0.7s ease 0.25s;
  }

  .hero-title.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .line {
    display: block;
    color: #fff;
  }

  .line.accent {
    background: linear-gradient(90deg, #6366f1 0%, #a78bfa 50%, #818cf8 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  /* Subtitle */
  .hero-sub {
    font-size: clamp(1rem, 2vw, 1.2rem);
    color: rgba(255,255,255,0.5);
    line-height: 1.7;
    margin-bottom: 2.5rem;
    opacity: 0;
    transform: translateY(24px);
    transition: opacity 0.7s ease 0.4s, transform 0.7s ease 0.4s;
  }

  .hero-sub.visible {
    opacity: 1;
    transform: translateY(0);
  }

  /* CTA buttons */
  .hero-actions {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
    margin-bottom: 4rem;
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.7s ease 0.55s, transform 0.7s ease 0.55s;
  }

  .hero-actions.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .btn-primary {
    background: #6366f1;
    color: #fff;
    padding: 0.875rem 2rem;
    border-radius: 100px;
    text-decoration: none;
    font-size: 1rem;
    font-weight: 600;
    transition: all 0.25s;
    letter-spacing: 0.01em;
  }

  .btn-primary:hover {
    background: #818cf8;
    transform: translateY(-3px);
    box-shadow: 0 10px 30px rgba(99, 102, 241, 0.4);
  }

  .btn-ghost {
    background: rgba(255,255,255,0.06);
    color: rgba(255,255,255,0.75);
    padding: 0.875rem 2rem;
    border-radius: 100px;
    text-decoration: none;
    font-size: 1rem;
    font-weight: 500;
    border: 1px solid rgba(255,255,255,0.1);
    transition: all 0.25s;
  }

  .btn-ghost:hover {
    background: rgba(255,255,255,0.1);
    color: #fff;
  }

  /* Stats */
  .hero-stats {
    display: flex;
    align-items: center;
    gap: 2.5rem;
    flex-wrap: wrap;
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.7s ease 0.7s, transform 0.7s ease 0.7s;
  }

  .hero-stats.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .stat { display: flex; flex-direction: column; gap: 2px; }

  .stat-num {
    font-size: 2.25rem;
    font-weight: 800;
    color: #fff;
    letter-spacing: -0.03em;
    line-height: 1;
  }

  .stat-lbl {
    font-size: 0.8rem;
    color: rgba(255,255,255,0.4);
    font-weight: 500;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  .stat-sep {
    width: 1px;
    height: 3rem;
    background: rgba(255,255,255,0.1);
  }

  .rating {
    margin-left: auto;
    text-align: right;
  }

  .stars {
    color: #f59e0b;
    font-size: 1rem;
    letter-spacing: 2px;
    margin-bottom: 2px;
  }

  .rating-text {
    font-size: 0.8rem;
    color: rgba(255,255,255,0.45);
  }

  .rating-text strong {
    color: rgba(255,255,255,0.75);
  }

  .br { display: none; }

  @media (min-width: 768px) {
    .br { display: initial; }
  }

  @media (max-width: 640px) {
    .hero { padding: 8rem 0 4rem; }
    .stat-num { font-size: 1.75rem; }
    .rating { margin-left: 0; text-align: left; }
    .stat-sep { display: none; }
  }
</style>
