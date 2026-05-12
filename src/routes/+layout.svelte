<script>
  import "../app.css"
  import { afterNavigate } from "$app/navigation"
  import { onMount } from "svelte"

  let { children } = $props()

  onMount(() => {
    afterNavigate((nav) => {
      if (typeof gtag === "function") {
        gtag("event", "page_view", {
          page_path: nav.to?.url.pathname,
          page_location: window.location.href,
          page_title: document.title,
        })
      }
    })
  })
</script>

<div class="min-h-screen flex flex-col bg-base-100">
  <main class="flex-grow">
    {@render children()}
  </main>
</div>
