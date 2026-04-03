<script lang="ts">
  import { reveal } from './reveal.js';

  const cases = [
    {
      title: 'Molecular diagnostics suite',
      img: 'https://images.unsplash.com/photo-1581093450021-4a7360e9a6b5?auto=format&fit=crop&w=700&q=80',
    },
    {
      title: 'Clinical chemistry lab',
      img: 'https://images.unsplash.com/photo-1579165466949-3180a3d056d5?auto=format&fit=crop&w=700&q=80',
    },
    {
      title: 'Pathology & histology',
      img: 'https://images.unsplash.com/photo-1579684385127-1ef15d508118?auto=format&fit=crop&w=700&q=80',
    },
  ];
</script>

<section id="cases" class="cases">
  <div class="container">
    <div class="head reveal-up" use:reveal={0}>
      <h2>Our latest case studies</h2>
      <p>Real environments where Meditek workflows, instrumentation, and reporting come together.</p>
    </div>

    <div class="grid">
      {#each cases as c, i}
        <article class="item reveal-up" use:reveal={80 + i * 100}>
          <div class="img-wrap">
            <img src={c.img} alt="" loading="lazy" />
            <div class="shade"></div>
          </div>
          <h3>{c.title}</h3>
        </article>
      {/each}
    </div>
  </div>
</section>

<style>
  .cases {
    padding: 5rem 0;
    background: #f1f5f9;
    color: var(--meditek-navy, #0a1628);
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .head {
    text-align: center;
    max-width: 34rem;
    margin: 0 auto 2.75rem;
  }

  .head h2 {
    font-size: clamp(1.75rem, 3vw, 2.25rem);
    font-weight: 800;
    letter-spacing: -0.03em;
    margin-bottom: 0.65rem;
  }

  .head p {
    font-size: 0.95rem;
    color: rgba(15, 23, 42, 0.55);
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
  }

  .item {
    background: #fff;
    border-radius: 12px;
    overflow: hidden;
    border: 1px solid rgba(15, 23, 42, 0.06);
    box-shadow: 0 4px 20px rgba(15, 23, 42, 0.04);
    transition: transform 0.25s ease;
  }

  .item:hover {
    transform: translateY(-4px);
  }

  .img-wrap {
    position: relative;
    aspect-ratio: 4 / 3;
    overflow: hidden;
  }

  .img-wrap img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.5s ease;
  }

  .item:hover .img-wrap img {
    transform: scale(1.05);
  }

  .shade {
    position: absolute;
    inset: 0;
    background: linear-gradient(to top, rgba(10, 22, 40, 0.55), transparent 55%);
    opacity: 0.85;
  }

  h3 {
    padding: 1.1rem 1.15rem 1.25rem;
    font-size: 1rem;
    font-weight: 700;
    letter-spacing: -0.02em;
  }

  @media (max-width: 900px) {
    .grid {
      grid-template-columns: 1fr;
      max-width: 480px;
      margin: 0 auto;
    }
  }
</style>
