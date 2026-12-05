---
status: accepted
date: 2026-05-23
decision-makers: project maintainers
---

# Process all images in the browser

## Context and Problem Statement

The target users bundle receipts, scans and phone photos, which are private. The README and the app promise that images never leave the device. Where should image reading, resizing, encoding and PDF building run?

## Decision Drivers

* Privacy: files must not leave the user's device
* No accounts and no running cost for processing
* A static site must be enough

## Considered Options

* All processing in the browser
* Conversion on a server
* Browser processing with an optional upload path

## Decision Outcome

Chosen option: "All processing in the browser", because it keeps the privacy promise checkable (no endpoint receives files) and removes server cost and accounts.

### Consequences

* Good, because files stay on the device, and the app can be a static site.
* Good, because there is no cost for processing and no accounts.
* Bad, because speed and memory depend on the user's device.
* Bad, because work runs on the main thread (see risk R-03 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because device-specific problems, such as memory limits on phones, cannot be fixed on a server. They need client-side limits.

### Confirmation

Every processing step (EXIF reading, canvas drawing, JPEG encoding, PDF building and download) is in browser code under `lib/` and `hooks/`. The reviewed application files make no network call. A browser developer tools check of the network panel is the practical confirmation (not automated).

## Pros and Cons of the Options

### Conversion on a server

* Good, because stronger tools and more memory are available on a server.
* Bad, because files must be uploaded, and a server must be run and paid for.
* Bad, because the privacy claim would depend on server policy.

### Browser processing with an optional upload path

* Good, because large jobs could go to a server.
* Bad, because there would be two code paths to maintain, and users may not know which path ran.
* Bad, because no such path exists in the repository, and it would break the privacy promise (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `lib/image-utils.ts`, `lib/pdf-generator.ts`, `hooks/use-pdf-generator.ts`, added in commit `96d2a6d` (2026-05-23); the privacy statements in `README.md` and `components/empty-state.tsx`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
