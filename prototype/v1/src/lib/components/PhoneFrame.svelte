<script>
  let { title, children, class: className = "" } = $props();
</script>

<article class="phone-card {className}">
  <div class="phone-label">{title}</div>
  <div class="phone-screen">{@render children?.()}</div>
</article>
