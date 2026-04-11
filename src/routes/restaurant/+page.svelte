<script lang="ts">
  import {
    RestaurantNav,
    RestaurantHero,
    RestaurantStory,
    RestaurantFeature,
    RestaurantChef,
    RestaurantIngredients,
    RestaurantMenu,
    RestaurantWine,
    RestaurantTestimonials,
    RestaurantBlog,
    RestaurantBooking,
    RestaurantGallery,
    RestaurantFooter,
  } from '$lib/modules/restaurant';
</script>

<svelte:head>
  <title>Italianó Ristorante — Authentic Italian Cuisine</title>
  <meta
    name="description"
    content="Michelin-starred Italian dining in the heart of Florence. Handmade pasta, seasonal ingredients and an award-winning wine cellar. Reserve your table today."
  />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
  <link
    href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500;1,600&family=Inter:wght@300;400;500;600&display=swap"
    rel="stylesheet"
  />
</svelte:head>

<div class="restaurant-page">
  <RestaurantNav />
  <RestaurantHero />
  <RestaurantStory />
  <RestaurantFeature />
  <RestaurantChef />
  <RestaurantIngredients />
  <RestaurantMenu />
  <RestaurantWine />
  <RestaurantTestimonials />
  <RestaurantBlog />
  <RestaurantBooking />
  <RestaurantGallery />
  <RestaurantFooter />
</div>

<style>
  :global(.restaurant-page) {
    --rest-bg: #0e0c09;
    --rest-surface: #141210;
    --rest-gold: #c9a96e;
    --rest-gold-light: #e8c87a;
    --rest-text: #f5f0e8;
    font-family: 'Inter', system-ui, sans-serif;
    background: var(--rest-bg);
    color: var(--rest-text);
    overflow-x: hidden;
  }

  :global(.restaurant-page *) {
    font-family: 'Inter', system-ui, sans-serif;
    box-sizing: border-box;
  }

  :global(.restaurant-page h1, .restaurant-page h2, .restaurant-page h3) {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
  }

  /* Smooth scroll */
  :global(html) {
    scroll-behavior: smooth;
  }
</style>
