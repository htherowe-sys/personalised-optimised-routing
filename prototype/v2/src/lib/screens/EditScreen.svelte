<script>
  import StatusBar from "../components/StatusBar.svelte";
  import ScreenButton from "../components/ScreenButton.svelte";
  let {
    title,
    subtitle,
    metric,
    summary,
    entries = [],
    unfamiliar = false,
    slow = false,
    resetLabel = "Reset",
  } = $props();
</script>

<div class="screen edit-screen">
  <StatusBar />
  <ScreenButton compact>‹ Your Driving Style</ScreenButton>
  <h2>{title}</h2>
  <p class="screen-subtitle">{subtitle}</p>
  {#if summary}<div class="summary-card">
      <span>{summary}</span><strong>{metric}</strong>
    </div>{/if}
  {#if unfamiliar}
    <h3>What counts as familiar?</h3>
    <div class="threshold-card">
      <strong>A road becomes familiar after</strong><span
        >this many drives (unless always unfamiliar).</span
      >
      <div class="stepper"><b>−</b><strong>3</strong><b>+</b></div>
    </div>
    {#each [["Pembroke Road", "2", "Pembroke Road → Gym", "Maps 20 min · You 26 min"], ["Quarry Lane", "1", "Quarry Lane → Home", "1 counted drive"], ["Hollow Lane", "1", "Hollow Lane → Home", "Maps 15 min · You 19 min"]] as road}
      <div class="road-card">
        <h3>{road[0]}</h3>
        <p>{road[1]}　 drives counted</p>
        <div class="button-pair">
          <ScreenButton compact>Mark as familiar</ScreenButton><ScreenButton
            compact>Always unfamiliar</ScreenButton
          >
        </div>
        <strong class="used-title">Trips used for this road</strong>
        <div class="trip-card">
          <b>{road[2]}</b><span>{road[3]}</span><em>Delete</em>
        </div>
      </div>
    {/each}
  {:else if slow}
    {#each entries as item}<div class="road-card road-summary">
        <h3>{item[0]}</h3>
        <p>{item[1]}</p>
        <span>{item[2]}</span><em>Delete</em>
      </div>{/each}
  {:else}
    <div class="edit-cards">
      {#each entries as item}<div class="edit-card">
          <strong>{item[0]}</strong><span>{item[1]}</span><span
            class="edit-metric">{item[2]}</span
          ><b>{item[3]}</b>
        </div>{/each}
    </div>
  {/if}
  <div class="edit-footer">
    <ScreenButton tone="danger"
      >{unfamiliar ? "Reset unfamiliar roads" : resetLabel}</ScreenButton
    ><ScreenButton tone="outline-blue">Done</ScreenButton>
  </div>
</div>
