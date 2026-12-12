<script lang="ts">
  import type { Snippet } from "svelte";
  import { sesi } from "#lib/auth.svelte.ts";
  import favicon from "#lib/assets/favicon.svg";
  import "@fontsource/playfair-display/600.css";
  import "@fontsource/playfair-display/700.css";
  import "@fontsource/plus-jakarta-sans/400.css";
  import "@fontsource/plus-jakarta-sans/500.css";
  import "@fontsource/plus-jakarta-sans/600.css";
  import "@fontsource/plus-jakarta-sans/700.css";
  import "../app.css";

  let { children }: { children: Snippet } = $props();
</script>

<svelte:head>
  <link rel="icon" href={favicon} />
</svelte:head>

<header class="navbar">
  <div class="nav-inner">
    <a href="/" class="brand">
      <span class="dot"></span>
      Kafe Kampus
    </a>
    <nav class="nav-links">
      <a href="/">Beranda</a>
      <a href="/menu">Katalog Menu</a>
      <a href="/admin/menu">Admin</a>
      {#if !sesi.token}
        <a href="/login" class="nav-cta">Masuk</a>
      {/if}
    </nav>
  </div>
</header>

<main class="container">
  {@render children()}
</main>

<style>
  .navbar {
    position: sticky;
    top: 0;
    z-index: 10;
    background: rgba(247, 245, 240, 0.92);
    backdrop-filter: blur(8px);
    border-bottom: 1px solid var(--line);
  }
  .nav-inner {
    max-width: 1040px;
    margin: 0 auto;
    padding: 0.9rem 1.5rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .brand {
    display: flex;
    align-items: center;
    gap: 0.55rem;
    font-family: var(--font-serif);
    font-weight: 700;
    font-size: 1.05rem;
  }
  .dot {
    width: 9px;
    height: 9px;
    border-radius: 50%;
    background: var(--accent);
  }
  .nav-links {
    display: flex;
    align-items: center;
    gap: 1.4rem;
    font-size: 0.86rem;
    color: #5c544c;
  }
  .nav-links a:hover {
    color: var(--ink);
  }
  .nav-cta {
    background: var(--ink);
    color: #fff !important;
    padding: 0.42rem 1rem;
    border-radius: 999px;
    font-weight: 600;
  }
  .container {
    max-width: 1040px;
    margin: 0 auto;
    padding: 2.2rem 1.5rem 4rem;
  }
</style>
