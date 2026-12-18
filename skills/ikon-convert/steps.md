# Convert an existing app: the steps in full

The detail behind each step of `SKILL.md`, which this file sits beside. For a small export the list
in `SKILL.md` is the path and this file is reference: open only the section an item names, when you
reach it. The step and rule numbers here are the ones `SKILL.md` and the
profile files (`lovable.md`, `nextjs.md`, `replit.md`) name.

The steps in one line each. `ikon docs convert/steps --section "Step 4b"` prints one of them, and
`--outline` lists them with their line numbers.

- **0b, only a live site:** walk the site with a browser tool and write `reference/site/spec.md` before scaffolding.
- **1, inventory:** list every screen, flow, AI call, job, email, payment, table and policy before the first line of C#.
- **2, Tailwind into Crosswind:** check whether the export is on Tailwind v3 or v4; only v3 classes need the table.
- **3, scaffold:** `ikon new <Name> --minimal`, with `--private` for an export only named people use; skipped when the app already exists.
- **4, the backend becomes the app:** route handlers become methods on the one server process; there is no fetch layer.
- **4b, auth:** declare providers in `[Surface.Auth] Methods` and sign in with `ClientFunctions.LoginShowAsync`, never a hand-made sign-in.
- **4c, gate access:** an app that holds its own credential refuses visitors who may not use it.
- **5, writes with reads:** convert each screen's writes with its reads, and count both.
- **6, traps:** no loads started from a render, and the other mistakes that each cost a debugging round.
- **7, verify:** walk every route with `ikon browse` at desktop width and at 390px, and exercise each feature.
- **8, finish:** `ikon build`, `ikon deploy`, check the deployed app as a stranger, and report in the stated order.

## Why the screens are rewritten

**The React UI does not run as it is.** An IKON app renders its screens from C# (`view.*` components with Crosswind classes) and the browser is a thin client, so the `.tsx` files and their Tailwind classes are not carried over. A component with no C# equivalent (a map, a chart library, a canvas) can stay React as a custom node (`custom-react-node-embed` pattern), one at a time; keeping the whole React app is not an option. The size of the export is the size of the rewrite: before a large one, say so to the person. Roughly: an export of about five screens with no shared live state is a small job; one where several people see each other's changes live (a quiz, a game, a shared board) is a larger one, because the shared state is designed first (`app-structure`, "Pick it before writing any state") and the pattern to start from is `multi-user-game`.

**The backend becomes the same C# app**, and the sign-in becomes the platform's (the table in `SKILL.md` has the mappings). The app goes in a new folder beside the export; when you may write only inside the export's folder, in a subfolder of it (`SKILL.md`, "Where the app goes").

## What the result is

The result is one IKON app: a C# app that holds the state and renders the UI for every connected
client, with the platform's services where the export faked something or paid a third party for it.
The export is the source of truth for what the app looks like and does. The platform's current
conventions, in AGENTS.md and the guides under `docs/Ikon.Agentic.Docs/guides/`, are the source of
truth for how it is built. Where the two disagree, the look and the features come from the export
and the architecture comes from the platform.

Two changes do most of the work, and the rest is mapping:

1. The Tailwind v3 classes become Crosswind classes, renamed as you transcribe (step 2).
2. The frontend and the backend become one app instance (step 4). Rebuilding the export's split
   inside an IKON app, as HTTP endpoints the UI fetches from or as several apps calling each other,
   is the mistake this playbook exists to prevent.

## The full path, for a larger export or a live site

The step numbers in parentheses name the sections of `steps.md` (step 0 is in `SKILL.md`); read a section when you reach its step, not all of them first.

1. Read the sources where they are, and decide where the app goes (`SKILL.md`, "Where the sources are" and "Where the app goes").
2. Find the export's profile and read its file, `nextjs.md`, `lovable.md` or `replit.md` (step 0).
3. List every screen, feature, table and write before the first line of C# (step 1).
4. Transcribe the UI, renaming the Tailwind v3 classes and the shadcn tokens as you go (step 2).
5. Scaffold with `ikon new <Name> --minimal`, plus `--private` when only named people use the export (step 3).
6. Turn the API routes, server actions and data hooks into methods and reactives on the app class,
   with the platform's sign-in, files, email and AI in place of the export's providers (step 4).
