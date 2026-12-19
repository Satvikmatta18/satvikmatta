<script lang="ts">
  import { page } from "$app/stores";

  const links = [
    { name: "writing", href: "/writing" },
    { name: "photos", href: "/photos" },
  ];
</script>

<header
  class="layout-md flex justify-between items-start"
  data-sveltekit-noscroll
  data-sveltekit-preload-code="eager"
>
  <h1 class="font-medium text-black text-2xl mb-10">
    <a href="/">Satvik Matta</a>
  </h1>
  <nav aria-label="Main navigation">
    {#each links as link (link)}
      <a
        href={link.href}
        aria-current={$page.url.pathname === link.href ? "page" : undefined}
        class="hover:text-black transition-colors"
        class:text-black={$page.url.pathname === link.href}
      >
        {link.name}
      </a>
    {/each}
  </nav>
</header>

<style lang="postcss">
  nav {
    @apply flex items-start text-neutral-500 justify-end space-x-6 text-sm py-1.5;
  }

  @media (max-width: 420px) {
    nav {
      @apply flex-col items-end space-x-0;
    }
  }
</style>
