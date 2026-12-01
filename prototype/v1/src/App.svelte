<script>
  import PhoneFrame from "./lib/components/PhoneFrame.svelte";
  import ProfileScreen from "./lib/screens/ProfileScreen.svelte";
  import EditScreen from "./lib/screens/EditScreen.svelte";
  import RouteScreen from "./lib/screens/RouteScreen.svelte";
  import PromptScreen from "./lib/screens/PromptScreen.svelte";
  import CheckInScreen from "./lib/screens/CheckInScreen.svelte";

  const edits = [
    {
      title: "Night driving",
      subtitle: "Maps’ prediction vs how long you actually took",
      metric: "56% longer than Maps",
      summary: "3 trips counted",
      resetLabel: "Reset night driving",
      entries: [
        [
          "Moor Lane → Home",
          "Latest trip · 14.2 mi",
          "Maps 25 min",
          "You 45 min",
        ],
        ["Ashby Road → Home", "Sun 9 Nov · 20:15", "Maps 18 min", "You 27 min"],
        ["Quarry Lane → Gym", "Tue 4 Nov · 19:50", "Maps 32 min", "You 44 min"],
      ],
    },
    {
      title: "Unlit roads",
      subtitle: "Maps’ prediction vs how long you actually took",
      metric: "45% longer than Maps",
      summary: "3 trips counted",
      resetLabel: "Reset unlit roads",
      entries: [
        [
          "Moor Lane → Home",
          "Latest trip · 14.2 mi",
          "Maps 20 min",
          "You 29 min",
        ],
        ["Ashby Road → Home", "Counted trip", "Maps 20 min", "You 29 min"],
        ["Quarry Lane → Gym", "Counted trip", "Maps 20 min", "You 29 min"],
      ],
    },
    {
      title: "Single-track & winding roads",
      subtitle: "Maps’ prediction vs how long you actually took",
      metric: "30% longer than Maps",
      summary: "5 trips counted",
      resetLabel: "Reset single-track & winding roads",
      entries: [
        [
          "Moor Lane → Home",
          "Latest trip · 14.2 mi",
          "Maps 20 min",
          "You 26 min",
        ],
        ["Ashby Road → Home", "Counted trip", "Maps 20 min", "You 26 min"],
        ["Quarry Lane → Gym", "Counted trip", "Maps 20 min", "You 26 min"],
        ["Pembroke Road → Gym", "Counted trip", "Maps 20 min", "You 26 min"],
        ["Hollow Lane → Home", "Counted trip", "Maps 20 min", "You 26 min"],
      ],
    },
    {
      title: "Motorways & fast roads",
      subtitle: "Maps’ prediction vs how long you actually took",
      metric: "8% quicker than Maps",
      summary: "4 trips counted",
      resetLabel: "Reset motorways & fast roads",
      entries: [
        [
          "Moor Lane → Home",
          "Latest trip · 14.2 mi",
          "Maps 20 min",
          "You 18.4 min",
        ],
        ["Ashby Road → Home", "Counted trip", "Maps 20 min", "You 18.4 min"],
        ["Quarry Lane → Gym", "Counted trip", "Maps 20 min", "You 18.4 min"],
        ["Pembroke Road → Gym", "Counted trip", "Maps 20 min", "You 18.4 min"],
      ],
    },
    {
      title: "Dawn / dusk",
      subtitle: "Maps’ prediction vs how long you actually took",
      metric: "15% longer than Maps",
      summary: "2 trips counted",
      resetLabel: "Reset dawn / dusk",
      entries: [
        [
          "Moor Lane → Home",
          "Latest trip · 14.2 mi",
          "Maps 20 min",
          "You 23 min",
        ],
        ["Ashby Road → Home", "Counted trip", "Maps 20 min", "You 23 min"],
      ],
    },
    {
      title: "Rain",
      subtitle: "Maps’ prediction vs how long you actually took",
      metric: "Not enough data yet",
      summary: "1 trip counted",
      resetLabel: "Reset rain",
      entries: [
        [
          "Moor Lane → Home",
          "Latest trip · 14.2 mi",
          "Maps 20 min",
          "You 20 min",
        ],
      ],
    },
    {
      title: "Fog",
      subtitle: "Maps’ prediction vs how long you actually took",
      metric: "No trips yet",
      summary: "0 trips counted",
      resetLabel: "Reset fog",
      entries: [],
    },
    {
      title: "Ice / snow",
      subtitle: "Maps’ prediction vs how long you actually took",
      metric: "No trips yet",
      summary: "0 trips counted",
      resetLabel: "Reset ice / snow",
      entries: [],
    },
    {
      title: "Strong wind",
      subtitle: "Maps’ prediction vs how long you actually took",
      metric: "No trips yet",
      summary: "0 trips counted",
      resetLabel: "Reset strong wind",
      entries: [],
    },
    {
      title: "Unfamiliar roads",
      subtitle: "Only unfamiliar roads appear here.",
      metric: "~25% longer on unfamiliar roads",
      summary: "Across your counted trips you take",
      unfamiliar: true,
    },
    {
      title: "Your slow roads",
      subtitle: "Road-specific changes and the trips behind them.",
      metric: "15% longer than Maps",
      summary: "0 trips counted",
      resetLabel: "Reset slow roads",
      slow: true,
      entries: [["Moor Lane", "+15% longer than Maps", "Moor Lane → Home"]],
    },
    {
      title: "Your fast roads",
      subtitle: "Road-specific changes and the trips behind them.",
      metric: "8% quicker than Maps",
      summary: "0 trips counted",
      resetLabel: "Reset fast roads",
      slow: true,
      entries: [["A-road", "8% quicker than Maps", "Moor Lane → Home"]],
    },
  ];
