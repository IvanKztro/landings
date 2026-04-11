<script lang="ts">
  import { reveal } from './reveal.ts';

  const wines = [
    { name: 'Barolo', region: 'Piedmont, 2019', desc: 'Full-bodied with notes of tar, roses, and dried fruits. Pairs with aged cheeses and truffle.', price: '$124' },
    { name: 'Barbaresco', region: 'Piedmont, 2020', desc: 'Elegant Nebbiolo with violet aromas, earthy tannins and a long, spiced finish.', price: '$117' },
    { name: 'Chianti', region: 'Tuscany, 2021', desc: 'Medium body, cherry fruit, earthy minerality. The perfect companion to our pasta dishes.', price: '$68' },
    { name: 'Prosecco', region: 'Veneto, NV', desc: 'Crisp and lightly sparkling with green apple and white peach — ideal as an aperitivo.', price: '$42' },
    { name: 'Soave', region: 'Veneto, 2022', desc: 'Delicate white with almond blossom, citrus and a clean mineral finish.', price: '$1200' },
  ];
</script>

<section id="wine" class="wine">
  <div class="wine-inner">
    <div class="wine-bottle-side" use:reveal>
      <div class="bottle-wrap">
        <img
          src="https://luxelistreviews.com/wp-content/uploads/2023/03/DSC_0714-scaled.jpg"
          alt="Premium Italian red wine bottle"
          loading="lazy"
        />
      </div>
      <div class="bottle-badges">
        <div class="b-badge" use:reveal={200}>
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" d="M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.519 4.674a1 1 0 00.95.69h4.915c.969 0 1.371 1.24.588 1.81l-3.976 2.888a1 1 0 00-.363 1.118l1.518 4.674c.3.922-.755 1.688-1.538 1.118l-3.976-2.888a1 1 0 00-1.176 0l-3.976 2.888c-.783.57-1.838-.197-1.538-1.118l1.518-4.674a1 1 0 00-.363-1.118l-3.976-2.888c-.784-.57-.38-1.81.588-1.81h4.914a1 1 0 00.951-.69l1.519-4.674z"/>
          </svg>
          <span>Wine Spectator 92pts</span>
        </div>
        <div class="b-badge" use:reveal={280}>
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
          </svg>
          <span>DOC Certified</span>
        </div>
      </div>
    </div>

    <div class="wine-list-side">
      <div class="section-header" use:reveal>
        <p class="section-eyebrow">Curated Cellar</p>
        <h2 class="section-title">Wine Selection</h2>
        <div class="ornament" aria-hidden="true">
          <span class="line"></span>
          <span class="diamond"></span>
          <span class="line"></span>
        </div>
        <p class="section-sub">
          Our sommelier has hand-selected each bottle from the finest estates across Italy,
          pairing naturally with our seasonal menu.
        </p>
      </div>

      <div class="wine-list">
        {#each wines as wine, i}
          <div class="wine-item" use:reveal={80 + i * 70}>
            <div class="wine-info">
              <div class="wine-row">
                <h3 class="wine-name">{wine.name}</h3>
                <span class="wine-price">{wine.price}</span>
              </div>
              <p class="wine-region">{wine.region}</p>
              <p class="wine-desc">{wine.desc}</p>
            </div>
          </div>
        {/each}
      </div>

      <div use:reveal={400}>
        <a href="#booking" class="wine-cta">Request a Pairing</a>
      </div>
    </div>
  </div>
</section>

<style>
  .wine {
    background: var(--rest-surface, #141210);
    overflow: hidden;
  }

  .wine-inner {
    max-width: 1400px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: 1fr 1.4fr;
    align-items: start;
    min-height: 700px;
  }

  .wine-bottle-side {
    position: relative;
    background: var(--rest-bg, #0e0c09);
    padding: 5rem 3rem;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 2rem;
    min-height: 700px;
    justify-content: center;
    opacity: 0;
    transform: translateX(-24px);
    transition: opacity 0.85s ease, transform 0.85s ease;
  }

  :global(.wine-bottle-side.in-view) {
    opacity: 1;
    transform: translateX(0);
  }

  .bottle-wrap {
    width: min(200px, 55%);
    aspect-ratio: 1/2.3;
    overflow: hidden;
  }

  .bottle-wrap img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center center;
    filter: brightness(0.85) contrast(1.1);
    transition: filter 0.5s;
  }

  .wine-bottle-side:hover .bottle-wrap img {
    filter: brightness(1) contrast(1);
  }

  .bottle-badges {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
    width: 100%;
    max-width: 220px;
  }

  .b-badge {
    display: flex;
    align-items: center;
    gap: 0.6rem;
    background: rgba(201, 169, 110, 0.07);
    border: 1px solid rgba(201, 169, 110, 0.18);
    padding: 0.7rem 1rem;
    opacity: 0;
    transform: translateY(14px);
    transition: opacity 0.6s ease, transform 0.6s ease;
  }

  :global(.b-badge.in-view) {
    opacity: 1;
    transform: translateY(0);
  }

  .b-badge svg {
    width: 16px;
    height: 16px;
    color: var(--rest-gold, #c9a96e);
    flex-shrink: 0;
  }

  .b-badge span {
    font-size: 0.72rem;
    letter-spacing: 0.08em;
    color: rgba(245, 240, 232, 0.65);
    text-transform: uppercase;
  }

  .wine-list-side {
    padding: 5rem 4rem 5rem 3rem;
  }

  .section-header {
    margin-bottom: 2.5rem;
    opacity: 0;
    transform: translateY(22px);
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
    font-size: clamp(2rem, 4vw, 3rem);
    font-weight: 600;
    color: #fff;
    margin: 0 0 1.25rem;
  }

  .ornament {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    margin-bottom: 1.25rem;
  }

  .ornament .line { width: 40px; height: 1px; background: rgba(201, 169, 110, 0.4); }
  .ornament .diamond { width: 5px; height: 5px; background: var(--rest-gold, #c9a96e); transform: rotate(45deg); }

  .section-sub {
    font-size: 0.9rem;
    color: rgba(245, 240, 232, 0.5);
    line-height: 1.75;
    font-weight: 300;
    max-width: 42ch;
  }

  .wine-list {
    display: flex;
    flex-direction: column;
    gap: 0;
    margin-bottom: 2.5rem;
  }

  .wine-item {
    padding: 1.25rem 0;
    border-bottom: 1px solid rgba(201, 169, 110, 0.08);
    opacity: 0;
    transform: translateX(20px);
    transition: opacity 0.65s ease, transform 0.65s ease;
  }

  .wine-item:first-child { border-top: 1px solid rgba(201, 169, 110, 0.08); }

  :global(.wine-item.in-view) {
    opacity: 1;
    transform: translateX(0);
  }

  .wine-row {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 1rem;
    margin-bottom: 0.25rem;
  }

  .wine-name {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: 1.15rem;
    font-weight: 600;
    color: #fff;
    margin: 0;
    transition: color 0.2s;
  }

  .wine-item:hover .wine-name { color: var(--rest-gold, #c9a96e); }

  .wine-price {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: 1.05rem;
    color: var(--rest-gold, #c9a96e);
    white-space: nowrap;
  }

  .wine-region {
    font-size: 0.72rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: rgba(201, 169, 110, 0.55);
    margin-bottom: 0.4rem;
  }

  .wine-desc {
    font-size: 0.82rem;
    color: rgba(245, 240, 232, 0.45);
    line-height: 1.65;
    font-weight: 300;
  }

  .wine-cta {
    display: inline-block;
    border: 1px solid rgba(201, 169, 110, 0.35);
    color: var(--rest-gold, #c9a96e);
    padding: 0.8rem 2rem;
    text-decoration: none;
    font-size: 0.78rem;
    font-weight: 600;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    transition: background 0.25s, border-color 0.25s, color 0.25s, transform 0.2s;
  }

  .wine-cta:hover {
    background: var(--rest-gold, #c9a96e);
    border-color: var(--rest-gold, #c9a96e);
    color: #0e0c09;
    transform: translateY(-2px);
  }

  @media (max-width: 900px) {
    .wine-inner {
      grid-template-columns: 1fr;
    }

    .wine-bottle-side {
      min-height: auto;
      padding: 3rem 2rem;
      flex-direction: row;
      justify-content: center;
    }

    .bottle-wrap { width: 100px; }
    .bottle-badges { flex-direction: row; flex-wrap: wrap; max-width: none; }

    .wine-list-side {
      padding: 3rem 2rem;
    }
  }

  @media (max-width: 480px) {
    .wine-bottle-side { display: none; }
  }
</style>
