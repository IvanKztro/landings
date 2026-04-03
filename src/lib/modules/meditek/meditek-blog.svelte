<script lang="ts">
  import { reveal } from './reveal.js';

  const posts = [
    {
      title: 'How labs are shortening time-to-result without sacrificing accuracy',
      category: 'Insights',
      date: 'Mar 18, 2026',
      img: 'https://images.unsplash.com/photo-1559757148-5c350d0d3c56?auto=format&fit=crop&w=700&q=80',
    },
    {
      title: 'Chain of custody in digital diagnostics: what providers should know',
      category: 'Compliance',
      date: 'Mar 4, 2026',
      img: 'https://images.unsplash.com/photo-1587854692152-cbe660dbde88?auto=format&fit=crop&w=700&q=80',
    },
    {
      title: 'Designing panels for population health programs at scale',
      category: 'Research',
      date: 'Feb 21, 2026',
      img: 'https://images.unsplash.com/photo-1576086213369-97a306d36557?auto=format&fit=crop&w=700&q=80',
    },
  ];
</script>

<section id="blog" class="blog">
  <div class="container">
    <div class="head reveal-up" use:reveal={0}>
      <h2>Latest news &amp; articles from the blog posts</h2>
      <p>Short reads on quality, operations, and the future of diagnostic science.</p>
    </div>

    <div class="grid">
      {#each posts as p, i}
        <article class="card reveal-up" use:reveal={80 + i * 90}>
          <a href="#blog" class="thumb">
            <img src={p.img} alt="" loading="lazy" />
          </a>
          <div class="body">
            <p class="meta"><span class="cat">{p.category}</span> · {p.date}</p>
            <h3><a href="#blog">{p.title}</a></h3>
            <a href="#blog" class="more">Read More</a>
          </div>
        </article>
      {/each}
    </div>
  </div>
</section>

<style>
  .blog {
    padding: 5rem 0;
    background: #fff;
    color: var(--meditek-navy, #0a1628);
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .head {
    text-align: center;
    max-width: 40rem;
    margin: 0 auto 2.75rem;
  }

  .head h2 {
    font-size: clamp(1.65rem, 3vw, 2.05rem);
    font-weight: 800;
    letter-spacing: -0.03em;
    line-height: 1.25;
    margin-bottom: 0.65rem;
  }

  .head p {
    font-size: 0.95rem;
    color: rgba(15, 23, 42, 0.55);
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
  }

  .card {
    background: #f8fafc;
    border-radius: 12px;
    overflow: hidden;
    border: 1px solid rgba(15, 23, 42, 0.06);
    transition:
      transform 0.25s ease,
      box-shadow 0.25s ease;
  }

  .card:hover {
    transform: translateY(-4px);
    box-shadow: 0 16px 40px rgba(15, 23, 42, 0.08);
  }

  .thumb {
    display: block;
    aspect-ratio: 16 / 10;
    overflow: hidden;
  }

  .thumb img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.5s ease;
  }

  .card:hover .thumb img {
    transform: scale(1.04);
  }

  .body {
    padding: 1.25rem 1.35rem 1.5rem;
  }

  .meta {
    font-size: 0.78rem;
    font-weight: 600;
    color: rgba(15, 23, 42, 0.45);
    margin-bottom: 0.5rem;
  }

  .cat {
    color: var(--meditek-emerald-dark, #059669);
  }

  h3 {
    font-size: 1.05rem;
    font-weight: 700;
    line-height: 1.4;
    letter-spacing: -0.02em;
    margin-bottom: 0.85rem;
  }

  h3 a {
    color: inherit;
    text-decoration: none;
    transition: color 0.2s;
  }

  h3 a:hover {
    color: var(--meditek-emerald, #10b981);
  }

  .more {
    font-size: 0.88rem;
    font-weight: 700;
    color: var(--meditek-emerald, #10b981);
    text-decoration: none;
  }

  .more:hover {
    text-decoration: underline;
  }

  @media (max-width: 900px) {
    .grid {
      grid-template-columns: 1fr;
      max-width: 480px;
      margin: 0 auto;
    }
  }
</style>
