<script lang="ts">
  import { reveal } from './reveal.js';

  const faqs = [
    {
      q: 'What industries do you work with?',
      a: 'We specialize in B2B SaaS, professional services, agencies, and e-commerce brands. If you have a sales team and a product worth selling, we can build VELOX systems that scale your revenue — regardless of industry.',
    },
    {
      q: 'How long until we see results?',
      a: 'Most clients see a measurable increase in booked meetings within the first 30 days. Full pipeline impact — including closed deals and revenue attribution — is typically visible by month 2 or 3.',
    },
    {
      q: 'Do I need to replace my current CRM?',
      a: 'No. We integrate natively with Salesforce, HubSpot, Pipedrive, and most modern CRMs. We build around your existing stack, not against it.',
    },
    {
      q: 'What makes Velox different from other agencies?',
      a: "We don't just consult — we build and own the results. Every system is custom, deployed, and actively optimized by our team. We don't hand you a playbook and disappear. We stay in until it works.",
    },
  ];

  let openIndex = $state<number | null>(0);

  function toggle(i: number) {
    openIndex = openIndex === i ? null : i;
  }
</script>

<section id="faq" class="faq">
  <div class="container">
    <div class="faq-grid">
      <!-- Left -->
      <div class="faq-left reveal-left" use:reveal={0}>
        <h2>FAQ</h2>
        <div class="arrow-deco" aria-hidden="true">
          <svg viewBox="0 0 120 120" fill="none">
            <path
              opacity="0.18"
              d="M116 13L116 91C116 93 115 95 113 97C111 99 109 100 107 100C105 100 103 99 101 97C99 95 98 93 98 91L98 27L15 113C13 115 11 116 9 116C7 116 5 115 3 113C1 111 0 109 0 107C0 105 1 103 3 101L86 15L28 15C26 15 24 14 22 12C20 10 19 8 19 6C19 4 20 2 22 0C24 -2 26 -3 28 -3L107 -3C108 -3 109 -3 110 -2.5C111 -2 112 -1.5 113 -1C114 -0.5 115 0 115.5 1C116 2 116 3 116 4L116 13Z"
              fill="#F5F9FF"
            />
          </svg>
        </div>
        <p class="faq-sub">
          Have questions about how we work?<br />Here are the most common ones.
        </p>
      </div>

      <!-- Right: accordion -->
      <div class="faq-right reveal-right" use:reveal={150}>
        {#each faqs as item, i}
          <div class="faq-item" class:open={openIndex === i}>
            <button class="faq-btn" onclick={() => toggle(i)}>
              <span class="faq-num">0{i + 1}</span>
              <span class="faq-q">{item.q}</span>
              <span class="faq-icon" aria-hidden="true">{openIndex === i ? '−' : '+'}</span>
            </button>
            <div class="faq-body">
              <p>{item.a}</p>
            </div>
          </div>
        {/each}
      </div>
    </div>
  </div>
</section>

<style>
  .faq {
    padding: 8rem 0;
    background: #090909;
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 2rem;
  }

  .faq-grid {
    display: grid;
    grid-template-columns: 1fr 1.5fr;
    gap: 6rem;
    align-items: start;
  }

  h2 {
    font-size: clamp(3rem, 7vw, 6rem);
    font-weight: 800;
    letter-spacing: -0.04em;
    line-height: 1;
    color: #fff;
    margin-bottom: 1rem;
  }

  .arrow-deco {
    width: 80px;
    height: 80px;
    margin-bottom: 1.5rem;
  }

  .faq-sub {
    font-size: 0.95rem;
    color: rgba(255,255,255,0.35);
    line-height: 1.7;
  }

  /* Accordion */
  .faq-item {
    border-bottom: 1px solid rgba(255,255,255,0.07);
  }

  .faq-item:first-child {
    border-top: 1px solid rgba(255,255,255,0.07);
  }

  .faq-btn {
    width: 100%;
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 1.5rem 0;
    background: none;
    border: none;
    color: #fff;
    cursor: pointer;
    text-align: left;
  }

  .faq-num {
    font-size: 0.75rem;
    font-weight: 700;
    color: #6366f1;
    letter-spacing: 0.05em;
    flex-shrink: 0;
    width: 2rem;
  }

  .faq-q {
    flex: 1;
    font-size: 1rem;
    font-weight: 600;
    color: rgba(255,255,255,0.85);
    line-height: 1.4;
    transition: color 0.2s;
  }

  .faq-item.open .faq-q,
  .faq-btn:hover .faq-q {
    color: #fff;
  }

  .faq-icon {
    font-size: 1.25rem;
    color: #6366f1;
    font-weight: 300;
    width: 1.5rem;
    text-align: center;
    flex-shrink: 0;
    transition: transform 0.25s;
  }

  .faq-item.open .faq-icon {
    transform: rotate(0deg);
  }

  .faq-body {
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.35s ease, padding 0.35s ease;
    padding: 0 0 0 3rem;
  }

  .faq-item.open .faq-body {
    max-height: 200px;
    padding: 0 0 1.5rem 3rem;
  }

  .faq-body p {
    font-size: 0.95rem;
    color: rgba(255,255,255,0.45);
    line-height: 1.8;
  }

  @media (max-width: 768px) {
    .faq-grid {
      grid-template-columns: 1fr;
      gap: 3rem;
    }

    h2 { font-size: 3.5rem; }
  }
</style>
