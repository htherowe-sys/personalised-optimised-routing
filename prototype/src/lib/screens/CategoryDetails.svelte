<script>
  import StatusBar from "../components/StatusBar.svelte";

  let {
    title,
    summary,
    count,
    note,
    resetLabel,
    trips = [],
    onBack,
    onDelete,
    onReset,
    onDone,
  } = $props();

  function minutes(value) {
    const number = Number.parseFloat(value);
    return Number.isFinite(number) ? number : 0;
  }

  function barWidth(value) {
    const values = trips.flatMap((trip) => [
      minutes(trip.maps),
      minutes(trip.actual),
    ]);
    const max = Math.max(1, ...values);
    return `${Math.max(12, Math.round((minutes(value) / max) * 116))}px`;
  }
</script>

<div class="screen category-details">
  <StatusBar />
  <button class="category-back" onclick={onBack}>‹ Your Driving Style</button>
  <h2>{title}</h2>
  <p class="category-subtitle">
    Maps’ prediction vs how long you actually took
  </p>

  <section class="category-summary">
    <span>Across your counted trips</span>
    <strong>{summary}</strong>
    <small><b>{count}</b> {count === 1 ? "trip" : "trips"} counted</small>
  </section>

  <p class="category-note">
    Delete any trip that wasn’t typical. Deleted trips are removed from this
    setting and its calculation.
  </p>

  {#if trips.length}
    <div class="category-trip-list">
      {#each trips as trip (trip.id)}
        <article class="category-trip-card">
          <header>
            <div>
              <h3>{trip.route}</h3>
              <p>{trip.note || "Counted trip"}</p>
            </div>
            <button class="delete-trip" onclick={() => onDelete(trip.id)}
              >Delete</button
            >
          </header>
          <div class="time-comparison">
            <span>Maps</span><i
              class="time-bar maps-bar"
              style={`width:${barWidth(trip.maps)}`}
            ></i><small>{trip.maps}</small>
          </div>
          <div class="time-comparison">
            <span>You</span><i
              class="time-bar actual-bar"
              style={`width:${barWidth(trip.actual)}`}
            ></i><small class="actual-time">{trip.actual}</small>
          </div>
        </article>
      {/each}
    </div>
  {:else}
    <div class="category-empty">
      No trips counted yet. Trips will appear here when your profile learns from
      a drive.
    </div>
  {/if}

  <div class="category-actions">
    <button class="category-reset" onclick={onReset}>{resetLabel}</button>
    <button class="category-done" onclick={onDone}>Done</button>
  </div>
</div>
