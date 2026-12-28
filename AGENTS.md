# Repository Guidelines

## Project Structure & Module Organization

This repository contains ViViet, a multilingual Vietnamese food application. The Next.js App Router application lives in `project/`:

- `app/`: pages, layouts, API routes, and global styles.
- `components/`: shared React components; `components/ui/` contains UI primitives.
- `hooks/` and `lib/`: hooks, dish data, translations, authentication, and persistence helpers.
- `public/`: food images, icons, and translation JSON files.
- `scripts/` and `qr-codes/`: translation/QR utilities and generated QR images.
- `supabase/schema.sql`: database setup for hosted persistence.

Product requirements and diagrams live in the root `PRD/` directory. No automated test suite is currently configured.

## Build, Test, and Development Commands

Run application commands from `project/`. Use pnpm, as declared in `package.json`.

- `pnpm install`: install dependencies.
- `pnpm dev`: start the local Next.js development server.
- `pnpm build`: create the production build.
- `pnpm start`: serve an existing production build.
- `pnpm exec tsc --noEmit`: check TypeScript independently. This is necessary because `next.config.mjs` currently allows builds with type errors.

Both npm and pnpm lockfiles exist; avoid unrelated lockfile churn when changing dependencies.

## Coding Style & Naming Conventions

Follow existing TypeScript/TSX conventions: two-space indentation, double quotes, and no semicolons. TypeScript strict mode is enabled. Use PascalCase for component exports, camelCase for functions and variables, and kebab-case filenames such as `dish-card.tsx` and `use-speech.ts`. Prefer `@/` imports for project-local modules. Keep styling consistent with Tailwind CSS and existing UI primitives. No ESLint or Prettier configuration is currently present.

## Testing Guidelines

Run the production build and independent type check before submitting changes. Manually verify affected flows, including language switching, dish navigation, mobile layout, theme switching, and admin access where relevant. Document checks and any failures in the pull request. No coverage threshold or test naming convention is established.

## Commit & Pull Request Guidelines

Recent commits use short, task-focused Vietnamese descriptions without a consistent Conventional Commits prefix. Keep commits focused and describe the behavior changed. Pull requests should explain the change, link relevant issues or requirements, list validation performed, and include screenshots for visual changes.

## Security & Configuration

Copy `project/.env.example` to `project/.env.local` for local configuration. Never commit credentials. Set a nondefault `ADMIN_PIN` for deployment and keep `SUPABASE_SECRET_KEY` server-side. Apply `supabase/schema.sql` when enabling Supabase persistence.
