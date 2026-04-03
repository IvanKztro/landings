<script lang="ts">
  import {
    VeloxNav,
    VeloxHero,
    VeloxAbout,
    VeloxServices,
    VeloxProcess,
    VeloxTestimonials,
    VeloxFaq,
    VeloxCta,
    VeloxFooter,
  } from '$lib/modules/velox';
</script>

<svelte:head>
  <title>Velox — AI-Powered Sales Agency</title>
  <meta name="description" content="We build intelligent AI sales systems that turn cold outreach into closed deals — faster, smarter, and at scale." />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
  <link
    href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Space+Grotesk:wght@400;500;600;700;800&display=swap"
    rel="stylesheet"
  />
</svelte:head>

<div class="velox-page">
  <VeloxNav />
  <VeloxHero />
  <VeloxAbout />
  <VeloxServices />
  <VeloxProcess />
  <VeloxTestimonials />
  <VeloxFaq />
  <VeloxCta />
  <VeloxFooter />
</div>

<style>
  :global(.velox-page) {
    --font-main: 'Space Grotesk', system-ui, sans-serif;
    font-family: var(--font-main);
    background: #060606;
    color: #fff;
    overflow-x: hidden;
  }

  :global(.velox-page *) {
    font-family: var(--font-main);
  }
</style>
