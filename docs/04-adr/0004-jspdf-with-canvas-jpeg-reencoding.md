---
status: accepted
date: 2026-05-23
decision-makers: project maintainers
---

# Build PDFs with jsPDF after canvas JPEG re-encoding

## Context and Problem Statement

The PDF must be built in the browser (see [ADR-0003](0003-client-side-only-processing.md)). Phone photos are large, often 4000 to 6000 pixels on the longest edge (comment in `lib/constants.ts`). The PDF should stay a reasonable size. Which library builds the PDF, and should the input images be embedded as they are?

## Decision Drivers

* Output file size controlled by the user's quality choice
* One code path for every accepted input format
* EXIF orientation must be applied before the image is placed

## Considered Options

* jsPDF, with every image re-encoded as JPEG on a canvas first
* Embed the original files without re-encoding
* pdf-lib, a different browser PDF library

## Decision Outcome

Chosen option: "jsPDF, with every image re-encoded as JPEG on a canvas first", because the canvas step applies the orientation and the size cap, and jsPDF adds each JPEG as one page with a predictable size.

### Consequences

* Good, because output size is controlled by the quality preset.
* Good, because one code path covers every accepted input format.
* Bad, because every image is re-encoded as lossy JPEG, even when the input is PNG or GIF.
* Bad, because transparent areas of an input image are likely to be filled with a dark colour when encoded as JPEG (inferred: JPEG has no alpha channel). This is not tested.
* Bad, because a change to the jsPDF API in a major version would affect `lib/pdf-generator.ts`.

### Confirmation

`package.json` lists `jspdf`. `lib/pdf-generator.ts` calls `new jsPDF(...)` and `addImage(..., "JPEG", ...)`, and `lib/image-utils.ts` calls `canvas.toDataURL("image/jpeg", ...)` before each image is added.

## Pros and Cons of the Options

### Embed the original files without re-encoding

* Good, because there is no quality loss from a second encode.
* Bad, because files can be very large, and the EXIF rotation would still need to be applied (inferred).
* Bad, because not every input format can be embedded directly by the PDF library in use (inferred).

### pdf-lib

* Good, because it is another well-known option for building PDFs in JavaScript.
* Bad, because its API and image handling differ from jsPDF, and the team would need to learn them.
* Neutral, because the repository does not say why it was not chosen (inferred: jsPDF was chosen first).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `package.json` (`jspdf`), `lib/pdf-generator.ts`, `lib/image-utils.ts` (comment: "jsPDF handles JPEG most efficiently"), `lib/constants.ts` (`MAX_IMAGE_DIMENSION`), all added in commit `96d2a6d` (2026-05-23). The original reasoning was not recorded; points marked (inferred) are reconstructed.
