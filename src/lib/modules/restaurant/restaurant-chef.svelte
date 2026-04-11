<script lang="ts">
  import { reveal } from './reveal.ts';
</script>

<section class="chef">
  <div class="container">
    <div class="section-header" use:reveal>
      <p class="section-eyebrow">The Maestro</p>
      <h2 class="section-title">Our Chef</h2>
      <div class="ornament" aria-hidden="true">
        <span class="line"></span>
        <span class="diamond"></span>
        <span class="line"></span>
      </div>
    </div>

    <div class="chef-grid">
      <div class="chef-img-wrap" use:reveal={60}>
        <div class="chef-img-frame">
          <img
            src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?auto=format&fit=crop&w=700&q=80"
            alt="Head Chef Marco Bellini"
            loading="lazy"
          />
        </div>
        <div class="chef-name-tag">
          <span class="chef-name-script">Marco Bellini</span>
          <span class="chef-title-tag">Head Chef</span>
        </div>
      </div>

      <div class="chef-copy" use:reveal={160}>
        <div class="quote-mark" aria-hidden="true">"</div>
        <blockquote class="chef-quote">
          Food is the universal<br />language of mankind.
        </blockquote>
        <p class="chef-body">
          Chef Marco trained under three Michelin-starred masters across Florence, Paris, and
          New York before returning to his roots. His philosophy is simple: respect the
          ingredient, trust the technique, and cook from the heart.
        </p>
        <div class="chef-stats">
          <div class="stat">
            <span class="stat-num">20+</span>
            <span class="stat-label">Years Experience</span>
          </div>
          <div class="stat-sep" aria-hidden="true"></div>
          <div class="stat">
            <span class="stat-num">3</span>
            <span class="stat-label">Michelin Stars</span>
          </div>
          <div class="stat-sep" aria-hidden="true"></div>
          <div class="stat">
            <span class="stat-num">12</span>
            <span class="stat-label">Awards Won</span>
          </div>
        </div>
        <div class="chef-signature">
          <span class="signature-script">Marco Bellini</span>
        </div>
      </div>
    </div>
  </div>
</section>

<style>
  .chef {
    background: var(--rest-bg, #0e0c09);
    padding: 6rem 0;
    overflow: hidden;
  }

  .container {
    max-width: 1180px;
    margin: 0 auto;
    padding: 0 2rem;
  }

  .section-header {
    text-align: center;
    margin-bottom: 4rem;
    opacity: 0;
    transform: translateY(24px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }

  :global(.section-header.in-view) {
    opacity: 1;
    transform: translateY(0);
  }

  .section-eyebrow {
    font-size: 0.72rem;
    font-weight: 500;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--rest-gold, #c9a96e);
    margin-bottom: 0.75rem;
  }

  .section-title {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: clamp(2.25rem, 5vw, 3.5rem);
    font-weight: 600;
    color: #fff;
    margin: 0 0 1.25rem;
  }

  .ornament {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.75rem;
  }

  .ornament .line { width: 40px; height: 1px; background: rgba(201, 169, 110, 0.4); }
  .ornament .diamond { width: 5px; height: 5px; background: var(--rest-gold, #c9a96e); transform: rotate(45deg); }

  .chef-grid {
    display: grid;
    grid-template-columns: 1fr 1.1fr;
    gap: 5rem;
    align-items: center;
  }

  .chef-img-wrap {
    position: relative;
    opacity: 0;
    transform: translateX(-28px);
    transition: opacity 0.85s ease, transform 0.85s ease;
  }

  :global(.chef-img-wrap.in-view) {
    opacity: 1;
    transform: translateX(0);
  }

  .chef-img-frame {
    aspect-ratio: 3/4;
    overflow: hidden;
    position: relative;
  }

  .chef-img-frame::before {
    content: '';
    position: absolute;
    inset: 0;
    border: 1px solid rgba(201, 169, 110, 0.2);
    z-index: 1;
    transform: translate(12px, 12px);
    pointer-events: none;
  }

  .chef-img-frame img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: top;
    filter: grayscale(20%);
    transition: filter 0.5s ease, transform 0.7s ease;
  }

  .chef-img-wrap:hover .chef-img-frame img {
    filter: grayscale(0%);
    transform: scale(1.03);
  }

  .chef-name-tag {
    position: absolute;
    bottom: -1.5rem;
    right: -1rem;
    background: var(--rest-surface, #141210);
    border: 1px solid rgba(201, 169, 110, 0.25);
    padding: 1rem 1.5rem;
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }

  .chef-name-script {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-style: italic;
    font-size: 1.25rem;
    color: #fff;
  }

  .chef-title-tag {
    font-size: 0.65rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--rest-gold, #c9a96e);
  }

  .chef-copy {
    padding-top: 1rem;
    opacity: 0;
    transform: translateX(28px);
    transition: opacity 0.85s ease, transform 0.85s ease;
  }

  :global(.chef-copy.in-view) {
    opacity: 1;
    transform: translateX(0);
  }

  .quote-mark {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: 6rem;
    line-height: 0.7;
    color: var(--rest-gold, #c9a96e);
    opacity: 0.35;
    margin-bottom: 0.5rem;
  }

  .chef-quote {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: clamp(1.5rem, 3vw, 2.1rem);
    font-style: italic;
    font-weight: 500;
    color: #fff;
    margin: 0 0 1.75rem;
    line-height: 1.3;
    border: none;
    padding: 0;
  }

  .chef-body {
    font-size: 0.95rem;
    color: rgba(245, 240, 232, 0.58);
    line-height: 1.85;
    font-weight: 300;
    margin-bottom: 2.5rem;
  }

  .chef-stats {
    display: flex;
    align-items: center;
    gap: 2rem;
    margin-bottom: 2.5rem;
    padding: 1.5rem 0;
    border-top: 1px solid rgba(201, 169, 110, 0.12);
    border-bottom: 1px solid rgba(201, 169, 110, 0.12);
  }

  .stat {
    display: flex;
    flex-direction: column;
    gap: 0.2rem;
  }

  .stat-num {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: 2rem;
    font-weight: 600;
    color: var(--rest-gold, #c9a96e);
    line-height: 1;
  }

  .stat-label {
    font-size: 0.68rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: rgba(245, 240, 232, 0.45);
  }

  .stat-sep {
    width: 1px;
    height: 40px;
    background: rgba(201, 169, 110, 0.2);
  }

  .chef-signature {
    margin-top: 0.5rem;
  }

  .signature-script {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-style: italic;
    font-size: 1.6rem;
    color: rgba(255, 255, 255, 0.6);
  }

  @media (max-width: 860px) {
    .chef-grid {
      grid-template-columns: 1fr;
      gap: 3.5rem;
    }

    .chef-img-frame { max-width: 420px; margin: 0 auto; }
    .chef-name-tag { right: 0; }
  }

  @media (max-width: 480px) {
    .chef { padding: 4rem 0; }
    .chef-stats { gap: 1.25rem; }
  }
</style>
