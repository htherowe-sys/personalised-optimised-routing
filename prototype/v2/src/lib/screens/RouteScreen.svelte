<script>
  import StatusBar from "../components/StatusBar.svelte";
  import ScreenButton from "../components/ScreenButton.svelte";
</script>

<div class="screen route-screen">
  <StatusBar />
  <h2>Route to Home</h2>
  <p class="route-time">Leaving 21:30 · Tonight</p>
  <div class="route-map">
    <div class="map-label label-a">Route 1 (B-road)</div>
    <div class="map-label label-b">Route 2 (A-road)</div>
    <div class="route-line alternate"></div>
    <div class="route-line direct"></div>
    <i class="map-start"></i><i class="map-end"></i>
  </div>
  <div class="route-option standard">
    <div><strong>Standard Fastest Route</strong><b>25 min</b></div>
    <span>B-road · unlit · unfamiliar</span><em>Your predicted time: 45 min</em>
  </div>
  <div class="route-option personal">
    <strong>Personalised Optimal Route</strong><span
      >Recommended · A-road · lit · familiar to you</span
    ><em>Your predicted time: 30 min · 15 min faster</em><small
      >Avoiding Moor Road (unlit B-road)<br />Avoiding Pembroke Road
      (unfamiliar)</small
    >
  </div>
  <p class="profile-status">Profile on · both route options available</p>
  <div class="route-actions">
    <ScreenButton>Edit driving profile</ScreenButton><ScreenButton
      >Settings</ScreenButton
    >
  </div>
  <div class="route-start">
    <ScreenButton tone="primary">Start drive</ScreenButton>
  </div>
</div>
