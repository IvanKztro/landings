<script lang="ts">
  import { reveal } from './reveal.js';
  import { onMount } from 'svelte';

  const testimonials = [
    {
      quote: 'Velox added $400K to our pipeline in 60 days. The AI prospecting system is a genuine game changer for our sales team.',
      name: 'Sarah Mitchell',
      role: 'VP of Sales, TechCorp',
      initials: 'SM',
      color: '#6366f1',
    },
    {
      quote: 'Our SDRs now book 3x more qualified meetings. We stopped wasting time on cold calls that go nowhere. Best ROI of the year.',
      name: 'James Rodrigo',
      role: 'Founder, GrowthLabs',
      initials: 'JR',
      color: '#3b82f6',
    },
    {
      quote: 'We went from 20 to 80 demos per month. Velox completely transformed our outbound motion in under 90 days.',
      name: 'Maria Chen',
      role: 'CEO, ScaleFast',
      initials: 'MC',
      color: '#10b981',
    },
    {
      quote: 'The deal intelligence dashboard alone saved us 3 hours per rep per week. The system pays for itself ten times over.',
      name: 'David Park',
      role: 'Head of Revenue, Arctis',
      initials: 'DP',
      color: '#f59e0b',
    },
    {
      quote: 'Honestly didn\'t believe AI could replace our manual outreach. Velox proved us wrong — in the best possible way.',
      name: 'Lena Kraft',
      role: 'Sales Director, NordFlow',
      initials: 'LK',
      color: '#ec4899',
    },
  ];

  let activeIndex = $state(0);
  let interval: ReturnType<typeof setInterval>;

  onMount(() => {
    interval = setInterval(() => {
      activeIndex = (activeIndex + 1) % testimonials.length;
    }, 4000);

    return () => clearInterval(interval);
  });
</script>

<section id="testimonials" class="testimonials">
  <div class="container">
    <div class="testi-grid">
      <!-- Left -->
      <div class="testi-left reveal-left" use:reveal={0}>
        <p class="label">Client Reviews</p>
        <h2>Results That<br />Speak for Themselves</h2>
        <p class="testi-sub">
          We measure our success by the deals our clients close, not vanity metrics.
          Here's what founders and sales leaders say.
        </p>

        <div class="nav-dots">
          {#each testimonials as _, i}
            <button
              class="dot"
              class:active={activeIndex === i}
              onclick={() => activeIndex = i}
              aria-label="Testimonial {i + 1}"
            ></button>
          {/each}
        </div>
      </div>

      <!-- Right: sliding cards -->
      <div class="testi-right reveal-right" use:reveal={150}>
        <div class="cards-track">
          {#each testimonials as t, i}
            <div
              class="testi-card"
              class:active={i === activeIndex}
              class:prev={i === (activeIndex - 1 + testimonials.length) % testimonials.length}
            >
              <div class="stars">★★★★★</div>
              <p class="quote">"{t.quote}"</p>
              <div class="author">
                <div class="avatar" style="background: {t.color}20; border-color: {t.color}40; color: {t.color}">
                  {t.initials}
                </div>
                <div>
                  <p class="author-name">{t.name}</p>
                  <p class="author-role">{t.role}</p>
                </div>
              </div>
            </div>
          {/each}
        </div>
      </div>
    </div>
  </div>
</section>

<style>
  .testimonials {
    padding: 8rem 0;
    background: #060606;
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 2rem;
  }

  .testi-grid {
    display: grid;
    grid-template-columns: 1fr 1.4fr;
    gap: 6rem;
    align-items: center;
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
    margin-bottom: 1.25rem;
  }

  .testi-sub {
    font-size: 0.95rem;
    color: rgba(255,255,255,0.4);
    line-height: 1.75;
    margin-bottom: 2.5rem;
  }

  .nav-dots {
    display: flex;
    gap: 0.5rem;
  }

  .dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: rgba(255,255,255,0.15);
    border: none;
    cursor: pointer;
    transition: all 0.3s;
    padding: 0;
  }

  .dot.active {
    background: #6366f1;
    width: 24px;
    border-radius: 4px;
  }

  /* Cards */
  .cards-track {
    position: relative;
    height: 280px;
  }

  .testi-card {
    position: absolute;
    inset: 0;
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.08);
    border-radius: 20px;
    padding: 2.5rem;
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
    opacity: 0;
    transform: translateX(40px) scale(0.98);
    transition: opacity 0.5s ease, transform 0.5s ease;
    pointer-events: none;
  }

  .testi-card.prev {
    opacity: 0;
    transform: translateX(-40px) scale(0.98);
  }

  .testi-card.active {
    opacity: 1;
    transform: translateX(0) scale(1);
    pointer-events: auto;
  }

  .stars {
    font-size: 0.95rem;
    color: #f59e0b;
    letter-spacing: 2px;
  }

  .quote {
    font-size: 1.05rem;
    color: rgba(255,255,255,0.75);
    line-height: 1.7;
    font-style: italic;
    flex: 1;
  }

  .author {
    display: flex;
    align-items: center;
    gap: 0.875rem;
  }

  .avatar {
    width: 44px;
    height: 44px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.8rem;
    font-weight: 700;
    border: 1px solid;
    flex-shrink: 0;
  }

  .author-name {
    font-size: 0.9rem;
    font-weight: 600;
    color: #fff;
  }

  .author-role {
    font-size: 0.8rem;
    color: rgba(255,255,255,0.35);
    margin-top: 1px;
  }

  @media (max-width: 768px) {
    .testi-grid {
      grid-template-columns: 1fr;
      gap: 3rem;
    }

    .cards-track { height: 320px; }
  }
</style>
