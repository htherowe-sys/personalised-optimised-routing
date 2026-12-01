<script>
  import StatusBar from "./lib/components/StatusBar.svelte";
  import Toggle from "./lib/components/Toggle.svelte";
  import CategoryDetails from "./lib/screens/CategoryDetails.svelte";

  const STORAGE_KEY = "driving-style-state-v1";
  const roadTypes = [
    {
      key: "unlit",
      title: "Unlit roads",
      detail: "Street lighting can affect your pace.",
      factor: "Unlit road",
    },
    {
      key: "winding",
      title: "Single-track & winding roads",
      detail: "Narrow or winding roads.",
      factor: "Narrow / winding road",
    },
    {
      key: "fast",
      title: "Motorways & fast roads",
      detail: "Your pace on faster roads.",
      factor: "Fast road",
    },
    {
      key: "unfamiliar",
      title: "Unfamiliar roads",
      detail: "Roads you have not driven often.",
      factor: "Unfamiliar road",
    },
  ];
  const conditions = [
    { key: "dawn", title: "Dawn / dusk (low sun & glare)" },
    { key: "night", title: "Night" },
    { key: "rain", title: "Rain" },
    { key: "fog", title: "Fog" },
    { key: "ice", title: "Ice / snow" },
    { key: "wind", title: "Strong wind" },
  ];
  const defaults = () => ({
    dataVersion: 3,
    profileEnabled: true,
    remindersEnabled: true,
    alwaysShowBothRoutes: true,
    categoryEnabled: Object.fromEntries(
      [
        ...roadTypes,
        ...conditions,
        { key: "slowRoad" },
        { key: "fastRoad" },
      ].map(({ key }) => [key, true]),
    ),
    evidence: Object.fromEntries(
      [
        ...roadTypes,
        ...conditions,
        { key: "slowRoad" },
        { key: "fastRoad" },
      ].map(({ key }) => [key, 0]),
    ),
    evidenceTrips: {},
    roadFacts: {},
    tripHistory: [],
    developerNotes: [],
  });

  const sampleTrips = {
    unlit: [
      ["Moor Lane → Home", "Counted trip", "20 min", "29 min"],
      ["Ashby Road → Home", "Counted trip", "20 min", "29 min"],
      ["Quarry Lane → Gym", "Counted trip", "20 min", "29 min"],
    ],
    winding: [
      ["Moor Lane → Home", "Counted trip", "20 min", "26 min"],
      ["Ashby Road → Home", "Counted trip", "20 min", "26 min"],
      ["Quarry Lane → Gym", "Counted trip", "20 min", "26 min"],
      ["Pembroke Road → Gym", "Counted trip", "20 min", "26 min"],
      ["Hollow Lane → Home", "Counted trip", "20 min", "26 min"],
    ],
    fast: [
      ["Moor Lane → Home", "Counted trip", "20 min", "18.4 min"],
      ["Ashby Road → Home", "Counted trip", "20 min", "18.4 min"],
      ["Quarry Lane → Gym", "Counted trip", "20 min", "18.4 min"],
      ["Pembroke Road → Gym", "Counted trip", "20 min", "18.4 min"],
    ],
    unfamiliar: [
      ["Moor Lane → Home", "Latest trip · Moor Lane +15%", "20 min", "26 min"],
      ["Pembroke Road → Gym", "Maps 20 min · You 26 min", "20 min", "26 min"],
      ["Hollow Lane → Home", "Maps 15 min · You 19 min", "15 min", "19 min"],
    ],
    dawn: [
      ["Moor Lane → Home", "Counted trip", "20 min", "23 min"],
      ["Ashby Road → Home", "Counted trip", "20 min", "23 min"],
    ],
    night: [
      ["Moor Lane → Home", "Latest trip · 14.2 mi", "25 min", "45 min"],
      ["Ashby Road → Home", "Sun 9 Nov · 20:15", "18 min", "27 min"],
      ["Quarry Lane → Gym", "Tue 4 Nov · 19:50", "32 min", "44 min"],
    ],
    rain: [["Moor Lane → Home", "Counted trip", "20 min", "20 min"]],
  };

  function demoState() {
    const data = defaults();
    for (const [key, rows] of Object.entries(sampleTrips)) {
      data.evidence[key] = rows.length;
      data.evidenceTrips[key] = rows.map(
        ([route, note, maps, actual], index) => ({
          id: `sample-${key}-${index}`,
          route,
          note,
          maps,
          actual,
          date: `2025-11-${String(14 - index).padStart(2, "0")}T21:40:00.000Z`,
        }),
      );
    }
    return data;
  }

  function dedupeLegacyFeedback(history = []) {
    const records = [...history].sort(
      (a, b) => new Date(a.date).getTime() - new Date(b.date).getTime(),
    );
    return records.reduce((unique, trip) => {
      const previous = unique.at(-1);
      const relatedFeedback =
        previous &&
        previous.route === trip.route &&
        Math.abs(
          new Date(trip.date).getTime() - new Date(previous.date).getTime(),
        ) <
          10 * 60 * 1000 &&
        (previous.unrelated ||
          trip.unrelated ||
          previous.fastFeedbackUnrelated ||
          trip.fastFeedbackUnrelated);
      if (!relatedFeedback) {
        unique.push(trip);
        return unique;
      }
      unique[unique.length - 1] = {
        ...previous,
        ...trip,
        id: previous.id,
        date: previous.date,
        unrelated: previous.unrelated || trip.unrelated,
      };
      return unique;
    }, []);
  }

  function loadState() {
    try {
      const saved = JSON.parse(localStorage.getItem(STORAGE_KEY));
      if (saved) {
        const usedProfile =
          Object.values(saved.evidence || {}).some((count) => count > 0) ||
          (saved.tripHistory || []).length > 0 ||
          Object.keys(saved.roadFacts || {}).length > 0 ||
          (saved.developerNotes || []).length > 0;
        if ((saved.dataVersion || 0) < 3 && !usedProfile) {
          const seeded = demoState();
          return {
            ...seeded,
            profileEnabled: saved.profileEnabled ?? true,
            remindersEnabled: saved.remindersEnabled ?? true,
            alwaysShowBothRoutes: saved.alwaysShowBothRoutes ?? true,
            categoryEnabled: {
              ...seeded.categoryEnabled,
              ...saved.categoryEnabled,
            },
          };
        }
        return {
          ...defaults(),
          ...saved,
          dataVersion: 3,
          tripHistory:
            (saved.dataVersion || 0) < 3 ?
              dedupeLegacyFeedback(saved.tripHistory || [])
            : saved.tripHistory || [],
          categoryEnabled: {
            ...defaults().categoryEnabled,
            ...saved.categoryEnabled,
          },
          evidence: { ...defaults().evidence, ...saved.evidence },
          evidenceTrips: saved.evidenceTrips || {},
        };
      }
    } catch {
      /* Use clean defaults if saved data is unavailable. */
    }
    return demoState();
  }

  let state = $state(loadState());
  let view = $state("routes");
  let activeTripId = $state("");
  let selectedRoute = $state("personal");
  let tripCondition = $state("night");
  let lastTripCondition = $state("");
  let feedbackHasGeneralStep = $state(false);
  let selectedReasons = $state([]);
  let reasonText = $state("");
  let reasonMessage = $state("");
  let correctionChoices = $state([]);
  let correctionsNote = $state("");
  let standardChoiceReason = $state("");
  let settingsCategory = $state("");
  let deviceContent;

  $effect(() => localStorage.setItem(STORAGE_KEY, JSON.stringify(state)));

  $effect(() => {
    const screenKey =
      view === "edit-category" ? `${view}:${settingsCategory}` : view;
    void screenKey;
    if (deviceContent) {
      deviceContent.scrollTo({ top: 0, left: 0, behavior: "auto" });
    }
  });

  const slowRoads = [
    { name: "Moor Road", prediction: "20 min", actual: "24 min" },
  ];
  const fastRoads = [
    { name: "B-road", prediction: "24 min", actual: "21 min" },
  ];

  function changeProfile(enabled) {
    if (state.profileEnabled === enabled) return;
    state.profileEnabled = enabled;
    if (!enabled && state.remindersEnabled) view = "prompt";
  }

  function toggleCategory(key) {
    state.categoryEnabled[key] = !state.categoryEnabled[key];
  }

  function setBothRoutes(value) {
    state.alwaysShowBothRoutes = value;
    if (!value && state.profileEnabled) selectedRoute = "personal";
  }

  function beginDrive() {
    activeTripId = crypto.randomUUID();
    feedbackHasGeneralStep = false;
    if (!state.profileEnabled) selectedRoute = "standard";
    standardChoiceReason = "";
    selectedReasons = [];
    reasonText = "";
    reasonMessage = "";
    correctionChoices = [];
    correctionsNote = "";
    view = "drive";
  }

  function finishDrive() {
    lastTripCondition = "";
    feedbackHasGeneralStep = false;
    recordFasterRoads();
    if (selectedRoute === "standard") {
      view = "feedback-standard";
      return;
    }
    // Demo scenarios represent conditions that apply to all or most of a trip.
    // Conditions switched off in the profile are intentionally ignored.
    if (tripCondition !== "none" && state.categoryEnabled[tripCondition]) {
      addEvidence(tripCondition);
      lastTripCondition = tripCondition;
      view = "feedback-road";
    } else {
      feedbackHasGeneralStep = true;
      view = "feedback-global";
    }
  }

  function addEvidence(
    key,
    amount = 1,
    note = `Added from a ${key} trip`,
    roadKey = "",
  ) {
    if (!state.categoryEnabled[key]) return;
    state.evidence[key] = (state.evidence[key] || 0) + amount;
    state.evidenceTrips[key] ||= [];
    for (let index = 0; index < amount; index += 1) {
      const example = sampleTrips[key]?.[0] || [
        "Moor Lane → Home",
        "Latest trip · 14.2 mi",
        "20 min",
        "24 min",
      ];
      state.evidenceTrips[key].push({
        id: crypto.randomUUID(),
        date: new Date().toISOString(),
        note,
        roadKey,
        route: example[0],
        maps: example[2],
        actual: example[3],
      });
    }
  }

  function recordFasterRoads() {
    for (const road of fastRoads) {
      if (
        Number.parseFloat(road.actual) >= Number.parseFloat(road.prediction) ||
        !state.categoryEnabled.fastRoad
      )
        continue;
      state.roadFacts[road.name] = {
        ...(state.roadFacts[road.name] || {}),
        fast: true,
      };
      addEvidence(
        "fastRoad",
        1,
        `${road.name} was faster than predicted`,
        road.name,
      );
    }
  }

  function classifyReason(note) {
    const text = note.toLowerCase();
    const rules = [
      ["unlit", /unlit|dark road|no street ?lights|poor lighting/],
      ["winding", /winding|narrow|single.track|tight bend/],
      ["unfamiliar", /unfamiliar|first time|didn.t know|new road/],
      ["night", /night|dark|late evening/],
      ["dawn", /sunset|sunrise|dawn|dusk|low sun|glare/],
      ["rain", /rain|wet road|heavy shower/],
      ["fog", /fog|mist/],
      ["ice", /ice|snow|icy/],
      ["wind", /wind|gust/],
      ["fast", /motorway|dual carriageway|fast road/],
    ];
    return rules.find(([, pattern]) => pattern.test(text))?.[0] || null;
  }

  function submitReason() {
    const note = reasonText.trim();
    if (!note) {
      reasonMessage = "Add a short note first.";
      return;
    }
    const match = classifyReason(note);
    if (match && state.categoryEnabled[match]) {
      addEvidence(match);
      if (conditions.some((item) => item.key === match))
        lastTripCondition = match;
      reasonMessage = `Added to ${conditions.find((item) => item.key === match)?.title || roadTypes.find((item) => item.key === match)?.title || match}.`;
    } else if (match) {
      reasonMessage =
        "That setting is switched off, so this trip was not added to it.";
    } else {
      state.developerNotes.push({
        id: crypto.randomUUID(),
        note,
        date: new Date().toISOString(),
      });
      reasonMessage =
        "This reason did not match a current setting. It has been saved for review and was not added to your profile.";
    }
    view = "feedback-road";
  }

  function setChoice(list, key) {
    list =
      list.includes(key) ? list.filter((item) => item !== key) : [...list, key];
    return list;
  }

  function toggleReason(key) {
    if (key === "unrelated") {
      selectedReasons =
        selectedReasons.includes("unrelated") ? [] : ["unrelated"];
      return;
    }
    if (selectedReasons.includes("unrelated")) return;
    selectedReasons = setChoice(selectedReasons, key);
  }
  function toggleCorrection(key) {
    correctionChoices = setChoice(correctionChoices, key);
  }

  function saveTripFeedback(details = {}) {
    const id = activeTripId || crypto.randomUUID();
    activeTripId = id;
    const index = state.tripHistory.findIndex((trip) => trip.id === id);
    const existing = index < 0 ? {} : state.tripHistory[index];
    const updated = {
      ...existing,
      ...details,
      id,
      date: existing.date || new Date().toISOString(),
    };
    if (index < 0) state.tripHistory.push(updated);
    else state.tripHistory[index] = updated;
  }

  function routeEta(baseMinutes, factors, roadKey = "") {
    if (!state.profileEnabled) return `${baseMinutes} min`;
    const modifiers = {
      unlit: 0.25,
      winding: 0.18,
      unfamiliar: 0.15,
      night: 0.35,
      dawn: 0.1,
      rain: 0.08,
      fog: 0.12,
      ice: 0.2,
      wind: 0.05,
      fast: -0.08,
      slowRoad: 0.15,
    };
    const adjustment = factors.reduce((total, key) => {
      return (
        total +
        (state.categoryEnabled[key] !== false && state.evidence[key] > 0 ?
          modifiers[key] || 0
        : 0)
      );
    }, 0);
    const roadAdjustment =
      state.categoryEnabled.fastRoad && state.roadFacts[roadKey]?.fast ?
        -0.08
      : 0;
    return `${Math.max(1, Math.round(baseMinutes * (1 + adjustment + roadAdjustment)))} min`;
  }

  function standardRouteFactors() {
    return [
      tripCondition,
      ...(state.roadFacts["Moor Road"]?.wellLit ? [] : ["unlit"]),
      ...(state.roadFacts["Pembroke Road"]?.familiar ? [] : ["unfamiliar"]),
    ].filter((key) => key !== "none");
  }

  function personalRouteFactors() {
    return ["fast", tripCondition].filter((key) => key !== "none");
  }

  function fastRoadSummary() {
    const count = Object.values(state.roadFacts).filter(
      (facts) => facts.fast,
    ).length;
    return count ?
        `${count} road${count === 1 ? "" : "s"} learned as fast`
      : countLabel("fastRoad");
  }

  function submitStandardFeedback() {
    for (const key of correctionChoices) {
      if (key === "moor-lit")
        state.roadFacts["Moor Road"] = {
          ...(state.roadFacts["Moor Road"] || {}),
          wellLit: true,
        };
      if (key === "pembroke-familiar")
        state.roadFacts["Pembroke Road"] = {
          ...(state.roadFacts["Pembroke Road"] || {}),
          familiar: true,
        };
    }
    saveTripFeedback({
      route: "standard",
      choiceReason: standardChoiceReason,
      corrections: correctionChoices,
      note: correctionsNote.trim(),
    });
    activeTripId = "";
    view = "result";
  }

  function submitRoadFeedback() {
    if (selectedReasons.includes("unrelated")) {
      saveTripFeedback({ route: selectedRoute, unrelated: true });
      selectedReasons = [];
      activeTripId = "";
      view = "result";
      return;
    }
    for (const key of selectedReasons) {
      if (key === "slowRoad")
        addEvidence("slowRoad", 1, "Slow road report", "Moor Road");
      else addEvidence(key);
    }
    const facts = state.roadFacts["Moor Road"] || {};
    state.roadFacts["Moor Road"] = {
      ...facts,
      slowFactors: selectedReasons.filter((key) => key !== "unrelated"),
    };
    if (selectedReasons.includes("unfamiliar"))
      state.roadFacts["Moor Road"] = {
        ...state.roadFacts["Moor Road"],
        familiar: false,
      };
    if (selectedReasons.includes("slowRoad"))
      state.roadFacts["Moor Road"] = {
        ...state.roadFacts["Moor Road"],
        slow: true,
      };
    saveTripFeedback({ route: selectedRoute, reasons: selectedReasons });
    selectedReasons = [];
    activeTripId = "";
    view = "result";
  }

  function resetProfile() {
    const fresh = defaults();
    state.profileEnabled = fresh.profileEnabled;
    state.remindersEnabled = fresh.remindersEnabled;
    state.alwaysShowBothRoutes = fresh.alwaysShowBothRoutes;
    state.categoryEnabled = fresh.categoryEnabled;
    state.evidence = fresh.evidence;
    state.evidenceTrips = fresh.evidenceTrips;
    state.roadFacts = fresh.roadFacts;
    state.tripHistory = fresh.tripHistory;
    state.developerNotes = fresh.developerNotes;
    view = "profile";
  }

  function openCategory(key) {
    settingsCategory = key;
    view = "edit-category";
  }
  function categoryLabel(key) {
    return (
      [...roadTypes, ...conditions].find((item) => item.key === key)?.title ||
      (key === "fastRoad" ? "Your fast roads" : "Slow roads")
    );
  }
  function countLabel(key) {
    const count = state.evidence[key] || 0;
    return count ?
        `${count} ${count === 1 ? "trip" : "trips"} counted`
      : "Not enough data yet";
  }

  function unfamiliarRoadSummary() {
    const familiarCount = Object.values(state.roadFacts).filter(
      (facts) => facts.familiar === true,
    ).length;
    return familiarCount ?
        `${familiarCount} road${familiarCount === 1 ? "" : "s"} marked familiar`
      : countLabel("unfamiliar");
  }

  function categorySummary(key) {
    const trips = state.evidenceTrips[key] || [];
    if (trips.length < 2)
      return trips.length ? "Not enough data yet" : "No trips counted yet";
    const changes = trips.map((trip) => {
      const maps = Number.parseFloat(trip.maps);
      const actual = Number.parseFloat(trip.actual);
      return maps > 0 ? ((actual - maps) / maps) * 100 : 0;
    });
    const average = Math.round(
      changes.reduce((sum, value) => sum + value, 0) / changes.length,
    );
    if (Math.abs(average) < 3) return "Not enough data yet";
    return `${Math.abs(average)}% ${average < 0 ? "quicker" : "longer"} than Maps`;
  }

  function resetCategory(key) {
    state.evidence[key] = 0;
    state.evidenceTrips[key] = [];
    const roadProperty =
      key === "unlit" ? "wellLit"
      : key === "unfamiliar" ? "familiar"
      : key === "fastRoad" ? "fast"
      : key === "slowRoad" ? "slow"
      : null;
    if (roadProperty) {
      for (const road of Object.keys(state.roadFacts))
        deleteRoadCorrection(road, roadProperty);
    }
  }

  function categoryResetLabel(key) {
    if (key === "fastRoad") return "Reset fast roads";
    if (key === "slowRoad") return "Reset slow roads";
    return `Reset ${categoryLabel(key).toLowerCase()}`;
  }

  function deleteEvidenceTrip(key, id) {
    const deleted = (state.evidenceTrips[key] || []).find(
      (item) => item.id === id,
    );
    state.evidenceTrips[key] = (state.evidenceTrips[key] || []).filter(
      (item) => item.id !== id,
    );
    state.evidence[key] = Math.max(0, (state.evidence[key] || 0) - 1);
    if (
      deleted?.roadKey &&
      key === "fastRoad" &&
      !state.evidenceTrips[key].some((item) => item.roadKey === deleted.roadKey)
    )
      removeRoadProperty(deleted.roadKey, "fast", false);
    if (
      deleted?.roadKey &&
      key === "slowRoad" &&
      !state.evidenceTrips[key].some((item) => item.roadKey === deleted.roadKey)
    )
      removeRoadProperty(deleted.roadKey, "slow", false);
  }

  function removeRoadProperty(road, property, removeEvidence = true) {
    const evidenceCategory =
      property === "fast" ? "fastRoad"
      : property === "slow" ? "slowRoad"
      : null;
    if (evidenceCategory && removeEvidence) {
      const evidence = state.evidenceTrips[evidenceCategory] || [];
      const removed = evidence.filter((item) => item.roadKey === road).length;
      state.evidenceTrips[evidenceCategory] = evidence.filter(
        (item) => item.roadKey !== road,
      );
      state.evidence[evidenceCategory] = Math.max(
        0,
        (state.evidence[evidenceCategory] || 0) - removed,
      );
    }
    const facts = { ...(state.roadFacts[road] || {}) };
    delete facts[property];
    if (Object.keys(facts).length) state.roadFacts[road] = facts;
    else delete state.roadFacts[road];
  }

  function deleteRoadCorrection(road, property) {
    removeRoadProperty(road, property);
  }

  function roadCorrections(key) {
    const property =
      key === "unlit" ? "wellLit"
      : key === "unfamiliar" ? "familiar"
      : key === "fastRoad" ? "fast"
      : key === "slowRoad" ? "slow"
      : null;
    if (!property) return [];
    return Object.entries(state.roadFacts).flatMap(([road, facts]) => {
      if (!Object.hasOwn(facts, property)) return [];
      const descriptions = {
        wellLit: facts.wellLit ? "Marked as well lit" : "Marked as unlit",
        familiar:
          facts.familiar ? "Marked as familiar" : "Marked as unfamiliar",
        fast: "Learned as a fast road",
        slow: "Marked as a slow road",
      };
      return [{ road, property, description: descriptions[property] }];
    });
  }
