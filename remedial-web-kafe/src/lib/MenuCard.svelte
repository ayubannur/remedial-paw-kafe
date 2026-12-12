<script lang="ts">
  import type { Menu } from "#lib/api.ts";

  let { menu }: { menu: Menu } = $props();
  const tersedia = $derived(menu.stok > 0);
</script>

<article class="kartu-menu" class:tersedia class:habis={!tersedia}>
  <div class="atas">
    <span class="kategori">{menu.kategori}</span>
    <span class="badge">
      <span class="indikator"></span>
      {tersedia ? `Stok ${menu.stok}` : "Habis"}
    </span>
  </div>
  <h3>{menu.nama}</h3>
  <div class="bawah">
    <p class="harga">Rp {menu.harga.toLocaleString("id-ID")}</p>
    <span class="ket">{tersedia ? "Tersedia" : "Kosong"}</span>
  </div>
</article>

<style>
  .kartu-menu {
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 14px;
    padding: 1.1rem 1.15rem 1rem;
    display: flex;
    flex-direction: column;
    gap: 0.6rem;
    transition: transform 0.18s ease, box-shadow 0.18s ease;
  }
  .kartu-menu:hover {
    transform: translateY(-2px);
    box-shadow: 0 10px 24px -14px rgba(40, 28, 16, 0.35);
  }
  .atas {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .kategori {
    font-size: 0.68rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--muted);
    font-weight: 600;
  }
  .badge {
    display: inline-flex;
    align-items: center;
    gap: 0.35rem;
    font-size: 0.72rem;
    font-weight: 600;
    padding: 0.22rem 0.6rem;
    border-radius: 999px;
  }
  .indikator {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: currentColor;
  }
  h3 {
    font-family: var(--font-serif);
    font-size: 1.12rem;
    margin: 0;
    color: var(--ink);
  }
  .bawah {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    border-top: 1px solid var(--line);
    padding-top: 0.65rem;
    margin-top: 0.2rem;
  }
  .harga {
    margin: 0;
    font-weight: 700;
    color: var(--ink);
  }
  .ket {
    font-size: 0.75rem;
    color: var(--muted);
  }

  /* Class kondisional: stok > 0 */
  .tersedia .badge {
    background: #e7f6ec;
    color: #1f8a4c;
  }

  /* Class kondisional: stok 0 */
  .habis {
    background: #faf8f5;
  }
  .habis .badge {
    background: #fdeaea;
    color: #c23b3b;
  }
  .habis h3,
  .habis .harga {
    color: #8d857c;
  }
  .habis .harga {
    font-weight: 500;
  }
</style>
