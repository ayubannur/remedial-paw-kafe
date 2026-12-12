<script lang="ts">
  import type { Snippet } from "svelte";
  import { goto } from "$app/navigation";
  import { sesi, logout } from "#lib/auth.svelte.ts";

  let { children }: { children: Snippet } = $props();

  $effect(() => {
    if (!sesi.token) {
      goto("/login");
    }
  });
</script>

{#if sesi.token}
  <div class="admin-bar">
    <div class="admin-info">
      <span class="admin-title">Dashboard Admin</span>
      <span class="user-pill">{sesi.user?.email ?? "Admin"}</span>
    </div>
    <button class="btn-logout" onclick={logout}>Keluar</button>
  </div>
  {@render children()}
{:else}
  <p class="redirect-msg">Mengalihkan ke halaman login...</p>
{/if}

<style>
  .admin-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 14px;
    padding: 0.8rem 1.1rem;
    margin-bottom: 1.2rem;
  }
  .admin-info {
    display: flex;
    align-items: center;
    gap: 0.75rem;
  }
  .admin-title {
    font-family: var(--font-serif);
    font-weight: 700;
    font-size: 1.05rem;
  }
  .user-pill {
    font-size: 0.75rem;
    background: #f1ede6;
    color: #5c544c;
    padding: 0.25rem 0.7rem;
    border-radius: 999px;
  }
  .btn-logout {
    background: transparent;
    border: 1px solid #d8d0c4;
    border-radius: 999px;
    padding: 0.38rem 1rem;
    font-size: 0.8rem;
    font-weight: 600;
  }
  .btn-logout:hover {
    background: #fdeaea;
    border-color: #f2c4c4;
    color: #c23b3b;
  }
  .redirect-msg {
    text-align: center;
    color: var(--muted);
    margin-top: 4rem;
  }
</style>
