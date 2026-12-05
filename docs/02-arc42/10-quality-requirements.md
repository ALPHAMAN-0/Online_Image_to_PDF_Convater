# 10. Quality requirements

No numeric targets (speed, file size, memory) are written in the repository. The scenarios below describe the expected behaviour in words. None of them is measured, and no test checks them.

## Quality tree

```mermaid
flowchart LR
    q["Quality of the converter"] --> priv["Security and privacy"]
    q --> usab["Usability"]
    q --> perf["Performance efficiency"]
    q --> port["Portability"]
    q --> maint["Maintainability"]
    priv --> QS01["QS-01 no upload of user files"]
    usab --> QS02["QS-02 keyboard reorder"]
    usab --> QS03["QS-03 rejected file is reported"]
    perf --> QS04["QS-04 page stays responsive"]
    port --> QS07["QS-07 sub-path deploy"]
    maint --> QS06["QS-06 new page size"]
    q --> rel["Reliability"]
    rel --> QS05["QS-05 settings restored"]
```

## Quality scenarios

Each scenario is written as source, stimulus and response. The measure is `Target not defined` for every scenario, because the repository states no number.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Security and privacy | The user generates a PDF from ten photos. No file leaves the browser, and the only output is the download. | Target not defined. Checked by code reading only. Could be checked in browser developer tools. No automated check. | [NFR-01](../05-rtm/README.md#non-functional-requirements) |
| QS-02 | Usability | The user reorders images with the keyboard. The page number on each card follows the new order, and the PDF follows it too. | Target not defined. Checked by code reading only. | [FR-04](../05-rtm/README.md#functional-requirements) |
| QS-03 | Usability | The user drops a file that is not an image. The file is not added, and the user is told about it. | Target not defined. Checked by code reading only. Dropped files that the zone rejects are not reported (see [R-05](11-risks-and-technical-debt.md)). | [FR-02](../05-rtm/README.md#functional-requirements) |
| QS-04 | Performance efficiency | The user converts a set of large phone photos on a low-end device. The page keeps responding while the progress bar moves. | Target not defined. Not checked. Work runs on the main thread (see [R-03](11-risks-and-technical-debt.md)). | [FR-12](../05-rtm/README.md#functional-requirements) |
| QS-05 | Reliability | The user returns to the page after closing it. The page size, margin, fit, quality and file name are restored. | Target not defined. Checked by code reading only. | [FR-15](../05-rtm/README.md#functional-requirements) |
| QS-06 | Maintainability | A developer adds a new page size. Changes are needed only in the constants, the settings hook, the PDF generator and the settings panel. | Target not defined. Documented in [ARCHITECTURE.md](../../ARCHITECTURE.md). | None in the RTM. Maintainability is an `(inferred)` goal, see [section 1](01-introduction-and-goals.md). |
| QS-07 | Portability | The owner deploys the app to a sub-path of GitHub Pages. The build uses the repository name as the base path, and the assets load. | Target not defined. The build step runs in the deploy workflow. It was not run for this document. | [NFR-05](../05-rtm/README.md#non-functional-requirements) |

## Quality checks available

| Check | Command or file | Run by the deploy workflow? |
|-------|-----------------|-----------------------------|
| Lint | `npm run lint` (ESLint with the Next.js core web vitals config) | No |
| Type check | `npm run type-check` (`tsc --noEmit`) | No |
| Build | `npm run build` | Yes |
| Automated tests | None | Not applicable: no test suite exists. |

The Next.js build runs its own type and lint checks by default (inferred from the Next.js default behaviour, not from the repository).

**Evidence:** `package.json`, `.github/workflows/deploy.yml`, `ARCHITECTURE.md`, `README.md`.