7. Convert the writes with the reads, and count them against the list (step 5).
8. Measure the result against the export: styles, the phone width, a stranger's browser (step 7).
9. Deploy, check the deployed app, and report what did not convert (step 8).

## Step 0b: Only a live site

With no source, the site is the specification, and it is a weaker one than source. Walk it with
a browser tool before scaffolding anything, and write what you learn to `reference/site/spec.md`
(create the folder when the app has none):

- Every route you can reach from the start page, breadth first, on the same origin.
- Per screen: what it shows, what a person can do there, the controls and their labels, the data
  entities the screen implies, and a desktop and a phone screenshot saved beside the spec.
- The visual tokens as the browser renders them: font families, the palette in use, radii, the
  signature surfaces.
- A **Not seen** list: every route behind a sign-in, every form you did not submit, everything the
  site does on a timer or a webhook. Put this list in the result, so the person knows which screens
  to check themselves.

The screenshots are the parity baseline for step 7, and a live site gives a better one than
source does. A single-page app's bundle is public. When everything is behind a sign-in you have
no account for, download `assets/index-*.js`, format it, and read the route table, the data calls
(`.from('table')`, `.insert(`, `fetch('/api/`) and the strings out of it. That is the closest
thing to source a site behind a sign-in offers, and the inventory of step 1 comes from it.

## Step 1: Inventory before any code

Write a feature inventory from the export and the profile's first-read files, before the first
line of C#:

- Every screen, flow, interaction, AI call, scheduled job, email, payment and notification.
- Every data table and its relations; every row-level policy or per-user filter. A column that no
  screen or call reads or writes (a `note` the schema has and the UI never shows) is dead: carry it
  over only when the brief asks for what it holds, and list the ones left out in the result.
- **The seed.** A `prisma/seed.ts`, a Drizzle seed script or a `seed.sql` is often the only data an
  example app ever shows, and sometimes holds a row a write depends on. It comes over by rule 8.
- **Every write.** List the mutations as the export defines them: `builder.mutation` entries, the
  POST, PATCH, PUT and DELETE call sites, server actions, Supabase `insert`, `update`, `upsert`
  and `delete` calls, edge functions that change rows. The count is what step 5 is measured
  against. A conversion that estimates this count ships read-only pages that look finished.
- The concrete visual tokens: hex palette, font families, radii, shadows, the signature gradients,
  spacing patterns.
- The export's own defects: broken assets, dead code, races. Fix them in the conversion rather than
  reproducing them.
- **What does not convert.** Rows in the old database come over as an export (step 4, rule 8), but
  user accounts do not, because the old provider holds the credentials. Write both down now so the
  result can say so.

Read the platform side in the same pass: AGENTS.md, and the `theming`, `app-structure`,
`reactive-state`, `databases` and `endpoints-webhooks` guides, plus `tokens.md` beside this file.
Those guides are written into the app's `docs/` by `ikon new`, so when no app exists yet, step 3
comes first and the reading follows it. A large export (tens of thousands of lines) is converted
in stages: the shell, the sign-in and the data layer first, then the screens in order of how often
a person reaches them. The result names what was deferred.

## Step 2: Tailwind v3 into Crosswind, as you transcribe

**First find which Tailwind the export is on, and apply the table below to a v3 export only.** A
v4 export has `@import "tailwindcss";` and an `@theme` block in its CSS and `@tailwindcss/vite` in
`package.json` (Lovable projects from mid-2026 on, Replit's workspace layout): its classes copy as
written, its `@theme` variables are the palette, and a `tailwind.config.ts` left beside them is
stale. A v3 export has `@tailwind base;` and a `tailwind.config.*` with `theme.extend`, and every
class below is renamed as you transcribe. Crosswind tracks Tailwind v4 and renders a v4 class at
Tailwind's own value, so classes copy over once they are spelled the v4 way. There is no tool to
run afterwards. The conversion is a rewrite, so every class you write is v4, whatever the source
said. The same applies to any file you copy in whole.

**The one-step-down renames.** Every v3 name below is also a valid v4 name with a different value,
so no automated check catches a slip. Only the parity diff in step 7 does. Read `borderRadius` in
the config before renaming a radius class. Every shadcn export maps `lg`, `md` and `sm` to its
`--radius` (`calc(var(--radius) - 2px)` and so on), and then the table's `rounded-sm` to
`rounded-xs` rename is wrong, since the export's `rounded-sm` was 4 px and `rounded-xs` is 2 px. For
such an export, keep the class names and set the theme's per-rung keys (`["rounded-lg"]`,
`["rounded-md"]`, `["rounded-sm"]`) to the config's values.

