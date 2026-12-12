<script lang="ts">
  import { onMount } from "svelte";
  import {
    listMenu,
    createMenu,
    updateMenu,
    deleteMenu,
    ApiError,
    type Menu,
    type KategoriMenu,
  } from "#lib/api.ts";

  let daftarMenu = $state<Menu[]>([]);
  let memuat = $state(true);
  let mengirim = $state(false);
  let pesan = $state("");
  let galatField = $state<{ field: string; message: string }[]>([]);

  let editId = $state<number | null>(null);
  let nama = $state("");
  let kategori = $state<KategoriMenu>("Kopi");
  let harga = $state(15000);
  let stok = $state(10);

  async function muat() {
    memuat = true;
    try {
      daftarMenu = await listMenu();
    } catch (e) {
      pesan = e instanceof ApiError ? e.message : "Gagal memuat daftar menu.";
    } finally {
      memuat = false;
    }
  }

  onMount(muat);

  function resetForm() {
    editId = null;
    nama = "";
    kategori = "Kopi";
    harga = 15000;
    stok = 10;
    galatField = [];
  }

  function mulaiEdit(item: Menu) {
    editId = item.id;
    nama = item.nama;
    kategori = item.kategori;
    harga = item.harga;
    stok = item.stok;
    pesan = "";
    galatField = [];
  }

  async function simpan(event: SubmitEvent) {
    event.preventDefault();
    mengirim = true;
    pesan = "";
    galatField = [];

    const payload = {
      nama,
      kategori,
      harga: Number(harga),
      stok: Number(stok),
    };

    try {
      if (editId !== null) {
        await updateMenu(editId, payload);
        pesan = "Menu berhasil diperbarui.";
      } else {
        await createMenu(payload);
        pesan = "Menu baru berhasil ditambahkan.";
      }
      resetForm();
      await muat();
    } catch (e) {
      if (e instanceof ApiError) {
        pesan = e.message;
        galatField = e.errors;
      } else {
        pesan = "Terjadi kesalahan tak terduga.";
      }
    } finally {
      mengirim = false;
    }
  }

  async function hapus(id: number) {
    if (!confirm("Yakin ingin menghapus menu ini?")) return;
    pesan = "";
    try {
      await deleteMenu(id);
      if (editId === id) resetForm();
      pesan = "Menu berhasil dihapus.";
      await muat();
    } catch (e) {
      pesan = e instanceof ApiError ? e.message : "Gagal menghapus menu.";
    }
  }
</script>

