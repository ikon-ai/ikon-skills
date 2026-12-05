# Lovable profile

A Lovable project is a Vite and React frontend with shadcn components and React Router, usually
with a Supabase backend the Lovable editor set up. Lovable syncs every project to GitHub, so when
you were given a live site at `*.lovable.app`, the source exists. Ask for the repository link
before building from a site walk.

**What changes for a Supabase app.** The screens are rewritten in C#, and the backend moves too.
Accounts do not move: Supabase's users and credentials stay behind, so an old user signs in with an
email code and is matched to their old rows by email, with no sign-up step (pattern
`roster-email-match`), or, when the app itself checks who the person is, gets a ticket from
`app.SignIn.IssueTicketAsync`. Row-level-security policies become per-user checks in the app's
queries, edge functions become methods, and the rows come over only from an export: a CSV per
table or a `pg_dump` archive.

## Read first

| File | What it is |
|---|---|
| `src/integrations/supabase/types.ts` | The database schema as TypeScript types, generated from the live database: every table under `Tables`, and under `Functions` the Postgres functions the app calls with `supabase.rpc(...)`. The entities come from here; each function becomes a method or a query. A table no source file reads or writes is schema only: carry it as an entity without a screen, and say so in the result. |
| `supabase/migrations/*.sql` | The schema history, with the row-level-security policies and the triggers. Each policy is a per-user rule to carry over (rule 3 of step 4). Older exports have no migrations folder, and then the policies are gone with it: `types.ts` is the whole schema, each table's rule is inferred from the filters the client's queries use (an unfiltered select on a per-user table means a policy scoped it to the owner), and the inference is written down as a decision in the result. A stray migration can be in `src/supabase/migrations/`. |
| `supabase/functions/*/index.ts` | Edge functions: server code the frontend called over HTTP. Each becomes a method (rule 1). One that calls an LLM becomes `Emerge.Run`; one that proxies a third-party API becomes a method with an `HttpClient`. Many exports have none. |
| `supabase/config.toml` | Which auth providers (`[auth.external.google]`), storage buckets and functions were on; `verify_jwt = true` on a function means signed-in callers only. An older export holds only the project id; then the buckets are found by `storage.from(` in the source. |
| `src/integrations/supabase/client.ts` | The project ref and the public anon key, sometimes hard-coded as a fallback. Nothing to convert; the ref names the database the rows export from (rule 8). |
| `src/pages/*`, `src/App.tsx` | The screens and the React Router routes, one partial class per screen; a `ProtectedRoute` wrapper marks the signed-in ones. |
| `src/components/ui/*` | shadcn, as generated. Do not read these for behaviour; map them with `tokens.md`. |
| `src/components/*` (outside `ui/`) | The app's own components, where the behaviour is. |
| `src/hooks/*`, `src/contexts/*` | Data hooks, usually React Query over the Supabase client, and the auth context. The queries and mutations to count. |
| `src/index.css`, `tailwind.config.ts` | The theme. Exports to mid-2026 are Tailwind v3: `@tailwind base;` and a `:root` block of shadcn HSL variables (`--primary: 222 47% 11%`) the config maps. Read `theme.extend.colors` in the config first: an export that hard-codes `primary: "#4A90E2"` there has overridden the variable, and that hex is the brand colour. Newer exports are Tailwind v4: `@import "tailwindcss";` and an `@theme` block (`--color-primary: hsl(340 55% 52%)`), with `@tailwindcss/vite` in `package.json`; the `tailwind.config.ts` beside it is stale and is not the theme. |
| `index.html` | Hand-written CSS Lovable puts outside the theme: an animated gradient, a keyframe, a signature class. `src/App.css` beside it is the Vite template and is unused. |
| `README.md` | Lovable's template text, with the project's URL and sometimes its brief. |

## Mappings particular to Lovable

- **`supabase.from('table').select()` in a hook** is a read the server already has: the entity is
  queried in a method and held in a reactive (rule 2). `useQuery` keys, `staleTime`, `invalidateQueries`
  and `useMutation` wrappers are deleted. The write count of step 1 is every `.insert(`, `.update(`,
  `.upsert(`, `.delete(` and `.rpc(` on a Supabase query, plus `storage.from(...).upload` and
  `.remove`. A `Map.delete` or `Set.delete` in the same grep is not one, so read each hit.
