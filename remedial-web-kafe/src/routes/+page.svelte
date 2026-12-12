<section class="hero">
  <span class="eyebrow">Specialty Coffee & Kitchen</span>
  <h1>Sajian Harian & Manajemen Stok Kafe</h1>
  <p class="lead">
    Jelajahi kurasi kopi, minuman non-kopi, dan camilan segar kami secara real-time,
    atau kelola ketersediaan stok langsung melalui panel admin.
  </p>
  <div class="hero-actions">
    <a href="/menu" class="btn-primary">Lihat Katalog Menu</a>
    <a href="/admin/menu" class="btn-secondary">Panel Admin</a>
  </div>
</section>

<style>
  .hero {
    margin-top: 3rem;
    padding: 3.5rem 3rem;
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 22px;
    background-image: radial-gradient(
      circle at 92% 12%,
      rgba(122, 74, 43, 0.1),
      transparent 42%
    );
  }
  .eyebrow {
    display: inline-block;
    font-size: 0.72rem;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    color: var(--accent);
    font-weight: 700;
    margin-bottom: 1rem;
  }
  h1 {
    font-size: 2.6rem;
    line-height: 1.15;
    max-width: 620px;
  }
  .lead {
    max-width: 560px;
    color: #5c544c;
    line-height: 1.7;
    margin: 1.1rem 0 2rem;
  }
  .hero-actions {
    display: flex;
    gap: 0.8rem;
  }
</style>
