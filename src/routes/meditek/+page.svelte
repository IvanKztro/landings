<script lang="ts">
  import {
    MeditekNav,
    MeditekHero,
    MeditekFeatures,
    MeditekAbout,
    MeditekStats,
    MeditekTestimonials,
    MeditekCases,
    MeditekProcess,
    MeditekProducts,
    MeditekWhy,
    MeditekContact,
    MeditekBlog,
    MeditekFooter,
  } from '$lib/modules/meditek';
</script>

<svelte:head>
  <title>Meditek — Laboratory &amp; Research Services</title>
  <meta
    name="description"
    content="High-quality laboratory services: modern equipment, accredited workflows, and fast, reliable diagnostics."
  />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
  <link
    href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap"
    rel="stylesheet"
  />
</svelte:head>

<div class="meditek-page">
  <MeditekNav />
  <MeditekHero />
  <MeditekFeatures />
  <MeditekAbout />
  <MeditekStats />
  <MeditekTestimonials />
  <MeditekCases />
  <MeditekProcess />
  <MeditekProducts />
  <MeditekWhy />
  <MeditekContact />
  <MeditekBlog />
  <MeditekFooter />
</div>

<style>
  :global(.meditek-page) {
    --meditek-navy: #0a1628;
    --meditek-navy-text: #0f172a;
    --meditek-emerald: #10b981;
    --meditek-emerald-hover: #059669;
    --meditek-emerald-dark: #047857;
    --meditek-emerald-light: #34d399;
    font-family: 'Plus Jakarta Sans', system-ui, sans-serif;
    background: #fff;
    color: var(--meditek-navy-text);
    overflow-x: hidden;
  }

  :global(.meditek-page *) {
    font-family: 'Plus Jakarta Sans', system-ui, sans-serif;
  }
</style>