- **A live site whose Supabase project no longer answers** (a `CORS` or `ERR_NAME_NOT_RESOLVED`
  failure on every data call) shows only its public pages, so the signed-in screens come from the
  export alone, and the result says so.
- **A realtime channel** (`supabase.channel(...).on('postgres_changes', ...)`) needs nothing,
  because a changed reactive is streamed to every client.
- **`supabase.auth`** (sign-in forms, `onAuthStateChange`, `ProtectedRoute` components, `user.id`
  checks) becomes `[Surface.Auth] Methods` and `ClientFunctions.LoginShowAsync`; `supabase.auth.signOut()` becomes `ClientFunctions.LogoutAsync()`. `LoginShowAsync` opens the sign-in screen with every method in the entered surface's `Methods` list except `guest` and `global`, email included (`LoginAsync(provider)` only sends the user to one OAuth provider and does nothing for `email`); `user.id` is `ReactiveScope.UserId`.
  A Google provider in `config.toml` is `google` among the methods. The `email` method is a
  one-time code, so a forgot-password flow has no equivalent and is dropped. The fields a sign-up
  form collected (name, role), which a database trigger outside the export copied into `profiles`,
  become a one-time profile form shown from `app.OnClientJoined` when the user's row is missing.
- **RLS policies** of the form `auth.uid() = user_id` become a `WHERE` on `ReactiveScope.UserId` in every
  query of that table, or a per-user `SessionIdentity` when the whole app is per user. A trigger
  that seeds rows for a new user (`create_default_… for user`) runs in `app.OnClientJoined` when the
  user's rows are missing.
- **Storage buckets** (`supabase.storage.from('avatars')`) become `app.Files`. A public bucket that
  held private files (homework, documents) becomes the private `app.Files.Data` tree, which is a
  fix to name in the result.
- **A per-user theme** (an export that rewrites the shadcn CSS variables per user) is carried as
  arbitrary-property classes on the app's root `Box`: `[--bg-background:#fef3c7]`,
  `[--bg-brand-solid:#0284c7]`, one per semantic token the person recoloured, and every
  `bg-background`, `bg-card` and `bg-brand-solid` inside the root follows. Overlays that render
  outside the root (dialogs, sheets, menus) keep the app theme; say so in the result.
- **The email sign-in** sends a one-time code, so the export's "check your email for a link" copy
  becomes "enter the code".
- **Browser notifications** (a `useNotifications` hook over the Notification API) become
  `app.Notifications`.
- **Edge-function secrets** (`Deno.env.get('OPENAI_API_KEY')`) are not needed for AI, which the
  platform provides; other secrets move to `app.Secrets`.
- **The shadcn theme**: the HSL variables in `index.css`, or the `@theme` block in a v4 export, are
  the palette. Map them through `tokens.md`, with `--primary` as the brand colour (`["primary"]` in
  `IkonTheme`) and the `.dark` block as `DarkMode`. Lovable projects often carry the stock shadcn
  zinc theme untouched, in which case pick a visual direction as AGENTS.md asks rather than
  shipping the default.
- **Data**: the rows are in the project's Supabase database. Export them from the Supabase
  dashboard (CSV per table, or a SQL dump of `INSERT` statements, `pg_dump --data-only --column-inserts`) and load them into the app's database (`ikon db query --input seed.sql --yes` runs the file's `INSERT` statements, though not a `COPY ... FROM stdin`, which a plain `pg_dump` writes by default; `ikon db url --uri` prints the connection string; example rows the deployed app should show are inserted in `app.OnStarting` one row at a time on a unique key with `ON CONFLICT DO NOTHING`, never because "the table is empty", because sample profiles require an explicit `ikon db seed` request and every per-user instance runs `OnStarting`; `databases` guide, "Rows every copy starts with"). Auth
  users' credentials do not export, so everyone signs in again.
  A code-only export has no rows: the app starts empty, so say so in the result and ask the user for a CSV per table
  (Supabase Table Editor, Export) or a `pg_dump --format=custom` archive, which `ikon db import data.dump --clear --yes` loads
  (it refuses a database that already holds tables, such as the ones the app's `OnStarting` created, and `--clear` drops them first, after the question `--yes` answers; an extension outside the platform's list is skipped, and anything in the dump that needs it fails the restore) (`SKILL.md` step 10, `steps.md` "Step 4"); map old rows to users by email after each person's first sign-in.
