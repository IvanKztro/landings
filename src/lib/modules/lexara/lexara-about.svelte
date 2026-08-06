<script lang="ts">
  import { reveal } from './reveal.js';

  const aboutImg =
    'https://images.unsplash.com/photo-1521791055366-0d553872125f?auto=format&fit=crop&w=850&q=75';

  const points = [
    {
      title: 'Client-Centered Approach',
      desc: 'We prioritize transparency, communication and your best interests at every stage.',
    },
    {
      title: 'Experienced Legal Team',
      desc: 'Skilled attorneys across corporate, civil, and criminal law working as one team.',
    },
    {
      title: 'Proven Track Record',
      desc: 'Successful outcomes in negotiations, litigation and advisory for decades running.',
    },
  ];
</script>

<section id="about" class="about">
  <div class="container">
    <div class="grid">
      <div class="visual reveal-left" use:reveal={0}>
        <img src={aboutImg} width="850" height="700" alt="Attorneys reviewing a case" loading="lazy" />
      </div>

      <div class="copy">
        <p class="label reveal-up" use:reveal={0}>Our Legal Expertise</p>
        <h2 class="reveal-up" use:reveal={80}>Legal Solutions, Crafted for You</h2>
        <p class="lead reveal-up" use:reveal={140}>
          Whatever your legal need, our experienced lawyers bring clarity and confidence to every
          case. We focus on strategy, preparation, and effective representation.
        </p>

        <ul class="bullets">
          {#each points as p, i}
            <li class="reveal-up" use:reveal={200 + i * 90}>
              <span class="ico" aria-hidden="true">§</span>
              <span><strong>{p.title} — </strong>{p.desc}</span>
            </li>
          {/each}
        </ul>

        <a href="#practice" class="btn reveal-up" use:reveal={480}>View All Practice Areas</a>
      </div>
    </div>
  </div>
</section>

<style>
  .about {
    padding: 5.5rem 0;
    background: var(--lex-cream, #f7f3ec);
    color: var(--lex-text, #2a2420);
  }

  .container {
    max-width: 1240px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3.5rem;
    align-items: center;
  }

  .visual img {
    width: 100%;
    height: 100%;
    max-height: 520px;
    object-fit: cover;
    border-radius: 12px;
    display: block;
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
    line-height: 1.2;
    letter-spacing: -0.01em;
    margin-bottom: 1.1rem;
  }

  .lead {
    font-size: 1rem;
    line-height: 1.75;
    color: rgba(42, 36, 32, 0.65);
    margin-bottom: 1.75rem;
    max-width: 32rem;
  }

  .bullets {
    list-style: none;
    margin-bottom: 2rem;
  }

  .bullets li {
    display: flex;
    gap: 1rem;
    align-items: flex-start;
    margin-bottom: 1.1rem;
    font-size: 0.95rem;
    line-height: 1.6;
    color: rgba(42, 36, 32, 0.78);
  }

  .ico {
    flex-shrink: 0;
    width: 2rem;
    height: 2rem;
    border-radius: 50%;
    background: rgba(176, 141, 87, 0.15);
    color: var(--lex-gold, #b08d57);
    font-weight: 700;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.95rem;
  }

  .btn {
    display: inline-flex;
    background: var(--lex-ink, #1b1512);
    color: #fff;
    text-decoration: none;
    font-weight: 600;
    font-size: 0.92rem;
    padding: 0.85rem 1.8rem;
    border-radius: 999px;
    transition:
      background 0.25s,
      transform 0.25s;
  }

  .btn:hover {
    background: var(--lex-gold, #b08d57);
    transform: translateY(-2px);
  }

  @media (max-width: 900px) {
    .grid {
      grid-template-columns: 1fr;
    }

    .visual img {
      max-height: 360px;
    }
  }
</style>
