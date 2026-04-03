<script lang="ts">
  import { reveal } from './reveal.js';

  const links = {
    Company: ['About Us', 'Work Process', 'Case Studies', 'Blog'],
    Services: ['Lead Generation', 'Pipeline Automation', 'Sales Intelligence', 'CRM Integration'],
    Legal: ['Privacy Policy', 'Terms of Use', 'Security'],
  };

  const socials = [
    {
      name: 'X (Twitter)',
      href: '#',
      icon: `<svg viewBox="0 0 24 24" fill="currentColor"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-4.714-6.231-5.401 6.231H2.746l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>`,
    },
    {
      name: 'LinkedIn',
      href: '#',
      icon: `<svg viewBox="0 0 24 24" fill="currentColor"><path d="M16 8a6 6 0 016 6v7h-4v-7a2 2 0 00-2-2 2 2 0 00-2 2v7h-4v-7a6 6 0 016-6zM2 9h4v12H2z"/><circle cx="4" cy="4" r="2"/></svg>`,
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
    <div class="footer-top">
      <div class="footer-brand">
        <a href="/velox" class="logo">Velox<span>.</span></a>
        <p class="tagline">VELOX-powered sales systems<br />that close deals at scale.</p>
        <div class="socials">
          {#each socials as s}
            <a href={s.href} aria-label={s.name} class="social-link">
              {@html s.icon}
            </a>
          {/each}
        </div>
      </div>

      {#each Object.entries(links) as [group, items]}
        <div class="footer-col">
          <h4>{group}</h4>
          <ul>
            {#each items as item}
              <li><a href="#">{item}</a></li>
            {/each}
          </ul>
        </div>
      {/each}

      <div class="footer-col newsletter">
        <h4>Stay Updated</h4>
        <p>Get weekly insights on VELOX sales strategy.</p>
        <form class="newsletter-form" onsubmit={(e) => e.preventDefault()}>
          <input type="email" placeholder="your@email.com" required />
          <button type="submit">→</button>
        </form>
      </div>
    </div>

    <div class="footer-bottom">
      <p>© 2025 Velox. All rights reserved.</p>
      <p class="built">Built by Ivan — Portfolio Project</p>
    </div>
  </div>
</footer>

<style>
  .footer {
    background: #040404;
    border-top: 1px solid rgba(255,255,255,0.06);
    padding: 5rem 0 2rem;
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 2rem;
  }

  .footer-top {
    display: grid;
    grid-template-columns: 1.5fr 1fr 1fr 1fr 1.4fr;
    gap: 3rem;
    padding-bottom: 3rem;
    border-bottom: 1px solid rgba(255,255,255,0.06);
    margin-bottom: 2rem;
  }

  .logo {
    font-size: 1.5rem;
    font-weight: 800;
    color: #fff;
    text-decoration: none;
    letter-spacing: -0.03em;
    display: inline-block;
    margin-bottom: 1rem;
  }

  .logo span { color: #6366f1; }

  .tagline {
    font-size: 0.85rem;
    color: rgba(255,255,255,0.3);
    line-height: 1.6;
    margin-bottom: 1.5rem;
  }

  .socials {
    display: flex;
    gap: 0.75rem;
  }

  .social-link {
    width: 36px;
    height: 36px;
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    color: rgba(255,255,255,0.4);
    transition: all 0.2s;
    text-decoration: none;
  }

  :global(.social-link svg) {
    width: 16px;
    height: 16px;
  }

  .social-link:hover {
    border-color: #6366f1;
    color: #6366f1;
    transform: translateY(-2px);
  }

  .footer-col h4 {
    font-size: 0.8rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: rgba(255,255,255,0.5);
    margin-bottom: 1.25rem;
  }

  .footer-col ul {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .footer-col ul a {
    font-size: 0.88rem;
    color: rgba(255,255,255,0.35);
    text-decoration: none;
    transition: color 0.2s;
  }

  .footer-col ul a:hover {
    color: rgba(255,255,255,0.75);
  }

  .newsletter p {
    font-size: 0.85rem;
    color: rgba(255,255,255,0.3);
    line-height: 1.6;
    margin-bottom: 1rem;
  }

  .newsletter-form {
    display: flex;
    gap: 0;
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 100px;
    overflow: hidden;
    background: rgba(255,255,255,0.04);
  }

  .newsletter-form input {
    flex: 1;
    background: none;
    border: none;
    padding: 0.65rem 1.1rem;
    color: #fff;
    font-size: 0.85rem;
    outline: none;
  }

  .newsletter-form input::placeholder {
    color: rgba(255,255,255,0.25);
  }

  .newsletter-form button {
    background: #6366f1;
    border: none;
    color: #fff;
    padding: 0.65rem 1.1rem;
    cursor: pointer;
    font-size: 1rem;
    transition: background 0.2s;
  }

  .newsletter-form button:hover {
    background: #818cf8;
  }

  .footer-bottom {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 1rem;
  }

  .footer-bottom p {
    font-size: 0.8rem;
    color: rgba(255,255,255,0.2);
  }

  .built {
    font-style: italic;
  }

  @media (max-width: 1024px) {
    .footer-top { grid-template-columns: 1fr 1fr 1fr; }
    .footer-brand { grid-column: 1 / -1; }
  }

  @media (max-width: 640px) {
    .footer-top { grid-template-columns: 1fr 1fr; gap: 2rem; }
    .newsletter { grid-column: 1 / -1; }
  }

  @media (max-width: 420px) {
    .footer-top { grid-template-columns: 1fr; }
  }
</style>
