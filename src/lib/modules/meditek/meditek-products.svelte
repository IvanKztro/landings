<script lang="ts">
  import { reveal } from './reveal.js';

  const cards = [
    {
      title: 'Research-grade reagents',
      desc: 'Stable formulations and lot tracking for longitudinal studies and multi-site trials.',
    },
    {
      title: 'Diagnostic consumables',
      desc: 'Sterile, compliant supplies designed for high-throughput clinical environments.',
    },
  ];
</script>

<section id="products" class="products">
  <div class="bg" aria-hidden="true"></div>
  <div class="overlay" aria-hidden="true"></div>

  <div class="container">
    <div class="row reveal-up" use:reveal={0}>
      <div>
        <h2>Our laboratory products are of the highest quality</h2>
        <p class="sub">Everything we ship is validated against the same standards we use in-house.</p>
      </div>
      <a href="#contact" class="view-all">View All</a>
    </div>

    <div class="grid">
      {#each cards as c, i}
        <article class="card reveal-up" use:reveal={80 + i * 100}>
          <div class="hex" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <path d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4" />
            </svg>
          </div>
          <h3>{c.title}</h3>
          <p>{c.desc}</p>
        </article>
      {/each}
    </div>
  </div>
</section>

<style>
  .products {
    position: relative;
    padding: 5rem 0;
    color: #fff;
    overflow: hidden;
  }

  .bg {
    position: absolute;
    inset: 0;
    background: var(--meditek-navy, #0a1628);
    background-image: url('https://images.unsplash.com/photo-1518152006812-fabf1bd015ec?auto=format&fit=crop&w=1920&q=50');
    background-size: cover;
    background-position: center;
  }

  .overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(10, 22, 40, 0.94) 0%, rgba(10, 22, 40, 0.88) 100%);
  }

  .container {
    position: relative;
    z-index: 1;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .row {
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    gap: 2rem;
    margin-bottom: 2.5rem;
    flex-wrap: wrap;
  }

  h2 {
    font-size: clamp(1.65rem, 3vw, 2.15rem);
    font-weight: 800;
    letter-spacing: -0.03em;
    line-height: 1.2;
    max-width: 28rem;
    margin-bottom: 0.5rem;
  }

  .sub {
    font-size: 0.95rem;
    color: rgba(255, 255, 255, 0.55);
    line-height: 1.55;
    max-width: 32rem;
  }

  .view-all {
    display: inline-flex;
    align-items: center;
    padding: 0.65rem 1.35rem;
    border-radius: 6px;
    border: 1px solid rgba(255, 255, 255, 0.22);
    color: #fff;
    text-decoration: none;
    font-weight: 600;
    font-size: 0.9rem;
    transition:
      background 0.2s,
      border-color 0.2s;
    white-space: nowrap;
  }

  .view-all:hover {
    background: rgba(255, 255, 255, 0.08);
    border-color: rgba(255, 255, 255, 0.35);
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1.5rem;
  }

  .card {
    background: #fff;
    color: var(--meditek-navy, #0a1628);
    border-radius: 12px;
    padding: 2rem 1.75rem;
    box-shadow: 0 16px 48px rgba(0, 0, 0, 0.2);
    transition: transform 0.25s ease;
  }

  .card:hover {
    transform: translateY(-4px);
  }

  .hex {
    width: 52px;
    height: 52px;
    margin-bottom: 1.25rem;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(145deg, rgba(16, 185, 129, 0.2), rgba(16, 185, 129, 0.06));
    color: #059669;
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
  }

  .hex :global(svg) {
    width: 24px;
    height: 24px;
  }

  h3 {
    font-size: 1.15rem;
    font-weight: 800;
    margin-bottom: 0.65rem;
    letter-spacing: -0.02em;
  }

  .card p {
    font-size: 0.92rem;
    line-height: 1.65;
    color: rgba(15, 23, 42, 0.62);
  }

  @media (max-width: 700px) {
    .grid {
      grid-template-columns: 1fr;
    }

    .row {
      flex-direction: column;
      align-items: flex-start;
    }
  }
</style>
