<script lang="ts">
  import { reveal } from './reveal.js';

  const quick = ['Home', 'About Us', 'Case Studies', 'Blog', 'Contact'];
  const services = ['Clinical chemistry', 'Molecular testing', 'Pathology', 'Research panels'];

  const socials = [
    {
      name: 'LinkedIn',
      href: '#',
      icon: `<svg viewBox="0 0 24 24" fill="currentColor"><path d="M16 8a6 6 0 016 6v7h-4v-7a2 2 0 00-2-2 2 2 0 00-2 2v7h-4v-7a6 6 0 016-6zM2 9h4v12H2z"/><circle cx="4" cy="4" r="2"/></svg>`,
    },
    {
      name: 'X',
      href: '#',
      icon: `<svg viewBox="0 0 24 24" fill="currentColor"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-4.714-6.231-5.401 6.231H2.746l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>`,
    },
    {
      name: 'Instagram',
      href: '#',
      icon: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="2" width="20" height="20" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none"/></svg>`,
    },
  ];
</script>

<footer class="footer reveal-fade" use:reveal={0}>
  <div class="container">
    <div class="top">
      <div class="brand">
        <a href="/meditek" class="logo">Meditek</a>
        <p class="about">
          Accredited laboratory services and research partnerships — precision you can cite in every
          decision.
        </p>
        <div class="socials">
          {#each socials as s}
            <a href={s.href} class="soc" aria-label={s.name}>
              {@html s.icon}
            </a>
          {/each}
        </div>
        <form class="news" onsubmit={(e) => e.preventDefault()}>
          <input type="email" placeholder="Newsletter email" required autocomplete="email" />
          <button type="submit">Join</button>
        </form>
      </div>

      <div class="col">
        <h4>Quick Links</h4>
        <ul>
          {#each quick as item}
            <li><a href="#">{item}</a></li>
          {/each}
        </ul>
      </div>

      <div class="col">
        <h4>Our Services</h4>
        <ul>
          {#each services as item}
            <li><a href="#features">{item}</a></li>
          {/each}
        </ul>
      </div>

      <div class="col contact">
        <h4>Contact Info</h4>
        <p>Calle Salud 120, Madrid</p>
        <p><a href="tel:+34900123456">+34 900 123 456</a></p>
        <p><a href="mailto:hello@meditek.lab">hello@meditek.lab</a></p>
      </div>
    </div>

    <div class="bottom">
      <p>© 2026 Meditek. All rights reserved.</p>
    </div>
  </div>
</footer>

<style>
  .footer {
    background: #060d18;
    color: rgba(255, 255, 255, 0.85);
    padding: 4rem 0 2rem;
    border-top: 1px solid rgba(255, 255, 255, 0.06);
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .top {
    display: grid;
    grid-template-columns: 1.4fr 1fr 1fr 1fr;
    gap: 2.5rem;
    padding-bottom: 2.5rem;
    border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    margin-bottom: 1.75rem;
  }

  .logo {
    font-size: 1.5rem;
    font-weight: 800;
    color: #fff;
    text-decoration: none;
    letter-spacing: -0.03em;
    display: inline-block;
    margin-bottom: 0.85rem;
  }

  .about {
    font-size: 0.88rem;
    line-height: 1.65;
    color: rgba(255, 255, 255, 0.45);
    margin-bottom: 1.25rem;
    max-width: 22rem;
  }

  .socials {
    display: flex;
    gap: 0.6rem;
    margin-bottom: 1.35rem;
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
    color: var(--meditek-emerald-light, #34d399);
    border-color: rgba(16, 185, 129, 0.45);
    background: rgba(16, 185, 129, 0.08);
  }

  :global(.soc svg) {
    width: 16px;
    height: 16px;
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
  }

  .news input::placeholder {
    color: rgba(255, 255, 255, 0.3);
  }

  .news button {
    background: var(--meditek-emerald, #10b981);
    border: none;
    color: #fff;
    font-weight: 700;
    font-size: 0.8rem;
    padding: 0 1rem;
    cursor: pointer;
    transition: background 0.2s;
  }

  .news button:hover {
    background: #059669;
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

  .contact p {
    font-size: 0.88rem;
    line-height: 1.6;
    color: rgba(255, 255, 255, 0.5);
    margin-bottom: 0.35rem;
  }

  .contact a {
    color: rgba(255, 255, 255, 0.75);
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
