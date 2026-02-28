# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start development server on localhost:3000
npm run build    # Build for production
npm run lint     # Run ESLint
npm run test     # Run all tests with Vitest (watch mode)
npx vitest run   # Run tests once (CI mode)
npx vitest run tests/components/Navbar.test.tsx  # Run a single test file
```

## Architecture

**Pocket Heist** is a Next.js 16 app using the App Router with React 19.

### Route Groups

- `app/(public)/` — Unauthenticated pages: home (`/`), login, signup, preview
- `app/(dashboard)/` — Protected pages: heists list, create, and `[id]` detail view

### Styling

- **Tailwind CSS v4** via PostCSS — utility classes in JSX
- **CSS Modules** for component-scoped styles (e.g., `Navbar.module.css`)
- **Theme tokens** defined in `app/globals.css` as CSS variables:
  - `--primary`: #C27AFF, `--secondary`: #FB64B6, `--dark`: #030712, `--light`: #0A101D, `--success`: #05DF72, `--error`: #FF6467

### Components

Components live in `components/` with barrel exports via `index.ts`. The `@/*` path alias resolves to the project root.

### Testing

Vitest + React Testing Library with jsdom. Tests are in `tests/`. The `vitest.setup.ts` imports `@testing-library/jest-dom/vitest` matchers — no manual imports needed in test files. Vitest globals (`describe`, `it`, `expect`) are enabled without imports.
