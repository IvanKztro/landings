<script lang="ts">
  import { reveal } from './reveal.js';

  const groupImg =
    'https://images.unsplash.com/photo-1521791136064-7986c2920216?auto=format&fit=crop&w=750&q=75';

  const areas = [
    { icon: '⚖', title: 'Commercial Litigation', desc: 'Representation in disputes, contract issues, claims and negotiations.' },
    { icon: '🏛', title: 'Corporate & Business Law', desc: 'Business formation, contracts, compliance, shareholder agreements.' },
    { icon: '👪', title: 'Family & Matrimonial Law', desc: 'Divorce, custody, alimony and guardianship handled with compassion.' },
    { icon: '🛡', title: 'Criminal & Defense Law', desc: 'Strategic defense for misdemeanor and felony cases.' },
  ];
</script>

<section id="practice" class="practice">
  <div class="container">
    <div class="grid">
      <div class="visual reveal-left" use:reveal={0}>
        <img src={groupImg} width="726" height="755" alt="Legal team in a meeting" loading="lazy" />
      </div>

      <div class="copy">
        <p class="label reveal-up" use:reveal={0}>Legal Services</p>
        <h2 class="reveal-up" use:reveal={60}>Explore Our Practice Areas</h2>
        <p class="lead reveal-up" use:reveal={120}>
          Choose from a wide range of legal services backed by experience and trust.
        </p>

        <div class="cards">
          {#each areas as a, i}
            <div class="card reveal-up" use:reveal={160 + i * 90}>
              <span class="ico" aria-hidden="true">{a.icon}</span>
              <h3>{a.title}</h3>
              <p>{a.desc}</p>
            </div>
          {/each}
        </div>
      </div>
    </div>
  </div>
</section>

<style>
  .practice {
    padding: 5.5rem 0;
    background: #fff;
    color: var(--lex-text, #2a2420);
  }

  .container {
    max-width: 1240px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .grid {
    display: grid;
    grid-template-columns: 0.85fr 1.15fr;
    gap: 3.5rem;
    align-items: center;
  }

  .visual img {
    width: 100%;
    height: 100%;
    max-height: 620px;
    object-fit: cover;
    border-radius: 12px;
    display: block;
  }

  .label {
    font-size: 0.78rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.14em;
    color: var(--lex-gold, #b08d57);
    margin-bottom: 0.75rem;
  }

  h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(1.9rem, 3.2vw, 2.6rem);
    font-weight: 600;
    line-height: 1.2;
    margin-bottom: 0.75rem;
  }

  .lead {
    font-size: 1rem;
    line-height: 1.7;
    color: rgba(42, 36, 32, 0.6);
    margin-bottom: 2.5rem;
  }

  .cards {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1.5rem;
  }

  .card {
    background: var(--lex-cream, #f7f3ec);
    border-radius: 12px;
    padding: 1.75rem 1.5rem;
    transition:
      box-shadow 0.25s ease,
      transform 0.25s ease;
  }

  .card:hover {
    transform: translateY(-3px);
    box-shadow: 0 14px 32px rgba(27, 21, 18, 0.08);
  }

  .ico {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 3rem;
    height: 3rem;
    border-radius: 50%;
    background: rgba(176, 141, 87, 0.15);
    font-size: 1.4rem;
    margin-bottom: 1rem;
  }

  .card h3 {
    font-size: 1.05rem;
    font-weight: 700;
    margin-bottom: 0.45rem;
    letter-spacing: -0.01em;
  }

  .card p {
    font-size: 0.88rem;
    line-height: 1.6;
    color: rgba(42, 36, 32, 0.58);
  }

  @media (max-width: 900px) {
    .grid {
      grid-template-columns: 1fr;
    }

    .visual img {
      max-height: 340px;
    }
  }

  @media (max-width: 560px) {
    .cards {
      grid-template-columns: 1fr;
    }
  }
</style>
