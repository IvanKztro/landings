<script lang="ts">
  import { reveal } from './reveal.ts';
</script>

<section class="feature">
  <div class="feature-grid">
    <div class="feature-copy" use:reveal>
      <p class="feature-date">Signature Dish · Chef's Selection</p>
      <h2 class="feature-title">Love for Italian Food,<br />Mamma Mia!</h2>
      <div class="feature-divider" aria-hidden="true"></div>
      <p class="feature-body">
        Our signature tagliatelle al ragù is slow-braised for six hours using a secret family
        recipe passed down through three generations. Finished with aged Parmigiano-Reggiano
        and fresh basil from our rooftop garden.
      </p>
      <a href="#menu" class="feature-link">
        Explore Full Menu
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
          <path stroke-linecap="round" stroke-linejoin="round" d="M17 8l4 4m0 0l-4 4m4-4H3" />
        </svg>
      </a>
    </div>
    <div class="feature-img-wrap" use:reveal={120}>
      <img
        src="https://i0.wp.com/www.imbored-letsgo.com/wp-content/uploads/2022/09/Spaghetti-with-Meat-Sauce-1.jpg?ssl=1"
        alt="Signature pasta dish with rich meat sauce"
        loading="lazy"
      />
      <div class="feature-label">
        <span class="label-tag">Chef's Special</span>
      </div>
    </div>
  </div>
</section>

<style>
  .feature {
    background: var(--rest-surface, #141210);
    overflow: hidden;
  }

  .feature-grid {
    max-width: 1400px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: 1fr 1.2fr;
    align-items: center;
    min-height: 580px;
  }

  .feature-copy {
    padding: 5rem 4rem 5rem 3rem;
    opacity: 0;
    transform: translateX(-28px);
    transition: opacity 0.8s ease, transform 0.8s ease;
  }

  :global(.feature-copy.in-view) {
    opacity: 1;
    transform: translateX(0);
  }

  .feature-date {
    font-size: 0.7rem;
    font-weight: 600;
    letter-spacing: 0.22em;
    text-transform: uppercase;
    color: var(--rest-gold, #c9a96e);
    margin-bottom: 1.25rem;
  }

  .feature-title {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: clamp(1.8rem, 3.5vw, 2.8rem);
    font-weight: 600;
    color: #fff;
    margin: 0 0 1.5rem;
    line-height: 1.2;
  }

  .feature-divider {
    width: 36px;
    height: 2px;
    background: var(--rest-gold, #c9a96e);
    margin-bottom: 1.5rem;
    opacity: 0.7;
  }

  .feature-body {
    font-size: 0.95rem;
    color: rgba(245, 240, 232, 0.58);
    line-height: 1.85;
    font-weight: 300;
    max-width: 38ch;
    margin-bottom: 2.25rem;
  }

  .feature-link {
    display: inline-flex;
    align-items: center;
    gap: 0.6rem;
    color: var(--rest-gold, #c9a96e);
    text-decoration: none;
    font-size: 0.82rem;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    border-bottom: 1px solid rgba(201, 169, 110, 0.35);
    padding-bottom: 0.2rem;
    transition: gap 0.2s, border-color 0.2s;
  }

  .feature-link svg {
    width: 16px;
    height: 16px;
    transition: transform 0.2s;
  }

  .feature-link:hover {
    gap: 0.9rem;
    border-color: var(--rest-gold, #c9a96e);
  }

  .feature-link:hover svg { transform: translateX(4px); }

  .feature-img-wrap {
    position: relative;
    height: 100%;
    min-height: 580px;
    opacity: 0;
    transform: translateX(28px);
    transition: opacity 0.9s ease 0.1s, transform 0.9s ease 0.1s;
    overflow: hidden;
  }

  :global(.feature-img-wrap.in-view) {
    opacity: 1;
    transform: translateX(0);
  }

  .feature-img-wrap img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    transition: transform 0.8s ease;
  }

  .feature-img-wrap:hover img { transform: scale(1.04); }

  .feature-img-wrap::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(90deg, var(--rest-surface, #141210) 0%, transparent 30%);
    z-index: 1;
  }

  .feature-label {
    position: absolute;
    bottom: 2rem;
    right: 2rem;
    z-index: 2;
  }

  .label-tag {
    background: rgba(10, 8, 5, 0.75);
    border: 1px solid rgba(201, 169, 110, 0.35);
    color: var(--rest-gold, #c9a96e);
    font-size: 0.7rem;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    padding: 0.5rem 1rem;
    backdrop-filter: blur(8px);
  }

  @media (max-width: 900px) {
    .feature-grid {
      grid-template-columns: 1fr;
    }

    .feature-copy {
      padding: 3.5rem 2rem 2rem;
    }

    .feature-img-wrap {
      min-height: 340px;
    }

    .feature-img-wrap::before {
      background: linear-gradient(180deg, var(--rest-surface, #141210) 0%, transparent 30%);
    }
  }

  @media (max-width: 480px) {
    .feature-img-wrap { min-height: 260px; }
  }
</style>
