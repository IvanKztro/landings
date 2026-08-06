<script lang="ts">
  import { reveal } from './reveal.js';

  const rowA = [
    'Corporate & Business Law',
    'Immigration Law',
    'Banking & Finance Law',
    'Intellectual Property (IP) Law',
    'Criminal Defense',
  ];
  const rowB = [
    'Environmental & Energy Law',
    'Technology & Cyber Law',
    'Real Estate & Property Law',
    'Labor & Employment Law',
    'Taxation & Compliance',
  ];
</script>

<section id="industries" class="industries">
  <div class="container">
    <div class="head reveal-up" use:reveal={0}>
      <p class="label">Industries</p>
      <h2>Areas We Are Dedicated to Serving</h2>
      <p class="sub">Choose from a wide range of legal services backed by experience and trust.</p>
    </div>
  </div>

  <div class="track track-a">
    <div class="scroller">
      {#each [...rowA, ...rowA] as item}
        <span class="pill">{item}</span>
      {/each}
    </div>
  </div>

  <div class="track track-b">
    <div class="scroller reverse">
      {#each [...rowB, ...rowB] as item}
        <span class="pill">{item}</span>
      {/each}
    </div>
  </div>
</section>

<style>
  .industries {
    padding: 5.5rem 0;
    background: #fff;
    color: var(--lex-text, #2a2420);
    overflow: hidden;
  }

  .container {
    max-width: 1240px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .head {
    text-align: center;
    max-width: 36rem;
    margin: 0 auto 3rem;
  }

  .label {
    font-size: 0.78rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.14em;
    color: var(--lex-gold, #b08d57);
    margin-bottom: 0.75rem;
  }

  h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(1.9rem, 3.2vw, 2.6rem);
    font-weight: 600;
    margin-bottom: 0.75rem;
  }

  .sub {
    font-size: 0.95rem;
    color: rgba(42, 36, 32, 0.55);
  }

  .track {
    width: 100%;
    overflow: hidden;
    margin-bottom: 1.25rem;
    mask-image: linear-gradient(90deg, transparent, #fff 8%, #fff 92%, transparent);
  }

  .scroller {
    display: flex;
    gap: 1.25rem;
    width: max-content;
    animation: scrollLeft 32s linear infinite;
  }

  .scroller.reverse {
    animation: scrollRight 32s linear infinite;
  }

  .track:hover .scroller {
    animation-play-state: paused;
  }

  .pill {
    flex-shrink: 0;
    display: inline-flex;
    align-items: center;
    gap: 0.6rem;
    background: var(--lex-cream, #f7f3ec);
    border-radius: 999px;
    padding: 0.9rem 1.6rem;
    font-size: 1rem;
    font-weight: 500;
    white-space: nowrap;
  }

  @keyframes scrollLeft {
    from {
      transform: translateX(0);
    }
    to {
      transform: translateX(-50%);
    }
  }

  @keyframes scrollRight {
    from {
      transform: translateX(-50%);
    }
    to {
      transform: translateX(0);
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .scroller,
    .scroller.reverse {
      animation: none;
    }
  }
</style>