| v3 source says | you write | v3 source says | you write |
|---|---|---|---|
| `shadow-sm` | `shadow-xs` | `rounded-sm` (any corner form) | `rounded-xs` |
| `shadow` | `shadow-sm` | `rounded` | `rounded-sm` |
| `blur-sm` / `blur` | `blur-xs` / `blur-sm` | `drop-shadow-sm` / `drop-shadow` | `drop-shadow-xs` / `drop-shadow-sm` |
| `backdrop-blur-sm` / `backdrop-blur` | `backdrop-blur-xs` / `backdrop-blur-sm` | `outline-none` | `outline-hidden` |
| `ring` | `ring-3` | `bg-opacity-50` (removed) | `bg-black/50` slash syntax |

**The removals.** v4 dropped `flex-shrink`, `flex-shrink-0`, `flex-grow`, `flex-grow-0`,
`overflow-ellipsis`, `decoration-slice` and `decoration-clone`; Crosswind rewrites those to their v4
names (`shrink`, `grow`, `text-ellipsis`, `box-decoration-*`), so they render, and you still write
the v4 names. The `*-opacity-*` utilities (`bg-opacity-50`, `text-opacity-70`) have no rewrite: they
compile to a colour variable no theme defines, which clears the colour set beside them. Nothing at
runtime says so; the build reports IKON035. Write the alpha on the colour (`bg-black/50`).

**Not a rename.** Crosswind registers both `bg-gradient-to-*` and `bg-linear-to-*`, so gradients
copy as written, and so do the named animations (`animate-spin`, `animate-pulse`, `animate-ping`).

**A v3 default that moved, and a plugin with no equivalent.** A bare `border` was gray-200 in v3 and is `currentColor` in v4, but
Crosswind defaults it to the neutral hairline (`border-secondary`), so an input or a card that relied
on it converts as written (add `border-input` on a field for the field border). The `prose` classes of the typography plugin have no Crosswind
equivalent: render the text with `view.Markdown` or with explicit text styles.

**The config and the CSS file become the theme.** An IKON app has no CSS file to copy into.
`theme.extend` in `tailwind.config.*` (colours, fonts, radii) and the variables in `index.css`
become `IkonTheme` keys in the app constructor; `dark:` variants and the `.dark` class become a
`DarkMode` block, or `Mode = ThemeMode.Fixed` when the export has one look; `@apply` blocks and
hand-written CSS become style arrays or theme variables. The `theming` guide has the keys. A v3
export's parity diff shows two more things. First, Tailwind v4 re-tuned the palette (`red-500` is
`rgb(251,44,54)` where v3's was `rgb(239,68,68)`, and the greys moved), so pin the steps the
export uses with palette overrides (`["red-500"] = "#ef4444"`). Second, the platform's default font
is Inter, so an export that relied on Tailwind's system stack sets `["font-body"]`, the font role
that body text uses, to the stack. A font key takes a stack as written; only a single family name is bundled.

**shadcn tokens are not IKON tokens, and one of them inverts.** In shadcn, `bg-primary` with
`text-primary-foreground` is the brand button. In IKON, `bg-primary` is the page surface; the brand
fill is `bg-brand-solid`, its text `text-primary-on-brand`, brand-coloured text
`text-brand-secondary`, the neutral hairline `border-secondary` (`border-primary` is a legacy neutral border
that new code does not write, one step stronger in light mode and the same colour in dark). A shadcn button copied as written
disappears on one colour scheme. `tokens.md` beside this file has the full table, with this row
first, and the table from shadcn components to Parallax composites (`Button.PrimaryMd`,
`Card.Default`, Dialog, Tabs, Select, Sheet to `view.Sheet`, Toaster to a `Toasts` field with `view.ToastHost`).

## Step 3: Scaffold and structure

