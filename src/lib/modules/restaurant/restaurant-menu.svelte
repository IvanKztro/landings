<script lang="ts">
  import { reveal } from './reveal.ts';

  const categories = ['All', 'Pasta', 'Secondi', 'Antipasti'];
  let activeCategory = $state('All');

  const menuItems = [
    {
      name: 'Bolognese',
      desc: 'Slow-braised wagyu ragù, hand-rolled tagliatelle, aged Parmigiano-Reggiano.',
      price: '$16',
      category: 'Pasta',
      img: 'https://images.unsplash.com/photo-1621996346565-e3dbc646d9a9?auto=format&fit=crop&w=500&q=80',
    },
    {
      name: 'Lasagne',
      desc: 'Eight-layer béchamel and beef lasagne, slow-baked for two hours.',
      price: '$18',
      category: 'Pasta',
      img: 'https://images.unsplash.com/photo-1619895092538-128341789043?auto=format&fit=crop&w=500&q=80',
    },
    {
      name: 'Carbonara',
      desc: 'Guanciale, egg yolk, Pecorino Romano, freshly cracked black pepper.',
      price: '$16',
      category: 'Pasta',
      img: 'https://images.unsplash.com/photo-1612874742237-6526221588e3?auto=format&fit=crop&w=500&q=80',
    },
    {
      name: 'Cacciatore',
      desc: 'Free-range chicken, San Marzano tomatoes, olives, capers, rosemary.',
      price: '$21',
      category: 'Secondi',
      img: 'https://images.unsplash.com/photo-1598515214211-89d3c73ae83b?auto=format&fit=crop&w=500&q=80',
    },
    {
      name: 'Calamari',
      desc: 'Lightly floured Sicilian calamari, lemon aioli, fresh herbs.',
      price: '$15',
      category: 'Antipasti',
      img: 'https://images.unsplash.com/photo-1599487488170-d11ec9c172f0?auto=format&fit=crop&w=500&q=80',
    },
    {
      name: 'Bruschetta',
      desc: 'Toasted sourdough, heirloom tomatoes, buffalo mozzarella, basil oil.',
      price: '$14',
      category: 'Antipasti',
      img: 'https://images.unsplash.com/photo-1572695157366-5e585ab2b69f?auto=format&fit=crop&w=500&q=80',
    },
    {
      name: 'Bistecca',
      desc: 'Florentine T-bone, Chianina beef, rosemary salt, truffle butter.',
      price: '$21',
      category: 'Secondi',
      img: 'https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=500&q=80',
    },
    {
      name: 'Coro Raro',
      desc: 'Chef\'s 7-course tasting menu with wine pairing — an evening of culinary theatre.',
      price: '$89',
      category: 'Secondi',
      img: 'https://images.unsplash.com/photo-1414235077428-338989a2e8c0?auto=format&fit=crop&w=500&q=80',
    },
  ];

  let filtered = $derived(
    activeCategory === 'All'
      ? menuItems
      : menuItems.filter((m) => m.category === activeCategory)
  );
</script>

