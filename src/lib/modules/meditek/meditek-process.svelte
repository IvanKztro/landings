<script lang="ts">
  import { reveal } from './reveal.js';

  const steps = [
    {
      n: '1',
      title: 'Sample collection',
      desc: 'Barcoded kits and clear instructions ensure integrity from the first draw.',
    },
    {
      n: '2',
      title: 'Prep & analysis',
      desc: 'Specimens are processed under controlled conditions with full traceability.',
    },
    {
      n: '3',
      title: 'Quality review',
      desc: 'Technologists validate runs, flags, and controls before release.',
    },
    {
      n: '4',
      title: 'Secure delivery',
      desc: 'Encrypted reports reach your portal with audit-ready documentation.',
    },
  ];

  const centerImg =
    'https://images.unsplash.com/photo-1582719478250-c89cae4dc85b?auto=format&fit=crop&w=600&q=80';
</script>

<section id="process" class="process">
  <div class="container">
    <div class="head reveal-up" use:reveal={0}>
      <h2>Tests in the lab can be done in four simple steps.</h2>
      <p>A transparent workflow you can explain to patients and partners in minutes.</p>
    </div>

    <div class="layout">
      <div class="step s1 reveal-up" use:reveal={60}>
        <span class="num">{steps[0].n}</span>
        <h3>{steps[0].title}</h3>
        <p>{steps[0].desc}</p>
      </div>

      <div class="hex-center reveal-up" use:reveal={120}>
        <div class="hex-border"></div>
        <div class="hex-inner">
          <img src={centerImg} alt="Laboratory technician analyzing samples" loading="lazy" />
        </div>
      </div>

      <div class="step s2 reveal-up" use:reveal={60}>
        <span class="num">{steps[1].n}</span>
        <h3>{steps[1].title}</h3>
        <p>{steps[1].desc}</p>
      </div>

      <div class="step s3 reveal-up" use:reveal={140}>
        <span class="num">{steps[2].n}</span>
        <h3>{steps[2].title}</h3>
        <p>{steps[2].desc}</p>
      </div>

      <div class="step s4 reveal-up" use:reveal={140}>
        <span class="num">{steps[3].n}</span>
        <h3>{steps[3].title}</h3>
        <p>{steps[3].desc}</p>
      </div>
    </div>
  </div>
</section>

<style>
  .process {
    padding: 5.5rem 0;
    background: #fff;
    color: var(--meditek-navy, #0a1628);
  }

  .container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .head {
    text-align: center;
    max-width: 38rem;
    margin: 0 auto 3.5rem;
  }

  .head h2 {
    font-size: clamp(1.65rem, 3vw, 2.1rem);
    font-weight: 800;
    letter-spacing: -0.03em;
    line-height: 1.25;
    margin-bottom: 0.75rem;
  }

  .head p {
    font-size: 0.95rem;
    color: rgba(15, 23, 42, 0.55);
    line-height: 1.55;
  }

  .layout {
    display: grid;
    grid-template-columns: 1fr minmax(220px, 280px) 1fr;
    grid-template-rows: auto auto;
    gap: 2rem 2rem;
    align-items: center;
  }

  .hex-center {
    grid-row: 1 / 3;
    grid-column: 2;
    position: relative;
    justify-self: center;
    width: 100%;
    max-width: 280px;
    aspect-ratio: 1 / 1.1;
  }

  .s1 {
    grid-column: 1;
    grid-row: 1;
  }
  .s2 {
    grid-column: 3;
    grid-row: 1;
  }
  .s3 {
    grid-column: 1;
    grid-row: 2;
  }
  .s4 {
    grid-column: 3;
    grid-row: 2;
  }

  .step {
    background: #f8fafc;
    border: 1px solid rgba(15, 23, 42, 0.06);
    border-radius: 12px;
    padding: 1.35rem 1.25rem;
    transition:
      box-shadow 0.25s ease,
      border-color 0.25s ease;
  }

  .step:hover {
    border-color: rgba(16, 185, 129, 0.35);
    box-shadow: 0 8px 28px rgba(16, 185, 129, 0.12);
  }

  .num {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-width: 2rem;
    height: 2rem;
    padding: 0 0.5rem;
    border-radius: 6px;
    background: rgba(16, 185, 129, 0.15);
    color: #047857;
    font-weight: 800;
    font-size: 0.85rem;
    margin-bottom: 0.65rem;
  }

  .step h3 {
    font-size: 1rem;
    font-weight: 700;
    margin-bottom: 0.45rem;
    letter-spacing: -0.02em;
  }

  .step p {
    font-size: 0.88rem;
    line-height: 1.6;
    color: rgba(15, 23, 42, 0.58);
  }

  .hex-border {
    position: absolute;
    inset: -3px;
    background: linear-gradient(150deg, rgba(16, 185, 129, 0.5), rgba(16, 185, 129, 0.12));
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
  }

  .hex-inner {
    position: absolute;
    inset: 0;
    overflow: hidden;
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
    background: #e2e8f0;
  }

  .hex-inner img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  @media (max-width: 900px) {
    .layout {
      grid-template-columns: 1fr;
      grid-template-rows: none;
    }

    .hex-center {
      grid-row: auto;
      grid-column: 1;
      order: -1;
      margin-bottom: 0.5rem;
    }

    .s1,
    .s2,
    .s3,
    .s4 {
      grid-column: 1;
      grid-row: auto;
    }
  }
</style>
