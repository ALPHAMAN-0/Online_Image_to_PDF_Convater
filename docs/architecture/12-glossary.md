# 12. Glossary

**Last updated:** 2026-12-05

| Term | Meaning in this project |
| --- | --- |
| ADR | Architecture Decision Record. A short file that records one decision. See the [ADR folder](../adr/README.md). |
| arc42 | The architecture documentation template used in this folder. |
| Base path | The URL prefix for the whole site. Set by `NEXT_PUBLIC_BASE_PATH` for GitHub Pages. |
| Blob | A browser object that holds file data. The generated PDF is a Blob. |
| Blob URL | A temporary `blob:` address for a Blob. Created for previews and released after use. |
| Canvas | A browser drawing surface used to correct, resize and re-encode each image. |
| Client-side | Work that runs in the user's browser, not on a server. |
| Data URL | An image embedded in a string, such as `data:image/jpeg;base64,...`. Used to pass images to jsPDF. |
| EXIF | Metadata stored in photos. This project reads the orientation tag. |
| exifr | The JavaScript library that reads EXIF data. |
| Fit | Image placement mode. Fit to page keeps the aspect ratio. Stretch fills the page. Original size places the image at its pixel size. |
| jsPDF | The JavaScript library that builds PDF files in the browser. |
| Margin | Space left empty around the image on each page. Options are none, small, medium and large (0, 10, 20 and 30 mm). |
| Page geometry | The width, height and orientation of one PDF page. Computed from the page size, orientation and image size. |
| Quality preset | One of low, medium or high. Sets the JPEG quality and the longest edge. |
| Radix UI | Unstyled accessible UI primitives used by the shadcn/ui components. |
| RTM | Requirements traceability matrix. See [the matrix](../requirements/traceability-matrix.md). |
| shadcn/ui | A set of UI components that are copied into the project and styled with Tailwind CSS. |
| Static export | A build that writes plain HTML, JavaScript and CSS files, with no server needed. |
| Object URL | Another name for a blob URL. |
| Tailwind CSS | A utility-first CSS framework. Version 3 is used here. |
| Toast | A short message shown on screen, from the sonner library. |
| `localStorage` | Browser storage that keeps values after the page is closed. |
| dnd-kit | The drag and drop library used to reorder the image cards. |
| react-dropzone | The library that provides the drop zone for file uploads. |
