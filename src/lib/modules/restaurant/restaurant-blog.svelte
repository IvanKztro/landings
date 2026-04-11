<script lang="ts">
  import { reveal } from './reveal.ts';

  const posts = [
    {
      tag: 'Travel',
      title: 'Our Culinary Journey Through Italy',
      excerpt: 'Every year, our kitchen team travels to the source — meeting producers, foraging truffles, and rediscovering Italian flavors at their most authentic.',
      img: 'https://blog.italotreno.com/wp-content/uploads/2025/02/italian-food.jpg',
      date: 'March 12, 2025',
      read: '5 min read',
    },
    {
      tag: 'Culture',
      title: 'Savor the Flavors: A Taste of Italy',
      excerpt: 'From the olive groves of Puglia to the vineyards of Chianti, we explore what makes Italian cuisine the most beloved in the world.',
      img: 'https://images.unsplash.com/photo-1476124369491-e7addf5db371?auto=format&fit=crop&w=700&q=80',
      date: 'February 8, 2025',
      read: '4 min read',
    },
    {
      tag: 'Recipes',
      title: 'The Perfect Pasta: Techniques and Secrets',
      excerpt: 'We reveal the fundamentals behind our hand-rolled pasta — from flour selection to the precise hydration that gives it that silky bite.',
      img: 'https://www.thedailymeal.com/img/gallery/10-chef-approved-tips-for-making-perfect-pasta-dishes/intro-1696876581.jpg',
      date: 'January 24, 2025',
      read: '6 min read',
    },
  ];
</script>

<section id="blog" class="blog">
  <div class="container">
    <div class="section-header" use:reveal>
      <p class="section-eyebrow">From the Kitchen</p>
      <h2 class="section-title">Resources & Articles</h2>
      <div class="ornament" aria-hidden="true">
        <span class="line"></span>
        <span class="diamond"></span>
        <span class="line"></span>
      </div>
    </div>

    <div class="posts-grid">
      {#each posts as post, i}
        <article class="post-card" use:reveal={i * 90}>
          <div class="post-img">
            <img src={post.img} alt={post.title} loading="lazy" />
            <span class="post-tag">{post.tag}</span>
          </div>
          <div class="post-body">
            <div class="post-meta">
              <span>{post.date}</span>
              <span class="sep">·</span>
              <span>{post.read}</span>
            </div>
            <h3 class="post-title">{post.title}</h3>
            <p class="post-excerpt">{post.excerpt}</p>
            <a href="#blog" class="post-link">
              Read Article
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17 8l4 4m0 0l-4 4m4-4H3"/>
              </svg>
            </a>
          </div>
        </article>
      {/each}
    </div>
  </div>
</section>

<style>
  .blog {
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

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.75rem;
  }

  .post-card {
    border: 1px solid rgba(201, 169, 110, 0.08);
    overflow: hidden;
    background: rgba(255, 255, 255, 0.02);
    transition: border-color 0.3s;
    opacity: 0;
    transform: translateY(32px);
    transition: opacity 0.7s ease, transform 0.7s ease, border-color 0.3s;
  }

  :global(.post-card.in-view) {
    opacity: 1;
    transform: translateY(0);
  }

  .post-card:hover { border-color: rgba(201, 169, 110, 0.2); }

  .post-img {
    position: relative;
    aspect-ratio: 16/10;
    overflow: hidden;
  }

  .post-img img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.6s ease;
    filter: brightness(0.88);
  }

  .post-card:hover .post-img img {
    transform: scale(1.05);
    filter: brightness(1);
  }

  .post-tag {
    position: absolute;
    top: 1rem;
    left: 1rem;
    background: var(--rest-gold, #c9a96e);
    color: #0e0c09;
    font-size: 0.62rem;
    font-weight: 700;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    padding: 0.3rem 0.7rem;
  }

  .post-body {
    padding: 1.5rem;
  }

  .post-meta {
    display: flex;
    align-items: center;
    gap: 0.4rem;
    font-size: 0.72rem;
    color: rgba(245, 240, 232, 0.35);
    letter-spacing: 0.04em;
    margin-bottom: 0.75rem;
  }

  .sep { opacity: 0.5; }

  .post-title {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: 1.2rem;
    font-weight: 600;
    color: #fff;
    margin: 0 0 0.75rem;
    line-height: 1.3;
    transition: color 0.2s;
  }

  .post-card:hover .post-title { color: var(--rest-gold, #c9a96e); }

  .post-excerpt {
    font-size: 0.83rem;
    color: rgba(245, 240, 232, 0.45);
    line-height: 1.7;
    font-weight: 300;
    margin-bottom: 1.25rem;
  }

  .post-link {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    color: var(--rest-gold, #c9a96e);
    text-decoration: none;
    font-size: 0.75rem;
    font-weight: 600;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    transition: gap 0.2s;
  }

  .post-link svg {
    width: 14px;
    height: 14px;
    transition: transform 0.2s;
  }

  .post-link:hover { gap: 0.75rem; }
  .post-link:hover svg { transform: translateX(4px); }

  @media (max-width: 840px) {
    .posts-grid { grid-template-columns: 1fr 1fr; }
  }

  @media (max-width: 560px) {
    .posts-grid { grid-template-columns: 1fr; }
    .blog { padding: 4rem 0; }
  }
</style>
