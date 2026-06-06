# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Refine is a React meta-framework for building CRUD-heavy enterprise applications (admin panels, dashboards, internal tools). It provides headless hooks and components for authentication, access control, routing, networking, state management, and i18n.

## Monorepo Structure

- **Package manager**: pnpm v9+ with workspaces
- **Build system**: Lerna + tsup (esbuild-based)
- **Testing**: Vitest with jsdom environment
- **Linting/Formatting**: Biome (JS/TS/JSON), Prettier (markdown)
- **Version management**: Changesets

Key directories:
- `packages/core` - Core framework (@refinedev/core)
- `packages/antd`, `packages/mui`, `packages/mantine`, `packages/chakra-ui` - UI library integrations
- `packages/simple-rest`, `packages/graphql`, `packages/supabase`, etc. - Data providers
- `packages/nextjs-router`, `packages/remix-router`, `packages/react-router` - Router integrations
- `packages/devtools-*` - Devtools infrastructure
- `examples/` - Example applications for testing/integration
- `documentation/` - Docusaurus-based docs site

## Common Commands

```bash
# Install dependencies (builds packages automatically)
pnpm install

# Install without building (faster)
pnpm install --ignore-scripts

# Build specific packages
pnpm build --scope @refinedev/antd
pnpm build:all  # builds all @refinedev/* packages

# Watch mode for development
pnpm dev --scope @refinedev/core --scope @refinedev/antd

# Run tests for specific package
pnpm test --scope @refinedev/core
cd packages/core && pnpm test          # run tests
cd packages/core && pnpm test:watch    # watch mode
cd packages/core && pnpm test:ui       # UI mode

# Linting
pnpm lint           # check all
pnpm lint:fix       # auto-fix
pnpm lint:ci        # CI mode

# Create changeset (required for PRs)
pnpm changeset

# Version packages after changesets
pnpm version-packages

# Documentation development
pnpm dev:docs       # start docs site

# Clean slate (remove all builds, node_modules, lockfiles)
pnpm coffee         # full reinstall and rebuild
```

## Package Architecture

### Core Package (@refinedev/core)

The core exports:
- **Contexts**: `Refine` component wraps the app, provides contexts for data, auth, access control, i18n, notification, live updates, routing, resources
- **Hooks**: Data hooks (`useList`, `useOne`, `useCreate`, etc.), form hooks, navigation hooks, auth hooks
- **Components**: Headless UI components for CRUD pages

Path aliases in core package:
- `@contexts/*`, `@hooks/*`, `@components/*`, `@definitions/*`, `@test/*`

### UI Integration Packages

Each UI package (@refinedev/antd, @refinedev/mui, etc.):
- Exports UI components that wrap core hooks (e.g., `useDataGrid` + DataGrid component)
- Has peer dependencies on the UI library and @refinedev/core
- Uses `@refinedev/ui-tests` for shared test utilities
- Build generates both ESM and CJS outputs with type declarations

### Package Build Pattern

All packages use tsup with similar config:
- Entry: `src/index.tsx`
- Output: ESM (`dist/index.mjs`) + CJS (`dist/index.cjs`)
- Sourcemaps enabled
- Type declarations generated via `../shared/generate-declarations.js`

### Adding Dependencies

```bash
cd packages/core
pnpm add my-new-dep
```

## Testing

Tests are co-located with source files (`.spec.ts`, `.test.ts` files) or in `test/` directories. Each package has its own `vitest.config.mts`.

Test setup files: `test/vitest.setup.ts` (per package)
Mock helpers: `test/dataMocks.ts`, `test/mutation-helpers.ts`

## Commit Convention

Uses conventional commits enforced by commitlint:
```
<type>(scope): <description>
```
Examples: `feat(core): add useAwesome hook`, `fix(antd): resolve table rendering issue`

## Changesets

Required for all PRs that modify packages. Creates a file under `.changeset/` with:
- Package name(s) affected
- Version bump type (major/minor/patch)
- Description linking to the issue

```bash
pnpm changeset
```

Changeset format should include issue link:
```md
---
"@refinedev/core": minor
---

feat: added x feature #ISSUE_ID

Resolves #1234
```