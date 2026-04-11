<script lang="ts">
  const photos = [
    {
      src: 'https://images.unsplash.com/photo-1574484284002-952d92456975?auto=format&fit=crop&w=600&q=80',
      alt: 'Artisan lasagne plated elegantly',
    },
    {
      src: 'https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=600&q=80',
      alt: 'Perfectly grilled bistecca Florentine',
    },
    {
      src: 'https://images.unsplash.com/photo-1486297678162-eb2a19b0a32d?auto=format&fit=crop&w=600&q=80',
      alt: 'Aged parmesan and charcuterie board',
    },
    {
      src: 'https://images.unsplash.com/photo-1414235077428-338989a2e8c0?auto=format&fit=crop&w=600&q=80',
      alt: 'Romantic restaurant dining atmosphere',
    },
    {
      src: 'https://www.recipetineats.com/tachyon/2017/07/Beef-Ragu-11a.jpg',
      alt: 'Fresh pasta with rich meat ragù',
    },
  ];
</script>

<div class="gallery">
  {#each photos as photo, i}
    <div class="gallery-item" style="--i:{i}">
      <img src={photo.src} alt={photo.alt} loading="lazy" />
      <div class="gallery-overlay" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
          <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 15.75l5.159-5.159a2.25 2.25 0 013.182 0l5.159 5.159m-1.5-1.5l1.409-1.409a2.25 2.25 0 013.182 0l2.909 2.909m-18 3.75h16.5a1.5 1.5 0 001.5-1.5V6a1.5 1.5 0 00-1.5-1.5H3.75A1.5 1.5 0 002.25 6v12a1.5 1.5 0 001.5 1.5zm10.5-11.25h.008v.008h-.008V8.25zm.375 0a.375.375 0 11-.75 0 .375.375 0 01.75 0z"/>
        </svg>
      </div>
    </div>
  {/each}
</div>

<style>
  .gallery {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 0;
  }

  .gallery-item {
    position: relative;
    aspect-ratio: 1;
    overflow: hidden;
    cursor: pointer;
  }

  .gallery-item img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.6s ease, filter 0.4s ease;
    filter: brightness(0.82) saturate(0.9);
  }

  .gallery-item:hover img {
    transform: scale(1.08);
    filter: brightness(1) saturate(1.1);
  }

  .gallery-overlay {
    position: absolute;
    inset: 0;
    background: rgba(10, 8, 5, 0.5);
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0;
    transition: opacity 0.3s ease;
  }

  .gallery-overlay svg {
    width: 32px;
    height: 32px;
    color: rgba(245, 240, 232, 0.85);
  }

  .gallery-item:hover .gallery-overlay { opacity: 1; }

  @media (max-width: 768px) {
    .gallery { grid-template-columns: repeat(3, 1fr); }
    .gallery-item:nth-child(n+4) { display: none; }
  }

  @media (max-width: 480px) {
    .gallery { grid-template-columns: repeat(2, 1fr); }
    .gallery-item:nth-child(n+3) { display: none; }
  }
</style>
