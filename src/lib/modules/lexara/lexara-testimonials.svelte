<script lang="ts">
  import { reveal } from './reveal.js';

  const items = [
    {
      quote: 'Lexara guided us through a complex acquisition with total clarity. Every deadline was met without a single surprise.',
      name: 'Arturo Méndez',
      role: 'CEO, Nortec Holdings',
    },
    {
      quote: 'From the first call to the final ruling, the team was meticulous and responsive. I felt represented, not just processed.',
      name: 'Sarah Whitfield',
      role: 'Private Client',
    },
    {
      quote: 'Their negotiation strategy saved us months of litigation and a considerable amount in legal fees.',
      name: 'David Okoro',
      role: 'COO, Bridgeline Logistics',
    },
    {
      quote: 'Compassionate and sharp — exactly what we needed during a difficult family matter.',
      name: 'Elena Castillo',
      role: 'Family Law Client',
    },
    {
      quote: 'The contract review process was thorough and fast. They caught issues our internal team missed entirely.',
      name: 'Priya Nair',
      role: 'Founder, Verona Textiles',
    },
    {
      quote: 'Transparent billing, honest advice, strong results. Everything you want from outside counsel.',
      name: 'Michael Torres',
      role: 'General Counsel, Alaric Corp',
    },
  ];
</script>

<section id="testimonials" class="testimonials">
  <div class="container">
    <div class="head reveal-up" use:reveal={0}>
      <p class="label">Client Reviews</p>
      <h2>What Our Clients Say</h2>
    </div>

    <div class="masonry">
      {#each items as t, i}
        <article class="card reveal-up" use:reveal={(i % 3) * 100}>
          <div class="stars" aria-label="5 out of 5 stars">★★★★★</div>
          <blockquote>&ldquo;{t.quote}&rdquo;</blockquote>
          <div class="who">
            <h4>{t.name}</h4>
            <p>{t.role}</p>
          </div>
        </article>
      {/each}
    </div>
  </div>
</section>

<style>
  .testimonials {
    padding: 5.5rem 0;
    background: var(--lex-cream, #f7f3ec);
    color: var(--lex-text, #2a2420);
  }

  .container {
    max-width: 1240px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .head {
    text-align: center;
    max-width: 34rem;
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
  }

  .masonry {
    columns: 3;
    column-gap: 1.5rem;
  }

  .card {
    break-inside: avoid;
    margin-bottom: 1.5rem;
    background: #fff;
    border-radius: 12px;
    padding: 2rem 1.75rem;
    display: inline-block;
    width: 100%;
    transition:
      box-shadow 0.25s ease,
      transform 0.25s ease;
  }

  .card:hover {
    transform: translateY(-3px);
    box-shadow: 0 16px 36px rgba(27, 21, 18, 0.08);
  }

  .stars {
    color: var(--lex-gold, #b08d57);
    letter-spacing: 3px;
    font-size: 0.9rem;
    margin-bottom: 1rem;
  }

  blockquote {
    font-size: 0.95rem;
    line-height: 1.7;
    color: rgba(42, 36, 32, 0.75);
    font-style: italic;
    margin-bottom: 1.25rem;
  }

  .who h4 {
    font-size: 0.95rem;
    font-weight: 700;
    margin-bottom: 0.15rem;
  }

  .who p {
    font-size: 0.82rem;
    color: rgba(42, 36, 32, 0.5);
  }

  @media (max-width: 900px) {
    .masonry {
      columns: 2;
    }
  }

  @media (max-width: 600px) {
    .masonry {
      columns: 1;
    }
  }
</style>
