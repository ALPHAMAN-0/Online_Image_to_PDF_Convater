# ADR-0006: Build the UI with shadcn/ui, Radix UI and Tailwind CSS

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The UI needs accessible controls: a select, radio buttons, a tooltip, a progress bar and a toast. It must be responsive and support light and dark themes. The README asks for keyboard navigation and ARIA labels. The `components.json` file is set up for shadcn/ui, with Tailwind CSS and CSS variables.

## Decision
We use shadcn/ui components, stored in `components/ui/`. They are built on Radix UI primitives and styled with Tailwind CSS v3 and the `tailwindcss-animate` plugin. Icons come from lucide-react.

## Alternatives Considered
### Alternative 1: A component library such as Material UI or Chakra UI
- **Pros**: Complete set of components in one package.
- **Cons**: Larger dependency. Styling is harder to match to the app.
- **Why not**: (inferred) Not used. The team wanted components that live in the repository and can be edited directly.

### Alternative 2: Plain CSS modules with hand-written components
- **Pros**: No framework. Full control.
- **Cons**: Accessible widgets such as select and radio group are hard to write well.
- **Why not**: (inferred) Radix provides the accessible behaviour, and shadcn/ui gives the styling starting point.

## Consequences
### Positive
- Component code is in the repository and can be changed directly.
- Accessible behaviour comes from Radix.
- Theme colours are CSS variables in `app/globals.css`.

### Negative
- Updates to shadcn/ui components are manual, because the code is copied in.
- Tailwind CSS v3 is used. Moving to a later major version is a separate task.

### Risks
- Styles depend on the Tailwind configuration in `tailwind.config.ts`. A change there can alter many components at once.
