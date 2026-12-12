<script lang="ts">
  import { goto } from "$app/navigation";
  import { simpanSesi } from "#lib/auth.svelte.ts";

  const API_URL = import.meta.env.VITE_API_URL || "http://localhost:4000/api";

  let email = $state("");
  let password = $state("");
  let pesan = $state("");
  let mengirim = $state(false);

  async function kirim(event: SubmitEvent) {
    event.preventDefault();
    pesan = "";
    mengirim = true;

    try {
      const respons = await fetch(`${API_URL}/auth/login`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ email, password }),
      });
      const isi = await respons.json();

      if (!respons.ok || !isi.success) {
        pesan = isi.message ?? "Login gagal.";
        return;
      }

      simpanSesi(isi.data.token, { email });
      goto("/admin/menu");
    } catch {
      pesan = "Tidak dapat terhubung ke server API.";
    } finally {
      mengirim = false;
    }
  }
</script>

<div class="auth-wrap">
  <div class="auth-card">
    <div class="auth-head">
      <h1>Masuk Admin</h1>
      <p>Gunakan akun kasir atau pengelola untuk mengatur menu & stok.</p>
    </div>

    <form onsubmit={kirim} class="form-login">
      <label>
        Email
        <input type="email" bind:value={email} placeholder="admin@kafe.com" required />
      </label>
      <label>
        Password
        <input type="password" bind:value={password} placeholder="••••••••" required />
      </label>
      <button type="submit" class="btn-submit" disabled={mengirim}>
        {mengirim ? "Memproses..." : "Masuk ke Dashboard"}
      </button>
    </form>

    {#if pesan}
      <p class="galat">{pesan}</p>
    {/if}
  </div>
</div>

<style>
  .auth-wrap {
    display: flex;
    justify-content: center;
    padding-top: 3rem;
  }
  .auth-card {
    width: 100%;
    max-width: 400px;
    background: var(--surface);
    border: 1px solid var(--line);
    border-radius: 18px;
    padding: 2rem;
    box-shadow: 0 18px 40px -28px rgba(40, 28, 16, 0.4);
  }
  .auth-head h1 {
    font-size: 1.6rem;
  }
  .auth-head p {
    color: var(--muted);
    font-size: 0.84rem;
    margin: 0.35rem 0 1.4rem;
  }
  .form-login {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }
  .btn-submit {
    margin-top: 0.4rem;
    width: 100%;
  }
  .galat {
    margin: 1rem 0 0;
    background: #fdeaea;
    color: #c23b3b;
    padding: 0.65rem 0.85rem;
    border-radius: 10px;
    font-size: 0.84rem;
  }
</style>
