# 10. Quality requirements

**Last updated:** 2026-12-05

No numeric targets (speed, file size, memory) are written in the repository. The scenarios below describe the expected behaviour in words. They are not measured, and no test checks them.

## Quality tree

```mermaid
flowchart TD
    q["Quality of the converter"] --> priv["Privacy"]
    q --> usab["Usability"]
    q --> perf["Performance"]
    q --> port["Portability"]
    q --> maint["Maintainability"]
    priv --> p1["No upload of user files"]
    usab --> u1["Keyboard and screen reader support"]
    usab --> u2["Responsive layout"]
    usab --> u3["Clear error messages"]
    perf --> f1["Images capped by quality preset"]
    perf --> f2["Blob URLs released"]
    port --> o1["Static export with base path"]
    maint --> m1["Hooks, lib and components separated"]
    maint --> m2["Options kept in constants file"]
```

## Quality scenarios

| ID | Quality | Scenario | Expected response | How it is checked today |
| --- | --- | --- | --- |
| QS-01 | Privacy | The user generates a PDF from ten photos. | No file leaves the browser. The only output is the download. | Code reading only. Could be checked in browser developer tools. No automated check. |
| QS-02 | Usability | The user reorders images with the keyboard. | The page number on each card follows the new order, and the PDF follows it too. | Code reading only. |
| QS-03 | Usability | The user drops a file that is not an image. | The file is not added. The user is told about it. | Code reading only. See risk R-05 in [section 11](11-risks-and-technical-debt.md). |
| QS-04 | Performance | The user converts a set of large phone photos on a low-end device. | The page keeps responding while the progress bar moves. | Not checked. Work runs on the main thread. See risk R-03. |
| QS-05 | Reliability | The user returns to the page after closing it. | The chosen page size, margin, fit, quality and file name are restored. | Code reading only. |
| QS-06 | Maintainability | A developer adds a new page size. | Changes are needed only in the constants, the settings hook, the PDF generator and the settings panel. | Documented in [ARCHITECTURE.md](../../ARCHITECTURE.md). |
| QS-07 | Portability | The owner deploys the app to a sub-path of GitHub Pages. | The build uses the repository name as base path and the assets load. | Build step in the deploy workflow. Not run for this document. |

## Quality checks available

| Check | Command or file | Run by the deploy workflow? |
| --- | --- | --- |
| Lint | `npm run lint` (ESLint with the Next.js core web vitals config) | No |
| Type check | `npm run type-check` (`tsc --noEmit`) | No |
| Build | `npm run build` | Yes |
| Automated tests | None | Not applicable: no test suite exists. |

The Next.js build runs its own type and lint checks by default (inferred from the Next.js default behaviour, not from the repository).
