# Replit profile

A Replit Agent app is an Express backend, a Vite and React frontend with shadcn and wouter, and a
Drizzle schema, in one of two layouts. The **classic layout** has `client/`, `server/` and
`shared/` at the root. The **workspace layout**, which `.replit` marks with
`[agent] stack = "PNPM_WORKSPACE"`, is a pnpm monorepo: the apps under `artifacts/` and the shared
packages under `lib/`, with an OpenAPI spec as the contract between them. The design intent is
often in `attached_assets/`, which holds what the person gave the Replit agent: mockups,
screenshots, documents and sometimes earlier code. Read that folder before the app's own source.

## Read first, in either layout

| File | What it is |
|---|---|
| `attached_assets/*` | What the person handed the Replit agent: mockups and screenshots, or a pasted requirements document. Richer than the shipped app for intent, and for look when it holds images. |
| `screenshots/*` | Screenshots the agent took of the running app. When the live site is gone, they are the parity baseline of step 7. |
| `replit.md`, `README.md` | The agent's own notes on the project: its architecture, the decisions it made, a feature list. They are intent, and they are often out of date: a README that says a feature calls GPT-4o may describe code that calls a free API. Where they disagree, trust the code. In the workspace layout `replit.md` is often still the unfilled template; then the code is the only record. |
| `.replit` | How the app was run, and under `[agent]` which layout it is and which integration packs were added (`integrations = ["javascript_object_storage:…", …]`). Not needed to run; the IKON app has its own run and deploy. |
| `.agents/agent_assets_metadata.toml`, `client/requirements.md` | The agent's bookkeeping: files it generated, packages it chose and why. Read it for intent; none of it is the product. |
| `components/ui/*` (under `client/src/` or `artifacts/<app>/src/`) | shadcn, as generated. Map with `tokens.md`. Some exports mix in Mantine; its components map to the same `view.*` rows. |

## Read first, classic layout