Skip this step when the app already exists, which it does for a task Studio created.

```bash
ikon new <Name> --minimal --private
```

A new app requires sign-in and lets any account in. `--private` adds `Roles`, which admit only people given a role (`ikon profile role add user --email <address>`). Use it for an export that only named people use. Leave it off when anyone may sign up. For a site anyone may read, including one where only writing needs sign-in, leave it off and set `Guests` on its surface (pattern `_start`, "Public to read, sign-in to write").

That creates the app, in `./<Name>/`, and its cloud space together, beside the export, as `ikon docs convert --section "Where the app goes"`
says (its step 2 covers when to drop `--private`). With `--project-dir .` it creates the app in the current folder instead, which
must not be the export's, and a script has to name the template (`--minimal` for a conversion,
since the export replaces everything). A multi-organisation account may need `--org-id`. Never
scaffold by hand when it fails. Read why it failed. An app created with `--local`
has no cloud app: it builds (`dotnet build app/<Name>/<Name>.csproj`) and takes a migration
(EF Core: `ikon db migrate add`), but cannot run or deploy until `ikon link` gives it one. The app's config
is `ikon-config.toml`, which these docs also call `ikon-config`.

- A partial class per screen (`<Name>App.Landing.cs`, `.Shell.cs`, `.Chat.cs`), static content as
  C# records under `Data/`, prose and content files in the app root's `private/` read through
  `app.Files.Private`, static media where the `app-structure` guide says (`public/` for what is served
  by path, `private/` for what the code reads).
- The theme in the constructor: palette, `font-heading` and `font-body` (a Google Fonts family is
  bundled by name), `Mode = ThemeMode.Fixed` for a single committed look. Decorative values
  (gradients, glass, glows) stay as literal values where they are used, not in the theme.

## Step 4: The backend becomes the app

An IKON app is one server process per `SessionIdentity`. It holds the state and renders the UI
for every connected client, and a UI handler already runs on the server. The export's split into a
frontend that fetches and a backend that serves does not exist here. Apply these rules in order:

1. **A route handler becomes a method.** `app.post('/api/todos')`, a Next.js `route.ts` or server
   action, a Supabase edge function: each becomes a method on the `[App]` class, in a partial
   file per former resource or service, called directly from the UI handler that used to `fetch`
   it. There is no HTTP, serialisation or bearer header in between. The request's user is
   `ReactiveScope.UserId`.
2. **Fetched state becomes held state.** What React Query, SWR, Redux or a Supabase realtime
   channel kept in sync on the client is a `Reactive<T>`, `ClientReactive<T>` or `UserReactive<T>`
   the server already holds and streams. Loading flags, cache invalidation, polling and optimistic
   updates are deleted rather than converted. A realtime subscription needs nothing, because a
   changed reactive is streamed as a diff.
3. **Tables stay tables.** A Supabase, Prisma or Drizzle schema becomes EF Core entities on the
   app's default Postgres (`app:postgres`), migrated with `ikon db migrate add` (EF Core only; Dapper: `app.MigrateDatabaseAsync`), which also works
   before the app is linked; the migration files it writes carry their own namespace, which is
   fine, since the no-namespace rule is about the app's own files. A few flat tables can use
   Dapper and idempotent DDL at startup instead, which the `databases` guide recommends for a small
   app. Settings for the whole app become one row in a settings table
   (`app-settings-in-database` pattern) and a user's saved choices a row per user
   (`per-user-value-in-database`); `PersistentReactive<T>` and `PersistentUserReactive<T>` keep a
   separate value in each instance.
   Each row-level-security policy becomes a `WHERE` on `ReactiveScope.UserId`, or a `SessionIdentity` choice, never a second
   service. The `databases` guide has the shape, including for the built-in database.
