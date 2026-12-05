# ADR-0005: Keep state in hooks and save settings to localStorage

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app is one page with three concerns: the image list, the PDF settings and the generation run. The settings should survive a reload. The image list should not, because the README says images are not stored. There is no backend and no global data source.

## Decision
We keep each concern in a custom React hook: `useImageUpload`, `usePdfSettings` and `usePdfGenerator`. The page calls the hooks and passes the results to components. The settings are saved to `localStorage` under the key `img2pdf:settings:v1`.

## Alternatives Considered
### Alternative 1: A global store such as Redux or Zustand
- **Pros**: One store. Good tools for debugging.
- **Cons**: Extra dependency and boilerplate for three small pieces of state.
- **Why not**: Not used in the repository. (inferred) The state is small and local to one page.

### Alternative 2: Save the images in IndexedDB as well
- **Pros**: The list would survive a reload.
- **Cons**: Large storage, more code, and privacy questions about stored photos.
- **Why not**: (inferred) Not used. The images are kept only in memory, which fits the privacy goal in [ADR-0003](0003-client-side-only-processing.md).

## Consequences
### Positive
- Each hook can be read on its own. The page is short.
- Settings persist across reloads with no extra dependency.

### Negative
- `localStorage` is synchronous and small. It is not suitable for large data.
- Stored values are not checked when loaded (risk R-06 in [section 11](../architecture/11-risks-and-technical-debt.md)).

### Risks
- Hooks that grow large could become hard to test. There are no tests today.
