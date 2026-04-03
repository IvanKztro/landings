<script lang="ts">
  import { reveal } from './reveal.js';

  const microImg =
    'https://images.unsplash.com/photo-1581092918056-0c4c3acd3789?auto=format&fit=crop&w=500&q=80';
  const labImg =
    'https://images.unsplash.com/photo-1579684385127-1ef15d508118?auto=format&fit=crop&w=400&q=80';
</script>

<section id="why" class="why">
  <div class="container">
    <div class="grid">
      <div class="copy reveal-left" use:reveal={0}>
        <p class="label">Why Meditek</p>
        <h2>Why you should choose our laboratory</h2>
        <p class="lead">
          Independent validation, responsive operations, and a partner mindset — we invest in outcomes,
          not just throughput.
        </p>
        <ul class="bullets">
          <li>
            <span class="ico" aria-hidden="true">✓</span>
            <span>Transparent SLAs and escalation paths for critical values</span>
          </li>
          <li>
            <span class="ico" aria-hidden="true">✓</span>
            <span>Integration-ready data feeds for EHR and LIMS workflows</span>
          </li>
        </ul>
        <a href="#about" class="btn">About Us</a>
      </div>

      <div class="visual reveal-right" use:reveal={100}>
        <div class="micro-wrap">
          <img class="micro" src={microImg} alt="Laboratory microscope" loading="lazy" />
        </div>
        <div class="hex-side">
          <div class="hex-border"></div>
          <div class="hex-inner">
            <img src={labImg} alt="" loading="lazy" />
          </div>
        </div>
        <div class="cell-badge" aria-hidden="true">
          <span class="ring"></span>
          <span class="dot"></span>
        </div>
      </div>
    </div>
  </div>
</section>

<style>
  .why {
    padding: 5.5rem 0;
    background: #f8fafc;
    color: var(--meditek-navy, #0a1628);
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .grid {
    display: grid;
    grid-template-columns: 1fr 1.1fr;
    gap: 3rem 4rem;
    align-items: center;
  }

  .label {
    font-size: 0.78rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.12em;
    color: var(--meditek-emerald, #10b981);
    margin-bottom: 0.65rem;
  }

  h2 {
    font-size: clamp(1.65rem, 3vw, 2.1rem);
    font-weight: 800;
    letter-spacing: -0.03em;
    line-height: 1.2;
    margin-bottom: 1rem;
  }

  .lead {
    font-size: 1rem;
    line-height: 1.7;
    color: rgba(15, 23, 42, 0.62);
    margin-bottom: 1.5rem;
  }

  .bullets {
    list-style: none;
    margin-bottom: 1.75rem;
  }

  .bullets li {
    display: flex;
    gap: 0.75rem;
    align-items: flex-start;
    margin-bottom: 0.85rem;
    font-size: 0.95rem;
    line-height: 1.55;
    color: rgba(15, 23, 42, 0.75);
  }

  .ico {
    flex-shrink: 0;
    width: 1.5rem;
    height: 1.5rem;
    border-radius: 50%;
    background: rgba(16, 185, 129, 0.15);
    color: #059669;
    font-size: 0.7rem;
    font-weight: 800;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .btn {
    display: inline-flex;
    background: var(--meditek-emerald, #10b981);
    color: #fff;
    text-decoration: none;
    font-weight: 600;
    font-size: 0.92rem;
    padding: 0.75rem 1.5rem;
    border-radius: 6px;
    transition:
      background 0.2s,
      transform 0.2s;
    box-shadow: 0 4px 16px rgba(16, 185, 129, 0.3);
  }

  .btn:hover {
    background: #059669;
    transform: translateY(-2px);
  }

  .visual {
    position: relative;
    min-height: 340px;
  }

  .micro-wrap {
    position: absolute;
    left: 0;
    bottom: 0;
    width: 58%;
    max-width: 280px;
    z-index: 2;
    filter: drop-shadow(0 20px 40px rgba(15, 23, 42, 0.18));
  }

  .micro {
    width: 100%;
    height: auto;
    display: block;
  }

  .hex-side {
    position: absolute;
    right: 4%;
    top: 8%;
    width: 48%;
    max-width: 240px;
    aspect-ratio: 1 / 1.1;
  }

  .hex-border {
    position: absolute;
    inset: -3px;
    background: linear-gradient(145deg, rgba(16, 185, 129, 0.55), rgba(16, 185, 129, 0.1));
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

  .cell-badge {
    position: absolute;
    right: 0;
    bottom: 12%;
    width: 120px;
    height: 120px;
    z-index: 3;
  }

  .ring {
    position: absolute;
    inset: 0;
    border-radius: 50%;
    border: 3px solid rgba(16, 185, 129, 0.45);
    background: radial-gradient(circle at 30% 30%, rgba(16, 185, 129, 0.25), transparent 60%),
      conic-gradient(from 0deg, #10b981, #34d399, #047857, #10b981);
    opacity: 0.9;
  }

  .dot {
    position: absolute;
    inset: 18%;
    border-radius: 50%;
    background: radial-gradient(circle, #a7f3d0 0%, #047857 70%);
    box-shadow: inset 0 0 20px rgba(255, 255, 255, 0.35);
  }

  @media (max-width: 900px) {
    .grid {
      grid-template-columns: 1fr;
    }

    .visual {
      min-height: 300px;
      max-width: 420px;
      margin: 0 auto;
    }
  }

  @media (max-width: 480px) {
    .cell-badge {
      width: 88px;
      height: 88px;
      right: -4%;
    }
  }
</style>
