<script>
  let { on = true, disabled = false } = $props();
</script>

<span
  class="toggle {on ? 'on' : ''} {disabled ? 'disabled' : ''}"
  aria-hidden="true"><i></i></span
>