</script>

<main class="product-shell">
  <aside class="product-nav">
    <div class="brand-mark">D</div>
    <p class="nav-eyebrow">DRIVING STYLE</p>
    <button
      class:current={view === "routes" || view === "drive"}
      aria-current={view === "routes" || view === "drive" ? "page" : undefined}
      onclick={() => (view = "routes")}>Routes</button
    >
    <button
      class:current={view === "profile" || view === "edit-category"}
      aria-current={view === "profile" || view === "edit-category" ?
        "page"
      : undefined}
      onclick={() => (view = "profile")}>Your driving style</button
    >
    <button
      class:current={view === "history"}
      aria-current={view === "history" ? "page" : undefined}
      onclick={() => (view = "history")}
      >Trip history <span>{state.tripHistory.length}</span></button
    >
    <button
      class:current={view === "needs-review"}
      aria-current={view === "needs-review" ? "page" : undefined}
      onclick={() => (view = "needs-review")}
      >Needs review <span>{state.developerNotes.length}</span></button
    >
    <div class="nav-bottom">
      <span class:online={state.profileEnabled} class="profile-dot"></span><span
        >Profile {state.profileEnabled ? "on" : "off"}</span
      >
    </div>
  </aside>

  <section class="app-area">
    <header class="app-topbar">
      <div>
        <span class="eyebrow">YOUR PERSONAL ROUTE PROFILE</span>
        <h1>
          {view === "routes" || view === "drive" ? "Routes"
          : view.startsWith("feedback") ? "Trip check-in"
          : view === "profile" || view === "edit-category" ?
            "Your Driving Style"
          : view === "history" ? "Trip history"
          : view === "needs-review" ? "Needs review"
          : "Trip complete"}
        </h1>
      </div>
      <span class="demo-badge">LOCAL DEMO</span>
    </header>

    <div class="device-wrap">
      <div class="device">
        <div class="device-content" bind:this={deviceContent}>
          {#if view === "routes"}
            <div class="screen flow-routes">
              <StatusBar />
              <h2>Route to Home</h2>
              <p class="route-time">Leaving 21:30 · Tonight</p>
              <div class="route-map">
                <svg
                  class="route-map-svg"
                  viewBox="0 0 342 300"
                  preserveAspectRatio="none"
                  aria-hidden="true"
                >
                  <path
                    class="route-map-alternative"
                    class:active={selectedRoute === "standard"}
                    class:inactive={selectedRoute !== "standard"}
                    d="M30 270 C39 240 47 203 53 167 C58 132 63 108 88 96 C111 84 132 83 146 62 C158 43 164 25 184 24 C208 22 228 37 251 39 C275 41 296 28 316 20"
                  />
                  <path class="route-map-direct-track" d="M30 270 L316 20" />
                  <path
                    class="route-map-direct"
                    class:active={selectedRoute === "personal"}
                    class:inactive={selectedRoute !== "personal"}
                    pathLength="1"
                    d="M30 270 L316 20"
                  />
                  <circle class="route-map-start" cx="30" cy="270" r="8" />
                  <circle class="route-map-end" cx="316" cy="20" r="8" />
                </svg>
                <div
                  class="map-label label-a"
                  class:route-label-active={selectedRoute === "standard"}
                  class:route-label-inactive={selectedRoute !== "standard"}
                >
                  Route 1 (B-road)
                </div>
                <div
                  class="map-label label-b"
                  class:route-label-active={selectedRoute === "personal"}
                  class:route-label-inactive={selectedRoute !== "personal"}
                >
                  Route 2 (A-road)
                </div>
              </div>
              {#if state.alwaysShowBothRoutes && state.profileEnabled}
                <button
                  aria-pressed={selectedRoute === "standard"}
                  class:selected={selectedRoute === "standard"}
                  class="route-option standard"
                  onclick={() => (selectedRoute = "standard")}
                  ><span class="route-option-heading"
                    ><strong>Standard Fastest Route</strong><b
                      >{routeEta(25, [], "")}</b
                    ></span
                  ><span
                    >B-road · {state.roadFacts["Moor Road"]?.wellLit ?
                      "lit"
                    : "unlit"} · {state.roadFacts["Pembroke Road"]?.familiar ?
                      "familiar"
                    : "unfamiliar"}</span
                  ><em
                    >Your predicted time: {routeEta(
                      25,
                      standardRouteFactors(),
                      "B-road",
                    )}</em
                  ></button
                >
                <button
                  aria-pressed={selectedRoute === "personal"}
                  class:selected={selectedRoute === "personal"}
                  class="route-option personal"
                  onclick={() => (selectedRoute = "personal")}
                  ><strong>Personalised Optimal Route</strong><span
                    >Recommended · A-road · lit · familiar to you</span
                  ><em
                    >Your predicted time: {routeEta(30, personalRouteFactors())}
                    · profile adjusted</em
                  ><small
                    >{#if !state.roadFacts["Moor Road"]?.wellLit && state.categoryEnabled.unlit}Avoiding
                      Moor Road (unlit B-road){/if}{#if !state.roadFacts["Pembroke Road"]?.familiar && state.categoryEnabled.unfamiliar}<br
                      />Avoiding Pembroke Road (unfamiliar){/if}{#if state.roadFacts["Pembroke Road"]?.familiar}<br
                      />Pembroke Road marked familiar{/if}</small
                  ></button
                >
              {:else if state.profileEnabled}
                <button class="route-option personal selected"
                  ><strong>Personalised Optimal Route</strong><span
                    >Always show both routes is off</span
                  ><em>Your predicted time: 30 min</em></button
                >
              {:else}
                <button class="route-option standard selected"
                  ><span class="route-option-heading"
                    ><strong>Standard Fastest Route</strong><b>25 min</b></span
                  ><span>Average-driver prediction · profile off</span></button
                >
              {/if}
              <p class="profile-status">
                {#if !state.profileEnabled}Profile off · standard route only{:else}Profile
                  on · {state.alwaysShowBothRoutes ?
                    "both route options available"
                  : "personalised route only"}{/if}
              </p>
              <div class="route-actions">
                <button class="screen-button" onclick={() => (view = "profile")}
                  >Driving profile</button
                ><button
                  class="screen-button"
                  onclick={() => openCategory("route-options")}>Settings</button
                >
              </div>
              <div class="route-start">
                <button class="screen-button primary" onclick={beginDrive}
                  >Start drive</button
                >
              </div>
            </div>
          {:else if view === "prompt"}
            <div class="screen prompt-screen">
              <div class="prompt-backdrop">
                <StatusBar />
                <h2>Route to Home</h2>
                <p>Leaving 21:30 · Tonight</p>
                <div class="map-ghost"></div>
                <div class="route-start">
                  <span class="screen-button primary">Start drive</span>
                </div>
              </div>
              <div class="prompt-dim"></div>
              <div class="prompt-dialog">
                <div class="alert-icon">!</div>
                <h3>Your driving profile is switched off</h3>
                <p>
                  Route times will use the average driver, so they may be less
                  accurate for you tonight.
                </p>
                <button
                  class="screen-button primary"
                  onclick={() => {
                    state.profileEnabled = true;
                    view = "routes";
                  }}>Turn profile on</button
                ><button
                  class="screen-button outline-blue"
                  onclick={() => (view = "routes")}>Keep it off</button
                ><button
                  class="text-action"
                  onclick={() => {
                    state.remindersEnabled = false;
                    view = "routes";
                  }}>Don’t ask again</button
                >
              </div>
            </div>
          {:else if view === "drive"}
            <div class="screen flow-drive">
              <StatusBar />
              <div class="drive-badge">● DEMO DRIVE</div>
              <h2>On your way to Home</h2>
              <p>
                {selectedRoute === "standard" ?
                  "Standard fastest route · 25 min"
                : "Personalised route · 30 min"}
              </p>
              <div class="drive-map">
                <div class="drive-path"></div>
                <span>Current trip · 14.2 mi</span>
              </div>
              <div class="drive-trip-card">
                <span>Estimated arrival</span><strong>22:06</strong><small
                  >Trip took 36 min. Moor Road was 4 min slower than predicted.</small
                >
              </div>
              <label class="scenario-select"
                >Conditions on this demo trip<select bind:value={tripCondition}
                  ><option value="night">Night for the whole trip</option
                  ><option value="dawn">Dawn / dusk for most of the trip</option
                  ><option value="none">No clear driving-condition match</option
                  ></select
                ></label
              ><button class="screen-button primary" onclick={finishDrive}
                >Finish demo trip</button
              ><button
                class="text-action"
                onclick={() => {
                  activeTripId = "";
                  view = "routes";
                }}>End without feedback</button
              >
            </div>
          {:else if view === "feedback-standard"}
            <div class="screen flow-feedback">
              <StatusBar />
              <div class="step-tag">POST-TRIP · STANDARD ROUTE</div>
              <h2>Quick check-in</h2>
              <p>
                You took the standard route (28 min). We predicted 45 min for
                you.
              </p>
              <h3>What made you choose the standard route?</h3>
              <p class="helper">
                Your answer helps us improve the route recommendation.
              </p>
              {#each [["fastest", "It looked faster"], ["familiar", "I know the route"], ["safer", "It felt safer"], ["other", "Another reason"]] as item}<button
                  class:checked={standardChoiceReason === item[0]}
                  class="choice correction-choice"
                  onclick={() =>
                    (standardChoiceReason =
                      standardChoiceReason === item[0] ? "" : item[0])}
                  ><span class="checkmark"></span>{item[1]}</button
                >{/each}
              <h3>Which road(s) did we predict wrong?</h3>
              <p class="helper">Select all that apply.</p>
              <button
                class:checked={correctionChoices.includes("moor-lit")}
                class="choice correction-choice"
                onclick={() => toggleCorrection("moor-lit")}
                ><span class="checkmark"></span>Moor Road is well lit</button
              >
              <button
                class:checked={correctionChoices.includes("pembroke-familiar")}
                class="choice correction-choice"
                onclick={() => toggleCorrection("pembroke-familiar")}
                ><span class="checkmark"></span>Pembroke Road is familiar to me</button
              >
              <label class="form-label" for="standard-note"
                >Something else (unrelated)</label
              ><textarea
                id="standard-note"
                bind:value={correctionsNote}
                placeholder="e.g. a different driver or car issue"></textarea>
              <div class="flow-footer">
                <strong class="feedback-progress">1/1</strong><button
                  class="screen-button"
                  onclick={() => (view = "routes")}>Skip all</button
                ><button
                  class="screen-button primary"
                  onclick={submitStandardFeedback}>Done</button
                >
              </div>
            </div>
          {:else if view === "feedback-global"}
            <div class="screen flow-feedback">
              <StatusBar />
              <div class="step-tag">POST-TRIP · GENERAL DELAY</div>
              <h2>What caused the delay?</h2>
              <p>
                Your trip was 35% slower than predicted. Tell us what happened
                and we’ll see if it matches a setting in your profile.
              </p>
              <label class="form-label" for="reason-note">What happened?</label
              ><textarea
                id="reason-note"
                bind:value={reasonText}
                placeholder="For example: it was raining heavily for most of the drive"
              ></textarea>{#if reasonMessage}<p class="inline-message">
                  {reasonMessage}
                </p>{/if}<button
                class="choice unrelated-choice"
                onclick={() => {
                  saveTripFeedback({ route: selectedRoute, unrelated: true });
                  view = "feedback-road";
                }}
                ><span class="checkmark"></span>Something else (unrelated)</button
              >
              <div class="flow-footer">
                <strong class="feedback-progress">1/2</strong><button
                  class="screen-button"
                  onclick={() => (view = "feedback-road")}>Skip</button
                ><button class="screen-button primary" onclick={submitReason}
                  >Save reason</button
                >
              </div>
            </div>
          {:else if view === "feedback-road"}
            <div
              class="screen checkin-screen road-feedback-screen"
              data-node-id="1:65"
            >
              <div class="checkin-backdrop">
                <StatusBar />
                <h2>You have arrived</h2>
                <p>Trip summary: 36 min · 14.2 mi</p>
              </div>
              <div class="checkin-dim"></div>
              <section
                class="checkin-sheet road-feedback-sheet"
                aria-label="Quick check-in"
              >
                <div class="drag-handle"></div>
                <div class="checkin-heading">
                  <h2>Quick check-in</h2>
                  <span>Optional</span>
                </div>
                <div class="checkin-copy road-feedback-copy">
                  <p>You drove about 15% slower than predicted</p>
                  <p>on <strong>Moor Lane</strong>. What caused it?</p>
                  <small>Tap all that apply.</small>
                </div>
                <div class="road-feedback-choices">
                  {#each roadTypes.filter((type) => type.key !== "fast") as type}
                    <button
                      disabled={selectedReasons.includes("unrelated")}
                      aria-pressed={selectedReasons.includes(type.key)}
                      class:checked={selectedReasons.includes(type.key)}
                      class="road-feedback-choice"
                      onclick={() => toggleReason(type.key)}
                      >{type.factor}</button
                    >
                  {/each}
                  <button
                    disabled={selectedReasons.includes("unrelated")}
                    aria-pressed={selectedReasons.includes("slowRoad")}
                    class:checked={selectedReasons.includes("slowRoad")}
                    class="road-feedback-choice"
                    onclick={() => toggleReason("slowRoad")}
                    >Something else — mark as slow road</button
                  >
                </div>
                <button
                  aria-pressed={selectedReasons.includes("unrelated")}
                  class:checked={selectedReasons.includes("unrelated")}
                  class="road-feedback-choice unrelated road-feedback-unrelated"
                  onclick={() => toggleReason("unrelated")}
                  >Something else (unrelated)</button
                >
                <p class="checkin-hint road-feedback-hint">
                  e.g. a different driver or car issue. This trip won’t<br />be
                  added to your driving profile.
                </p>
                <div class="checkin-footer road-feedback-footer">
                  <strong>{feedbackHasGeneralStep ? "2/2" : "1/1"}</strong
                  ><button
                    class="screen-button road-skip-button"
                    onclick={submitRoadFeedback}>Skip all</button
                  ><button
                    class="screen-button primary road-done-button"
                    onclick={submitRoadFeedback}>Done</button
                  >
                </div>
              </section>
            </div>
          {:else if view === "result"}
            <div class="screen flow-result">
              <StatusBar />
              <div class="result-check">✓</div>
              <h2>You have arrived</h2>
              <p>Trip summary: 36 min · 14.2 mi</p>
              <div class="result-card">
                <strong>Driving profile updated</strong
                >{#if lastTripCondition}<span
                    >{categoryLabel(lastTripCondition)} now includes this trip.</span
                  >{:else}<span>No driving-condition evidence was added.</span
                  >{/if}{#if state.categoryEnabled.fastRoad}<span
                    >{fastRoads[0].name} was automatically added to Your fast roads.</span
                  >{:else}<span
                    >Fast-road learning is switched off, so no fast-road
                    evidence was added.</span
                  >{/if}<span
                  >{state.tripHistory.length} trip{(
                    state.tripHistory.length === 1
                  ) ?
                    ""
                  : "s"} saved.</span
                >
              </div>
              <button
                class="screen-button primary"
                onclick={() => (view = "routes")}>Back to routes</button
              ><button class="screen-button" onclick={() => (view = "profile")}
                >View driving profile</button
              >
            </div>
          {:else if view === "profile"}
            <div class="screen flow-profile">
              <StatusBar />
              <header class="profile-heading">
                <h2>Your Driving Style</h2>
                <p>Used to personalise route times</p>
              </header>
              <section class="profile-prefs">
                {@render SettingInteractive(
                  "Use my driving profile",
                  state.profileEnabled ?
                    "On: ETAs reflect how you drive"
                  : "Off: Maps’ average-driver times. Data kept.",
                  state.profileEnabled,
                  () => changeProfile(!state.profileEnabled),
                )}
                {@render SettingInteractive(
                  "Profile off reminders",
                  "Get a reminder when your profile is turned off.",
                  state.remindersEnabled,
                  () => (state.remindersEnabled = !state.remindersEnabled),
                )}
                {@render SettingInteractive(
                  "Always show both routes",
                  "Show standard and personalised route options.",
                  state.alwaysShowBothRoutes,
                  () => setBothRoutes(!state.alwaysShowBothRoutes),
                )}
              </section>
              {@render ProfileSection(
                "Road type",
                "These settings affect the route.",
                roadTypes,
              )}
              {@render ProfileSection(
                "Driving conditions",
                "These settings affect the ETA, not the route.",
                conditions,
              )}
              {@render ProfileSection(
                "Your roads",
                "Road-specific changes based on your trips.",
                [
                  {
                    key: "slowRoad",
                    title: "Slow roads",
                    detail: "Roads where you usually drive more slowly.",
                  },
                  {
                    key: "fastRoad",
                    title: "Fast roads",
                    detail: "Roads where you usually drive more quickly.",
                  },
                ],
              )}
              <div class="profile-utility-links">
                <button onclick={() => (view = "history")}
                  >Trip history · {state.tripHistory.length}</button
                ><button onclick={() => (view = "needs-review")}
                  >Needs review · {state.developerNotes.length}</button
                >
              </div>
              <button class="screen-button danger-button" onclick={resetProfile}
                >Reset profile</button
              ><button class="screen-button" onclick={() => (view = "routes")}
                >Back to routes</button
              >
            </div>
          {:else if view === "edit-category"}
            {#if settingsCategory === "route-options"}
              <div class="screen flow-edit">
                <StatusBar /><button
                  class="back-link"
                  onclick={() => (view = "routes")}>‹ Routes</button
                >
                <h2>Route options</h2>
                {@render SettingInteractive(
                  "Always show both routes",
                  "Show standard and personalised route options.",
                  state.alwaysShowBothRoutes,
                  () => setBothRoutes(!state.alwaysShowBothRoutes),
                )}<button
                  class="screen-button"
                  onclick={() => (view = "routes")}>Done</button
                >
              </div>
            {:else}
              <CategoryDetails
                title={categoryLabel(settingsCategory)}
                summary={categorySummary(settingsCategory)}
                count={state.evidence[settingsCategory] || 0}
                note="Delete any trip that wasn’t typical. Deleted trips are removed from this setting and its calculation."
                resetLabel={categoryResetLabel(settingsCategory)}
                trips={state.evidenceTrips[settingsCategory] || []}
                onBack={() => (view = "profile")}
                onDelete={(id) => deleteEvidenceTrip(settingsCategory, id)}
                onReset={() => resetCategory(settingsCategory)}
                onDone={() => (view = "profile")}
              />
            {/if}
          {:else if view === "history"}
            <div class="screen flow-edit">
              <StatusBar /><button
                class="back-link"
                onclick={() => (view = "routes")}>‹ Routes</button
              >
              <h2>Trip history</h2>
              {#if state.tripHistory.length}<div class="history-list">
                  {#each [...state.tripHistory].reverse() as trip}<div
                      class="evidence-card"
                    >
                      <strong
                        >{trip.route === "standard" ?
                          "Standard route"
                        : "Personalised route"}</strong
                      ><span
                        >{trip.choiceReason ?
                          `Selected because: ${trip.choiceReason}`
                        : trip.reasons?.length ?
                          `Reasons: ${trip.reasons.join(", ")}`
                        : trip.unrelated ? "Unrelated feedback"
                        : "Feedback saved"}</span
                      ><small>{new Date(trip.date).toLocaleString()}</small>
                    </div>{/each}
                </div>{:else}<p>
                  No trips saved yet. Finish a drive to add feedback here.
                </p>{/if}
            </div>
          {:else if view === "needs-review"}
            <div class="screen flow-edit">
              <StatusBar /><button
                class="back-link"
                onclick={() => (view = "routes")}>‹ Routes</button
              >
              <h2>Needs review</h2>
              <p>
                Unmatched notes are saved on this device. They are not sent to a
                developer or an AI service.
              </p>
              {#if state.developerNotes.length}<div class="history-list">
                  {#each [...state.developerNotes].reverse() as item}<div
                      class="evidence-card"
                    >
                      <strong>Unmatched trip reason</strong><span
                        >{item.note}</span
                      ><small>{new Date(item.date).toLocaleString()}</small>
                    </div>{/each}
                </div>{:else}<p>There are no unmatched notes.</p>{/if}
            </div>
          {/if}
        </div>
      </div>
    </div>
  </section>
</main>

{#snippet SettingInteractive(title, detail, on, onclick)}
  <button
    type="button"
    aria-pressed={on}
    class="setting-row interactive-setting"
    {onclick}
    ><span class="setting-copy"
      ><strong>{title}</strong><span>{detail}</span></span
    ><Toggle {on} /></button
  >
{/snippet}

{#snippet ProfileSection(title, subtitle, items)}
  <section class="profile-group">
    <h3>{title}</h3>
    <p>{subtitle}</p>
    <div class="setting-list">
      {#each items as item}<div class="profile-item">
          <div class="setting-copy">
            <strong>{item.title}</strong><span
              >{item.key === "unfamiliar" ? unfamiliarRoadSummary()
              : item.key === "fastRoad" ? fastRoadSummary()
              : item.detail}</span
            ><small
              >{item.key === "fastRoad" ?
                fastRoadSummary()
              : countLabel(item.key)}</small
            >
          </div>
          <div class="profile-item-actions">
            <button
              class="mini-toggle"
              class:on={state.categoryEnabled[item.key] !== false}
              aria-label={`Toggle ${item.title}`}
              onclick={() => toggleCategory(item.key)}><i></i></button
            ><button class="edit-pill" onclick={() => openCategory(item.key)}
              >Edit ›</button
            >
          </div>
        </div>{/each}
    </div>
  </section>
{/snippet}
