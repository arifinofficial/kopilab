# AGENTS.md

This file contains guidelines for AI coding agents working in the kopilab monorepo.

## Project Overview

kopilab (formerly bhvr) is a full-stack TypeScript monorepo with:
- **Client**: React + Vite + TanStack Router + TailwindCSS
- **Server**: Hono backend (running on Bun)
- **Shared**: Shared TypeScript types and utilities

Package Manager: **Bun** (v1.2.4+)
Build System: **Turbo** (for monorepo orchestration and caching)

## Build, Lint, Test Commands

### Root Level (All Workspaces)

```bash
# Development
bun run dev                 # Run all workspaces in watch mode
bun run dev:client          # Run only client (Vite dev server on port 5173)
bun run dev:server          # Run only server (Hono on port 3000)

# Build
bun run build               # Build all workspaces with Turbo
bun run build:client        # Build only React frontend
bun run build:server        # Build only Hono backend

# Quality Checks
bun run lint                # Lint all workspaces
bun run type-check          # Type check all workspaces
bun run test                # Run tests across all workspaces
```

### Workspace-Specific Commands

**Client** (`client/` directory):
```bash
bun run dev                 # Start Vite dev server
bun run build               # Build for production (tsc + vite build)
bun run lint                # Run ESLint
bun run preview             # Preview production build
```

**Server** (`server/` directory):
```bash
bun run dev                 # Start Hono server with watch mode
bun run build               # Compile TypeScript (tsc)
```

**Shared** (`shared/` directory):
```bash
bun run dev                 # Watch mode TypeScript compilation
bun run build               # Compile TypeScript types
```

### Running Tests

**Note**: No test framework is currently configured. When adding tests:
- Use Vitest for the client (configured in `vitest.config.ts`)
- Use Bun's built-in test runner for server/shared
- To run a single test file: `bun test path/to/test-file.test.ts`

## Code Style Guidelines

### Import Organization

1. **External imports first** (grouped by category):
   ```typescript
   // React/framework
   import { StrictMode } from "react";
   import { RouterProvider, createRouter } from "@tanstack/react-router";
   
   // Third-party libraries
   import { Hono } from 'hono';
   import { cors } from 'hono/cors';
   ```

2. **Internal imports second** (using path aliases):
   ```typescript
   // Client imports (use @/ alias)
   import { cn } from "@/lib/utils";
   import { Button } from "@/components/ui/button";
   import beaver from "@/assets/beaver.svg";
   ```

3. **Shared types imports**:
   ```typescript
   // Client side: use bare "shared" module
   import type { ApiResponse } from "shared";
   
   // Server side: use "shared/dist"
   import type { ApiResponse } from 'shared/dist';
   ```

4. **Type-only imports**: Use `type` keyword for type imports:
   ```typescript
   import type { ApiResponse } from "shared";
   ```

### Path Aliases

- **Client**: `@/*` maps to `./client/src/*`
- **Root**: `@client/*`, `@server/*`, `@shared/*` for cross-workspace imports (defined in root tsconfig.json)

### Formatting

- **No Prettier** configured (manual formatting)
- Use **2 spaces** for indentation (observed pattern)
- Use **double quotes** for strings in TSX/JSX
- Use **single quotes** in TypeScript backend code
- **Semicolons**: Yes (enforced by ESLint)
- **Trailing commas**: Yes (ES5 style)

### TypeScript

#### Strictness
- **Strict mode enabled**: `"strict": true`
- `forceConsistentCasingInFileNames: true`
- `noFallthroughCasesInSwitch: true`
- `noUncheckedIndexedAccess: true`
- Optional: `noUnusedLocals`, `noUnusedParameters` (disabled by default)

#### Type Usage
- Prefer `interface` for object shapes, `type` for unions/intersections
- Use explicit return types for exported functions
- Avoid `any` - use `unknown` if type is truly unknown
- Use type guards for narrowing

#### Compiler Options
- **Module**: ESNext
- **Target**: ESNext
- **Module Resolution**: bundler
- **JSX**: react-jsx

### Naming Conventions

#### Files
- **React Components**: PascalCase or camelCase (e.g., `button.tsx`, `Index.tsx`)
- **Route files**: Special naming - `__root.tsx`, `index.tsx`
- **Type files**: camelCase (e.g., `index.ts`)
- **Utilities**: camelCase (e.g., `utils.ts`)
- **Generated files**: `*.gen.ts` (e.g., `routeTree.gen.ts`) - DO NOT edit

#### Code
- **React Components**: PascalCase (e.g., `Button`, `Index`)
- **Functions**: camelCase (e.g., `sendRequest`, `cn`)
- **Constants**: 
  - UPPER_CASE for environment constants (e.g., `SERVER_URL`)
  - camelCase for regular constants (e.g., `queryClient`)
- **Types/Interfaces**: PascalCase (e.g., `ApiResponse`)
- **Variables**: camelCase (e.g., `data`, `isLoading`)

### Error Handling

1. **Async operations**: Wrap in try-catch
   ```typescript
   try {
     const req = await fetch(`${SERVER_URL}/hello`);
     const res: ApiResponse = await req.json();
     setData(res);
   } catch (error) {
     console.log(error);
   }
   ```

2. **Critical failures**: Throw descriptive errors
   ```typescript
   if (!rootElement) {
     throw new Error(
       "Root element not found. Check if it's in your index.html or if the id is correct.",
     );
   }
   ```

3. **Don't throw from catch blocks** unless re-throwing
4. **Log errors** to console for debugging
5. **Server errors**: Return appropriate HTTP status codes with Hono's context

### React Patterns

1. **Functional components only** (no class components)
2. **Hooks**: Use React Query (`useMutation`, `useQuery`) for data fetching
3. **Routing**: TanStack Router with file-based routing
4. **State management**: Local state with `useState`, React Query for server state
5. **Styling**: TailwindCSS with `cn()` utility for conditional classes
6. **UI Components**: Use CVA (class-variance-authority) for variant styling

### Component Exports

- **Route components**: Default export
  ```typescript
  export default Index;
  ```
- **Reusable UI components**: Named exports
  ```typescript
  export { Button, buttonVariants };
  ```
- **Route definitions**: Named export `Route`
  ```typescript
  export const Route = createFileRoute("/")({
    component: Index,
  });
  ```

## Monorepo Workflow

1. **Always build shared first**: Shared types must be compiled before use
   ```bash
   turbo build --filter=shared
   ```

2. **Postinstall hook**: Automatically builds shared and server after install

3. **Development**: Run `bun run dev` to start all workspaces simultaneously

4. **Type safety**: Changes to shared types require rebuilding shared package

## Important Notes

- **DO NOT edit** generated files (e.g., `routeTree.gen.ts`)
- **Build shared package** before building client/server if types change
- **Use workspace protocol**: Dependencies reference like `"shared": "workspace:*"`
- **Turbo caching**: Turbo caches builds; use `--force` to ignore cache
- **Environment variables**: 
  - Client: Prefix with `VITE_` (e.g., `VITE_SERVER_URL`)
  - Server: Use `.env` files (not committed)

## ESLint Configuration

Client uses ESLint with:
- `@eslint/js` recommended config
- `typescript-eslint` recommended config
- `react-hooks` rules enforced
- `react-refresh/only-export-components` warning (allows constant exports)

## Resources

- [Bun Documentation](https://bun.sh/docs)
- [Hono Documentation](https://hono.dev/docs)
- [Vite Documentation](https://vitejs.dev/guide/)
- [TanStack Router](https://tanstack.com/router)
- [Turbo Documentation](https://turbo.build/docs)
