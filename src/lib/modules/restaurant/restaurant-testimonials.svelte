<script lang="ts">
  import { reveal } from './reveal.ts';

  const reviews = [
    {
      stars: 5,
      quote: 'The most extraordinary Italian dining experience I have had outside of Florence. The Bolognese alone is worth crossing the city for — rich, silky, and deeply satisfying.',
      name: 'Sophia Laurent',
      title: 'Food Critic, Bon Appétit',
      avatar: 'https://images.unsplash.com/photo-1494790108377-be9c29b29330?auto=format&fit=crop&w=150&q=80',
    },
    {
      stars: 5,
      quote: 'Chef Marco\'s attention to detail transforms every meal into an event. From the hand-rolled pasta to the impeccable wine pairings, this is Italian dining reimagined.',
      name: 'James Whitmore',
      title: 'Travel Writer, Condé Nast',
      avatar: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&w=150&q=80',
    },
    {
      stars: 5,
      quote: 'We celebrated our anniversary here and it could not have been more perfect. The ambiance, the service, the food — everything exceeded every expectation.',
      name: 'Elena Marchetti',
      title: 'Regular Guest',
      avatar: 'https://images.unsplash.com/photo-1544005313-94ddf0286df2?auto=format&fit=crop&w=150&q=80',
    },
  ];

  let active = $state(0);

  function next() { active = (active + 1) % reviews.length; }
  function prev() { active = (active - 1 + reviews.length) % reviews.length; }
</script>

<section class="testimonials">
  <div class="container">
    <div class="section-header" use:reveal>
      <p class="section-eyebrow">What They Say</p>
      <h2 class="section-title">Our Guests</h2>
      <div class="ornament" aria-hidden="true">
        <span class="line"></span>
        <span class="diamond"></span>
        <span class="line"></span>
      </div>
    </div>

    <div class="review-wrap" use:reveal={100}>
      <div class="stars" aria-label="{reviews[active].stars} out of 5 stars">
        {#each { length: 5 } as _, i}
          <svg viewBox="0 0 24 24" fill={i < reviews[active].stars ? 'currentColor' : 'none'} stroke="currentColor" stroke-width="1.5" aria-hidden="true">
            <path d="M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.519 4.674a1 1 0 00.95.69h4.915c.969 0 1.371 1.24.588 1.81l-3.976 2.888a1 1 0 00-.363 1.118l1.518 4.674c.3.922-.755 1.688-1.538 1.118l-3.976-2.888a1 1 0 00-1.176 0l-3.976 2.888c-.783.57-1.838-.197-1.538-1.118l1.518-4.674a1 1 0 00-.363-1.118l-3.976-2.888c-.784-.57-.38-1.81.588-1.81h4.914a1 1 0 00.951-.69l1.519-4.674z"/>
          </svg>
        {/each}
      </div>

      <blockquote class="review-quote">
        "{reviews[active].quote}"
      </blockquote>

      <div class="reviewer">
        <img src={reviews[active].avatar} alt={reviews[active].name} class="reviewer-avatar" />
        <div>
          <p class="reviewer-name">{reviews[active].name}</p>
          <p class="reviewer-title">{reviews[active].title}</p>
        </div>
      </div>

      <div class="review-nav">
        <button onclick={prev} aria-label="Previous review">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/>
          </svg>
        </button>
        <div class="dots">
          {#each reviews as _, i}
            <button
              class="dot"
              class:active={active === i}
              onclick={() => (active = i)}
              aria-label="Go to review {i + 1}"
            ></button>
          {/each}
        </div>
        <button onclick={next} aria-label="Next review">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
          </svg>
        </button>
      </div>
    </div>
  </div>
</section>

<style>
  .testimonials {
    background: var(--rest-bg, #0e0c09);
    padding: 6rem 0;
    overflow: hidden;
    position: relative;
  }

  .testimonials::before {
    content: '';
    position: absolute;
    inset: 0;
    background-image: url('https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=1920&q=40');
    background-size: cover;
    background-position: center;
    opacity: 0.05;
  }

  .container {
    max-width: 860px;
    margin: 0 auto;
    padding: 0 2rem;
    position: relative;
    z-index: 1;
  }

  .section-header {
    text-align: center;
    margin-bottom: 3.5rem;
    opacity: 0;
    transform: translateY(24px);
    transition: opacity 0.7s ease, transform 0.7s ease;
  }

  :global(.section-header.in-view) { opacity: 1; transform: translateY(0); }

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

  .review-wrap {
    text-align: center;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1.75rem;
    opacity: 0;
    transform: translateY(24px);
    transition: opacity 0.8s ease, transform 0.8s ease;
  }

  :global(.review-wrap.in-view) { opacity: 1; transform: translateY(0); }

  .stars {
    display: flex;
    gap: 0.35rem;
  }

  .stars svg {
    width: 20px;
    height: 20px;
    color: var(--rest-gold, #c9a96e);
  }

  .review-quote {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: clamp(1.25rem, 2.5vw, 1.6rem);
    font-style: italic;
    font-weight: 500;
    color: rgba(245, 240, 232, 0.88);
    line-height: 1.55;
    max-width: 680px;
    border: none;
    padding: 0;
    margin: 0;
  }

  .reviewer {
    display: flex;
    align-items: center;
    gap: 1rem;
    margin-top: 0.5rem;
  }

  .reviewer-avatar {
    width: 52px;
    height: 52px;
    border-radius: 50%;
    object-fit: cover;
    border: 2px solid rgba(201, 169, 110, 0.3);
  }

  .reviewer-name {
    font-size: 0.9rem;
    font-weight: 600;
    color: #fff;
    text-align: left;
    margin: 0;
  }

  .reviewer-title {
    font-size: 0.75rem;
    color: rgba(245, 240, 232, 0.45);
    letter-spacing: 0.06em;
    text-align: left;
    margin: 0;
  }

  .review-nav {
    display: flex;
    align-items: center;
    gap: 1.25rem;
    margin-top: 0.5rem;
  }

  .review-nav > button {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 38px;
    height: 38px;
    border: 1px solid rgba(201, 169, 110, 0.25);
    background: transparent;
    color: rgba(245, 240, 232, 0.55);
    cursor: pointer;
    transition: border-color 0.2s, color 0.2s, background 0.2s;
  }

  .review-nav > button svg { width: 18px; height: 18px; }

  .review-nav > button:hover {
    border-color: var(--rest-gold, #c9a96e);
    color: var(--rest-gold, #c9a96e);
    background: rgba(201, 169, 110, 0.06);
  }

  .dots {
    display: flex;
    gap: 0.45rem;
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
    transform: scale(1.4);
  }

  @media (max-width: 480px) {
    .testimonials { padding: 4rem 0; }
    .review-quote { font-size: 1.1rem; }
  }
</style>
