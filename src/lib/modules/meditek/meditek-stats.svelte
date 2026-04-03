<script lang="ts">
  import { reveal } from './reveal.js';

  const stats = [
    { value: '120K+', label: 'Tests processed', icon: 'flask' },
    { value: '350+', label: 'Partner clinics', icon: 'building' },
    { value: '48h', label: 'Avg. turnaround', icon: 'timer' },
    { value: '99.2%', label: 'Quality score', icon: 'award' },
  ];
</script>

<section class="stats" aria-label="Laboratory statistics">
  <div class="container">
    <div class="grid">
      {#each stats as s, i}
        <div class="stat reveal-up" use:reveal={i * 80}>
          <div class="hex" aria-hidden="true">
            {#if s.icon === 'flask'}
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <path d="M9 3h6l1 4v12a2 2 0 01-2 2H10a2 2 0 01-2-2V7l1-4z" />
              </svg>
            {:else if s.icon === 'building'}
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <path d="M3 21h18M5 21V7l8-4v18M19 21V11M9 9v0M9 13v0M9 17v0" />
              </svg>
            {:else if s.icon === 'timer'}
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <circle cx="12" cy="12" r="10" />
                <path d="M12 6v6l4 2" stroke-linecap="round" />
              </svg>
            {:else}
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                <path d="M12 15l-2 5 2-1 2 1-2-5z" />
                <path d="M8 15h8M12 3v2M6 15l-2 4h16l-2-4" />
              </svg>
            {/if}
          </div>
          <p class="value">{s.value}</p>
          <p class="label">{s.label}</p>
        </div>
      {/each}
    </div>
  </div>
</section>

<style>
  .stats {
    padding: 3.25rem 0;
    background: linear-gradient(135deg, #059669 0%, #10b981 45%, #0d9488 100%);
    color: #fff;
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 1.5rem;
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 2rem;
    text-align: center;
  }

  .stat {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.65rem;
  }

  .hex {
    width: 52px;
    height: 52px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba(255, 255, 255, 0.18);
    color: #fff;
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
    margin-bottom: 0.25rem;
  }

  .hex :global(svg) {
    width: 24px;
    height: 24px;
  }

  .value {
    font-size: clamp(1.85rem, 3.5vw, 2.35rem);
    font-weight: 800;
    letter-spacing: -0.03em;
    line-height: 1;
  }

  .label {
    font-size: 0.85rem;
    font-weight: 500;
    opacity: 0.92;
    max-width: 12rem;
  }

  @media (max-width: 768px) {
    .grid {
      grid-template-columns: repeat(2, 1fr);
      gap: 2.5rem 1.5rem;
    }
  }

  @media (max-width: 380px) {
    .grid {
      grid-template-columns: 1fr;
    }
  }
</style>