4. **Instance topology comes from the data, not from the old deployment.** Per-user data means
   `SessionIdentity(UserId)` with user-scoped state. Shared data means `SessionIdentity()`. Rooms,
   boards and workspaces mean an identity keyed by the room. Records shared across instances stay
   in the database, live state shared across instances is a `[Cell]`, and a revision `[Cell]` that
   every write bumps makes the other instances reload changed rows (`reactive-state` guide, "State
   shared by instances"). Per-user data that another user watches (a parent and a child, a coach and an athlete)
   is one shared instance with `UserReactive` state per user, where a write reloads the writer and
   the watchers who are online, because per-user instances would not see each other's writes. A
   former microservice is a partial class, and a former service-to-service call is a method call.
5. **Only what the outside world calls stays an endpoint.** A webhook from a third party, an API
   other systems consume, and tools for an agent (`[Mcp]`) are `[HttpGet]`, `[HttpPost]` and
   `[Mcp]` methods. An `[Mcp]` tool defaults to `EndpointAuth.User`, so a public read-only one
   needs `Auth = EndpointAuth.Public`. A route that only served the export's own frontend is deleted. Where the
   platform has the service, the endpoint goes too: Stripe to `app.Payments`, Twilio to
   `app.Telephony`, Resend or SendGrid to `app.Email`, web push to `app.Notifications`. A URL
   another program subscribes to (a calendar feed, an RSS feed) is an `[HttpGet]` endpoint that
   renders from the database, never a file written to `app.Files.Public`, because that file's URL
   is relative to the app and carries the content's hash, so it changes with every write.
6. **Auth is the platform's.** NextAuth, Supabase auth, Replit auth, Passport and every password
   gate become `[Surface.Auth] Methods` in `ikon-config` and `ClientFunctions.LoginShowAsync`. Step 4b says why
   nothing else works. There is no username-and-password method, and `email` sends a one-time
   code, so a password reset has no equivalent. The fields a sign-up form collected become a
   one-time profile form the app shows a user whose row is missing. A public welcome page in front
   of the sign-in is merged into that form when the surface admits no guests.
7. **Background work and files follow the same rule.** Cron and queues (Vercel cron, BullMQ,
   Replit scheduled tasks) become `[Scheduled]` methods or a loop started from `Main`. A job a request
   started and forgot (`setImmediate(runPipeline)`, a queue push) becomes a `Task.Run` from the
   handler under `app.BackgroundWork.StartAsync(expectedDuration, reason)`, which keeps the
   instance alive with nobody connected. The job writes a shared reactive the page reads, which
   replaces the client's polling, and `app.OnStarting` resumes the jobs a restart left unfinished.
   A health route that also fed a status badge becomes a loop and a reactive, and the route is
   deleted.
   Supabase storage, S3 and the export's `public/` become `app.Files`. Environment variables become
   `app.Secrets`, set with `ikon secret set`. An LLM call becomes `Emerge.Run`, a direct Gemini,
   OpenAI or Anthropic SDK call included, with the model named by `LLMModel`; the provider's keys
   and service-account files are not needed. Emerge retries on its own (`MaxRetries`,
   `MaxInvalidJsonReplies` on the pass), so an export that shows its own attempt counter sets
   them to zero and one, or the counter is wrong. A rate limit keyed by IP address has nothing to
   key on in a UI handler, because a client's `Context` carries no address (an endpoint that stays,
   rule 5, has `HttpRequest.RemoteAddress`, and in the cloud the caller is the second-to-last
   `X-Forwarded-For` entry). Key it on `ReactiveScope.UserId`, which a guest has
   too, and add a global ceiling, since a guest id costs nothing to replace.
