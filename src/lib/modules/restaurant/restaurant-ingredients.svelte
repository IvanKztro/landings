<script lang="ts">
  import { reveal } from './reveal.ts';

  const ingredients = [
    {
      name: 'Frullatura',
      desc: 'Our pasta is stone-ground daily from heritage durum wheat imported directly from Sicily.',
      img: 'https://images.unsplash.com/photo-1556910103-1c02745aae4d?auto=format&fit=crop&w=600&q=80',
      alt: 'Fresh pasta dough being prepared',
    },
    {
      name: 'Hand-rolled',
      desc: 'Each sheet rolled by hand to exactly 2mm — the secret to our pasta\'s perfect bite.',
      img: 'https://platform.eater.com/wp-content/uploads/sites/2/chorus/uploads/chorus_asset/file/25925540/rolling_fresh_pasta_how_to.jpg?quality=90&strip=all&crop=16.666666666667%2C0%2C66.666666666667%2C100&w=2400',
      alt: 'Hand rolling pasta sheets',
    },
    {
      name: 'San Marzano',
      desc: 'Our sauces start with DOP San Marzano tomatoes, slow-simmered for four hours with fresh basil.',
      img: 'https://images.unsplash.com/photo-1546094096-0df4bcaaa337?auto=format&fit=crop&w=600&q=80',
      alt: 'Fresh tomatoes and basil',
    },
    {
      name: 'Aged Parmesan',
      desc: '36-month Parmigiano-Reggiano, crumbled table-side on select dishes for ultimate umami depth.',
      img: 'https://images.unsplash.com/photo-1486297678162-eb2a19b0a32d?auto=format&fit=crop&w=600&q=80',
      alt: 'Aged Parmigiano-Reggiano cheese wheel',
    },
  ];

  let activeSlide = $state(0);
</script>

<section class="ingredients">
  <div class="container">
    <div class="section-header" use:reveal>
      <p class="section-eyebrow">From Source to Plate</p>
      <h2 class="section-title">Quality Ingredients</h2>
      <p class="section-sub">
        We believe great cooking starts long before the kitchen — with farmers,<br class="hide-sm" />
        producers, and artisans who share our obsession for excellence.
      </p>
      <div class="ornament" aria-hidden="true">
        <span class="line"></span>
        <span class="diamond"></span>
        <span class="line"></span>
      </div>
    </div>

    <div class="cards-grid">
      {#each ingredients as item, i}
        <div class="card" use:reveal={i * 90}>
          <div class="card-img">
            <img src={item.img} alt={item.alt} loading="lazy" />
          </div>
          <div class="card-body">
            <h3 class="card-name">{item.name}</h3>
            <p class="card-desc">{item.desc}</p>
          </div>
        </div>
      {/each}
    </div>

    <div class="dots" aria-hidden="true">
      {#each ingredients as _, i}
        <button
          class="dot"
          class:active={activeSlide === i}
          onclick={() => (activeSlide = i)}
          aria-label="Go to slide {i + 1}"
        ></button>
      {/each}
    </div>
  </div>
</section>

<style>
  .ingredients {
    background: var(--rest-surface, #141210);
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
    margin-bottom: 3.5rem;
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
    margin: 0 0 1rem;
  }

  .section-sub {
    font-size: 0.95rem;
    color: rgba(245, 240, 232, 0.5);
    line-height: 1.75;
    font-weight: 300;
    margin-bottom: 1.5rem;
  }

  .hide-sm { display: inline; }

  .ornament {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.75rem;
  }

  .ornament .line { width: 40px; height: 1px; background: rgba(201, 169, 110, 0.4); }
  .ornament .diamond { width: 5px; height: 5px; background: var(--rest-gold, #c9a96e); transform: rotate(45deg); }

  .cards-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1.5rem;
    margin-bottom: 2rem;
  }

  .card {
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(201, 169, 110, 0.1);
    overflow: hidden;
    transition: border-color 0.3s, transform 0.3s;
    opacity: 0;
    transform: translateY(32px);
    transition: opacity 0.7s ease, transform 0.7s ease, border-color 0.3s;
  }

  :global(.card.in-view) {
    opacity: 1;
    transform: translateY(0);
  }

  .card:hover {
    border-color: rgba(201, 169, 110, 0.3);
  }

  .card-img {
    aspect-ratio: 1;
    overflow: hidden;
  }

  .card-img img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.6s ease;
    filter: grayscale(15%);
  }

  .card:hover .card-img img {
    transform: scale(1.06);
    filter: grayscale(0%);
  }

  .card-body {
    padding: 1.25rem;
  }

  .card-name {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: 1.2rem;
    font-weight: 600;
    color: #fff;
    margin: 0 0 0.6rem;
  }

  .card-desc {
    font-size: 0.82rem;
    color: rgba(245, 240, 232, 0.5);
    line-height: 1.7;
    font-weight: 300;
  }

  .dots {
    display: flex;
    justify-content: center;
    gap: 0.5rem;
    margin-top: 0.5rem;
  }

  .dot {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    border: none;
    background: rgba(201, 169, 110, 0.25);
    cursor: pointer;
    transition: background 0.25s, transform 0.25s;
    padding: 0;
  }

  .dot.active {
    background: var(--rest-gold, #c9a96e);
    transform: scale(1.3);
  }

  @media (max-width: 900px) {
    .cards-grid {
      grid-template-columns: repeat(2, 1fr);
    }
  }

  @media (max-width: 560px) {
    .cards-grid {
      grid-template-columns: 1fr;
      gap: 1rem;
    }
    .hide-sm { display: none; }
    .ingredients { padding: 4rem 0; }
  }
</style>
