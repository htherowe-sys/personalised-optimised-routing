<script>
  import StatusBar from "../components/StatusBar.svelte";
  import SettingRow from "../components/SettingRow.svelte";
  import ScreenButton from "../components/ScreenButton.svelte";
  let { enabled = true } = $props();
  const roadTypes = [
    ["Unlit roads", "45% longer than Maps", "3", "trips"],
    ["Single-track & winding roads", "30% longer than Maps", "5", "trips"],
    ["Motorways & fast roads", "8% quicker than Maps", "4", "trips"],
    ["Unfamiliar roads", "25% longer than Maps", "3", "roads"],
  ];
  const conditions = [
    ["Dawn / dusk (low sun & glare)", "15% longer than Maps", "2", "trips"],
    ["Night", "56% longer than Maps", "3", "trips"],
    ["Rain", "Not enough data yet", "1", "trips"],
    ["Fog", "No trips yet", "0", "trips"],
    ["Ice / snow", "No trips yet", "0", "trips"],
    ["Strong wind", "No trips yet", "0", "trips"],
  ];
  const personalRoads = [
    ["Slow roads", "No trips yet", "0", "trips"],
    ["Fast roads", "No trips yet", "0", "trips"],
  ];
</script>

<div class="screen profile-screen">
  <StatusBar />
  <header class="profile-heading">
    <h2>Your Driving Style</h2>
    <p>Used to personalise route times</p>
  </header>
  <section class="profile-prefs">
    <SettingRow
      title="Use my driving profile"
      detail={enabled ?
        "On: ETAs reflect how you drive"
      : "Off: Maps’ average-driver times. Data kept."}
      on={enabled}
      disabled={!enabled}
    />
    <SettingRow
      title="Turn off profile reminders"
      detail="Don’t show the profile-off reminder."
      on={enabled}
      disabled={!enabled}
    />
  </section>
  {@render ProfileGroup(
    "Road type",
    "These settings affect the route.",
    roadTypes,
    enabled,
  )}
  {@render ProfileGroup(
    "Driving conditions",
    "These settings affect the ETA, not the route.",
    conditions,
    enabled,
  )}
  {@render ProfileGroup(
    "Your roads",
    "Road-specific changes based on your trips.",
    personalRoads,
    enabled,
  )}
  <div class="profile-footer">
    <ScreenButton tone="danger">Reset profile</ScreenButton><ScreenButton
      >Back to routes</ScreenButton
    >
  </div>
</div>

{#snippet ProfileGroup(title, subtitle, rows, enabled)}
  <section class="profile-group">
    <h3>{title}</h3>
    <p>{subtitle}</p>
    <div class="setting-list">
      {#each rows as row}<SettingRow
          title={row[0]}
          detail={row[1]}
          metric={`${row[2]}　 ${row[3]}`}
          action="Edit ›"
          on={enabled}
          disabled={!enabled}
        />{/each}
    </div>
  </section>
{/snippet}
