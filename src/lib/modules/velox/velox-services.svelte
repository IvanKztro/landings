<script lang="ts">
  import { reveal } from './reveal.js';

  const services = [
    {
      num: '01',
      title: 'AI Lead Generation',
      desc: 'We identify and qualify your ideal prospects using AI-powered data enrichment, behavioral scoring, and intent signals — so your team only talks to buyers ready to act.',
      gradient: 'linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%)',
    },
    {
      num: '02',
      title: 'Pipeline Automation',
      desc: 'Automate follow-ups, nurture sequences, and deal progression so no opportunity slips through the cracks. Your pipeline runs 24/7 without lifting a finger.',
      gradient: 'linear-gradient(135deg, #3b82f6 0%, #06b6d4 100%)',
    },
    {
      num: '03',
      title: 'Sales Intelligence',
      desc: 'Real-time dashboards and AI-driven insights that reveal where your revenue is leaking and exactly where to focus for maximum ROI every single quarter.',
      gradient: 'linear-gradient(135deg, #10b981 0%, #059669 100%)',
    },
  ];

  const tags = ['CRM Integration', 'Outbound AI', 'Email Sequences', 'Call Intelligence', 'Deal Scoring', 'Lead Enrichment', 'Sales Forecasting', 'LinkedIn Automation'];
</script>

<section id="services" class="services">
  <div class="container">
    <div class="section-header">
      <div class="reveal-left" use:reveal={0}>
        <p class="label">What We Build</p>
        <h2>From Ideas to<br />Intelligent Revenue</h2>
      </div>
      <a href="#contact" class="header-link reveal-right" use:reveal={100}>All services &nbsp;→</a>
    </div>

    <div class="services-grid">
      {#each services as svc, i}
        <div class="service-card reveal-up" use:reveal={i * 120} style="--grad: {svc.gradient}">
          <div class="card-border"></div>
          <div class="card-inner">
            <span class="card-num">{svc.num}</span>
            <h3>{svc.title}</h3>
            <p>{svc.desc}</p>
            <div class="card-arrow">→</div>
          </div>
        </div>
      {/each}
    </div>

    <div class="tags-row reveal-up" use:reveal={200}>
      {#each tags as tag}
        <span class="tag">{tag}</span>
      {/each}
    </div>
  </div>
</section>

<style>
  .services {
    padding: 8rem 0;
    background: #060606;
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 2rem;
  }

  .section-header {
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    margin-bottom: 3.5rem;
    gap: 2rem;
    flex-wrap: wrap;
  }

  .label {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    font-size: 0.8rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    color: #6366f1;
    margin-bottom: 1rem;
  }

  .label::before {
    content: '';
    width: 20px;
    height: 2px;
    background: #6366f1;
    border-radius: 2px;
  }

  h2 {
    font-size: clamp(2rem, 4vw, 3rem);
    font-weight: 800;
    letter-spacing: -0.03em;
    line-height: 1.1;
    color: #fff;
  }

  .header-link {
    color: rgba(255,255,255,0.45);
    text-decoration: none;
    font-size: 0.9rem;
    font-weight: 500;
    border: 1px solid rgba(255,255,255,0.1);
    padding: 0.5rem 1.25rem;
    border-radius: 100px;
    transition: all 0.2s;
    align-self: flex-end;
    white-space: nowrap;
  }

  .header-link:hover {
    color: #fff;
    border-color: rgba(255,255,255,0.25);
  }

  .services-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
    margin-bottom: 3rem;
  }

  .service-card {
    position: relative;
    border-radius: 20px;
    padding: 2px;
    cursor: pointer;
    transition: transform 0.3s ease;
  }

  .service-card:hover {
    transform: translateY(-8px);
  }

  .card-border {
    position: absolute;
    inset: 0;
    border-radius: 20px;
    background: var(--grad);
    opacity: 0;
    transition: opacity 0.3s;
    -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
    mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
    -webkit-mask-composite: xor;
    mask-composite: exclude;
    padding: 2px;
  }

  .service-card:hover .card-border {
    opacity: 1;
  }

  .card-inner {
    position: relative;
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.07);
    border-radius: 18px;
    padding: 2.5rem 2rem;
    height: 100%;
    display: flex;
    flex-direction: column;
    gap: 1rem;
    transition: background 0.3s, border-color 0.3s;
  }

  .service-card:hover .card-inner {
    background: rgba(255,255,255,0.05);
    border-color: transparent;
  }

  .card-num {
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 0.08em;
    color: #6366f1;
    text-transform: uppercase;
  }

  h3 {
    font-size: 1.3rem;
    font-weight: 700;
    color: #fff;
    letter-spacing: -0.02em;
    line-height: 1.3;
  }

  p {
    font-size: 0.95rem;
    color: rgba(255,255,255,0.45);
    line-height: 1.75;
    flex: 1;
  }

  .card-arrow {
    font-size: 1.2rem;
    color: rgba(255,255,255,0.15);
    transition: color 0.2s, transform 0.2s;
    align-self: flex-start;
  }

  .service-card:hover .card-arrow {
    color: #6366f1;
    transform: translateX(4px);
  }

  .tags-row {
    display: flex;
    flex-wrap: wrap;
    gap: 0.6rem;
    padding-top: 1rem;
    border-top: 1px solid rgba(255,255,255,0.06);
  }

  .tag {
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.08);
    color: rgba(255,255,255,0.45);
    font-size: 0.8rem;
    font-weight: 500;
    padding: 0.4rem 1rem;
    border-radius: 100px;
    transition: all 0.2s;
    cursor: default;
  }

  .tag:hover {
    background: rgba(99,102,241,0.1);
    border-color: rgba(99,102,241,0.3);
    color: rgba(255,255,255,0.75);
  }

  @media (max-width: 768px) {
    .services-grid { grid-template-columns: 1fr; }
    .section-header { flex-direction: column; align-items: flex-start; }
  }
</style>
