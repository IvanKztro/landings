<script lang="ts">
  import { reveal } from './reveal.js';
</script>

<section class="about">
  <div class="container">
    <div class="about-grid">
      <!-- Left -->
      <div class="about-left">
        <div class="reveal-up" use:reveal={0}>
          <p class="label">About Us</p>
          <h2>Powering Revenue<br />with Velox</h2>
          <a href="#contact" class="about-link">Learn more &nbsp;→</a>
        </div>
      </div>

      <!-- Right -->
      <div class="about-right reveal-right" use:reveal={150}>
        <p class="about-desc">
          At <strong>Velox</strong>, we combine deep sales expertise with cutting-edge AI to build
          systems that think, prospect, and close — so your team can focus on what matters most:
          building real relationships and closing big deals.
        </p>
        <p class="about-desc">
          Our agency blends technical precision with proven sales strategy. We don't just automate
          tasks — we engineer revenue growth from the ground up.
        </p>

        <div class="about-stats">
          <div class="astat">
            <div class="astat-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <path d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
              </svg>
            </div>
            <div>
              <p class="astat-num">500+</p>
              <p class="astat-lbl">Deals Closed</p>
            </div>
          </div>
          <div class="astat">
            <div class="astat-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            <div>
              <p class="astat-num">98%</p>
              <p class="astat-lbl">Client Retention</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<style>
  .about {
    padding: 8rem 0;
    position: relative;
  }

  .about::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 1px;
    background: linear-gradient(90deg, transparent, rgba(99,102,241,0.4), transparent);
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 2rem;
  }

  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1.6fr;
    gap: 6rem;
    align-items: start;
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
    margin-bottom: 1.25rem;
  }

  .label::before {
    content: '';
    display: inline-block;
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
    margin-bottom: 2rem;
    color: #fff;
  }

  .about-link {
    display: inline-flex;
    align-items: center;
    color: #6366f1;
    text-decoration: none;
    font-weight: 600;
    font-size: 0.95rem;
    transition: gap 0.2s;
    gap: 0.25rem;
  }

  .about-link:hover {
    gap: 0.5rem;
  }

  .about-desc {
    font-size: 1.05rem;
    color: rgba(255,255,255,0.5);
    line-height: 1.8;
    margin-bottom: 1.5rem;
  }

  .about-desc strong {
    color: rgba(255,255,255,0.85);
    font-weight: 600;
  }

  .about-stats {
    display: flex;
    gap: 2rem;
    margin-top: 2.5rem;
    flex-wrap: wrap;
  }

  .astat {
    display: flex;
    align-items: center;
    gap: 1rem;
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.08);
    border-radius: 16px;
    padding: 1.25rem 1.75rem;
    flex: 1;
    min-width: 160px;
  }

  .astat-icon {
    width: 42px;
    height: 42px;
    color: #6366f1;
    flex-shrink: 0;
  }

  .astat-icon svg {
    width: 100%;
    height: 100%;
  }

  .astat-num {
    font-size: 1.75rem;
    font-weight: 800;
    color: #fff;
    letter-spacing: -0.03em;
    line-height: 1;
  }

  .astat-lbl {
    font-size: 0.78rem;
    color: rgba(255,255,255,0.4);
    text-transform: uppercase;
    letter-spacing: 0.05em;
    font-weight: 500;
    margin-top: 3px;
  }

  @media (max-width: 768px) {
    .about-grid {
      grid-template-columns: 1fr;
      gap: 3rem;
    }
  }
</style>
