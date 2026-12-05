---
status: accepted
date: 2026-05-23
decision-makers: project maintainers
---

# Build the UI with shadcn/ui, Radix UI and Tailwind CSS

## Context and Problem Statement

The UI needs accessible controls: a select, radio buttons, a tooltip, a progress bar and a toast. It must be responsive and support light and dark themes. The README asks for keyboard navigation and ARIA labels. Which UI approach should the app use?

## Decision Drivers

* Accessible behaviour for select, radio group, tooltip and progress
* Responsive layout and light and dark themes
* Component code the team can edit directly

## Considered Options

* shadcn/ui components on Radix UI primitives, styled with Tailwind CSS
* A component library such as Material UI or Chakra UI
* Plain CSS modules with hand-written components

## Decision Outcome

Chosen option: "shadcn/ui components on Radix UI primitives, styled with Tailwind CSS", because the component code lives in the repository and can be changed directly, Radix gives the accessible behaviour, and Tailwind gives the styling.

### Consequences

* Good, because component code is in the repository and can be changed directly.
* Good, because accessible behaviour comes from Radix.
* Good, because theme colours are CSS variables in `app/globals.css`.
* Bad, because updates to shadcn/ui components are manual, since the code is copied in.
* Bad, because Tailwind CSS v3 is used, and moving to a later major version is a separate task.
* Bad, because styles depend on `tailwind.config.ts`, and a change there can alter many components at once.

### Confirmation

`components.json` is set up for shadcn/ui with CSS variables. Primitives sit in `components/ui/`, and `package.json` lists the `@radix-ui/*` packages, `tailwindcss` 3 and `tailwindcss-animate`.

## Pros and Cons of the Options

### A component library such as Material UI or Chakra UI

* Good, because the complete set of components comes in one package.
* Bad, because the dependency is larger, and styling is harder to match to the app.
* Neutral, because it is not used (inferred: the team wanted components that live in the repository).

### Plain CSS modules with hand-written components

* Good, because there is no framework and full control.
* Bad, because accessible widgets such as select and radio group are hard to write well.
* Neutral, because it is not used (inferred: Radix provides the accessible behaviour).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `components.json`, `tailwind.config.ts`, `components/ui/`, `package.json`, all added in commit `96d2a6d` (2026-05-23). The original reasoning was not recorded; points marked (inferred) are reconstructed.
