<script lang="ts">
  import { reveal } from './reveal.js';

  const steps = [
    {
      num: '01',
      title: 'Discovery & Audit',
      desc: 'We analyze your current sales process, identify leaks in the pipeline, and define the highest-impact opportunities for AI automation.',
    },
    {
      num: '02',
      title: 'Strategy & Design',
      desc: 'We design a custom AI sales system tailored to your ICP, sales motion, and revenue goals — no templates, no shortcuts.',
    },
    {
      num: '03',
      title: 'Build & Integrate',
      desc: 'We build and deploy the system, integrating with your existing CRM and tools. Zero disruption to your current workflow.',
    },
    {
      num: '04',
      title: 'Launch & Optimize',
      desc: 'We launch, monitor every metric, and continuously optimize until the system delivers consistent, predictable revenue growth.',
    },
  ];
</script>

<section id="process" class="process">
  <div class="container">
    <div class="section-head reveal-up" use:reveal={0}>
      <p class="label">Work Process</p>
      <h2>How We Build Your<br />AI Sales Machine</h2>
    </div>

    <div class="steps-list">
      {#each steps as step, i}
        <div class="step reveal-up" use:reveal={i * 100}>
          <div class="step-num">{step.num}</div>
          <div class="step-line" aria-hidden="true"></div>
          <h3>{step.title}</h3>
          <p>{step.desc}</p>
        </div>
      {/each}
    </div>
  </div>
</section>

<style>
  .process {
    padding: 8rem 0;
    background: #090909;
    position: relative;
  }

  .process::before,
  .process::after {
    content: '';
    position: absolute;
    left: 0;
    right: 0;
    height: 1px;
    background: linear-gradient(90deg, transparent, rgba(99,102,241,0.3), transparent);
  }

  .process::before { top: 0; }
  .process::after { bottom: 0; }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 2rem;
  }

  .section-head {
    text-align: center;
    margin-bottom: 5rem;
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
    line-height: 1.15;
    color: #fff;
  }

  .steps-list {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 0;
    position: relative;
  }

  .steps-list::before {
    content: '';
    position: absolute;
    top: 1.75rem;
    left: 2.5rem;
    right: 2.5rem;
    height: 1px;
    background: linear-gradient(90deg, #6366f1, rgba(99,102,241,0.1));
  }

  .step {
    padding: 0 1.5rem;
    position: relative;
  }

  .step:first-child { padding-left: 0; }
  .step:last-child { padding-right: 0; }

  .step-num {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 3.5rem;
    height: 3.5rem;
    border-radius: 50%;
    background: rgba(99,102,241,0.15);
    border: 1px solid rgba(99,102,241,0.4);
    font-size: 0.85rem;
    font-weight: 700;
    color: #6366f1;
    letter-spacing: 0.05em;
    margin-bottom: 1.75rem;
    position: relative;
    z-index: 1;
    transition: background 0.3s, border-color 0.3s;
  }

  .step:hover .step-num {
    background: rgba(99,102,241,0.3);
    border-color: #6366f1;
  }

  .step-line { display: none; }

  h3 {
    font-size: 1.1rem;
    font-weight: 700;
    color: #fff;
    margin-bottom: 0.75rem;
    letter-spacing: -0.02em;
  }

  p {
    font-size: 0.9rem;
    color: rgba(255,255,255,0.4);
    line-height: 1.75;
  }

  @media (max-width: 768px) {
    .steps-list {
      grid-template-columns: 1fr 1fr;
      gap: 3rem 2rem;
    }

    .steps-list::before { display: none; }

    .step { padding: 0; }
  }

  @media (max-width: 480px) {
    .steps-list { grid-template-columns: 1fr; }
  }
</style>
