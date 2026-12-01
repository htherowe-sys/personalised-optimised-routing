<script>
  import StatusBar from "../components/StatusBar.svelte";
  import ScreenButton from "../components/ScreenButton.svelte";
</script>

<div class="screen prompt-screen">
  <div class="prompt-backdrop">
    <StatusBar />
    <h2>Route to Home</h2>
    <p>Leaving 21:30 · Tonight</p>
    <div class="map-ghost"></div>
    <div class="route-start">
      <ScreenButton tone="primary">Start drive</ScreenButton>
    </div>
  </div>
  <div class="prompt-dim"></div>
  <div class="prompt-dialog">
    <div class="alert-icon">!</div>
    <h3>Your driving profile is switched off</h3>
    <p>
      Route times will use the average driver, so they may be less accurate for
      you tonight.
    </p>
    <ScreenButton tone="primary">Turn profile on</ScreenButton><ScreenButton
      tone="outline-blue">Keep it off</ScreenButton
    ><strong>Don’t ask again</strong>
  </div>
</div>
