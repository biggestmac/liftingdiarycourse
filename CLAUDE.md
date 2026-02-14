# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm start        # Start production server
npm run lint     # Run ESLint
```

No test framework is configured yet.

## Architecture

This is a Next.js 15 app using the **App Router** with React 19, TypeScript, and Tailwind CSS v4.

**Entry points:**
- `src/app/layout.tsx` — Root layout: metadata, Geist font setup, wraps all routes
- `src/app/page.tsx` — Home route (`/`)
- `src/app/globals.css` — Global styles, Tailwind import, CSS theme variables for light/dark mode

**Path alias:** `@/*` resolves to `./src/*`

**Styling:** Tailwind CSS v4 via PostCSS. Dark mode handled through `prefers-color-scheme` media query with CSS variables defined in `globals.css`.

The project is a course starter — only the default Create Next App scaffold exists so far.
