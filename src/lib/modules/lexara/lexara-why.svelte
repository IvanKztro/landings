<script lang="ts">
  import { reveal } from './reveal.js';

  const whyImg =
    'https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&w=800&q=75';

  const items = [
    {
      title: 'Experienced Attorneys',
      desc: 'Decades of combined courtroom and advisory experience across every practice area we serve.',
    },
    {
      title: 'Strategic Case Handling',
      desc: 'We build a tailored strategy for every matter, reducing surprises and keeping you in control.',
    },
    {
      title: 'Transparent Communication',
      desc: "We keep you informed at every step, so you can make confident decisions about your case.",
    },
  ];

  let openIndex = $state(0);

  function toggle(i: number) {
    openIndex = openIndex === i ? -1 : i;
  }
</script>

<section id="why" class="why">
  <div class="container">
    <div class="grid">
      <div class="copy">
        <p class="label reveal-up" use:reveal={0}>Why Lexara</p>
        <h2 class="reveal-up" use:reveal={60}>Why Clients Choose Our Law Firm</h2>
        <p class="lead reveal-up" use:reveal={120}>
          Legal issues can feel overwhelming — which is why we follow a structured, easy-to-understand
          process backed by strategic guidance at every step.
        </p>

        <div class="accordion reveal-up" use:reveal={180}>
          {#each items as item, i}
            <div class="item" class:open={openIndex === i}>
              <button type="button" class="head" onclick={() => toggle(i)}>
                <h4>{item.title}</h4>
                <span class="plus" aria-hidden="true">{openIndex === i ? '−' : '+'}</span>
              </button>
              <div class="panel">
                <p>{item.desc}</p>
              </div>
            </div>
          {/each}
        </div>
      </div>

      <div class="visual reveal-right" use:reveal={100}>
        <img src={whyImg} width="790" height="726" alt="Attorney consulting with a client" loading="lazy" />
      </div>
    </div>
  </div>
</section>

<style>
  .why {
    padding: 5.5rem 0;
    background: var(--lex-cream, #f7f3ec);
    color: var(--lex-text, #2a2420);
  }

  .container {
    max-width: 1240px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3.5rem;
    align-items: center;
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

  .accordion {
    display: flex;
    flex-direction: column;
  }

  .item {
    border-bottom: 1px solid rgba(42, 36, 32, 0.12);
  }

  .head {
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
    background: none;
    border: none;
    padding: 1.25rem 0;
    cursor: pointer;
    text-align: left;
  }

  .head h4 {
    font-size: 1.05rem;
    font-weight: 700;
    letter-spacing: -0.01em;
  }

  .plus {
    flex-shrink: 0;
    width: 1.75rem;
    height: 1.75rem;
    border-radius: 50%;
    background: rgba(176, 141, 87, 0.15);
    color: var(--lex-gold, #b08d57);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.1rem;
    font-weight: 600;
    transition: background 0.2s;
  }

  .item.open .plus {
    background: var(--lex-gold, #b08d57);
    color: #fff;
  }

  .panel {
    overflow: hidden;
    max-height: 0;
    transition: max-height 0.35s ease;
  }

  .item.open .panel {
    max-height: 200px;
  }

  .panel p {
    padding: 0 0 1.25rem;
    font-size: 0.92rem;
    line-height: 1.65;
    color: rgba(42, 36, 32, 0.6);
  }

  .visual img {
    width: 100%;
    height: min(560px, 70vh);
    object-fit: cover;
    border-radius: 12px;
    display: block;
  }

  @media (max-width: 900px) {
    .grid {
      grid-template-columns: 1fr;
    }

    .visual {
      order: -1;
    }

    .visual img {
      height: 320px;
    }
  }
</style>
