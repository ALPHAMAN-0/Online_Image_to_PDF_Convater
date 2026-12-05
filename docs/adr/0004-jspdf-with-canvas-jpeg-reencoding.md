# ADR-0004: Build PDFs with jsPDF after canvas JPEG re-encoding

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The PDF must be built in the browser (see [ADR-0003](0003-client-side-only-processing.md)). Phone photos are large, often 4000 to 6000 pixels on the longest edge, according to the comment in `lib/constants.ts`. The PDF should stay a reasonable size. The code comment in `lib/image-utils.ts` says jsPDF handles JPEG most efficiently.

## Decision
We build the PDF with jsPDF. Every image is first drawn on a canvas, corrected for orientation, resized to the quality preset's longest edge and encoded as JPEG. jsPDF then adds each JPEG as one page.

## Alternatives Considered
### Alternative 1: Embed the original files without re-encoding
- **Pros**: No quality loss from a second encode.
- **Cons**: Files can be very large. Not every input format can be embedded directly by the PDF library in use. (inferred)
- **Why not**: (inferred) Sizes would be too big, and the EXIF rotation would still need to be applied.

### Alternative 2: A different browser PDF library, such as pdf-lib
- **Pros**: Another well-known option for building PDFs in JavaScript.
- **Cons**: Its API and image handling differ from jsPDF. The team would need to learn them.
- **Why not**: The repository does not say. (inferred) jsPDF was chosen first and is listed in `package.json`.

## Consequences
### Positive
- Output size is controlled by the quality preset.
- One code path covers every accepted input format.

### Negative
- Every image is re-encoded as lossy JPEG, even when the input is PNG or GIF.
- Transparent areas of an input image are likely to be filled with a dark colour when encoded as JPEG (inferred: JPEG has no alpha channel). This is not tested.

### Risks
- Changes to the jsPDF API in a major version would affect the generator in [lib/pdf-generator.ts](../../lib/pdf-generator.ts).
