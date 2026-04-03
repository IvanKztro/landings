<script lang="ts">
  import { reveal } from './reveal.js';

  const items = [
    {
      quote:
        'Meditek’s turnaround and clarity of reporting transformed how we coordinate care. Our physicians trust the numbers.',
      name: 'Dr. Elena Vásquez',
      role: 'Chief Medical Officer, Horizon Clinics',
      initials: 'EV',
    },
    {
      quote:
        'From sample logistics to digital results, the team is responsive and meticulous. It feels like an extension of our own lab.',
      name: 'Marcus Chen',
      role: 'Lab Director, Riverside Health',
      initials: 'MC',
    },
  ];
</script>

<section id="testimonials" class="testimonials">
  <div class="container">
    <div class="head reveal-up" use:reveal={0}>
      <h2>See what they are talking about</h2>
      <p>Leaders in clinical and research settings rely on Meditek for consistent, defensible outcomes.</p>
    </div>

    <div class="cards">
      {#each items as t, i}
        <article class="card reveal-up" use:reveal={100 + i * 100}>
          <div class="avatar" aria-hidden="true">{t.initials}</div>
          <h3>{t.name}</h3>
          <p class="role">{t.role}</p>
          <blockquote class="quote">“{t.quote}”</blockquote>
          <div class="stars" aria-label="5 out of 5 stars">★★★★★</div>
        </article>
      {/each}
    </div>
  </div>
</section>

<style>
  .testimonials {
    padding: 5.5rem 0;
    background: #fff;
    color: var(--meditek-navy, #0a1628);
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .head {
    text-align: center;
    max-width: 36rem;
    margin: 0 auto 3rem;
  }

  .head h2 {
    font-size: clamp(1.75rem, 3vw, 2.25rem);
    font-weight: 800;
    letter-spacing: -0.03em;
    margin-bottom: 0.75rem;
  }

  .head p {
    font-size: 0.95rem;
    color: rgba(15, 23, 42, 0.55);
    line-height: 1.6;
  }

  .cards {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1.75rem;
  }

  .card {
    background: #f8fafc;
    border: 1px solid rgba(15, 23, 42, 0.06);
    border-radius: 14px;
    padding: 2rem 1.75rem 1.75rem;
    text-align: center;
    transition:
      box-shadow 0.25s ease,
      transform 0.25s ease;
  }

  .card:hover {
    transform: translateY(-3px);
    box-shadow: 0 16px 40px rgba(15, 23, 42, 0.08);
  }

  .avatar {
    width: 72px;
    height: 72px;
    margin: 0 auto 1rem;
    border-radius: 50%;
    background: linear-gradient(145deg, #10b981, #047857);
    color: #fff;
    font-weight: 700;
    font-size: 1.1rem;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 8px 24px rgba(16, 185, 129, 0.35);
  }

  h3 {
    font-size: 1.05rem;
    font-weight: 700;
    margin-bottom: 0.25rem;
  }

  .role {
    font-size: 0.82rem;
    color: rgba(15, 23, 42, 0.45);
    margin-bottom: 1.1rem;
  }

  .quote {
    font-size: 0.95rem;
    line-height: 1.7;
    color: rgba(15, 23, 42, 0.72);
    font-style: italic;
    margin-bottom: 1.25rem;
  }

  .stars {
    color: #f59e0b;
    letter-spacing: 3px;
    font-size: 0.95rem;
  }

  @media (max-width: 700px) {
    .cards {
      grid-template-columns: 1fr;
    }
  }
</style>
