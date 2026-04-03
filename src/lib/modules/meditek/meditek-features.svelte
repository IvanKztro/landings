<script lang="ts">
  import { reveal } from './reveal.js';

  const features = [
    {
      title: 'Modern Equipment',
      desc: 'State-of-the-art analyzers and calibrated instruments for precise, reproducible results on every sample.',
      icon: 'lab',
    },
    {
      title: 'Expert Team',
      desc: 'Board-certified pathologists and trained technicians reviewing each case with clinical rigor.',
      icon: 'team',
    },
    {
      title: 'Fast Turnaround',
      desc: 'Structured workflows and digital tracking so you get critical results when timing matters most.',
      icon: 'clock',
    },
    {
      title: 'Quality Assured',
      desc: 'CAP-style QA programs, chain-of-custody protocols, and full traceability from draw to report.',
      icon: 'shield',
    },
  ];

  const partners = ['BioHealth', 'ClinLab EU', 'MedCert', 'PathCore', 'NovaDiag'];
</script>

<section id="features" class="features">
  <div class="container">
    <div class="section-head reveal-up" use:reveal={0}>
      <p class="label">Why Meditek</p>
      <h2>Precision at every step</h2>
    </div>

    <div class="grid">
      {#each features as f, i}
        <article class="card reveal-up" use:reveal={80 + i * 90}>
          <div class="hex-icon" aria-hidden="true">
            {#if f.icon === 'lab'}
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <path
                  d="M9 3h6l1 4v12a2 2 0 01-2 2H10a2 2 0 01-2-2V7l1-4zM9 3v4h6V3M10 12h4"
                  stroke-linecap="round"
                />
              </svg>
            {:else if f.icon === 'team'}
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2M9 11a4 4 0 100-8 4 4 0 000 8z" />
                <path d="M23 21v-2a4 4 0 00-3-3.87M16 3.13a4 4 0 010 7.75" stroke-linecap="round" />
              </svg>
            {:else if f.icon === 'clock'}
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <circle cx="12" cy="12" r="10" />
                <path d="M12 6v6l4 2" stroke-linecap="round" />
              </svg>
            {:else}
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z" />
              </svg>
            {/if}
          </div>
          <h3>{f.title}</h3>
          <p>{f.desc}</p>
        </article>
      {/each}
    </div>

    <div class="partners reveal-up" use:reveal={200}>
      <p class="partners-label">Trusted by partners worldwide</p>
      <div class="partner-row">
        {#each partners as name}
          <span class="partner">{name}</span>
        {/each}
      </div>
    </div>
  </div>
</section>

<style>
  .features {
    padding: 5.5rem 0;
    background: #f8fafc;
    color: var(--meditek-navy-text, #0f172a);
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .section-head {
    text-align: center;
    margin-bottom: 3rem;
  }

  .label {
    font-size: 0.78rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.14em;
    color: var(--meditek-emerald, #10b981);
    margin-bottom: 0.65rem;
  }

  h2 {
    font-size: clamp(1.75rem, 3vw, 2.25rem);
    font-weight: 800;
    letter-spacing: -0.03em;
    color: var(--meditek-navy, #0a1628);
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1.5rem;
  }

  .card {
    background: #fff;
    border-radius: 12px;
    padding: 1.75rem 1.5rem;
    border: 1px solid rgba(15, 23, 42, 0.06);
    box-shadow: 0 4px 24px rgba(15, 23, 42, 0.04);
    transition:
      transform 0.25s ease,
      box-shadow 0.25s ease;
  }

  .card:hover {
    transform: translateY(-4px);
    box-shadow: 0 12px 40px rgba(15, 23, 42, 0.08);
  }

  .hex-icon {
    width: 56px;
    height: 56px;
    margin-bottom: 1.25rem;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(145deg, rgba(16, 185, 129, 0.18), rgba(16, 185, 129, 0.06));
    color: var(--meditek-emerald-dark, #059669);
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
  }

  .hex-icon :global(svg) {
    width: 26px;
    height: 26px;
  }

  h3 {
    font-size: 1.1rem;
    font-weight: 700;
    margin-bottom: 0.65rem;
    color: var(--meditek-navy, #0a1628);
    letter-spacing: -0.02em;
  }

  p {
    font-size: 0.9rem;
    line-height: 1.65;
    color: rgba(15, 23, 42, 0.62);
  }

  .partners {
    margin-top: 3.5rem;
    padding-top: 2.5rem;
    border-top: 1px solid rgba(15, 23, 42, 0.08);
    text-align: center;
  }

  .partners-label {
    font-size: 0.75rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    color: rgba(15, 23, 42, 0.4);
    margin-bottom: 1.25rem;
  }

  .partner-row {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 1.25rem 2.5rem;
  }

  .partner {
    font-size: 1.05rem;
    font-weight: 700;
    color: rgba(15, 23, 42, 0.28);
    letter-spacing: 0.02em;
    filter: grayscale(1);
    user-select: none;
  }

  @media (max-width: 1024px) {
    .grid {
      grid-template-columns: repeat(2, 1fr);
    }
  }

  @media (max-width: 540px) {
    .grid {
      grid-template-columns: 1fr;
    }
  }
</style>
