<script lang="ts">
  import {
    LexaraNav,
    LexaraHero,
    LexaraAbout,
    LexaraProcess,
    LexaraWhy,
    LexaraPractice,
    LexaraTestimonials,
    LexaraIndustries,
    LexaraBlog,
    LexaraFaq,
    LexaraFooter,
  } from '$lib/modules/lexara';
</script>

<svelte:head>
  <title>Lexara — Trusted Legal Solutions for Individuals &amp; Businesses</title>
  <meta
    name="description"
    content="Clear, strategic, results-focused legal solutions. Lexara's attorneys protect your interests with professionalism and precision."
  />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
  <link
    href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;600;700&family=Inter:wght@400;500;600;700&display=swap"
    rel="stylesheet"
  />
</svelte:head>

<div class="lexara-page">
  <LexaraNav />
  <LexaraHero />
  <LexaraAbout />
  <LexaraProcess />
  <LexaraWhy />
  <LexaraPractice />
  <LexaraTestimonials />
  <LexaraIndustries />
  <LexaraBlog />
  <LexaraFaq />
  <LexaraFooter />
</div>

<style>
  :global(.lexara-page) {
    --lex-ink: #1b1512;
    --lex-gold: #b08d57;
    --lex-gold-light: #d4af7a;
    --lex-cream: #f7f3ec;
    --lex-text: #2a2420;
    font-family: 'Inter', system-ui, sans-serif;
    background: #fff;
    color: var(--lex-text);
    overflow-x: hidden;
  }

  :global(.lexara-page *) {
    font-family: 'Inter', system-ui, sans-serif;
  }
</style>
