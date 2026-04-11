<script lang="ts">
  import { reveal } from './reveal.ts';

  const stories = [
    {
      tag: 'Italy',
      title: 'Rooted in Tradition',
      body: "Born from generations of culinary passion, our story begins in the rolling hills of Tuscany. Every recipe carries the soul of an Italian grandmother's kitchen — slow-cooked, hand-made, and made with love.",
      img: 'https://assets.simpleviewinc.com/simpleview/image/upload/c_limit,h_1200,q_75,w_1200/v1/clients/grandjunctionco/7d8d13abb95a17299c3e0a402d481ba46873a9f36b66fa153e31cfd78890e4a8_b8a3a6d0-50e9-421b-b6e8-d25e47096830.jpg',
      alt: 'Tuscan countryside vineyard',
      reverse: false,
    },
    {
      tag: 'Reimagined',
      title: 'Modern Soul, Ancient Craft',
      body: 'We honor the past while embracing innovation. Our chefs marry century-old techniques with contemporary artistry, creating plates that are as beautiful as they are delicious.',
      img: 'https://images.unsplash.com/photo-1555396273-367ea4eb4db5?auto=format&fit=crop&w=800&q=80',
      alt: 'Chef preparing fresh pasta',
      reverse: true,
    },
    {
      tag: 'Tuscan Hills',
      title: 'Ingredients That Travel',
      body: 'Our produce arrives weekly from family farms in Emilia-Romagna and Campania. Truffle from Umbria, buffalo mozzarella from Caserta, olive oil cold-pressed in Puglia.',
      img: 'https://images.unsplash.com/photo-1476124369491-e7addf5db371?auto=format&fit=crop&w=800&q=80',
      alt: 'Fresh Italian ingredients and herbs',
      reverse: false,
    },
  ];
</script>

<section id="story" class="story">
  <div class="container">
    <div class="section-header" use:reveal>
      <p class="section-eyebrow">Since 1987</p>
      <h2 class="section-title">Our Story</h2>
      <div class="ornament" aria-hidden="true">
        <span class="line"></span>
        <span class="diamond"></span>
        <span class="line"></span>
      </div>
    </div>

    <div class="stories">
      {#each stories as story, i}
        <div class="story-row" class:reverse={story.reverse}>
          <div class="story-img-wrap" use:reveal={i * 80}>
            <div class="story-img-inner">
              <img src={story.img} alt={story.alt} loading="lazy" />
            </div>
            <div class="story-tag">{story.tag}</div>
          </div>
          <div class="story-copy" use:reveal={i * 80 + 120}>
            <p class="copy-tag">{story.tag}</p>
            <h3 class="copy-title">{story.title}</h3>
            <div class="copy-divider" aria-hidden="true"></div>
            <p class="copy-body">{story.body}</p>
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>

<style>
  .story {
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
    margin-bottom: 4.5rem;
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
    letter-spacing: 0.01em;
  }

  .ornament {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.75rem;
  }

  .ornament .line {
    width: 40px;
    height: 1px;
    background: rgba(201, 169, 110, 0.4);
  }

  .ornament .diamond {
    width: 5px;
    height: 5px;
    background: var(--rest-gold, #c9a96e);
    transform: rotate(45deg);
  }

  .stories {
    display: flex;
    flex-direction: column;
    gap: 5rem;
  }

  .story-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 4rem;
    align-items: center;
  }

  .story-row.reverse {
    direction: rtl;
  }

  .story-row.reverse > * {
    direction: ltr;
  }

  .story-img-wrap {
    position: relative;
    opacity: 0;
    transform: translateX(-30px);
    transition: opacity 0.8s ease, transform 0.8s ease;
  }

  .story-row.reverse .story-img-wrap {
    transform: translateX(30px);
  }

  :global(.story-img-wrap.in-view) {
    opacity: 1;
    transform: translateX(0);
  }

  .story-img-inner {
    aspect-ratio: 4/3;
    overflow: hidden;
  }

  .story-img-inner img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.7s ease;
  }

  .story-img-wrap:hover .story-img-inner img {
    transform: scale(1.04);
  }

  .story-tag {
    position: absolute;
    bottom: -1rem;
    left: -1rem;
    background: var(--rest-gold, #c9a96e);
    color: #0e0c09;
    font-size: 0.72rem;
    font-weight: 700;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    padding: 0.5rem 1rem;
  }

  .story-copy {
    opacity: 0;
    transform: translateX(30px);
    transition: opacity 0.8s ease, transform 0.8s ease;
  }

  .story-row.reverse .story-copy {
    transform: translateX(-30px);
  }

  :global(.story-copy.in-view) {
    opacity: 1;
    transform: translateX(0);
  }

  .copy-tag {
    font-size: 0.7rem;
    font-weight: 600;
    letter-spacing: 0.22em;
    text-transform: uppercase;
    color: var(--rest-gold, #c9a96e);
    margin-bottom: 0.85rem;
  }

  .copy-title {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: clamp(1.5rem, 3vw, 2.2rem);
    font-weight: 600;
    color: #fff;
    margin: 0 0 1.25rem;
    line-height: 1.2;
  }

  .copy-divider {
    width: 36px;
    height: 2px;
    background: var(--rest-gold, #c9a96e);
    margin-bottom: 1.25rem;
    opacity: 0.7;
  }

  .copy-body {
    font-size: 0.95rem;
    color: rgba(245, 240, 232, 0.6);
    line-height: 1.85;
    font-weight: 300;
  }

  @media (max-width: 800px) {
    .story-row {
      grid-template-columns: 1fr;
      gap: 2rem;
    }

    .story-row.reverse {
      direction: ltr;
    }

    .story-tag { bottom: -0.75rem; left: -0.75rem; }

    .stories { gap: 4rem; }
  }

  @media (max-width: 480px) {
    .story { padding: 4rem 0; }
    .section-header { margin-bottom: 3rem; }
  }
</style>
