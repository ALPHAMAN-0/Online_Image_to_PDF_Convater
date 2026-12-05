# ADR-0003: Process all images in the browser

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The README and the app say that images never leave the device. The target users bundle receipts, scans and phone photos, which are private. The repository has no backend, no database and no environment variables for secrets. Every processing step (reading EXIF, drawing on a canvas, encoding JPEG and building the PDF) is written in browser code.

## Decision
We do all image work in the browser: upload checks, EXIF reading, resizing, JPEG encoding, PDF building and download. No file is sent to a server.

## Alternatives Considered
### Alternative 1: Convert on a server
- **Pros**: Stronger tools are available on a server. Work is not limited by the user's device.
- **Cons**: Files must be uploaded. A server must be run and paid for. Privacy claims must be backed by server policy.
- **Why not**: The privacy promise and the free, no-account model are the main product goals in the README.

### Alternative 2: Browser processing with an optional upload path
- **Pros**: Large jobs could go to a server.
- **Cons**: Two code paths to maintain. Users may not know which path ran.
- **Why not**: (inferred) No such path exists in the repository. It would break the privacy promise.

## Consequences
### Positive
- Files stay on the device. The app can be a static site.
- No cost for processing and no accounts.

### Negative
- Speed and memory depend on the user's device.
- Work runs on the main thread (see risk R-03 in [section 11](../architecture/11-risks-and-technical-debt.md)).

### Risks
- Device-specific problems, such as memory limits on phones, cannot be fixed on a server. They need client-side limits.