</script>

<main class="gallery">
  <header class="gallery-header">
    <div>
      <span class="eyebrow">VITE · SVELTE</span>
      <h1>Driving Style</h1>
      <p>Static screen library · 19 screens</p>
    </div>
    <div class="gallery-note">
      Responsive previews of the Figma mobile screens
    </div>
  </header>
  <section class="gallery-section">
    <div class="section-heading">
      <span>01</span>
      <h2>Routes & check-in</h2>
    </div>
    <div class="screen-grid">
      <PhoneFrame title="Routes · profile-aware" class="route-frame"
        ><RouteScreen /></PhoneFrame
      >
      <PhoneFrame title="Post-trip · what happened"
        ><CheckInScreen variant="happened" /></PhoneFrame
      >
      <PhoneFrame title="Post-trip · road conditions"
        ><CheckInScreen variant="conditions" /></PhoneFrame
      >
      <PhoneFrame title="Profile off prompt"><PromptScreen /></PhoneFrame>
      <PhoneFrame title="Post-trip · correct road data"
        ><CheckInScreen variant="correction" /></PhoneFrame
      >
    </div>
  </section>
  <section class="gallery-section">
    <div class="section-heading">
      <span>02</span>
      <h2>Driving profile</h2>
    </div>
    <div class="screen-grid profile-grid">
      <PhoneFrame title="Driving profile · settings on" class="long-frame"
        ><ProfileScreen /></PhoneFrame
      >
      <PhoneFrame title="Driving profile · settings off" class="long-frame"
        ><ProfileScreen enabled={false} /></PhoneFrame
      >
    </div>
  </section>
  <section class="gallery-section">
    <div class="section-heading">
      <span>03</span>
      <h2>Road & condition details</h2>
    </div>
    <div class="screen-grid">
      {#each edits as screen}<PhoneFrame
          title={`Edit · ${screen.title}`}
          class="detail-frame"><EditScreen {...screen} /></PhoneFrame
        >{/each}
    </div>
  </section>
</main>
