<script lang="ts">
  import { reveal } from './reveal.js';
</script>

<section id="contact" class="cta">
  <div class="container">
    <div class="cta-card reveal-up" use:reveal={0}>
      <!-- bg glow -->
      <div class="glow glow-1"></div>
      <div class="glow glow-2"></div>

      <p class="label">Ready to Scale?</p>
      <h2>Stop Leaving Revenue<br />on the Table.</h2>
      <p class="cta-sub">
        Let's build your Velox sales machine. Book a free strategy call and see
        exactly how we'd grow your pipeline in 90 days.
      </p>

      <div class="cta-actions">
        <a href="mailto:hello@velox.com" class="btn-primary">Book A Call &nbsp;→</a>
        <a href="#services" class="btn-ghost">See Case Studies</a>
      </div>

      <p class="cta-note">No commitment. 30-minute call. Real insights.</p>
    </div>
  </div>
</section>

<style>
  .cta {
    padding: 8rem 0;
    background: #060606;
  }

  .container {
    max-width: 1000px;
    margin: 0 auto;
    padding: 0 2rem;
  }

  .cta-card {
    position: relative;
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.08);
    border-radius: 28px;
    padding: 5rem 4rem;
    text-align: center;
    overflow: hidden;
  }

  .glow {
    position: absolute;
    border-radius: 50%;
    filter: blur(100px);
    pointer-events: none;
  }

  .glow-1 {
    width: 500px;
    height: 500px;
    background: rgba(99,102,241,0.12);
    top: -200px;
    left: -100px;
  }

  .glow-2 {
    width: 400px;
    height: 400px;
    background: rgba(139,92,246,0.08);
    bottom: -150px;
    right: -50px;
  }

  .label {
    position: relative;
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
    width: 20px;
    height: 2px;
    background: #6366f1;
    border-radius: 2px;
  }

  h2 {
    position: relative;
    font-size: clamp(2.25rem, 5vw, 4rem);
    font-weight: 800;
    letter-spacing: -0.04em;
    line-height: 1.1;
    color: #fff;
    margin-bottom: 1.5rem;
  }

  .cta-sub {
    position: relative;
    font-size: 1.05rem;
    color: rgba(255,255,255,0.45);
    line-height: 1.75;
    max-width: 480px;
    margin: 0 auto 2.5rem;
  }

  .cta-actions {
    position: relative;
    display: flex;
    gap: 1rem;
    justify-content: center;
    flex-wrap: wrap;
    margin-bottom: 1.5rem;
  }

  .btn-primary {
    background: #6366f1;
    color: #fff;
    padding: 0.9rem 2rem;
    border-radius: 100px;
    text-decoration: none;
    font-size: 1rem;
    font-weight: 600;
    transition: all 0.25s;
  }

  .btn-primary:hover {
    background: #818cf8;
    transform: translateY(-3px);
    box-shadow: 0 10px 30px rgba(99,102,241,0.4);
  }

  .btn-ghost {
    background: rgba(255,255,255,0.06);
    color: rgba(255,255,255,0.65);
    padding: 0.9rem 2rem;
    border-radius: 100px;
    text-decoration: none;
    font-size: 1rem;
    font-weight: 500;
    border: 1px solid rgba(255,255,255,0.1);
    transition: all 0.25s;
  }

  .btn-ghost:hover {
    background: rgba(255,255,255,0.1);
    color: #fff;
  }

  .cta-note {
    position: relative;
    font-size: 0.8rem;
    color: rgba(255,255,255,0.25);
  }

  @media (max-width: 640px) {
    .cta-card { padding: 3rem 1.5rem; }
  }
</style>