8. **Data moves separately, and the result says what cannot move.** Rows come over as an export
   from the old database (CSV or SQL from Supabase, Neon or Postgres) loaded into the app's
   database with `ikon db query --input seed.sql --yes` (`--yes` answers the question a primary app asks before SQL that writes), or a `pg_dump --format=custom` archive with `ikon db import data.dump --clear --yes` (it refuses a database that already holds tables, such as the ones the app's `OnStarting` created, and `--clear` drops them first, after the question `--yes` answers; `ikon db url --uri` prints its connection string for another tool). A seed the app depends on (step 1),
   which includes the example rows the deployed app should show, is inserted in `app.OnStarting`
   one row at a time on a unique key (`ON CONFLICT (slug) DO NOTHING`), never because "the table is empty":
   every per-user instance and the deploy's boot capture run `OnStarting` (`databases` guide, "Rows every copy starts with"). Required rows stay in startup initialization; optional sample rows go
   in `app.Seed` (AGENTS.md). Give each row a unique natural key and no explicit id, because rows seeded with explicit ids leave the
   identity sequence behind them and the next insert collides. User accounts do not come over,
   because the old provider holds the credentials, so every person signs in again through the
   platform, and the app maps them by email where it must. Rows keyed by a username or an integer
   user id, with no email beside them, are loaded for each person after their first sign-in, with
   the new user id written in. Say this in the result rather than letting the person find an empty
   app. When there is no export of the old rows (no access to the old database), the app starts empty, and
   the result says so, asks the user for a CSV export or a `pg_dump` archive and says how to load it later (`ikon db query --input` for SQL, `ikon db import --clear --yes` for the archive); build an import screen only when the person asked for one.

## Step 4b: Use the app's native auth, never a hand-rolled sign-in

Exports arrive with their own auth: an OAuth redirect, a token in `localStorage`, a password gate.
None of it converts. An IKON app declares its providers in `ikon-config` under `[Surface.Auth] Methods`
(`google`, `apple`, `microsoft`, `email`, `passkey`, `sso`, `phone`), sets `Guests` under the same
table for anonymous entry (`"off"`, the default, `"per-visitor"` or `"shared-user"`), and signs a
visitor in with one call: `ClientFunctions.LoginShowAsync(reason)` opens the platform's sign-in
dialog with every method in the entered surface's `Methods`, which is what an export's login modal
was, and `ClientFunctions.LoginAsync("google")` starts one provider. The default `Methods` are
`google`, `apple`, `microsoft`, `email` and `passkey` (only `email` and `passkey` with `--private`),
so make it the ones the export offered, and set `Guests` when the export let visitors in without an
account.
When the export used a provider the platform lacks (GitHub), the nearest set replaces it (`email` when any signed-in
person may act), and the result
says so. The platform then gives every client a real `UserId`, `IsAnonymous` and `AuthSessionId`,
a guest included. In a render or a handler the caller is `ReactiveScope.UserId` (`UserIdOrNull`
is null outside a user scope), which holds for the whole handler. The whole `Context`,
`IsAnonymous` included, is `app.CurrentClientContext`. That is null once the client has left
while a long handler still runs, so capture `IsAnonymous` at join into a `ClientReactive`.
`Context` is not an ambient property. The `email` method sends a one-time code, not a link. Two
clients of the same user join concurrently (a browser and the `look` browser of `ikon browse`),
so a per-user loader in `OnClientJoined` runs twice at once. Load once per user, behind a flag.

Rebuilding the export's redirect flow fails in two ways, and the first one is hard to spot:

- The auth service scopes a token to the domain that requested it, so a return URL on the app's
  own domain yields a token with almost no rights on the platform API. Sign-in succeeds, the user
  record reads back correctly, and every permission-gated screen is empty.
- It reimplements token storage, a return page and a callback URL the platform already provides.

A service token is not an API bearer. When the app needs a credential of its own,
`ikon auth token create` mints a revocable one; it is stored as an app secret, exchanged for a
short-lived access token with `ServiceTokenExchanger` (which reads it from the `IKON_SERVICE_TOKEN`
environment variable, so the app copies the secret from `app.Secrets` into that variable with
`Environment.SetEnvironmentVariable` before the exchange), and never presented to the API directly. Native
auth establishes identity, not a credential for any other API. If the app must act against a
backend as the signed-in operator, confirm that path exists before building the app.

## Step 4c: Gate access when the app holds a credential its visitors do not

The moment the app acts with a credential of its own, a service token or an API key, every visitor
can do whatever that credential can unless the app refuses them. The scaffold's `ikon-config`
lets any account sign in (an empty `DomainAllowlist`), a surface with `Guests` set admits visitors
without an account, and `ReactiveScope.UserId` is populated for anonymous guests too, so a check on
it is not an authentication check. Put all three in place:

1. In the config: a `[[Surface]]` whose `Methods` under `[Surface.Auth]` list only the providers
   you want, `Guests = "off"`, `DomainAllowlist` at the top of the file set to the
   organisation's domain, and no `Routes`, since an authenticated console has nothing to prerender.
2. In the app, independent of the config: refuse when the caller's `IsAnonymous` is true
   (`app.CurrentClientContext`).
3. The one that authorises: read the signed-in operator's own record from the backend with the
   app's credential, and refuse unless their role permits the action. Identity comes from the
   platform, but the authorisation decision is yours and cannot be skipped.

Sign-out has to be real. Clearing the app's own cache leaves the user signed in to the platform,
so call `ClientFunctions.LogoutAsync` from somewhere an operator will find it.

## Step 5: Convert the writes with the reads, and count them

A read-only page looks finished. It has a heading, real data and no placeholder, so neither a
screenshot nor a route walk shows what is missing. Convert each screen's writes with its reads.
When a write must wait, leave the placeholder in rather than a read-only imitation, because a page
saying "coming soon" tells the truth.

Diff the mutation list from step 1 against the writes the app issues, and keep the count in the
result. For every screen ask what a person can change there, then check the export for the
mutations you have not implemented: creates, deletes, PATCH bodies, lifecycle transitions
(publish, suspend, archive), file uploads, exports, "load more".

Two shapes worth building once: a form contract (edits held per `scope:field`, the server value
when nothing is typed, a save bar only when something is dirty, drafts reset after a save) and a
list contract (loading, error and empty states, row actions and pagination in one place). A PATCH
the old backend applied wholesale is merged from the object the server returned, or saving one card
erases the others.

## Step 6: Traps that each cost a debugging round

- **Do not start loads from a render.** The React idiom, a component declaring what it needs and
  the framework fetching it, does not convert. IKON's render is a pure function of state, and a
  reactive written inside a render callback is dropped, with `WarnUpdateIgnoredInCallback` in the
  app log naming the call site. Data the screen fetches comes from a `Loader` or `UserLoader`
  field instead: the render reads `loader.Get(key)`, which shows `Loading` until the platform has
  loaded the key outside the render. A fetch a person starts (a button, a form) stays in its event
  handler.
- **`view.Text` does not inherit `font-family`.** Colour and size inherit from a parent's style
  array, but the font does not, so a `font-mono` or `font-serif` on a wrapping `Box` leaves every
  inner `Text` in the body font, and a straight transcription silently drops the export's
  display and mono faces. Repeat the font class on the `Text` that shows the words.
- **A page state a client without a URL cannot follow.** `app.Navigation.SetPathAsync` returns
  false for a client that registers no URL function (a client of the C#, C++ or Rust SDK), and the
  `url-path-route-state` pattern's rule of routing only on true then leaves every navigation
  button dead for it. Keep that rule for browsers, where false means the address bar did not move,
  and switch the page state on false only for a client whose `ContextType` is not `Browser` (the
  pattern's notes), because such a client has no URL to keep in step. A C# SDK client a person
  uses therefore connects as `ContextType.Native`, not `Browser`: as `Browser` it still gets false
  and the rule never routes it.
- **A hot reload that restarts runs `app.OnStarting` again** in the same process (one applied live does not), so startup work that resumes
  background jobs runs twice during development. Guard it so a job already running is not started
  again. The app's own log lines are in the newest `ikon-server-*.log` under
  `build/app/artifacts/bin/<App>/debug/`, which `ikon run --detach` prints as its App log; while
  the local run is live, `ikon logs` shows them first, under Local run.
- **A handler reads the reactive, not what the render captured.** A C# closure keeps the list or
  the value the render had when it built the control, so a handler that uses it saves a stale
  selection after a fast second click, and a status toggle that flips the captured value undoes
  itself. Read `_x.Value` inside the handler, and write the absolute new state.
- **Keep the render pure.** A value derived during render re-runs on every change of what it
  read. If you put an unrounded clock in a request key, every render misses the cache, every
  completed load re-renders, and one bad key saturates the shared HTTP client for every connected
  user. Round a clock that is used in a key to the hour or the day.
- **Hot reload fails for an app that runs EF Core's `MigrateAsync` in `OnStarting`** on a context that does
  not ignore `PendingModelChangesWarning`, as the `databases` guide's contexts do. The reloaded assembly's model reads as changed and the start throws
  `PendingModelChangesWarning`, leaving a blank page, so read the log before trusting one. Ignore that warning in the context's options
  (`ConfigureWarnings(w => w.Ignore(RelationalEventId.PendingModelChangesWarning))`), or stop and
  start after each C# change.
- **An HTTP handler binds one body parameter.** A parameter named after a path capture binds that
  segment, and on an `[HttpGet]` a scalar parameter (a string, number, `bool`, enum, date) binds
  from the query string by its name; any other parameter binds from the body, and the bundle build
  rejects a second one.
- **`ikon deploy` exits 0 when only the prerender build fails.** The app deploys without its
  public routes and the output warns `PUBLIC_ROUTES_UNAVAILABLE`, so read the output as well as the
  exit code.
- UI details: `onSubmit` handlers use the submitted argument, not a server-side draft; layout
  primitives take no `onClick:`, a clickable card is `view.Box` with one; a field's `label:` is
  visible, so omit it where the design had none; Lucide has no brand icons and prefers canonical
  names (`circle-play`, not `play-circle`); `hover:` never fires on touch, so pair reveals with
  `pointer-coarse:opacity-100` and give phones a drawer; `truncate` in a centred flex column needs
  `w-full`.
- **Charts follow the app theme when `theme:` is omitted**, in light and dark. A preset such as
  `ChartThemes.DefaultDark` is fixed to one scheme and is for a surface that never changes, and
  passing any `theme:` drops the brand accent of a single-series chart (the `charts` guide). Cap
  the bottom axis near 12 ticks; use a faint dashed grid, a categorical colour scheme, and
  full-contrast chart text at about 12px.
- **A backend that stays external is under-documented.** When a third-party API remains, check its
  envelope shapes, `limit` caps, cursor semantics, required parameters and error bodies against the
  live API, not the export's assumptions.

## Step 7: Verify by measurement, not by eye

- Walk every route with `ikon browse` at desktop width and at 390px, with zero console or page
  errors, and exercise the features: send a message and wait for the streamed reply, save a
  form and read the value back after a reload, toggle a setting. A `view.Link` is among the text
  driver's actions and `tap` follows it, and `--path /posts` opens the session at a deep link.
- **When the original's backend is gone** (a Lovable or Replit site whose database no longer
  answers), the parity baseline is its public pages plus the export's own screenshots, and the
  result says which screens were compared against source alone. When the live screens are behind
  a sign-in you have no account for, mount the export's own screen components in a scratch
  harness page of the export (`npm install` in a copy, one route that renders the dashboard with
  sample rows) and probe that against the app. One such diff found a shadcn `[&_svg]:size-4`
  shrinking icons, a collapsed margin and the v4 palette drift.
- **Look at the app as a stranger, every time.** The local frontend signs you in as the developer
  and a reused browser profile keeps the session, so every ordinary test runs authenticated. Run
  `ikon run --no-auto-frontend-login` with a fresh browser profile and confirm two things: the
  sign-in wall appears, and a deep link to a privileged route shows no data.
- **Exercise the writes**: open, edit, save, and confirm the value comes back from the server.
- **Check for the thing that is only true when it worked**: the list row, not the success
  toast; the app's own error card, not any page containing the word "error".
- **The computed-style parity diff.** Run the original (`npm run dev`, or the live site) beside
  the IKON app in one headless browser. Probe matched elements by text and placeholder for
  `border-radius`, `font-family`, `font-size`, `padding`, `box-shadow` and colours, and print the
  mismatches, treating notation noise (oklch against rgb of one colour, `9999px` against
  `infinity*1px`) as equal. Fix until only noise remains, and keep paired screenshots per page for
  a person to look at.

## Step 8: Finish

Build with `ikon build`, deploy with `ikon deploy`, and re-verify the deployed address as a
stranger: the sign-in wall, one full feature round trip signed in, a reload-persistence check.
Read the deploy output as well as its exit code.

The result states, in this order: every export feature present or deliberately mapped, with the
write count against the export's mutations; what did not convert and what the person does about it
(the data export and import, every user signing in again); for a conversion from a site walk, that
it was one, and the Not seen list.

A finished conversion is: every export feature present or deliberately mapped, reads and writes
alike, counted rather than estimated; nobody who should not reach a screen can, verified from a
stranger's browser; no endpoint that only the app's own UI calls and no `fetch` in the result;
pixel parity within measurement noise; real platform services behind every interaction; the phone
width working; deployed and checked live. The two failures that survive everything else are a
read-only page that looks finished and an access check that was never written, and both render
perfectly in a screenshot.
