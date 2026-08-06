<script lang="ts">
  import { reveal } from './reveal.js';

  const faqs = [
    { q: 'How do I schedule a legal consultation?', a: 'You can book a consultation through our online form or by calling our office directly. We aim to respond within one business day.' },
    { q: 'How long does it take to resolve a legal case?', a: 'Timelines vary by case type and complexity. We provide a realistic estimate after the initial case evaluation.' },
    { q: 'What should I bring to my first meeting with a lawyer?', a: 'Bring any relevant documents, correspondence, and a written timeline of events related to your matter.' },
    { q: 'How much do your services cost?', a: 'Fees depend on the scope of work. We offer transparent quotes and, for some matters, flexible payment plans.' },
    { q: 'Will my legal information remain confidential?', a: 'Yes. All client communications are protected by attorney-client privilege and handled with strict confidentiality.' },
    { q: 'Can you help with international legal matters?', a: 'Yes, our network of partner firms allows us to support clients with cross-border legal needs.' },
  ];

  let openIndex = $state(0);

  function toggle(i: number) {
    openIndex = openIndex === i ? -1 : i;
  }
</script>

<section id="faq" class="faq">
  <div class="container">
    <div class="head reveal-up" use:reveal={0}>
      <p class="label">FAQs</p>
      <h2>Frequently Asked Questions</h2>
    </div>

    <div class="cols">
      {#each faqs as f, i}
        <div class="item reveal-up" class:open={openIndex === i} use:reveal={60 * (i % 3)}>
          <button type="button" class="head-btn" onclick={() => toggle(i)}>
            <span>{f.q}</span>
            <span class="plus" aria-hidden="true">{openIndex === i ? '−' : '+'}</span>
          </button>
          <div class="panel">
            <p>{f.a}</p>
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>

<style>
  .faq {
    padding: 5.5rem 0;
    background: #fff;
    color: var(--lex-text, #2a2420);
  }

  .container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .head {
    text-align: center;
    margin: 0 auto 3rem;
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
  }

  .cols {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1rem 2rem;
  }

  .item {
    background: var(--lex-cream, #f7f3ec);
    border-radius: 10px;
    padding: 0 1.5rem;
  }

  .head-btn {
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
    background: none;
    border: none;
    padding: 1.15rem 0;
    cursor: pointer;
    text-align: left;
    font-size: 0.95rem;
    font-weight: 600;
    color: var(--lex-text, #2a2420);
  }

  .plus {
    flex-shrink: 0;
    width: 1.6rem;
    height: 1.6rem;
    border-radius: 50%;
    background: rgba(176, 141, 87, 0.15);
    color: var(--lex-gold, #b08d57);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.05rem;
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
    padding: 0 0 1.15rem;
    font-size: 0.88rem;
    line-height: 1.6;
    color: rgba(42, 36, 32, 0.6);
  }

  @media (max-width: 800px) {
    .cols {
      grid-template-columns: 1fr;
    }
  }
</style>