<section id="menu" class="menu">
  <div class="container">
    <div class="section-header" use:reveal>
      <p class="section-eyebrow">À la Carte</p>
      <h2 class="section-title">Our Menu</h2>
      <div class="ornament" aria-hidden="true">
        <span class="line"></span>
        <span class="diamond"></span>
        <span class="line"></span>
      </div>
    </div>

    <div class="category-tabs" use:reveal={80}>
      {#each categories as cat}
        <button
          class="tab"
          class:active={activeCategory === cat}
          onclick={() => (activeCategory = cat)}
        >{cat}</button>
      {/each}
    </div>

    <div class="menu-grid">
      {#each filtered as item, i (item.name)}
        <div class="menu-card" use:reveal={i * 60}>
          <div class="menu-img">
            <img src={item.img} alt={item.name} loading="lazy" />
            <span class="menu-category-tag">{item.category}</span>
          </div>
          <div class="menu-body">
            <div class="menu-row">
              <h3 class="menu-name">{item.name}</h3>
              <span class="menu-price">{item.price}</span>
            </div>
            <p class="menu-desc">{item.desc}</p>
          </div>
        </div>
      {/each}
    </div>

    <div class="menu-cta" use:reveal={200}>
      <a href="#booking" class="btn-outline">Reserve Your Table</a>
    </div>
  </div>
</section>

<style>
  .menu {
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
    margin-bottom: 2.5rem;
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
  }

  .ornament {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.75rem;
  }

  .ornament .line { width: 40px; height: 1px; background: rgba(201, 169, 110, 0.4); }
  .ornament .diamond { width: 5px; height: 5px; background: var(--rest-gold, #c9a96e); transform: rotate(45deg); }

  .category-tabs {
    display: flex;
    justify-content: center;
    gap: 0.5rem;
    margin-bottom: 3rem;
    flex-wrap: wrap;
    opacity: 0;
    transform: translateY(18px);
    transition: opacity 0.6s ease, transform 0.6s ease;
  }

  :global(.category-tabs.in-view) {
    opacity: 1;
    transform: translateY(0);
  }

  .tab {
    background: transparent;
    border: 1px solid rgba(201, 169, 110, 0.2);
    color: rgba(245, 240, 232, 0.55);
    font-size: 0.75rem;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    padding: 0.5rem 1.4rem;
    cursor: pointer;
    transition: background 0.22s, color 0.22s, border-color 0.22s;
  }

  .tab:hover {
    border-color: rgba(201, 169, 110, 0.5);
    color: #fff;
  }

  .tab.active {
    background: var(--rest-gold, #c9a96e);
    border-color: var(--rest-gold, #c9a96e);
    color: #0e0c09;
  }

  .menu-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1.5rem;
    margin-bottom: 3rem;
  }

  .menu-card {
    border: 1px solid rgba(201, 169, 110, 0.08);
    overflow: hidden;
    background: rgba(255, 255, 255, 0.025);
    transition: border-color 0.3s, transform 0.3s;
    opacity: 0;
    transform: translateY(32px);
    transition: opacity 0.65s ease, transform 0.65s ease, border-color 0.3s;
  }

  :global(.menu-card.in-view) {
    opacity: 1;
    transform: translateY(0);
  }

  .menu-card:hover {
    border-color: rgba(201, 169, 110, 0.25);
    transform: translateY(-4px);
  }

  .menu-img {
    position: relative;
    aspect-ratio: 4/3;
    overflow: hidden;
  }

  .menu-img img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.6s ease;
    filter: brightness(0.9);
  }

  .menu-card:hover .menu-img img {
    transform: scale(1.07);
    filter: brightness(1);
  }

  .menu-category-tag {
    position: absolute;
    top: 0.75rem;
    left: 0.75rem;
    background: rgba(10, 8, 5, 0.72);
    color: var(--rest-gold, #c9a96e);
    font-size: 0.62rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    padding: 0.3rem 0.65rem;
    backdrop-filter: blur(6px);
  }

  .menu-body {
    padding: 1.1rem;
  }

  .menu-row {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 0.5rem;
    margin-bottom: 0.5rem;
  }

  .menu-name {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: 1.1rem;
    font-weight: 600;
    color: #fff;
    margin: 0;
  }

  .menu-price {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: 1.05rem;
    font-weight: 600;
    color: var(--rest-gold, #c9a96e);
    white-space: nowrap;
  }

  .menu-desc {
    font-size: 0.78rem;
    color: rgba(245, 240, 232, 0.45);
    line-height: 1.65;
    font-weight: 300;
  }

  .menu-cta {
    text-align: center;
    opacity: 0;
    transform: translateY(18px);
    transition: opacity 0.6s ease, transform 0.6s ease;
  }

  :global(.menu-cta.in-view) {
    opacity: 1;
    transform: translateY(0);
  }

  .btn-outline {
    display: inline-block;
    border: 1px solid var(--rest-gold, #c9a96e);
    color: var(--rest-gold, #c9a96e);
    padding: 0.85rem 2.5rem;
    text-decoration: none;
    font-size: 0.8rem;
    font-weight: 600;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    transition: background 0.25s, color 0.25s, transform 0.2s;
  }

  .btn-outline:hover {
    background: var(--rest-gold, #c9a96e);
    color: #0e0c09;
    transform: translateY(-2px);
  }

  @media (max-width: 1000px) {
    .menu-grid { grid-template-columns: repeat(3, 1fr); }
  }

  @media (max-width: 720px) {
    .menu-grid { grid-template-columns: repeat(2, 1fr); }
  }

  @media (max-width: 480px) {
    .menu-grid { grid-template-columns: 1fr; gap: 1rem; }
    .menu { padding: 4rem 0; }
  }
</style>
