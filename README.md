# Patient Management App

A single-screen FHIR R4 Patient CRUD and search interface built with **Vite**, **Svelte (TypeScript)**, **Axios**, and **Tailwind CSS**, configured for the public **HAPI FHIR R4** sandbox (`https://hapi.fhir.org/baseR4`) by default, a custom FHIR server via `VITE_FHIR_BASE_URL`, or a built-in **Demo Mode** for reliable browser walkthroughs.

A Svelte, TypeScript, and Vite web application for searching, sorting, paginating, creating, updating, and deleting HL7 FHIR R4 `Patient` resources, with automatic fallback to a seeded Demo Mode.

**Live Demo:** [https://fhir-patient-management.bolt.host/](https://fhir-patient-management.bolt.host/)

## Tech Stack & Architecture

- **Frontend:** Svelte (TypeScript) compiled with Vite and styled with Tailwind CSS + Svelte-inspired warm stone/orange styling
- **HTTP Client:** Axios (`Content-Type: application/fhir+json` for `POST`/`PUT`, `Cache-Control: no-cache` on `GET` bundle fetches, `12000ms` request timeout)
- **FHIR Server & Demo Mode:** Defaults to `https://hapi.fhir.org/baseR4/Patient` (`VITE_FHIR_BASE_URL` override supported, e.g., `http://localhost:8080/fhir`), paired with a **Demo Mode (Seeded)** option (`12` sample FHIR R4 patients persisted in `localStorage` with a **Reset Sample Data** button) and automatic fallback when the live endpoint times out, fails on network, or returns a `5xx` error
- **Layout:** Single-screen **Patient Management App** interface combining mode controls, Create/Update form controls, Search/Sort/Pagination controls, status/error/fallback banners, and a patient table leading with **Patient ID** (with truncated display and full-ID hover tooltip), followed by **First & Last Name**, **Gender** badges, **Date of Birth**, **Phone**, and **Actions** (`Edit` and `Delete` with inline confirmation)

## Screenshots

- **Live FHIR Endpoint:** ![Live FHIR Endpoint](./src/assets/live-FHIR-endpoint.png)
- **Demo Mode (Seeded):** ![Demo Mode Seeded](./src/assets/Demo-Mode-seeded.png)

## FHIR Search, Sorting & Pagination

### Search Parameters

- **Name search (`name`):** Queries FHIR `Patient` resources matching the submitted first or last name (`name:missing=false` is always included on initial live queries), or filters matching patient names in Demo Mode.
- **Phone search (`telecom`):** Queries FHIR `Patient` telecom entries matching the submitted phone number, or matches raw/digit-normalized phone values in Demo Mode.
- **Draft vs. Active Search State:** Typing in the inputs updates draft values (`searchName`, `searchPhone`). Submitting the search form commits `activeSearchName` and `activeSearchPhone`, displays an active filter banner, and resets pagination to page `1`. Clicking **Clear** (or **Reset**) resets both draft and active search values and reloads the list.

### Sorting (`_sort`)

Supports server-side FHIR `_sort` parameters (and matching client-side ordering in Demo Mode) via the sort dropdown or clickable column headers (**First & Last Name** and **Date of Birth**):

- `family,given` — Name ascending (`↑`)
- `-family,-given` — Name descending (`↓`)
- `birthdate` — Birth date ascending (`↑`)
- `-birthdate` — Birth date descending (`↓`)
- `-_lastUpdated` — Most recently updated records first

Changing `_sort` or `_count` (`15`, `25`, or `50` records fetched per FHIR bundle page) resets pagination to page `1`.

### Filtered Page Accumulation & Bundle Pagination

- The table targets up to **10 visible rows** (`targetRows = 10`) per UI page after client-side filtering.
- In live FHIR mode, because the public sandbox contains blank or synthetic entries, `loadPatients` follows FHIR `Bundle.link` (`next` / `previous`) URLs across up to `20` pages per step (`maxPagesPerStep = 20`) until `10` non-excluded patients are collected or no further bundle link exists. In Demo Mode, pagination steps through the filtered, sorted seeded records directly.
- A monotonic request counter (`loadSeq`) ignores out-of-order or superseded responses when searches, sorts, or page steps change rapidly.

## Client-Side Noise Filtering (`isExcludedTestOrBlank`)

Records returned by the FHIR server (and Demo Mode dataset) are filtered before display to remove blanks and synthetic/test noise:

1. **Required Name Parts:** Excludes any patient missing a first/given name or last/family name (falling back to parsing `name[0].text` when structured `given`/`family` fields are absent).
2. **Minimum Letter Count:** Requires at least two Unicode letters in the combined name.
3. **Synthetic & Test Patterns:** Excludes names matching patterns such as `synthetic`, `same-state`, `test`, `perftest`, `testgiven`, `testfamily`, `oic-given`, `oic-family`, `pilottest`, `medassist`, `dummy`, `fake`, `sample`, `mock`, or ISO timestamp fragments (`YYYY-MM-DDtHH`).
4. **Token Shape Rules (Non-Search Mode):** When browsing without an active search query, excludes name tokens containing digits (`/\d/`), fewer than 2 letters after trimming edge punctuation, or 2 or more hyphens.
5. **Search-Relaxed Mode:** When `activeSearchName` or `activeSearchPhone` is set, token-shape rules (`strictSearch = true`) are relaxed so matching records are not inadvertently hidden, while blank and synthetic/test entries remain excluded.

## Form Validation & CRUD Behavior

### Client-Side Validation (`validateForm`)

- **First Name & Last Name:** Required (trimmed non-empty strings).
- **Gender:** Required; must be one of `male`, `female`, `other`, or `unknown`.
- **Date of Birth (`birthDate`):**
  - Required and must match `YYYY-MM-DD`.
  - Cannot be in the future; compared against local today (`getLocalTodayIso()`) and also constrained on `<input type="date" max={...}>`.
  - When opening an existing patient in **Edit** mode (`startEdit`), existing `birthDate` values are normalized with `.slice(0, 10)` so full ISO timestamps (such as `...Z`) populate the date picker cleanly without storing time/Zulu suffixes on save.
- **Phone Number (`phone`):**
  - **Required** when creating a new patient, or when editing a patient that already had a phone number on load (`hadPhoneOnLoad = true`).
  - **Optional** when editing an existing server patient that did not have a phone number on load (`hadPhoneOnLoad = false`), allowing updates to other fields without fabricating a phone number.
  - Whenever a phone number is provided, it must contain **7 to 15 digits** (`\D` stripped).

### Create (`POST`), Update (`PUT`), Delete (`DELETE`) & Error Handling

- **Create (`POST /Patient` or Demo Store):** Sends a FHIR `Patient` JSON resource containing `resourceType: "Patient"`, `name`, `gender`, `birthDate`, and optional `telecom` (`system: "phone"`), or prepends a newly assigned ID in Demo Mode.
- **Update (`PUT /Patient/{id}` or Demo Store):** Loads the patient into the form (with smooth scroll, active row highlight, and `Escape` key cancel support), preserves existing `id`, additional `name` entries, and non-phone `telecom` entries, and sends the updated resource to `/Patient/{id}` (or updates the record in Demo Mode).
- **Delete (`DELETE /Patient/{id}` or Demo Store):** Supports inline **Delete → Confirm / Cancel** per row, sending `DELETE /Patient/{id}` in live FHIR mode (stepping back a page if the last row on a higher page is removed) or removing the record from the local store in Demo Mode.
- **Server & Network Error Parsing (`formatFhirError`):** Inspects Axios responses and extracts FHIR `OperationOutcome` `issue` messages (`diagnostics`, `details.text`, or `code`) alongside the HTTP status code, or reports network errors when no response is received.

---

## Svelte + TS + Vite Template Reference

This template should help get you started developing with Svelte and TypeScript in Vite.

### Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Svelte](https://marketplace.visualstudio.com/items?itemName=svelte.svelte-vscode).

### Need an official Svelte framework?

Check out [SvelteKit](https://github.com/sveltejs/kit#readme), which is also powered by Vite. Deploy anywhere with its serverless-first approach and adapt to various platforms, with out of the box support for TypeScript, SCSS, and Less, and easily-added support for mdsvex, GraphQL, PostCSS, Tailwind CSS, and more.

### Technical considerations

**Why use this over SvelteKit?**

- It brings its own routing solution which might not be preferable for some users.
- It is first and foremost a framework that just happens to use Vite under the hood, not a Vite app.

This template contains as little as possible to get started with Vite + TypeScript + Svelte, while taking into account the developer experience with regards to HMR and intellisense. It demonstrates capabilities on par with the other `create-vite` templates and is a good starting point for beginners dipping their toes into a Vite + Svelte project.

Should you later need the extended capabilities and extensibility provided by SvelteKit, the template has been structured similarly to SvelteKit so that it is easy to migrate.

**Why `global.d.ts` instead of `compilerOptions.types` inside `jsconfig.json` or `tsconfig.json`?**

Setting `compilerOptions.types` shuts out all other types not explicitly listed in the configuration. Using triple-slash references keeps the default TypeScript setting of accepting type information from the entire workspace, while also adding `svelte` and `vite/client` type information.

**Why include `.vscode/extensions.json`?**

Other templates indirectly recommend extensions via the README, but this file allows VS Code to prompt the user to install the recommended extension upon opening the project.

**Why enable `allowJs` in the TS template?**

While `allowJs: false` would indeed prevent the use of `.js` files in the project, it does not prevent the use of JavaScript syntax in `.svelte` files. In addition, it would force `checkJs: false`, bringing the worst of both worlds: not being able to guarantee the entire codebase is TypeScript, and also having worse typechecking for the existing JavaScript. In addition, there are valid use cases in which a mixed codebase may be relevant.

**Why is HMR not preserving my local component state?**

HMR state preservation comes with a number of gotchas! It has been disabled by default in both `svelte-hmr` and `@sveltejs/vite-plugin-svelte` due to its often surprising behavior. You can read the details in [the svelte-hmr documentation](https://github.com/rixo/svelte-hmr#svelte-hmr).

If you have state that's important to retain within a component, consider creating an external store which would not be replaced by HMR.

```ts
// store.ts
// An extremely simple external store
import { writable } from 'svelte/store'
export default writable(0)