<div class="admin-grid">
  <section class="panel form-panel">
    <h2>{editId !== null ? `Edit Menu #${editId}` : "Tambah Menu"}</h2>

    <form onsubmit={simpan} novalidate class="form-menu">
      <label>
        Nama Menu
        <input type="text" bind:value={nama} placeholder="Contoh: Es Kopi Susu" />
      </label>

      <label>
        Kategori
        <select bind:value={kategori}>
          <option value="Kopi">Kopi</option>
          <option value="Non-Kopi">Non-Kopi</option>
          <option value="Makanan">Makanan</option>
        </select>
      </label>

      <div class="row-2">
        <label>
          Harga (Rp)
          <input type="number" bind:value={harga} />
        </label>
        <label>
          Stok
          <input type="number" bind:value={stok} />
        </label>
      </div>

      <div class="aksi-form">
        <button type="submit" class="btn-primary" disabled={mengirim}>
          {#if mengirim}
            Menyimpan...
          {:else if editId !== null}
            Simpan Perubahan
          {:else}
            Tambah Menu
          {/if}
        </button>
        {#if editId !== null}
          <button type="button" class="btn-ghost" onclick={resetForm}>Batal</button>
        {/if}
      </div>
    </form>

    {#if pesan}
      <p class="pesan" class:is-error={galatField.length > 0}>{pesan}</p>
    {/if}

    {#if galatField.length > 0}
      <ul class="galat">
        {#each galatField as g (g.field + g.message)}
          <li><strong>{g.field}</strong>: {g.message}</li>
        {/each}
      </ul>
    {/if}
  </section>

  <section class="panel table-panel">
    <div class="panel-head">
      <h2>Daftar Menu</h2>
      <span class="count">{daftarMenu.length} item</span>
    </div>

    {#if memuat}
      <p class="muted">Memuat data menu...</p>
    {:else if daftarMenu.length === 0}
      <p class="muted">Belum ada menu di database.</p>
    {:else}
      <div class="table-wrap">
        <table class="tabel-menu">
          <thead>
            <tr>
              <th>Menu</th>
              <th>Harga</th>
              <th>Stok</th>
              <th class="right">Aksi</th>
            </tr>
          </thead>
          <tbody>
            {#each daftarMenu as item (item.id)}
              <tr class:editing={editId === item.id}>
                <td>
                  <div class="item-name">{item.nama}</div>
                  <div class="item-cat">{item.kategori}</div>
                </td>
                <td class="nowrap">Rp {item.harga.toLocaleString("id-ID")}</td>
                <td>
                  <span class="stok-tag" class:habis={item.stok === 0}>
                    {item.stok}
                  </span>
                </td>
                <td class="aksi-kolom">
                  <button class="btn-sm" onclick={() => mulaiEdit(item)}>Edit</button>
                  <button class="btn-sm danger" onclick={() => hapus(item.id)}>Hapus</button>
                </td>
              </tr>
            {/each}
          </tbody>
        </table>
      </div>
    {/if}
  </section>
</div>

<style>
  .admin-grid {
    display: grid;
    grid-template-columns: 320px 1fr;
    gap: 1.2rem;
    align-items: start;
  }
  .panel {
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 16px;
    padding: 1.3rem 1.3rem 1.4rem;
  }
  h2 {
    font-size: 1.25rem;
    margin-bottom: 1rem;
  }
  .form-menu {
    display: flex;
    flex-direction: column;
    gap: 0.9rem;
  }
  .row-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0.7rem;
  }
  .aksi-form {
    display: flex;
    gap: 0.6rem;
    margin-top: 0.3rem;
  }
  .aksi-form .btn-primary {
    flex: 1;
  }
  .pesan {
    margin: 1rem 0 0;
    background: #e7f6ec;
    color: #1f8a4c;
    padding: 0.65rem 0.85rem;
    border-radius: 10px;
    font-size: 0.84rem;
  }
  .pesan.is-error {
    background: #fdeaea;
    color: #c23b3b;
  }
  .galat {
    margin: 0.6rem 0 0;
    padding: 0.7rem 0.9rem 0.7rem 1.9rem;
    background: #fff7f7;
    border: 1px solid #f6d3d3;
    border-radius: 10px;
    color: #a83232;
    font-size: 0.82rem;
    line-height: 1.7;
  }
  .panel-head {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
  }
  .count {
    font-size: 0.75rem;
    background: #f1ede6;
    padding: 0.2rem 0.65rem;
    border-radius: 999px;
    color: #5c544c;
  }
  .muted {
    color: var(--muted);
    font-size: 0.88rem;
  }
  .table-wrap {
    overflow-x: auto;
  }
  .tabel-menu {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.86rem;
  }
  th {
    text-align: left;
    font-size: 0.68rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--muted);
    font-weight: 600;
    padding: 0.5rem 0.6rem;
    border-bottom: 1px solid var(--line);
  }
  td {
    padding: 0.7rem 0.6rem;
    border-bottom: 1px solid var(--line);
    vertical-align: middle;
  }
  tr.editing td {
    background: #fbf6ee;
  }
  .right,
  .aksi-kolom {
    text-align: right;
  }
  .item-name {
    font-weight: 600;
  }
  .item-cat {
    font-size: 0.74rem;
    color: var(--muted);
  }
  .nowrap {
    white-space: nowrap;
  }
  .stok-tag {
    display: inline-block;
    min-width: 2rem;
    text-align: center;
    font-weight: 600;
    font-size: 0.78rem;
    padding: 0.18rem 0.5rem;
    border-radius: 999px;
    background: #e7f6ec;
    color: #1f8a4c;
  }
  .stok-tag.habis {
    background: #fdeaea;
    color: #c23b3b;
  }
  .aksi-kolom {
    white-space: nowrap;
  }
  .btn-sm {
    background: #fff;
    border: 1px solid #ddd5ca;
    border-radius: 8px;
    padding: 0.3rem 0.75rem;
    font-size: 0.78rem;
    font-weight: 500;
    margin-left: 0.3rem;
  }
  .btn-sm:hover {
    background: #f6f2ec;
  }
  .btn-sm.danger:hover {
    background: #fdeaea;
    border-color: #f2c4c4;
    color: #c23b3b;
  }
  @media (max-width: 820px) {
    .admin-grid {
      grid-template-columns: 1fr;
    }
  }
</style>
