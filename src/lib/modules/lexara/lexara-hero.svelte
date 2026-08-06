<script lang="ts">
  import { onMount } from 'svelte';

  let visible = $state(false);
  onMount(() => {
    requestAnimationFrame(() => {
      visible = true;
    });
  });

  const heroImg =
    'https://images.unsplash.com/photo-1521791136064-7986c2920216?auto=format&fit=crop&w=1920&q=70';

  const title = 'Trusted Legal Counsel For Individuals & Businesses';
  const words = title.split(' ');
</script>

<section id="hero" class="hero">
  <div class="hero-bg" style={`background-image: url('${heroImg}')`} aria-hidden="true"></div>
  <div class="hero-overlay" aria-hidden="true"></div>

  <div class="container">
    <div class="content">
      <p class="eyebrow" class:visible>Est. counsel you can rely on</p>
      <h1 class="title">
        {#each words as w, i}
          <span class="word" style={`--i:${i}`} class:visible>{w}&nbsp;</span>
        {/each}
      </h1>
      <div class="actions" class:visible>
        <a href="#contact" class="btn-primary">Book a Consultation</a>
        <a href="#practice" class="btn-ghost">View Practice Areas</a>
      </div>
      <p class="lead" class:visible>
        We deliver clear, strategic, results-focused legal solutions. From complex disputes to
        everyday matters, our attorneys protect your interests with precision and care.
      </p>
    </div>
  </div>
</section>

<style>
  .hero {
    position: relative;
    min-height: min(100vh, 880px);
    display: flex;
    align-items: flex-end;
    padding: 8rem 0 4.5rem;
    overflow: hidden;
    background: var(--lex-ink, #1b1512);
  }

  .hero-bg {
    position: absolute;
    inset: 0;
    background-size: cover;
    background-position: center;
    transform: scale(1.08);
    animation: slowZoom 18s ease-in-out infinite alternate;
  }

  @keyframes slowZoom {
    from {
      transform: scale(1.08);
    }
    to {
      transform: scale(1);
    }
  }

  .hero-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(
      100deg,
      rgba(20, 15, 12, 0.96) 0%,
      rgba(20, 15, 12, 0.78) 45%,
      rgba(20, 15, 12, 0.35) 100%
    );
  }

  .container {
    position: relative;
    z-index: 1;
    max-width: 1240px;
    margin: 0 auto;
    padding: 0 1.5rem;
    width: 100%;
  }

  .content {
    max-width: 46rem;
  }

  .eyebrow {
    font-size: 0.82rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.16em;
    color: var(--lex-gold-light, #d4af7a);
    margin-bottom: 1.1rem;
    opacity: 0;
    transform: translateY(14px);
    transition:
      opacity 0.65s ease 0.05s,
      transform 0.65s ease 0.05s;
  }

  .eyebrow.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .title {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2.4rem, 5vw, 4rem);
    font-weight: 600;
    line-height: 1.14;
    letter-spacing: -0.01em;
    color: #fff;
    margin: 0 0 1.5rem;
  }

  .word {
    display: inline-block;
    opacity: 0;
    filter: blur(6px);
    transform: translateY(16px);
    transition:
      opacity 0.6s ease,
      filter 0.6s ease,
      transform 0.6s ease;
    transition-delay: calc(var(--i) * 70ms);
  }

  .word.visible {
    opacity: 1;
    filter: blur(0);
    transform: translateY(0);
  }

  .actions {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
    margin-bottom: 2rem;
    opacity: 0;
    transform: translateY(18px);
    transition:
      opacity 0.7s ease 0.6s,
      transform 0.7s ease 0.6s;
  }

  .actions.visible {
    opacity: 1;
    transform: translateY(0);
  }

  .btn-primary {
    background: #fff;
    color: var(--lex-ink, #1b1512);
    padding: 0.9rem 1.9rem;
    border-radius: 999px;
    text-decoration: none;
    font-size: 0.95rem;
    font-weight: 600;
    transition:
      background 0.25s,
      color 0.25s,
      transform 0.25s;
  }

  .btn-primary:hover {
    background: var(--lex-gold, #b08d57);
    color: #fff;
    transform: translateY(-2px);
  }

  .btn-ghost {
    border: 1px solid rgba(255, 255, 255, 0.3);
    color: #fff;
    padding: 0.9rem 1.7rem;
    border-radius: 999px;
    text-decoration: none;
    font-size: 0.95rem;
    font-weight: 500;
    transition:
      background 0.2s,
      border-color 0.2s;
  }

  .btn-ghost:hover {
    background: rgba(255, 255, 255, 0.08);
    border-color: rgba(255, 255, 255, 0.5);
  }

  .lead {
    color: rgba(255, 255, 255, 0.62);
    font-size: 1rem;
    line-height: 1.75;
    max-width: 34rem;
    padding-left: 1.25rem;
    border-left: 2px solid var(--lex-gold, #b08d57);
    opacity: 0;
    transform: translateY(16px);
    transition:
      opacity 0.7s ease 0.75s,
      transform 0.7s ease 0.75s;
  }

  .lead.visible {
    opacity: 1;
    transform: translateY(0);
  }

  @media (max-width: 600px) {
    .hero {
      padding: 7rem 0 3.5rem;
      align-items: center;
      min-height: auto;
    }

    .content {
      text-align: center;
    }

    .actions {
      justify-content: center;
    }

    .lead {
      margin: 0 auto;
      text-align: left;
    }
  }
</style>
