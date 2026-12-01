# Driving Style

Prose word count: 359.

A mobile-first prototype for learning route preferences from trip feedback. It demonstrates the proposed experience locally and is not a live navigation service.

## Project status

- **Implemented:** route choice, profile settings, trip feedback, evidence updates, trip history, and an on-device review list. Profile data persists in browser local storage.
- **Simulated:** sample roads, trip times, and driving conditions use demo data and a scenario selector.
- **Planned:** live GPS / map / traffic / weather data, backend accounts and sync, remote developer review, and LLM-based text classification.

## Technology and AI

- **Stack:** Svelte 5, Vite 6, JavaScript, CSS, pnpm, and browser local storage.
- **Development tools:** OpenAI Codex (GPT-6) helped translate Figma screens into Svelte. The Figma MCP supplied frame details and screenshots to Codex. Figma was used entirely myself.
- **At runtime:** no AI model or API is used. Free text is matched locally with keyword / regular-expression rules and unmatched notes stay on this device. A future LLM provider and model are undecided but would be based on cost, accuracy, and efficiency.

## Run and inspect

Requires Node.js and pnpm. Install dependencies and start the Vite server:

```sh
pnpm install
pnpm dev
```

Open the local URL shown in the terminal. Select a route, start a demo drive, choose a condition, then select **Finish demo trip**. Visit the driving profile to inspect settings and saved evidence. Run `pnpm build` for a production build. No API keys are needed.

## Development record

- **Design:** translated the Figma screens into a mobile interface with reusable Svelte components.
- **Functionality:** added route choice, profile toggles, feedback, evidence updates, and local persistence to make the prototype flow work end to end.
- **Reliability and refinement:** 
  - Tied feedback to one trip to prevent duplicate history entries
  - Matched the check-in screen to Figma (a difficult screen to program in CSS etc, so started with a simplified version)
  - Added exclusive unrelated feedback, accurate progress labels, and animated route selection.
- **Checks:** `pnpm build` succeeds. Browser walkthroughs checked route selection, feedback progress, unrelated-choice disabling, and returning to the app after check-in.

## Additional files

- [System diagram](diagrams/system-diagram.pdf) marks implemented, simulated, and planned components.
- `src/` is the current app. `v1/`, `v2/`, and `v3/` are earlier screen iterations.
