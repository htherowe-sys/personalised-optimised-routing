<script>
  let { children, tone = "outline", compact = false } = $props();
</script>

<div class="screen-button {tone} {compact ? 'compact' : ''}">
  {@render children?.()}
</div>
