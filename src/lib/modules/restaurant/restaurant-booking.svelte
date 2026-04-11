<script lang="ts">
  import { reveal } from './reveal.ts';

  let name = $state('');
  let email = $state('');
  let date = $state('');
  let guests = $state('2');
  let message = $state('');
  let submitted = $state(false);

  function handleSubmit(e: Event) {
    e.preventDefault();
    submitted = true;
  }
</script>

<section id="booking" class="booking">
  <div class="booking-bg" aria-hidden="true"></div>
  <div class="booking-overlay" aria-hidden="true"></div>

  <div class="container">
    <div class="booking-grid">
      <div class="booking-copy" use:reveal>
        <p class="section-eyebrow">Make a Reservation</p>
        <h2 class="section-title">Book A Table</h2>
        <div class="ornament" aria-hidden="true">
          <span class="line"></span>
          <span class="diamond"></span>
          <span class="line"></span>
        </div>
        <p class="booking-sub">
          Join us for an unforgettable evening. We accept reservations up to 30 days in advance.
          For parties of 8 or more, please contact us directly.
        </p>
        <div class="booking-info">
          <div class="info-item">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 6v6h4.5m4.5 0a9 9 0 11-18 0 9 9 0 0118 0z"/>
            </svg>
            <div>
              <p class="info-label">Opening Hours</p>
              <p class="info-val">Tue–Sun: 12pm–10:30pm</p>
            </div>
          </div>
          <div class="info-item">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 6.75c0 8.284 6.716 15 15 15h2.25a2.25 2.25 0 002.25-2.25v-1.372c0-.516-.351-.966-.852-1.091l-4.423-1.106c-.44-.11-.902.055-1.173.417l-.97 1.293c-.282.376-.769.542-1.21.38a12.035 12.035 0 01-7.143-7.143c-.162-.441.004-.928.38-1.21l1.293-.97c.363-.271.527-.734.417-1.173L6.963 3.102a1.125 1.125 0 00-1.091-.852H4.5A2.25 2.25 0 002.25 4.5v2.25z"/>
            </svg>
            <div>
              <p class="info-label">Reservations</p>
              <p class="info-val">+1 (555) 123-4567</p>
            </div>
          </div>
          <div class="info-item">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 10.5a3 3 0 11-6 0 3 3 0 016 0z"/>
              <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 10.5c0 7.142-7.5 11.25-7.5 11.25S4.5 17.642 4.5 10.5a7.5 7.5 0 1115 0z"/>
            </svg>
            <div>
              <p class="info-label">Location</p>
              <p class="info-val">42 Via Dante, Centro Storico</p>
            </div>
          </div>
        </div>
      </div>

      <div class="booking-form-wrap" use:reveal={140}>
        {#if submitted}
          <div class="success-msg">
            <div class="success-icon" aria-hidden="true">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
              </svg>
            </div>
            <h3>Reservation Received!</h3>
            <p>We'll confirm your booking within 24 hours. Grazie!</p>
          </div>
        {:else}
          <form class="booking-form" onsubmit={handleSubmit} novalidate>
            <div class="form-row">
              <div class="field">
                <label for="booking-name">Full Name</label>
                <input
                  id="booking-name"
                  type="text"
                  placeholder="Sofia Rossi"
                  bind:value={name}
                  required
                />
              </div>
              <div class="field">
                <label for="booking-email">Email Address</label>
                <input
                  id="booking-email"
                  type="email"
                  placeholder="sofia@example.com"
                  bind:value={email}
                  required
                />
              </div>
            </div>
            <div class="form-row">
              <div class="field">
                <label for="booking-date">Preferred Date</label>
                <input
                  id="booking-date"
                  type="date"
                  bind:value={date}
                  required
                />
              </div>
              <div class="field">
                <label for="booking-guests">Number of Guests</label>
                <select id="booking-guests" bind:value={guests}>
                  {#each ['1','2','3','4','5','6','7'] as n}
                    <option value={n}>{n} {n === '1' ? 'guest' : 'guests'}</option>
                  {/each}
                </select>
              </div>
            </div>
            <div class="field">
              <label for="booking-message">Special Requests</label>
              <textarea
                id="booking-message"
                placeholder="Dietary requirements, celebrations, seating preferences…"
                rows="3"
                bind:value={message}
              ></textarea>
            </div>
            <button type="submit" class="submit-btn">Confirm Reservation</button>
          </form>
        {/if}
      </div>
    </div>
  </div>
</section>

<style>
  .booking {
    position: relative;
    padding: 6rem 0;
    overflow: hidden;
  }

  .booking-bg {
    position: absolute;
    inset: 0;
    background-image: url('https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=1920&q=70');
    background-size: cover;
    background-position: center;
  }

  .booking-overlay {
    position: absolute;
    inset: 0;
    background: rgba(10, 8, 5, 0.88);
  }

  .container {
    position: relative;
    z-index: 1;
    max-width: 1180px;
    margin: 0 auto;
    padding: 0 2rem;
  }

  .booking-grid {
    display: grid;
    grid-template-columns: 1fr 1.1fr;
    gap: 5rem;
    align-items: start;
  }

  .booking-copy {
    opacity: 0;
    transform: translateX(-24px);
    transition: opacity 0.8s ease, transform 0.8s ease;
  }

  :global(.booking-copy.in-view) { opacity: 1; transform: translateX(0); }

  .section-eyebrow {
    font-size: 0.72rem;
    font-weight: 500;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--rest-gold, #c9a96e);
    margin-bottom: 0.75rem;
  }

  .section-title {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: clamp(2rem, 4vw, 3rem);
    font-weight: 600;
    color: #fff;
    margin: 0 0 1.25rem;
  }

  .ornament {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    margin-bottom: 1.5rem;
  }

  .ornament .line { width: 40px; height: 1px; background: rgba(201, 169, 110, 0.4); }
  .ornament .diamond { width: 5px; height: 5px; background: var(--rest-gold, #c9a96e); transform: rotate(45deg); }

  .booking-sub {
    font-size: 0.9rem;
    color: rgba(245, 240, 232, 0.52);
    line-height: 1.8;
    font-weight: 300;
    margin-bottom: 2.5rem;
  }

  .booking-info {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
  }

  .info-item {
    display: flex;
    align-items: flex-start;
    gap: 0.85rem;
  }

  .info-item svg {
    width: 20px;
    height: 20px;
    color: var(--rest-gold, #c9a96e);
    flex-shrink: 0;
    margin-top: 2px;
  }

  .info-label {
    font-size: 0.68rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: rgba(245, 240, 232, 0.4);
    margin: 0 0 0.2rem;
  }

  .info-val {
    font-size: 0.9rem;
    color: rgba(245, 240, 232, 0.75);
    font-weight: 400;
    margin: 0;
  }

  .booking-form-wrap {
    opacity: 0;
    transform: translateX(24px);
    transition: opacity 0.85s ease, transform 0.85s ease;
  }

  :global(.booking-form-wrap.in-view) { opacity: 1; transform: translateX(0); }

  .booking-form {
    display: flex;
    flex-direction: column;
    gap: 1.1rem;
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(201, 169, 110, 0.12);
    padding: 2.5rem;
  }

  .form-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
  }

  .field {
    display: flex;
    flex-direction: column;
    gap: 0.4rem;
  }

  label {
    font-size: 0.68rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: rgba(245, 240, 232, 0.45);
  }

  input, select, textarea {
    background: rgba(255, 255, 255, 0.04);
    border: 1px solid rgba(201, 169, 110, 0.15);
    color: rgba(245, 240, 232, 0.85);
    padding: 0.75rem 1rem;
    font-size: 0.9rem;
    font-family: inherit;
    outline: none;
    transition: border-color 0.2s;
    width: 100%;
    box-sizing: border-box;
    appearance: none;
    -webkit-appearance: none;
  }

  input::placeholder, textarea::placeholder { color: rgba(245, 240, 232, 0.22); }

  input[type="date"] { color-scheme: dark; }

  input:focus, select:focus, textarea:focus {
    border-color: rgba(201, 169, 110, 0.5);
  }

  select {
    cursor: pointer;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 24 24' fill='none' stroke='%23c9a96e' stroke-width='2'%3E%3Cpath d='M6 9l6 6 6-6'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 1rem center;
    padding-right: 2.5rem;
  }

  select option {
    background: #141210;
    color: rgba(245, 240, 232, 0.85);
  }

  textarea { resize: vertical; min-height: 80px; }

  .submit-btn {
    background: var(--rest-gold, #c9a96e);
    color: #0e0c09;
    border: none;
    padding: 0.95rem 2rem;
    font-size: 0.82rem;
    font-weight: 700;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    cursor: pointer;
    transition: background 0.25s, transform 0.2s, box-shadow 0.25s;
    margin-top: 0.25rem;
    box-shadow: 0 4px 20px rgba(201, 169, 110, 0.2);
    font-family: inherit;
  }

  .submit-btn:hover {
    background: var(--rest-gold-light, #e8c87a);
    transform: translateY(-2px);
    box-shadow: 0 8px 28px rgba(201, 169, 110, 0.3);
  }

  .success-msg {
    text-align: center;
    padding: 3.5rem 2rem;
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(201, 169, 110, 0.2);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
  }

  .success-icon svg {
    width: 52px;
    height: 52px;
    color: var(--rest-gold, #c9a96e);
  }

  .success-msg h3 {
    font-family: 'Cormorant Garamond', 'Georgia', serif;
    font-size: 1.5rem;
    font-weight: 600;
    color: #fff;
    margin: 0;
  }

  .success-msg p {
    font-size: 0.9rem;
    color: rgba(245, 240, 232, 0.5);
    margin: 0;
  }

  @media (max-width: 900px) {
    .booking-grid {
      grid-template-columns: 1fr;
      gap: 3rem;
    }
  }

  @media (max-width: 540px) {
    .form-row { grid-template-columns: 1fr; }
    .booking-form { padding: 1.75rem; }
    .booking { padding: 4rem 0; }
  }
</style>