| File | What it is |
|---|---|
| `shared/schema.ts` | The Drizzle tables and the zod insert schemas. The entities and the validation rules come from here. |
| `shared/routes.ts` | Newer exports put a route contract here: method, path, input and response schemas per route. It covers the main resource only; the mutation list to count against (rule 1 of step 4) is the union of this file, `server/routes.ts`, `server/auth.ts` and every `server/replit_integrations/*/routes.ts`. |
| `server/routes.ts` | Every HTTP route the contract does not list, each a method to write: the main resource's extras, uploads, a search, a summary. |
| `server/storage.ts` | The `IStorage` interface and its implementation. `MemStorage` means nothing was ever persisted: the data goes to Postgres regardless of what the export did. `DatabaseStorage` over Drizzle means the queries are already written. |
| `server/auth.ts` or `server/replitAuth.ts` | Passport sessions (a `LocalStrategy` with scrypt, sessions in `connect-pg-simple`) or Replit Auth (OpenID Connect). Becomes `[Surface.Auth]` in `ikon-config`. |
| `server/replit_integrations/*` | The integration packs `.replit` names: `object_storage` (presigned uploads to Replit's bucket), `chat` and `image` (OpenAI), `batch`. Each has its own `routes.ts`; those routes count as mutations too. |
| `client/src/pages/*`, `client/src/App.tsx` | The screens and the wouter routes, one partial class per screen. |
| `client/src/lib/queryClient.ts`, `client/src/hooks/*` | React Query over `fetch('/api/...')` with `credentials: "include"`. The reads and writes against the routes. |
| `client/src/index.css`, `tailwind.config.ts` | The theme: shadcn HSL variables and a Tailwind v3 config. |

## Read first, workspace layout

| File | What it is |
|---|---|
| `lib/api-spec/openapi.yaml` | The contract: every route with its `operationId`, request and response schemas. This is the mutation list. |
| `lib/db/src/schema/*.ts` | The Drizzle tables and the `drizzle-zod` insert schemas, one file per table. |
| `artifacts/api-server/src/routes/*.ts`, `src/app.ts` | The Express 5 routes, mounted under `/api`, each a method to write. `src/lib/*` holds the work behind them. |
| `artifacts/<app>/src/pages/*`, `src/App.tsx` | The screens and the wouter routes, served under a `BASE_PATH`. |
| `artifacts/<app>/src/index.css` | The theme: Tailwind v4, an `@theme inline` block over shadcn HSL variables, often with a `--*-border` token per surface. No renames in step 2. |
| `lib/api-client-react/`, `lib/api-zod/` | Generated from the spec by Orval: React Query hooks (`useCreateX`, `useGetX`) and zod schemas. The pages call these hooks; each call becomes a method call. Nothing else to read. |
| `artifacts/mockup-sandbox/` | The agent's design scratch space. Read it for the look; none of it ships. |
| `artifacts/*/.replit-artifact/artifact.toml`, `pnpm-workspace.yaml` | How each artifact was built and served on Replit. Not needed. |

## Mappings particular to Replit

- **Each route** (`app.get`, `router.post`, every `operationId` in the spec) becomes a method, called
  from the UI handler that used to `fetch` it or call the generated hook. The route's `req.user` is
  `ReactiveScope.UserId`. The `IStorage` methods or the Drizzle queries behind it become the method's
  body over EF Core. The zod input schema's rules become the method's validation.
- **A custom Express and WebSocket server** with rooms, timers and in-memory game state becomes a `ReactiveDictionary` of rooms in one `SessionIdentity()` instance (`join-room-by-code`) with a timer loop (`live-quiz-countdown-loop`); each socket message becomes a `[Client]` reactive or handler. A player who reloads keeps their seat and score in a `UserReactive` keyed by the user, not by the socket id (`reactive-state`, "Which type").
- **`MemStorage`** is the common case for a quick Replit build, and it means the app lost its data
  on every restart. Convert it to Postgres entities. There is no data to move from it.
- **Passport or Replit Auth** (`isAuthenticated`, `req.isAuthenticated()`, `req.user.claims.sub`)
  becomes `[Surface.Auth] Methods` and `ClientFunctions.LoginShowAsync`, which opens the sign-in screen with every method in the entered surface's `Methods` list, email included (`LoginAsync(provider)` only sends the user to one OAuth provider and does nothing for `email`); the user's id is `ReactiveScope.UserId`.
  There is no username-and-password method, so the platform's profile replaces the `users` table
  of usernames and password hashes, or of Replit claims (email, name, picture), and the
  preferences columns on it stay as the app's own per-user entity. Rows keyed by a username have
  no email to match on, so they are loaded for each person after their first sign-in (rule 8).
  A public welcome page and a sign-up wizard that collected preferences before the account
  existed both move behind the sign-in: the wizard runs on first sign-in when the user's
  preferences row is missing, and the welcome text is merged into it.
- **The object storage pack** (`/api/uploads/request-url`, Uppy, presigned URLs to Replit's bucket)
  becomes `view.FileUpload` with the asset-storage start hook; the stored URL is an `AssetUri`.
  **The chat and image packs** (OpenAI through `server/replit_integrations/`) become `Emerge.Run`
  and `ImageGenerator.GenerateAsync`; the `OPENAI_API_KEY` is not needed.
- **The Vite proxy, the `/api` prefix, `BASE_PATH` and the `PORT` check** disappear with the routes.
- **Neon Postgres** holds the rows when the export used `DatabaseStorage` or the workspace layout's
  `lib/db`. Export them with `pg_dump` or CSV from the Neon console and load them into the app's
  database (rule 8).
- **`@replit/vite-plugin-*`**, `@replit/connectors-sdk`, the Replit banner script in `index.html`,
  `script/build.ts` and a `vercel.json` are left behind.
- **Scheduled Deployments** or a `setInterval` in `server/index.ts` become `[Scheduled]` methods (`Daily = "05:00"`, `EveryHours = 6`), whose intervals are at least an
  hour; a job on a faster interval usually belongs in the code a request runs, and only work that must run unattended is a loop started from `Main` (rule 7 of step 4). A job
  a route started with `setImmediate(runPipeline)`, the page's `refetchInterval` polling, a direct
  Gemini call through `@google/genai`, an IP-keyed rate limit over a `request_log` table and a
  health route the header badge reads are each covered by rule 7 of step 4.
