<script>
  import StatusBar from "./lib/components/StatusBar.svelte";
  import Toggle from "./lib/components/Toggle.svelte";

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

  function loadState() {
    try {
      const saved = JSON.parse(localStorage.getItem(STORAGE_KEY));
      if (saved)
        return {
          ...defaults(),
          ...saved,
          categoryEnabled: {
            ...defaults().categoryEnabled,
            ...saved.categoryEnabled,
          },
          evidence: { ...defaults().evidence, ...saved.evidence },
          evidenceTrips: saved.evidenceTrips || {},
        };
    } catch {
      /* Use clean defaults if saved data is unavailable. */
    }
    return defaults();
  }

  let state = $state(loadState());
  let view = $state("routes");
  let selectedRoute = $state("personal");
  let tripCondition = $state("night");
  let lastTripCondition = $state("");
  let selectedReasons = $state([]);
  let reasonText = $state("");
  let reasonMessage = $state("");
  let correctionChoices = $state([]);
  let correctionsNote = $state("");
  let standardChoiceReason = $state("");
  let settingsCategory = $state("");

  $effect(() => localStorage.setItem(STORAGE_KEY, JSON.stringify(state)));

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
      state.evidenceTrips[key].push({
        id: crypto.randomUUID(),
        date: new Date().toISOString(),
        note,
        roadKey,
      });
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
    selectedReasons = setChoice(selectedReasons, key);
  }
  function toggleCorrection(key) {
    correctionChoices = setChoice(correctionChoices, key);
  }

  function routeEta(baseMinutes, factors, roadKey = "") {
    if (!state.profileEnabled) return `${baseMinutes} min`;
    const modifiers = {
      unlit: 0.45,
      winding: 0.3,
      unfamiliar: 0.25,
      night: 0.56,
      dawn: 0.15,
      rain: 0.15,
      fog: 0.2,
      ice: 0.35,
      wind: 0.1,
      fast: -0.08,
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
    if (
      standardChoiceReason ||
      correctionChoices.length ||
      correctionsNote.trim()
    ) {
      state.tripHistory.push({
        id: crypto.randomUUID(),
        route: "standard",
        choiceReason: standardChoiceReason,
        corrections: correctionChoices,
        note: correctionsNote.trim(),
        date: new Date().toISOString(),
      });
    }
    view = "result";
  }

  function submitRoadFeedback() {
    if (selectedReasons.includes("unrelated")) {
      state.tripHistory.push({
        id: crypto.randomUUID(),
        route: selectedRoute,
        unrelated: true,
        date: new Date().toISOString(),
      });
      selectedReasons = [];
      view = "feedback-fast";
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
    state.tripHistory.push({
      id: crypto.randomUUID(),
      route: selectedRoute,
      reasons: selectedReasons,
      date: new Date().toISOString(),
    });
    selectedReasons = [];
    view = "feedback-fast";
  }

  function submitFastFeedback() {
    if (selectedReasons.includes("fast")) addEvidence("fast");
    if (
      selectedReasons.includes("roadFast") &&
      state.categoryEnabled.fastRoad
    ) {
      state.roadFacts["B-road"] = {
        ...(state.roadFacts["B-road"] || {}),
        fast: true,
      };
      addEvidence("fastRoad", 1, "Fast road report", "B-road");
    }
    if (selectedReasons.includes("unrelated"))
      state.tripHistory.push({
        id: crypto.randomUUID(),
        fastFeedbackUnrelated: true,
        date: new Date().toISOString(),
      });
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
      onclick={() => (view = "routes")}>Routes</button
    >
    <button
      class:current={view === "profile" || view === "edit-category"}
      onclick={() => (view = "profile")}>Your driving style</button
    >
    <button
      class:current={view === "history"}
      onclick={() => (view = "history")}
      >Trip history <span>{state.tripHistory.length}</span></button
    >
    <button
      class:current={view === "needs-review"}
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
        <div class="device-content">
          {#if view === "routes"}
            <div class="screen flow-routes">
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
              {#if state.alwaysShowBothRoutes && state.profileEnabled}
                <button
                  class:selected={selectedRoute === "standard"}
                  class="route-option standard"
                  onclick={() => (selectedRoute = "standard")}
                  ><span class="route-option-heading"
                    ><strong>Standard Fastest Route</strong><b
                      >{routeEta(25, standardRouteFactors(), "B-road")}</b
                    ></span
                  ><span
                    >B-road · {state.roadFacts["Moor Road"]?.wellLit ?
                      "lit"
                    : "unlit"} · {state.roadFacts["Pembroke Road"]?.familiar ?
                      "familiar"
                    : "unfamiliar"}</span
                  ><em
                    >Your predicted time: {routeEta(
                      45,
                      standardRouteFactors(),
                      "B-road",
                    )}</em
                  ></button
                >
                <button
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
                  ><option value="rain">Rain for the whole trip</option><option
                    value="dawn">Dawn / dusk for most of the trip</option
                  ><option value="none">No clear driving-condition match</option
                  ></select
                ></label
              ><button class="screen-button primary" onclick={finishDrive}
                >Finish demo trip</button
              ><button class="text-action" onclick={() => (view = "routes")}
                >End without feedback</button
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
                <button class="screen-button" onclick={() => (view = "routes")}
                  >Skip all</button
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
                  state.tripHistory.push({
                    id: crypto.randomUUID(),
                    route: selectedRoute,
                    unrelated: true,
                    date: new Date().toISOString(),
                  });
                  view = "feedback-road";
                }}
                ><span class="checkmark"></span>Something else (unrelated)</button
              >
              <div class="flow-footer">
                <button
                  class="screen-button"
                  onclick={() => (view = "feedback-road")}>Skip</button
                ><button class="screen-button primary" onclick={submitReason}
                  >Save reason</button
                >
              </div>
            </div>
          {:else if view === "feedback-road"}
            <div class="screen flow-feedback">
              <StatusBar />
              <div class="step-tag">POST-TRIP · MOOR ROAD</div>
              <h2>What made Moor Road slower?</h2>
              <p>
                We predicted {slowRoads[0].prediction}; your trip took {slowRoads[0]
                  .actual}. Select every factor that applied.
              </p>
              {#each roadTypes as type}<button
                  class:checked={selectedReasons.includes(type.key)}
                  class="choice"
                  onclick={() => toggleReason(type.key)}
                  ><span class="checkmark"></span>{type.factor}</button
                >{/each}
              <button
                class:checked={selectedReasons.includes("slowRoad")}
                class="choice slow-road-choice"
                onclick={() => toggleReason("slowRoad")}
                ><span class="checkmark"></span>Something else — mark as slow
                road</button
              >
              <button
                class:checked={selectedReasons.includes("unrelated")}
                class="choice unrelated-choice"
                onclick={() => {
                  selectedReasons =
                    selectedReasons.includes("unrelated") ? [] : ["unrelated"];
                }}
                ><span class="checkmark"></span>Something else (unrelated)</button
              >
              <p class="hint-copy">
                Unrelated issues, like a different driver or car problem, won’t
                change your driving profile.
              </p>
              <div class="flow-footer">
                <button class="screen-button" onclick={() => (view = "routes")}
                  >Skip</button
                ><button
                  class="screen-button primary"
                  onclick={submitRoadFeedback}>Next</button
                >
              </div>
            </div>
          {:else if view === "feedback-fast"}
            <div class="screen flow-feedback">
              <StatusBar />
              <div class="step-tag">POST-TRIP · FASTER ROAD</div>
              <h2>You were quicker on a road</h2>
              <p>
                On the B-road, your trip took {fastRoads[0].actual}, compared
                with {fastRoads[0].prediction} predicted.
              </p>
              <button
                class:checked={selectedReasons.includes("fast")}
                class="choice"
                onclick={() => toggleReason("fast")}
                ><span class="checkmark"></span>Add this to Motorways & fast
                roads</button
              >
              <button
                class:checked={selectedReasons.includes("roadFast")}
                class="choice"
                onclick={() => toggleReason("roadFast")}
                ><span class="checkmark"></span>Add B-road to Your fast roads</button
              >
              <button
                class:checked={selectedReasons.includes("unrelated")}
                class="choice unrelated-choice"
                onclick={() => {
                  selectedReasons =
                    selectedReasons.includes("unrelated") ? [] : ["unrelated"];
                }}
                ><span class="checkmark"></span>Something else (unrelated)</button
              >
              <div class="flow-footer">
                <button class="screen-button" onclick={() => (view = "result")}
                  >Skip</button
                ><button
                  class="screen-button primary"
                  onclick={submitFastFeedback}>Done</button
                >
              </div>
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
                  >{/if}<span
                  >{state.tripHistory.length} feedback item{(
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
              <button class="screen-button danger-button" onclick={resetProfile}
                >Reset profile</button
              ><button class="screen-button" onclick={() => (view = "routes")}
                >Back to routes</button
              >
            </div>
          {:else if view === "edit-category"}
            <div class="screen flow-edit">
              <StatusBar /><button
                class="back-link"
                onclick={() =>
                  (view =
                    settingsCategory === "route-options" ? "routes" : (
                      "profile"
                    ))}>‹ Your Driving Style</button
              >
              <h2>
                {settingsCategory === "route-options" ? "Route options" : (
                  categoryLabel(settingsCategory)
                )}
              </h2>
              {#if settingsCategory === "route-options"}
                {@render SettingInteractive(
                  "Always show both routes",
                  "Show standard and personalised route options.",
                  state.alwaysShowBothRoutes,
                  () => setBothRoutes(!state.alwaysShowBothRoutes),
                )}
              {:else}
                <div class="edit-stat">{countLabel(settingsCategory)}</div>
                {@render SettingInteractive(
                  `Use ${categoryLabel(settingsCategory).toLowerCase()} in routes`,
                  "Turn this evidence on or off for route estimates.",
                  state.categoryEnabled[settingsCategory] !== false,
                  () => toggleCategory(settingsCategory),
                )}
                {#each state.evidenceTrips[settingsCategory] || [] as trip (trip.id)}
                  <div class="evidence-card evidence-row">
                    <span
                      >{trip.note} · {new Date(
                        trip.date,
                      ).toLocaleDateString()}</span
                    ><button
                      class="delete-evidence"
                      onclick={() =>
                        deleteEvidenceTrip(settingsCategory, trip.id)}
                      >Delete</button
                    >
                  </div>
                {/each}
                {#each roadCorrections(settingsCategory) as correction (`${correction.road}-${correction.property}`)}
                  <div class="evidence-card evidence-row">
                    <span
                      ><strong>{correction.road}</strong> · {correction.description}</span
                    ><button
                      class="delete-evidence"
                      onclick={() =>
                        deleteRoadCorrection(
                          correction.road,
                          correction.property,
                        )}>Delete</button
                    >
                  </div>
                {/each}
              {/if}
              <button
                class="screen-button"
                onclick={() =>
                  (view =
                    settingsCategory === "route-options" ? "routes" : (
                      "profile"
                    ))}>Done</button
              >
            </div>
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
  <button class="setting-row interactive-setting" {onclick}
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
