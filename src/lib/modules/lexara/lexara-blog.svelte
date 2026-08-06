<script lang="ts">
  import { reveal } from './reveal.js';

  const posts = [
    {
      img: 'https://images.unsplash.com/photo-1521791136064-7986c2920216?auto=format&fit=crop&w=500&q=70',
      tag: 'Corporate',
      title: 'Understanding Corporate Agreements: A Complete Beginner’s Guide',
      excerpt: 'Learn the essentials of shareholder agreements and common pitfalls to avoid.',
    },
    {
      img: 'https://images.unsplash.com/photo-1589391886645-d51941baf7fb?auto=format&fit=crop&w=500&q=70',
      tag: 'Criminal Defense',
      title: 'Your Rights During a Criminal Investigation: What You Should Know',
      excerpt: 'Knowing your rights can protect you from mistakes that are difficult to undo.',
      },
    {
      img: 'https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?auto=format&fit=crop&w=500&q=70',
      tag: 'Immigration',
      title: 'Immigration Visa Rejection: 7 Common Reasons and How to Avoid Them',
      excerpt: 'This guide explains the most common reasons visa applications get denied.',
    },
  ];
</script>

<section id="blog" class="blog">
  <div class="container">
    <div class="head reveal-up" use:reveal={0}>
      <p class="label">Insights &amp; Legal Resources</p>
      <h2>Stay Updated With the Latest Legal News &amp; Articles</h2>
    </div>

    <div class="cards">
      {#each posts as p, i}
        <article class="card reveal-up" use:reveal={100 * i}>
          <div class="thumb">
            <img src={p.img} alt={p.title} loading="lazy" />
            <span class="tag">{p.tag}</span>
          </div>
          <h3>{p.title}</h3>
          <p>{p.excerpt}</p>
          <a href="#" class="more">Read More →</a>
        </article>
      {/each}
    </div>
  </div>
</section>

<style>
  .blog {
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
    max-width: 38rem;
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
    line-height: 1.25;
  }

  .cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.75rem;
  }

  .card {
    background: #fff;
    border-radius: 12px;
    overflow: hidden;
    transition:
      box-shadow 0.25s ease,
      transform 0.25s ease;
    padding-bottom: 1.75rem;
  }

  .card:hover {
    transform: translateY(-3px);
    box-shadow: 0 16px 36px rgba(27, 21, 18, 0.08);
  }

  .thumb {
    position: relative;
    aspect-ratio: 16 / 10;
    overflow: hidden;
  }

  .thumb img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.4s ease;
  }

  .card:hover .thumb img {
    transform: scale(1.06);
  }

  .tag {
    position: absolute;
    left: 1rem;
    bottom: 1rem;
    background: var(--lex-gold, #b08d57);
    color: #fff;
    font-size: 0.75rem;
    font-weight: 600;
    padding: 0.35rem 0.8rem;
    border-radius: 999px;
  }

  .card h3 {
    font-size: 1.05rem;
    font-weight: 700;
    line-height: 1.4;
    margin: 1.25rem 1.5rem 0.6rem;
  }

  .card p {
    font-size: 0.88rem;
    line-height: 1.6;
    color: rgba(42, 36, 32, 0.55);
    margin: 0 1.5rem 0.9rem;
  }

  .more {
    display: inline-block;
    margin: 0 1.5rem;
    color: var(--lex-ink, #1b1512);
    font-weight: 600;
    font-size: 0.88rem;
    text-decoration: none;
    transition: color 0.2s;
  }

  .more:hover {
    color: var(--lex-gold, #b08d57);
  }

  @media (max-width: 900px) {
    .cards {
      grid-template-columns: 1fr;
    }
  }
</style>
