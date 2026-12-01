<script>
  import Toggle from "./Toggle.svelte";
  let {
    title,
    detail = "",
    metric = "",
    action = "",
    on = true,
    disabled = false,
  } = $props();
</script>

<div class="setting-row {disabled ? 'muted' : ''}">
  <div class="setting-copy">
    <strong>{title}</strong><span>{detail}</span>{#if metric}<small
        >{metric}</small
      >{/if}
  </div>
  <div class="setting-actions">
    <Toggle {on} {disabled} />{#if action}<span class="edit-pill">{action}</span
      >{/if}
  </div>
</div>
