<script lang="ts">
  import "../app.css";
  import { onMount } from 'svelte';
  import Header from '$lib/components/Header.svelte';
  import Footer from '$lib/components/Footer.svelte';

  let { children } = $props();

  let isDark = $state(false);

  function toggleTheme() {
    isDark = !isDark;
    if (isDark) {
      document.documentElement.classList.add('dark');
      localStorage.setItem('theme', 'dark');
    } else {
      document.documentElement.classList.remove('dark');
      localStorage.setItem('theme', 'light');
    }
  }

  onMount(() => {
    isDark = localStorage.theme !== 'light';
    if (isDark) {
      document.documentElement.classList.add('dark');
    } else {
      document.documentElement.classList.remove('dark');
    }
  });
</script>

<svelte:head>
  <script>
    (function() {
      const theme = localStorage.getItem('theme');
      if (theme !== 'light') {
        document.documentElement.classList.add('dark');
      }
    })();
  </script>
</svelte:head>

<div class="bg-background-light dark:bg-background-dark text-text-light dark:text-text-dark font-sans antialiased transition-colors duration-300 min-h-screen w-full flex flex-col items-center">
  <a href="#main" class="skip-link fixed top-6 left-6 z-50 rounded-sm bg-background-light px-3 py-2 font-mono text-sm dark:bg-background-dark">Skip to content</a>

  <div class="fixed top-6 right-6 z-50">
    <button 
      aria-label="Toggle Dark Mode" 
      class="p-2 rounded-full hover:bg-black/5 dark:hover:bg-white/10 transition-colors text-subtext-light dark:text-subtext-dark cursor-pointer" 
      onclick={toggleTheme}
    >
      {#if isDark}
        <span class="material-icons text-xl">light_mode</span>
      {:else}
        <span class="material-icons text-xl">dark_mode</span>
      {/if}
    </button>
  </div>

  <div class="w-full max-w-2xl px-6 py-8 md:py-12">
    <Header />
    <main id="main" tabindex="-1">
      {@render children()}
    </main>
    <Footer />
  </div>
</div>
