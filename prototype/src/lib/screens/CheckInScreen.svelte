<script>
  import StatusBar from "../components/StatusBar.svelte";
  import ScreenButton from "../components/ScreenButton.svelte";
  let { variant = "happened" } = $props();
  const configs = {
    happened: {
      summary: "Trip summary: 36 min · 14.2 mi",
      lines: ["Your trip was 35% slower than predicted.", "What caused it?"],
      count: "1/2",
      action: "Next",
      notes: true,
    },
    conditions: {
      summary: "Trip summary: 36 min · 14.2 mi",
      lines: [
        "You drove about 15% slower than predicted",
        "on Moor Lane. What caused it?",
      ],
      count: "2/2",
      action: "Done",
      choices: [
        "Unlit road",
        "Narrow / winding road",
        "Unfamiliar road",
        "Something else — mark as slow road",
      ],
    },
    correction: {
      summary: "Trip summary: 28 min · 14.2 mi",
      lines: [
        "You took the standard route (28 min).",
        "We predicted 45 min for you.",
        "Which road(s) did we predict wrong?",
      ],
      count: "1/1",
      action: "Done",
      choices: ["Moor Road is well lit", "Pembroke Road is familiar to me"],
    },
  };
  let config = $derived(configs[variant]);
</script>

<div class="screen checkin-screen">
  <div class="checkin-backdrop">
    <StatusBar />
    <h2>You have arrived</h2>
    <p>{config.summary}</p>
  </div>
  <div class="checkin-dim"></div>
  <div class="checkin-sheet">
    <div class="drag-handle"></div>
    <div class="checkin-heading">
      <h2>Quick check-in</h2>
      <span>Optional</span>
    </div>
    <div class="checkin-copy">
      {#each config.lines as line}<p>
          {line}
        </p>{/each}{#if variant !== "happened"}<small>Tap all that apply.</small
        >{/if}
    </div>
    {#if config.notes}<div class="notes-box">Type here...</div>
      <div class="unrelated">Something else (unrelated)</div>{:else}<div
        class="choice-list"
      >
        {#each config.choices as choice}<div class="choice">
            {choice}
          </div>{/each}
      </div>
      <div class="unrelated">Something else (unrelated)</div>{/if}
    <p class="checkin-hint">
      e.g. a different driver or car issue. This trip won’t be added to your
      driving profile.
    </p>
    <div class="checkin-footer">
      <strong>{config.count}</strong><ScreenButton>Skip all</ScreenButton
      ><ScreenButton tone="primary">{config.action}</ScreenButton>
    </div>
  </div>
</div>
