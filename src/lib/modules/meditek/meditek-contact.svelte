<script lang="ts">
  import { reveal } from './reveal.js';
</script>

<section id="contact" class="contact">
  <div class="split">
    <div class="map-side reveal-left" use:reveal={0}>
      <iframe
        title="Map"
        src="https://www.openstreetmap.org/export/embed.html?bbox=-3.715%2C40.415%2C-3.685%2C40.435&amp;layer=mapnik"
        loading="lazy"
      ></iframe>
      <div class="pin" aria-hidden="true"></div>
      <div class="info-card">
        <p class="info-title">Visit Meditek</p>
        <p class="line">Calle Salud 120, Madrid</p>
        <p class="line"><a href="tel:+34900123456">+34 900 123 456</a></p>
        <p class="line"><a href="mailto:hello@meditek.lab">hello@meditek.lab</a></p>
      </div>
    </div>

    <div class="form-side reveal-right" use:reveal={100}>
      <h2>Feel free to write us</h2>
      <p class="sub">We reply within one business day. For urgent clinical matters, call our hotline.</p>
      <form
        class="form"
        onsubmit={(e) => {
          e.preventDefault();
        }}
      >
        <label class="field">
          <span>Name</span>
          <input type="text" name="name" placeholder="Your name" required autocomplete="name" />
        </label>
        <label class="field">
          <span>Email</span>
          <input type="email" name="email" placeholder="you@clinic.com" required autocomplete="email" />
        </label>
        <label class="field">
          <span>Message</span>
          <textarea name="message" rows="4" placeholder="How can we help?" required></textarea>
        </label>
        <button type="submit" class="submit">Send Message</button>
      </form>
    </div>
  </div>
</section>

<style>
  .contact {
    background: #e2e8f0;
  }

  .split {
    display: grid;
    grid-template-columns: 1fr 1fr;
    min-height: 520px;
  }

  .map-side {
    position: relative;
    min-height: 420px;
    background: #cbd5e1;
  }

  .map-side iframe {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    border: 0;
    filter: saturate(0.85) contrast(0.95);
  }

  .pin {
    position: absolute;
    top: 42%;
    left: 52%;
    width: 28px;
    height: 28px;
    background: var(--meditek-emerald, #10b981);
    border-radius: 50% 50% 50% 0;
    transform: rotate(-45deg);
    box-shadow: 0 4px 12px rgba(16, 185, 129, 0.5);
    z-index: 2;
    pointer-events: none;
  }

  .pin::after {
    content: '';
    position: absolute;
    top: 6px;
    left: 6px;
    width: 16px;
    height: 16px;
    background: #fff;
    border-radius: 50%;
  }

  .info-card {
    position: absolute;
    left: 1.5rem;
    bottom: 1.5rem;
    right: 1.5rem;
    max-width: 280px;
    background: var(--meditek-emerald, #10b981);
    color: #fff;
    padding: 1.25rem 1.35rem;
    border-radius: 10px;
    box-shadow: 0 12px 40px rgba(16, 185, 129, 0.35);
    z-index: 3;
  }

  .info-title {
    font-weight: 800;
    font-size: 1rem;
    margin-bottom: 0.65rem;
  }

  .line {
    font-size: 0.88rem;
    line-height: 1.55;
    opacity: 0.95;
  }

  .line a {
    color: inherit;
    text-decoration: underline;
    text-underline-offset: 2px;
  }

  .form-side {
    background: var(--meditek-navy, #0a1628);
    color: #fff;
    padding: 3rem 2.5rem;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  .form-side h2 {
    font-size: clamp(1.5rem, 2.5vw, 1.85rem);
    font-weight: 800;
    letter-spacing: -0.03em;
    margin-bottom: 0.5rem;
  }

  .sub {
    font-size: 0.9rem;
    color: rgba(255, 255, 255, 0.55);
    margin-bottom: 1.75rem;
    line-height: 1.55;
    max-width: 28rem;
  }

  .form {
    display: flex;
    flex-direction: column;
    gap: 1.1rem;
    max-width: 400px;
  }

  .field {
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
    font-size: 0.8rem;
    font-weight: 600;
    color: rgba(255, 255, 255, 0.55);
  }

  .field input,
  .field textarea {
    width: 100%;
    border: 1px solid rgba(255, 255, 255, 0.14);
    border-radius: 8px;
    padding: 0.65rem 0.85rem;
    font-size: 0.95rem;
    background: rgba(255, 255, 255, 0.06);
    color: #fff;
    font-family: inherit;
    transition:
      border-color 0.2s,
      background 0.2s;
  }

  .field input::placeholder,
  .field textarea::placeholder {
    color: rgba(255, 255, 255, 0.28);
  }

  .field input:focus,
  .field textarea:focus {
    outline: none;
    border-color: rgba(16, 185, 129, 0.55);
    background: rgba(255, 255, 255, 0.08);
  }

  .field textarea {
    resize: vertical;
    min-height: 120px;
  }

  .submit {
    align-self: flex-start;
    margin-top: 0.25rem;
    background: var(--meditek-emerald, #10b981);
    color: #fff;
    border: none;
    border-radius: 6px;
    padding: 0.75rem 1.75rem;
    font-weight: 700;
    font-size: 0.92rem;
    cursor: pointer;
    transition:
      background 0.2s,
      transform 0.2s;
    box-shadow: 0 4px 18px rgba(16, 185, 129, 0.35);
  }

  .submit:hover {
    background: #059669;
    transform: translateY(-1px);
  }

  @media (max-width: 900px) {
    .split {
      grid-template-columns: 1fr;
    }

    .map-side {
      min-height: 360px;
    }

    .form-side {
      padding: 2.5rem 1.5rem;
    }
  }
</style>
