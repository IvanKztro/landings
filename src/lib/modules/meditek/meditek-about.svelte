<script lang="ts">
  import { reveal } from './reveal.js';

  const imgA =
    'https://images.unsplash.com/photo-1532187863486-de79c9030452?auto=format&fit=crop&w=400&q=80';
  const imgB =
    'https://images.unsplash.com/photo-1581093458791-9d42e3c7e117?auto=format&fit=crop&w=400&q=80';
  const imgC =
    'https://images.unsplash.com/photo-1579154204601-01588f351e67?auto=format&fit=crop&w=400&q=80';
</script>

<section id="about" class="about">
  <div class="container">
    <div class="about-grid">
      <div class="collage reveal-left" use:reveal={0}>
        <div class="hex sm h1">
          <img src={imgA} alt="" loading="lazy" />
        </div>
        <div class="hex md h2">
          <img src={imgB} alt="" loading="lazy" />
        </div>
        <div class="badge-hex">
          <span class="num">30+</span>
          <span class="txt">Years<br />Experience</span>
        </div>
        <div class="hex sm h3">
          <img src={imgC} alt="" loading="lazy" />
        </div>
      </div>

      <div class="content reveal-right" use:reveal={120}>
        <p class="label">About Meditek</p>
        <h2>At the mind is inquiring, the universe is a laboratory.</h2>
        <p class="lead">
          We combine research-grade methodology with compassionate care — helping clinicians make
          faster, clearer decisions backed by data they can stand behind.
        </p>

        <div class="callout">
          <div class="callout-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
              <path d="M9 12l2 2 4-4m5 2a9 9 0 11-18 0 9 9 0 0118 0z" stroke-linecap="round" />
            </svg>
          </div>
          <p>
            <strong>Accredited testing.</strong> Every panel follows strict validation protocols and
            peer-reviewed standard operating procedures.
          </p>
        </div>

        <ul class="checks">
          <li>CLIA-aligned processes and documented controls</li>
          <li>Dedicated support for providers and research partners</li>
          <li>Secure portals for orders, results, and audit trails</li>
        </ul>

        <a href="#contact" class="btn">Read More</a>
      </div>
    </div>
  </div>
</section>

<style>
  .about {
    padding: 5.5rem 0;
    background: var(--meditek-navy, #0a1628);
    color: #fff;
    position: relative;
    overflow: hidden;
  }

  .about::before {
    content: '';
    position: absolute;
    top: -40%;
    right: -20%;
    width: 60%;
    height: 120%;
    background: radial-gradient(circle, rgba(16, 185, 129, 0.08) 0%, transparent 65%);
    pointer-events: none;
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1.5rem;
    position: relative;
    z-index: 1;
  }

  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1.15fr;
    gap: 3rem 4rem;
    align-items: center;
  }

  .collage {
    position: relative;
    min-height: 380px;
    max-width: 440px;
  }

  .hex {
    position: absolute;
    overflow: hidden;
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
    background: #060d18;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.35);
  }

  .hex img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  .hex.sm {
    width: 38%;
    aspect-ratio: 1 / 1.08;
  }

  .hex.md {
    width: 52%;
    aspect-ratio: 1 / 1.08;
  }

  .h1 {
    top: 4%;
    left: 0;
  }

  .h2 {
    top: 18%;
    right: 0;
  }

  .h3 {
    bottom: 6%;
    left: 18%;
  }

  .badge-hex {
    position: absolute;
    top: 38%;
    left: 8%;
    width: 42%;
    aspect-ratio: 1 / 1.08;
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
    background: linear-gradient(160deg, #10b981, #047857);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 1rem;
    box-shadow: 0 12px 40px rgba(16, 185, 129, 0.35);
  }

  .badge-hex .num {
    font-size: clamp(1.75rem, 4vw, 2.25rem);
    font-weight: 800;
    line-height: 1;
  }

  .badge-hex .txt {
    font-size: 0.72rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    margin-top: 0.35rem;
    opacity: 0.95;
  }

  .label {
    font-size: 0.78rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.12em;
    color: var(--meditek-emerald-light, #34d399);
    margin-bottom: 0.75rem;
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
    line-height: 1.75;
    color: rgba(255, 255, 255, 0.62);
    margin-bottom: 1.5rem;
  }

  .callout {
    display: flex;
    gap: 1rem;
    align-items: flex-start;
    background: rgba(16, 185, 129, 0.12);
    border: 1px solid rgba(16, 185, 129, 0.28);
    border-radius: 10px;
    padding: 1.1rem 1.25rem;
    margin-bottom: 1.5rem;
  }

  .callout-icon {
    flex-shrink: 0;
    width: 40px;
    height: 40px;
    border-radius: 10px;
    background: rgba(16, 185, 129, 0.25);
    color: #a7f3d0;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .callout-icon :global(svg) {
    width: 22px;
    height: 22px;
  }

  .callout p {
    font-size: 0.92rem;
    line-height: 1.65;
    color: rgba(255, 255, 255, 0.78);
  }

  .callout strong {
    color: #fff;
  }

  .checks {
    list-style: none;
    margin-bottom: 1.75rem;
  }

  .checks li {
    position: relative;
    padding-left: 1.6rem;
    margin-bottom: 0.65rem;
    font-size: 0.92rem;
    color: rgba(255, 255, 255, 0.72);
    line-height: 1.5;
  }

  .checks li::before {
    content: '';
    position: absolute;
    left: 0;
    top: 0.45rem;
    width: 8px;
    height: 5px;
    border-left: 2px solid #10b981;
    border-bottom: 2px solid #10b981;
    transform: rotate(-45deg);
  }

  .btn {
    display: inline-flex;
    align-items: center;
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
    box-shadow: 0 4px 16px rgba(16, 185, 129, 0.35);
  }

  .btn:hover {
    background: #059669;
    transform: translateY(-2px);
  }

  @media (max-width: 900px) {
    .about-grid {
      grid-template-columns: 1fr;
    }

    .collage {
      margin: 0 auto;
      max-width: 400px;
    }
  }

  @media (max-width: 480px) {
    .collage {
      min-height: 320px;
    }
  }
</style>
