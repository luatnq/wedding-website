# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A vanilla JavaScript wedding invitation website template ("undangan") with two applications: a guest-facing invitation page and an admin dashboard. No frameworks — pure HTML, CSS, and JS with Bootstrap 5. Backend API is separate (not in this repo).

## Commands

```bash
npm install              # Install dependencies
npm run dev              # Dev server at http://localhost:8080 (esbuild serve)
npm run build            # Bundle & minify JS into dist/
npm run build:public     # Build + copy assets/css/dist/html into public/ for deployment
npm run lint:js          # ESLint on js/
npm run lint:css         # Stylelint on css/
npm run lint:html        # HTMLHint on all HTML files
npx madge --circular js  # Check for circular dependencies (runs in CI)
```

There are no tests. CI runs lint + circular dependency check on the `4.x` branch, then deploys to Netlify.

## Architecture

### Entry Points

- **Guest page**: `index.html` → `js/guest.js` → `js/app/guest/guest.js`
- **Admin dashboard**: `dashboard.html` → `js/admin.js` → `js/app/admin/admin.js`

Both entry files are thin IIFE wrappers that call `.init()` and expose the result on `window.undangan`.

### Module Pattern

Every module uses the **IIFE revealing module pattern**: `export const name = (() => { ... return { publicApi }; })();`. Follow this pattern for new modules. Functions are annotated with JSDoc.

### Directory Layout

```
js/
├── guest.js, admin.js         # Bundle entry points
├── app/guest/                  # Guest page logic (video, audio, image, progress)
├── app/admin/                  # Admin dashboard (auth, navbar, settings)
├── app/components/             # Shared UI (comment, gif picker, card, like, pagination)
├── common/                     # Shared utilities (util, theme, language, session, storage, offline)
├── connection/                 # API layer (request builder, DTOs)
└── libs/                       # Third-party wrappers (bootstrap, confetti, loader)
css/
├── guest.css, admin.css        # Page-specific styles
├── animation.css               # CSS animations
└── common.css                  # Shared styles
```

### API & Request Layer

`js/connection/request.js` provides a fluent builder: `request(method, path).token(t).body(b).withCache().send()`. Base URL comes from `<body data-url="...">`. Auth uses JWT tokens (Bearer) or access keys (`x-access-key` header). Caching uses the browser Cache API with TTL.

### Configuration via HTML Data Attributes

The `<body>` element carries runtime config: `data-url` (API base URL), `data-key` (access key), `data-time` (wedding date), `data-audio`, `data-confetti`. Removing `data-url` and `data-key` disables the comment/API features.

### Key Patterns

- **Storage**: `storage(name)` in `js/common/storage.js` wraps localStorage with get/set/has/clear per namespace
- **Session**: `js/common/session.js` manages JWT tokens in sessionStorage with expiration checks
- **Theme**: Light/dark mode toggle with scroll-spy integration (`js/common/theme.js`)
- **Progress**: Resource loading tracker that fires `undangan.progress.done` when all resources (image, video, audio, libs, config, comment) are loaded
- **Offline**: Service worker registration and offline queue support (`js/common/offline.js`)
- **HTML safety**: `util.escapeHtml()` for text content, `util.safeInnerHTML()` using contextual fragments for trusted HTML

## Code Style (enforced by ESLint)

- Semicolons required
- `const` preferred, no `var`
- Strict equality (`===`) only
- No `eval`, no `console.log` (warn/error allowed)
- No nested ternaries (warning)
- `require-await` — don't mark functions async without await
- No circular dependencies (enforced by madge in CI)

## Branches

- `4.x` — main/production branch (CI deploys from here)
- `develop` — active development branch
