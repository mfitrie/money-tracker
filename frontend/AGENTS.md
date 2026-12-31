# AGENTS.md — Frontend

Guidance for AI coding agents working in `frontend/` of the Money Tracker project.

## Overview

Next.js (App Router) frontend for a personal money tracker. It talks to a Go backend
(`../backend`) **only through Next.js API routes** that act as an authenticated proxy (BFF).
Currency is Malaysian Ringgit (MYR).

## Tech stack

| Area | Library |
| --- | --- |
| Framework | `next` 16 (App Router), `react` / `react-dom` 19, TypeScript 5 |
| Auth | `next-auth` v4 (Credentials provider, JWT session) |
| Data fetching | `@tanstack/react-query` v5 (+ `@tanstack/eslint-plugin-query`) |
| Forms & validation | `react-hook-form`, `@hookform/resolvers`, `zod` v4 |
| UI components | shadcn/ui (style `new-york`) on `radix-ui` / `@radix-ui/*` |
| Styling | Tailwind CSS v4 (`@tailwindcss/postcss`), `tw-animate-css`, `class-variance-authority`, `clsx`, `tailwind-merge` |
| Icons | `lucide-react` |
| Charts | `recharts` v2 (wrapped by `components/ui/chart.tsx`) |
| Dates | `dayjs` (app code), `date-fns` + `react-day-picker` v9 (calendar / date range picker) |
| Theming | `next-themes` (class-based dark mode) |
| Toasts | `sonner` |

## Commands

```bash
npm install       # use npm — package-lock.json is the lockfile
npm run dev       # dev server on http://localhost:3000
npm run build     # production build (run this to type-check)
npm run lint      # eslint (next core-web-vitals + typescript)
```

There is no test suite. Before finishing a change, run `npm run lint` and `npm run build`.

## Environment variables (`.env.local`)

- `API_URL` — Go backend base URL, used server-side only (API routes, `lib/auth/auth.ts`).
- `NEXTAUTH_SECRET`, `NEXTAUTH_URL` — next-auth config.
- `NEXT_PUBLIC_API_URL` — exposed to the browser.

Never commit `.env.local` or print its values.

## Project structure

```
app/
  layout.tsx              # Root layout: NextAuthProvider > Providers (React Query) > ThemeProvider > SidebarProvider
  page.tsx, login/, dashboard/, account/   # Pages
  api/                    # BFF route handlers proxying to `${API_URL}/backend-api/...`
    auth/[...nextauth]/   # next-auth handler
    category/, transaction/, transaction/[id]/, user/[username]/, dashboard/*
components/
  ui/                     # shadcn/ui generated primitives — avoid hand-editing
  other-component/        # App-specific components (sidebar, navbar, date picker, dashboard widgets)
  providers/              # Client context providers (session)
  examples/               # Reference snippets, not used by pages
hooks/                    # providers.tsx (QueryClient), use-mobile.ts
lib/
  auth/auth.ts            # next-auth `authOptions`
  queries/                # Client fetchers + DTO types/zod schemas per domain (dashboard, transaction, category, user)
  utils.ts                # `cn()` helper
types/                    # Shared types (ResponseGet<T> pagination, next-auth module augmentation)
utils/utils.ts            # formatRMCurrency etc.
validation/               # zod schemas for forms (e.g. CreateTransactionDTOSchema)
proxy.ts                  # Next 16 proxy (formerly middleware): protects /dashboard, /account, /transaction
```

Path alias: `@/*` maps to the `frontend/` root (e.g. `@/components/ui/button`).

## Data flow & conventions

Adding a new backend-backed feature usually touches three layers:

1. **API route** — `app/api/<domain>/<name>/route.ts`
   - Get the session with `getServerSession(authOptions)` and forward
     `Authorization: Bearer ${session?.accessToken}` to `${process.env.API_URL}/backend-api/...`.
   - Forward query params with `URL.searchParams`. Return `Response.json(...)`.
   - On a failed upstream call, return `{ error: "<message>" }` with the upstream status; on an exception, return `{ error: "Internal server error" }` with status 500.
   - Copy the pattern from `app/api/dashboard/rangedatespend/route.ts`.
2. **Query function** — `lib/queries/<domain>.ts`
   - Define DTO interfaces, or a zod schema plus `z.infer` type, next to the fetcher.
   - Fetchers call the relative `/api/...` route (never the Go backend directly from the client) and `throw new Error(...)` when `!res.ok`.
3. **Component** — use `useQuery` / `useMutation` from React Query with the fetcher.
   - Include every input variable in the `queryKey`.
   - Invalidate related queries after mutations.
   - Show `Spinner` / `Skeleton` while loading, and use `sonner` `toast` for feedback.

Other conventions:

- Interactive components and pages need `"use client"`. Keep `authOptions` and `process.env.API_URL` usage server-side.
- Forms use `react-hook-form` with `zodResolver(schema)`. Schemas live in `validation/` or `lib/queries/`.
  zod v4 syntax applies (e.g. `{ error: "Required" }`, not `required_error`).
- Format money with `formatRMCurrency` from `@/utils/utils`. Use `dayjs` for date math, and send dates to the API as ISO strings (`date_from` / `date_to`).
- Merge class names with `cn()` from `@/lib/utils`. Use Tailwind theme tokens (`text-muted-foreground`, `var(--chart-1)`) so dark mode works.
- Add new shadcn components with `npx shadcn@latest add <component>`. They go into `components/ui/`.
- Charts: build a `ChartConfig` and render inside `ChartContainer` with `ChartTooltip` / `ChartTooltipContent`.
- Inside large components, the existing code groups hooks with banner comments
  (`//*----useState----*//`, `//*----useQuery----*//`). Keep this style when editing those files.
- File names are kebab-case (`date-picker-range.tsx`). Components use PascalCase named exports. Pages use `export default`.
- Session typing lives in `types/next-auth.d.ts` (`session.accessToken`, `session.user.id`, `session.user.username`). Update it if you add session fields.

## Deployment

`Dockerfile` builds with `node:20-alpine` and runs `npm start` on port 3000. The repo root also has
`docker-compose.yaml` and `k8s/` manifests. If you add a new environment variable, update those too.

## Commits

Conventional commits scoped to the area, e.g. `feat(frontend): ...`, `fix(frontend): ...`.
