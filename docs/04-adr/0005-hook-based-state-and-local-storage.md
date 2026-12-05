---
status: accepted
date: 2026-05-23
decision-makers: project maintainers
---

# Keep state in hooks and save settings to localStorage

## Context and Problem Statement

The app is one page with three concerns: the image list, the PDF settings and the generation run. The settings should survive a reload. The image list should not, because the README says images are not stored. There is no backend and no global data source. How should state be held, and where should the settings be saved?

## Decision Drivers

* Small state that is local to one page
* Settings persist across reloads with no extra dependency
* Images stay in memory only

## Considered Options

* Three custom React hooks, with settings in `localStorage`
* A global store such as Redux or Zustand
* Save the images in IndexedDB as well

## Decision Outcome

Chosen option: "Three custom React hooks, with settings in `localStorage`", because each concern fits one hook, the page stays short, and `localStorage` keeps the settings without another dependency. Images are not saved, which fits [ADR-0003](0003-client-side-only-processing.md).

### Consequences

* Good, because each hook can be read on its own, and the page is short.
* Good, because settings persist across reloads with no extra dependency.
* Bad, because `localStorage` is synchronous and small. It is not suitable for large data.
* Bad, because stored values are not checked when loaded (risk R-06 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because hooks that grow large could become hard to test. There are no tests today.

### Confirmation

`app/page.tsx` calls `useImageUpload`, `usePdfSettings` and `usePdfGenerator`. `hooks/use-pdf-settings.ts` reads and writes the key `img2pdf:settings:v1`. No global store package is listed in `package.json`.

## Pros and Cons of the Options

### A global store such as Redux or Zustand

* Good, because there is one store and good debugging tools.
* Bad, because it adds a dependency and boilerplate for three small pieces of state.
* Neutral, because it is not used in the repository (inferred: the state is small and local to one page).

### Save the images in IndexedDB as well

* Good, because the list would survive a reload.
* Bad, because it needs large storage and more code, and raises privacy questions about stored photos.
* Neutral, because it is not used (inferred: images are kept only in memory, which fits the privacy goal).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `hooks/use-image-upload.ts`, `hooks/use-pdf-settings.ts`, `hooks/use-pdf-generator.ts`, `lib/constants.ts` (`SETTINGS_STORAGE_KEY`), all added in commit `96d2a6d` (2026-05-23). The original reasoning was not recorded; points marked (inferred) are reconstructed.
