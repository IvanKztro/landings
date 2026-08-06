<script lang="ts">
  import { reveal } from './reveal.js';

  const quick = ['Home', 'About', 'Practice Area', 'Blog', 'Contact'];
  const legal = ['Terms & Conditions', 'Privacy Policy'];

  const socials = [
    { name: 'X', icon: `<svg viewBox="0 0 24 24" fill="currentColor"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-4.714-6.231-5.401 6.231H2.746l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>` },
    { name: 'Instagram', icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none"/></svg>` },
    { name: 'Facebook', icon: `<svg viewBox="0 0 24 24" fill="currentColor"><path d="M13.5 21v-7h2.4l.4-3H13.5V9.2c0-.9.3-1.5 1.6-1.5H16V5.1c-.3 0-1.3-.1-2.4-.1-2.4 0-4 1.5-4 4.2V11H7v3h2.6v7z"/></svg>` },
    { name: 'LinkedIn', icon: `<svg viewBox="0 0 24 24" fill="currentColor"><path d="M16 8a6 6 0 016 6v7h-4v-7a2 2 0 00-2-2 2 2 0 00-2 2v7h-4v-7a6 6 0 016-6zM2 9h4v12H2z"/><circle cx="4" cy="4" r="2"/></svg>` },
  ];
</script>

<section id="contact" class="cta reveal-fade" use:reveal={0}>
  <div class="container">
    <h2>Ready to discuss your case?</h2>
    <p>Book a confidential consultation with one of our attorneys today.</p>
    <a href="mailto:hello@lexara.law" class="btn">Book a Consultation</a>
  </div>
</section>

<footer class="footer reveal-fade" use:reveal={0}>
  <div class="container">
    <div class="top">
      <div class="brand">
        <a href="/lexara" class="logo">Lexara<span class="dot">.</span></a>
        <p class="about">
          Clear, strategic and results-focused legal solutions for individuals and businesses.
        </p>
        <p class="line"><strong>Email:</strong> hello@lexara.law</p>
        <p class="line"><strong>Phone:</strong> +1 234 567 89</p>
        <div class="socials">
          {#each socials as s}
            <a href="#" class="soc" aria-label={s.name}>{@html s.icon}</a>
          {/each}
        </div>
      </div>

      <div class="col">
        <h4>Navigation</h4>
        <ul>
          {#each quick as item}
            <li><a href="#">{item}</a></li>
          {/each}
        </ul>
      </div>

      <div class="col">
        <h4>Legal</h4>
        <ul>
          {#each legal as item}
            <li><a href="#">{item}</a></li>
          {/each}
        </ul>
      </div>

      <div class="col news-col">
        <h4>Subscribe to our newsletter</h4>
        <form class="news" onsubmit={(e) => e.preventDefault()}>
          <input type="email" placeholder="Enter your email" required autocomplete="email" />
          <button type="submit">Send</button>
        </form>
      </div>
    </div>

    <div class="bottom">
      <p>© 2026 Lexara. All rights reserved.</p>
    </div>
  </div>
</footer>

<style>
  .cta {
    background: var(--lex-ink, #1b1512);
    color: #fff;
    text-align: center;
    padding: 4.5rem 1.5rem;
  }

  .cta h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(1.8rem, 3vw, 2.4rem);
    font-weight: 600;
    margin-bottom: 0.6rem;
  }

  .cta p {
    color: rgba(255, 255, 255, 0.6);
    margin-bottom: 1.75rem;
  }

  .cta .btn {
    display: inline-flex;
    background: var(--lex-gold, #b08d57);
    color: #fff;
    text-decoration: none;
    font-weight: 600;
    font-size: 0.95rem;
    padding: 0.9rem 2rem;
    border-radius: 999px;
    transition:
      background 0.25s,
      transform 0.25s;
  }

  .cta .btn:hover {
    background: #c49f6a;
    transform: translateY(-2px);
  }

  .footer {
    background: #14100d;
    color: rgba(255, 255, 255, 0.85);
    padding: 4rem 0 2rem;
  }

  .container {
    max-width: 1240px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .top {
    display: grid;
    grid-template-columns: 1.4fr 1fr 1fr 1.2fr;
    gap: 2.5rem;
    padding-bottom: 2.5rem;
    border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    margin-bottom: 1.75rem;
  }

  .logo {
    font-family: 'Playfair Display', serif;
    font-size: 1.6rem;
    font-weight: 700;
    color: #fff;
    text-decoration: none;
    display: inline-block;
    margin-bottom: 0.85rem;
  }

  .dot {
    color: var(--lex-gold, #b08d57);
  }

  .about {
    font-size: 0.88rem;
    line-height: 1.65;
    color: rgba(255, 255, 255, 0.45);
    margin-bottom: 1rem;
    max-width: 22rem;
  }

  .line {
    font-size: 0.85rem;
    color: rgba(255, 255, 255, 0.55);
    margin-bottom: 0.35rem;
  }

  .socials {
    display: flex;
    gap: 0.6rem;
    margin-top: 1.1rem;
  }

  .soc {
    width: 38px;
    height: 38px;
    border-radius: 50%;
    border: 1px solid rgba(255, 255, 255, 0.12);
    display: flex;
    align-items: center;
    justify-content: center;
    color: rgba(255, 255, 255, 0.55);
    transition:
      color 0.2s,
      border-color 0.2s,
      background 0.2s;
  }

  .soc:hover {
    color: var(--lex-gold-light, #d4af7a);
    border-color: rgba(176, 141, 87, 0.45);
    background: rgba(176, 141, 87, 0.08);
  }

  :global(.soc svg) {
    width: 16px;
    height: 16px;
  }

  .col h4 {
    font-size: 0.75rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    color: rgba(255, 255, 255, 0.45);
    margin-bottom: 1.1rem;
  }

  .col ul {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 0.65rem;
  }

  .col a {
    color: rgba(255, 255, 255, 0.55);
    text-decoration: none;
    font-size: 0.88rem;
    transition: color 0.2s;
  }

  .col a:hover {
    color: #fff;
  }

  .news {
    display: flex;
    max-width: 280px;
    border: 1px solid rgba(255, 255, 255, 0.12);
    border-radius: 8px;
    overflow: hidden;
    background: rgba(255, 255, 255, 0.04);
  }

  .news input {
    flex: 1;
    border: none;
    background: transparent;
    padding: 0.6rem 0.85rem;
    color: #fff;
    font-size: 0.85rem;
    outline: none;
    min-width: 0;
  }

  .news input::placeholder {
    color: rgba(255, 255, 255, 0.3);
  }

  .news button {
    background: var(--lex-gold, #b08d57);
    border: none;
    color: #fff;
    font-weight: 700;
    font-size: 0.8rem;
    padding: 0 1rem;
    cursor: pointer;
    transition: background 0.2s;
  }

  .news button:hover {
    background: #c49f6a;
  }

  .bottom {
    text-align: center;
  }

  .bottom p {
    font-size: 0.8rem;
    color: rgba(255, 255, 255, 0.28);
  }

  @media (max-width: 1024px) {
    .top {
      grid-template-columns: 1fr 1fr;
    }

    .brand {
      grid-column: 1 / -1;
    }
  }

  @media (max-width: 560px) {
    .top {
      grid-template-columns: 1fr;
    }
  }
</style>
