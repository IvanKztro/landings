<script lang="ts">
  import { reveal } from './reveal.js';

  const processImg =
    'https://images.unsplash.com/photo-1450101499163-c8848c66ca85?auto=format&fit=crop&w=800&q=75';

  const steps = [
    {
      n: '01',
      title: 'Submit Your Case Details',
      desc: 'Tell us about your legal problem through our secure consultation form or by contacting us directly.',
    },
    {
      n: '02',
      title: 'Professional Case Evaluation',
      desc: 'Our attorneys review the facts, assess risk, and outline the strongest path forward for your matter.',
    },
    {
      n: '03',
      title: 'Build Your Legal Strategy',
      desc: 'We gather evidence, prepare filings, and move into representation step-by-step, keeping you informed.',
    },
  ];

  const services = [
    { icon: '⚖', title: 'Commercial Litigation', desc: 'Disputes, contract issues, claims and negotiations.' },
    { icon: '🏛', title: 'Corporate & Business Law', desc: 'Formation, contracts, compliance and agreements.' },
    { icon: '👪', title: 'Family & Matrimonial Law', desc: 'Divorce, custody, alimony and guardianship.' },
    { icon: '🛡', title: 'Criminal & Defense Law', desc: 'Strategic defense for misdemeanor and felony cases.' },
  ];
</script>

<section id="process" class="process">
  <div class="container">
    <div class="layout">
      <div class="text-col">
        <p class="label reveal-up" use:reveal={0}>How It Works</p>
        <h2 class="reveal-up" use:reveal={60}>A Simple &amp; Transparent Legal Process</h2>
        <p class="lead reveal-up" use:reveal={120}>
          Legal issues can feel stressful — which is why we follow a structured, easy-to-understand
          process from first contact to final resolution.
        </p>
        <div class="img-wrap reveal-up" use:reveal={180}>
          <img src={processImg} width="790" height="470" alt="Attorney signing a legal document" loading="lazy" />
        </div>
      </div>

      <div class="steps-col">
        {#each steps as s, i}
          <div class="step reveal-up" use:reveal={80 * i}>
            <span class="num">{s.n}</span>
            <h3>{s.title}</h3>
            <p>{s.desc}</p>
          </div>
        {/each}
      </div>
    </div>

    <div class="services-strip">
      {#each services as s, i}
        <div class="service reveal-up" use:reveal={80 * i}>
          <span class="s-icon" aria-hidden="true">{s.icon}</span>
          <h3>{s.title}</h3>
          <p>{s.desc}</p>
        </div>
      {/each}
    </div>
  </div>
</section>

<style>
  .process {
    padding: 5.5rem 0;
    background: #fff;
    color: var(--lex-text, #2a2420);
  }

  .container {
    max-width: 1240px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .layout {
    display: grid;
    grid-template-columns: 1.1fr 1fr;
    gap: 3.5rem;
    margin-bottom: 4rem;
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
    margin-bottom: 1.1rem;
  }

  .lead {
    font-size: 1rem;
    line-height: 1.7;
    color: rgba(42, 36, 32, 0.6);
    margin-bottom: 2rem;
    max-width: 30rem;
  }

  .img-wrap img {
    width: 100%;
    height: auto;
    border-radius: 12px;
    display: block;
    object-fit: cover;
  }

  .steps-col {
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
    justify-content: center;
  }

  .step {
    background: var(--lex-cream, #f7f3ec);
    border-radius: 12px;
    padding: 1.6rem 1.75rem;
    transition:
      box-shadow 0.25s ease,
      transform 0.25s ease;
  }

  .step:hover {
    transform: translateY(-3px);
    box-shadow: 0 14px 32px rgba(27, 21, 18, 0.08);
  }

  .num {
    display: inline-block;
    font-family: 'Playfair Display', serif;
    font-size: 1.1rem;
    font-weight: 700;
    color: var(--lex-gold, #b08d57);
    margin-bottom: 0.5rem;
  }

  .step h3 {
    font-size: 1.1rem;
    font-weight: 700;
    margin-bottom: 0.4rem;
    letter-spacing: -0.01em;
  }

  .step p {
    font-size: 0.9rem;
    line-height: 1.6;
    color: rgba(42, 36, 32, 0.6);
  }

  .services-strip {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1.5rem;
    padding-top: 3.5rem;
    border-top: 1px solid rgba(42, 36, 32, 0.08);
  }

  .service {
    background: var(--lex-cream, #f7f3ec);
    border-radius: 12px;
    padding: 1.75rem 1.5rem;
    transition:
      box-shadow 0.25s ease,
      transform 0.25s ease;
  }

  .service:hover {
    transform: translateY(-3px);
    box-shadow: 0 14px 32px rgba(27, 21, 18, 0.08);
  }

  .s-icon {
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

  .service h3 {
    font-size: 1.05rem;
    font-weight: 700;
    margin-bottom: 0.45rem;
    letter-spacing: -0.01em;
  }

  .service p {
    font-size: 0.88rem;
    line-height: 1.6;
    color: rgba(42, 36, 32, 0.58);
  }

  @media (max-width: 900px) {
    .layout {
      grid-template-columns: 1fr;
    }

    .services-strip {
      grid-template-columns: repeat(2, 1fr);
    }
  }

  @media (max-width: 560px) {
    .services-strip {
      grid-template-columns: 1fr;
    }
  }
</style>
