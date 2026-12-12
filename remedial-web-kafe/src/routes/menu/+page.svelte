<script lang="ts">
  import MenuCard from "#lib/MenuCard.svelte";

  let { data } = $props();

  let kataKunci = $state("");
  let kategoriDipilih = $state("Semua");

  const menuTersaring = $derived(
    data.menu.filter((item) => {
      const cocokNama = item.nama
        .toLowerCase()
        .includes(kataKunci.trim().toLowerCase());
      const cocokKategori =
        kategoriDipilih === "Semua" || item.kategori === kategoriDipilih;
      return cocokNama && cocokKategori;
    })
  );
</script>

<div class="page-head">
  <div>
    <h1>Katalog Menu</h1>
    <p class="subtitle">Pilihan sajian kafe yang diperbarui langsung dari dapur.</p>
  </div>
  <span class="status-pill" class:online={data.dariApi} class:offline={!data.dariApi}>
    {data.dariApi ? "Terhubung ke API" : "Mode Offline (Data Cadangan)"}
  </span>
</div>

<div class="filter-bar">
  <input
    type="text"
    bind:value={kataKunci}
    placeholder="Cari nama menu..."
  />
  <select bind:value={kategoriDipilih}>
    <option value="Semua">Semua Kategori</option>
    <option value="Kopi">Kopi</option>
    <option value="Non-Kopi">Non-Kopi</option>
    <option value="Makanan">Makanan</option>
  </select>
</div>

<p class="meta">Menampilkan <strong>{menuTersaring.length}</strong> menu</p>

{#if menuTersaring.length === 0}
  <div class="empty-state">
    <p>Tidak ada menu yang cocok dengan pencarianmu.</p>
  </div>
{:else}
  <div class="grid-menu">
    {#each menuTersaring as menu (menu.id)}
      <MenuCard {menu} />
    {/each}
  </div>
{/if}

<style>
  .page-head {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    gap: 1rem;
    margin-bottom: 1.4rem;
  }
  h1 {
    font-size: 1.9rem;
  }
  .subtitle {
    margin: 0.3rem 0 0;
    color: var(--muted);
    font-size: 0.88rem;
  }
  .status-pill {
    font-size: 0.75rem;
    font-weight: 600;
    padding: 0.35rem 0.85rem;
    border-radius: 999px;
    white-space: nowrap;
  }
  .status-pill.online {
    background: #e7f6ec;
    color: #1f8a4c;
  }
  .status-pill.offline {
    background: #fff4d6;
    color: #9a6a00;
  }
  .filter-bar {
    display: grid;
    grid-template-columns: 1fr 220px;
    gap: 0.7rem;
    background: var(--surface);
    border: 1px solid var(--line);
    padding: 0.6rem;
    border-radius: 14px;
  }
  .meta {
    font-size: 0.82rem;
    color: var(--muted);
    margin: 1rem 0 0.9rem;
  }
  .grid-menu {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 1rem;
  }
  .empty-state {
    background: var(--surface);
    border: 1px dashed #d8d0c4;
    border-radius: 14px;
    padding: 2.5rem;
    text-align: center;
    color: var(--muted);
  }
</style>
