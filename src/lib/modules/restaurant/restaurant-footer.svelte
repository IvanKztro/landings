<script lang="ts">
  const year = new Date().getFullYear();
</script>

<footer class="footer">
  <div class="container">
    <div class="footer-top">
      <div class="footer-brand">
        <a href="/restaurant" class="footer-logo">
          <span class="logo-script">Italianó</span>
        </a>
        <p class="footer-tagline">Authentic Italian cuisine,<br />crafted with passion since 1987.</p>
        <div class="social-links">
          <a href="#social" aria-label="Instagram" class="social-btn">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
              <rect x="2" y="2" width="20" height="20" rx="5" ry="5"/>
              <circle cx="12" cy="12" r="4"/>
              <circle cx="17.5" cy="6.5" r="0.5" fill="currentColor"/>
            </svg>
          </a>
          <a href="#social" aria-label="Facebook" class="social-btn">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
              <path d="M18 2h-3a5 5 0 00-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 011-1h3z"/>
            </svg>
          </a>
          <a href="#social" aria-label="TripAdvisor" class="social-btn">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" d="M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.519 4.674a1 1 0 00.95.69h4.915c.969 0 1.371 1.24.588 1.81l-3.976 2.888a1 1 0 00-.363 1.118l1.518 4.674c.3.922-.755 1.688-1.538 1.118l-3.976-2.888a1 1 0 00-1.176 0l-3.976 2.888c-.783.57-1.838-.197-1.538-1.118l1.518-4.674a1 1 0 00-.363-1.118l-3.976-2.888c-.784-.57-.38-1.81.588-1.81h4.914a1 1 0 00.951-.69l1.519-4.674z"/>
            </svg>
          </a>
        </div>
      </div>

      <div class="footer-nav-group">
        <h4 class="footer-nav-title">Navigate</h4>
        <nav class="footer-nav">
          <a href="#hero">Home</a>
          <a href="#story">Our Story</a>
          <a href="#menu">Menu</a>
          <a href="#wine">Wine List</a>
          <a href="#blog">Journal</a>
          <a href="#booking">Reservations</a>
        </nav>
      </div>

      <div class="footer-nav-group">
        <h4 class="footer-nav-title">Visit Us</h4>
        <div class="footer-contact">
          <p>42 Via Dante, Centro Storico<br />Florence, Italy 50122</p>
          <p><a href="tel:+15551234567">+1 (555) 123-4567</a></p>
          <p><a href="mailto:reservations@italiano.com">reservations@italiano.com</a></p>
          <p class="hours">Tue–Sun: 12pm – 10:30pm<br />Monday: Closed</p>
        </div>
      </div>
    </div>

    <div class="footer-bottom">
      <div class="footer-dots" aria-hidden="true">
        <span class="f-diamond"></span>
        <span class="f-line"></span>
        <span class="f-diamond"></span>
      </div>
      <p class="copyright">&copy; {year} Italianó Ristorante. All rights reserved.</p>
    </div>
  </div>
</footer>

<style>
  .footer {
    background: var(--rest-bg, #0e0c09);
    border-top: 1px solid rgba(201, 169, 110, 0.1);
    padding: 4rem 0 2rem;
  }

  .container {
    max-width: 1180px;
    margin: 0 auto;
    padding: 0 2rem;
  }

  .footer-top {
    display: grid;
    grid-template-columns: 1.4fr 1fr 1.2fr;
    gap: 4rem;
    padding-bottom: 3rem;
    border-bottom: 1px solid rgba(201, 169, 110, 0.08);
    margin-bottom: 2rem;
  }

  .footer-brand {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .footer-logo { text-decoration: none; }

  .logo-script {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: 2rem;
    font-weight: 600;
    font-style: italic;
    color: #fff;
  }

  .footer-tagline {
    font-size: 0.85rem;
    color: rgba(245, 240, 232, 0.4);
    line-height: 1.7;
    font-weight: 300;
  }

  .social-links {
    display: flex;
    gap: 0.65rem;
    margin-top: 0.25rem;
  }

  .social-btn {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 36px;
    height: 36px;
    border: 1px solid rgba(201, 169, 110, 0.2);
    color: rgba(245, 240, 232, 0.45);
    text-decoration: none;
    transition: border-color 0.2s, color 0.2s, background 0.2s;
  }

  .social-btn svg { width: 15px; height: 15px; }

  .social-btn:hover {
    border-color: var(--rest-gold, #c9a96e);
    color: var(--rest-gold, #c9a96e);
    background: rgba(201, 169, 110, 0.06);
  }

  .footer-nav-title {
    font-size: 0.68rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--rest-gold, #c9a96e);
    margin: 0 0 1.25rem;
  }

  .footer-nav {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .footer-nav a {
    font-size: 0.88rem;
    color: rgba(245, 240, 232, 0.5);
    text-decoration: none;
    transition: color 0.2s;
    font-weight: 300;
  }

  .footer-nav a:hover { color: rgba(245, 240, 232, 0.9); }

  .footer-contact {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .footer-contact p {
    font-size: 0.85rem;
    color: rgba(245, 240, 232, 0.5);
    line-height: 1.55;
    font-weight: 300;
    margin: 0;
  }

  .footer-contact a {
    color: rgba(245, 240, 232, 0.5);
    text-decoration: none;
    transition: color 0.2s;
  }

  .footer-contact a:hover { color: var(--rest-gold, #c9a96e); }

  .hours { font-size: 0.8rem !important; }

  .footer-bottom {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1.25rem;
  }

  .footer-dots {
    display: flex;
    align-items: center;
    gap: 0.6rem;
  }

  .f-diamond {
    width: 5px;
    height: 5px;
    background: var(--rest-gold, #c9a96e);
    transform: rotate(45deg);
    opacity: 0.5;
  }

  .f-line {
    width: 50px;
    height: 1px;
    background: rgba(201, 169, 110, 0.2);
  }

  .copyright {
    font-size: 0.75rem;
    color: rgba(245, 240, 232, 0.25);
    letter-spacing: 0.05em;
    text-align: center;
  }

  @media (max-width: 860px) {
    .footer-top {
      grid-template-columns: 1fr 1fr;
      gap: 2.5rem;
    }

    .footer-brand { grid-column: 1 / -1; }
  }

  @media (max-width: 540px) {
    .footer-top {
      grid-template-columns: 1fr;
      gap: 2rem;
    }
  }
</style>
