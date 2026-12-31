---
name: ikon-convert
description: Convert, port or migrate an existing web app (Lovable, Replit, Next.js, React and Tailwind) into an IKON app, from a folder, zip, repository link or live site, or when a brief names an export under reference/.
---

# Convert an existing app into an IKON app

Profiles, each a file beside this one: `lovable` (`lovable-tagger` or `supabase/`), `replit` (`.replit`), `nextjs` (`next.config.*`); a plain Vite app has none. `ikon docs convert/<profile>` prints one.

Nothing of the old app is imported: every screen and route, and its server logic, is rewritten in C#, and the old source is only the reference for what to build.

## A small export: the whole path

A small export (a few thousand lines at most, one author, the source in hand) needs only this list,
which holds what each part needs: do not open `steps.md` for it. For a larger export, or a live
site with no source, follow "The full path" in `steps.md` instead.

1. **Find the profile and inventory before any code**: read the profile file beside this one
   (`lovable.md` for `lovable-tagger` or `supabase/`, `replit.md` for `.replit`, `nextjs.md` for
   `next.config.*`, none for a plain Vite app), then list every screen, table, AI call, email and
   scheduled job, the seed data (`seed.ts`, `seed.sql`: often the only data the example shows),
   and every write (each insert, update, delete, POST, PATCH and server action), counted. A column
   no screen reads or writes is dead: leave it out and say so. Fix the export's own defects
   instead of copying them. Note now that user accounts do not come over, and whether you have an
   export of the old rows.
2. **Scaffold** beside the export, or in a subfolder of it when you may write only there ("Where the
   app goes"): `ikon new <Name> --minimal --private`, with `--org-id` on an account with several
   organisations. A new app requires sign-in and lets any account in. `--private` also sets `Roles`,
   which admit only people given a role (you get `admin`), and offers no guests; use it for an export
   that only named people use. Leave `--private` off where anyone may sign up and all data is per
   user. For a site anyone may read, even if only writing needs sign-in, leave it off and set `Guests`
   (`_start`, "Public to read, sign-in to write"). Invite-only needs `invite-link-membership` on top.
   Never scaffold by hand when it fails: read why. The config is `ikon-config*.toml`.
3. **Read the platform side**: AGENTS.md whole, then only the guide sections the inventory needs:
   `theming` for the palette, `databases` ("Dapper and raw SQL" for a few flat tables),
   `app-structure` ("SessionIdentity & ClientParameters") for who shares an instance, and
   `tokens.md` beside this file when the export uses shadcn.
4. **Transcribe each screen into C#**, one partial class per screen. Check the Tailwind version
   first: a v4 export (`@import "tailwindcss"`, `@theme`) copies its classes as written; a v3 one
   (`@tailwind base`, `tailwind.config.*`) is renamed as you write: `shadow-sm` to `shadow-xs`,
   `shadow` to `shadow-sm`, `rounded-sm` to `rounded-xs`, `rounded` to `rounded-sm`, `blur-sm`/`blur`
   to `blur-xs`/`blur-sm`, `ring` to `ring-3`, `outline-none` to `outline-hidden`, `bg-opacity-50` to
   `bg-black/50` (`*-opacity-*` has no rewrite: IKON035). A shadcn export maps `rounded-lg/md/sm` to
   its `--radius`; for it keep the names and set the theme keys `["rounded-lg"]`, `["rounded-md"]`,
   `["rounded-sm"]` to the config's values. A bare `border` (gray-200 in v3) stays as written:
   Crosswind draws it as the neutral hairline (`border-secondary`). No `prose` classes: use `view.Markdown`. The config's colours, fonts and radii
   and the CSS variables become `IkonTheme` keys in the app constructor, `Mode = ThemeMode.Fixed`
   for one look, a `DarkMode` block for `dark:`; v4 re-tuned the palette, so pin the export's
   steps (`["red-500"] = "#ef4444"`); a font key takes a family name or a stack, and Tailwind's
   system stack goes to `["font-body"]`. shadcn's `bg-primary` button becomes `bg-brand-solid`, since `bg-primary` is
   the page surface here (`tokens.md` has the rest).
5. **Each API route or server action becomes a method** on the app class that the UI handler calls
   (the user is `ReactiveScope.UserId`), fetched state becomes a reactive the server holds (loading
   flags, cache invalidation and polling are deleted), and the tables go to the built-in Postgres
   (EF Core: `ikon db migrate add`; Dapper: startup DDL; row-level security becomes a `WHERE` on `ReactiveScope.UserId`). Only
   what another program calls stays an `[HttpGet]` or `[HttpPost]` endpoint; Stripe, Twilio,
   Resend and web push become `app.Payments`, `app.Telephony`, `app.Email` and `app.Notifications`.
   Cron becomes a `[Scheduled]` method (`Daily = "05:00"`, `EveryHours = 6`); a job a request started and forgot becomes a `Task.Run` under
   `app.BackgroundWork.StartAsync(expectedDuration, reason)`; files `app.Files`; environment
   variables `app.Secrets` (`ikon secret set`); an LLM call `Emerge.Run`, with no provider key.
   Per-user data is `SessionIdentity(UserId)`, shared data `SessionIdentity()`, rooms an identity
   keyed by the room. A public read-mostly site whose visitors share one identity
   (`SessionIdentity()`) sets `MaxClients = 500` and `MaxShards` above 1 under
   `[Provisioning]` in `ikon-config*.toml`, so one instance does not serve them all; each shard has its own state, so shared records live in a database (`scaling` guide).
   Old rows are loaded from an export with `ikon db query --input seed.sql --yes`, or `ikon db import data.dump --clear --yes` for a `pg_dump --format=custom` archive (it refuses a database that already holds tables, and `--clear` drops them first, after the question `--yes` answers; `ikon db url --uri` for another tool); a seed the app
   depends on is inserted in `app.OnStarting` one row at a time on a unique key (`ON CONFLICT (slug) DO NOTHING`), never
   because "the table is empty": every per-user instance and the deploy's boot capture run it (`databases` guide, "Rows every copy
   starts with"; `app.Seed` profiles run only when explicitly requested).
6. **Sign-in is the platform's**: keep the export's methods in `[Surface.Auth] Methods` and open the
   dialog with `ClientFunctions.LoginShowAsync(reason)`; never rebuild a redirect flow. IKON has no
   GitHub sign-in, so a GitHub login becomes the `email` method's one-time code, which gives no name
   or picture: ask for a name at the first visit (`profiles-and-roles` guide). There is no password
   reset. A private app keeps `Guests = "off"` (the default); `ReactiveScope.UserId` is filled for
   guests too, so it is not a sign-in check.
7. **Convert every write with its read**, and count the writes against the inventory. A read-only
   page looks finished. Where a write must wait, leave a "coming soon" in rather than a read-only
   imitation.
8. **Traps** (each cost a debugging round): a reactive written inside a render is dropped, so load
   in the handler that opens the screen, never from a render; `view.Text` does not inherit
   `font-family`, so repeat the font class on the `Text`; a handler reads `_x.Value` itself rather
   than what the render captured; a hot reload that restarts runs `OnStarting` again, so guard job restarts, and
   an EF Core `MigrateAsync` there throws `PendingModelChangesWarning` unless that warning is
   ignored in the context options; an HTTP handler binds one body parameter.
9. **Check it**: an `ikon browse` walk of every screen at desktop width and at 390px with no
   console errors, every write saved and read back after a reload, and the sign-in wall seen
   from a stranger's browser (`ikon run --no-auto-frontend-login`, `look` for a screenshot).
   Compare screenshots with the export instead of running the computed-style diff. A plain local
   run uses the app's cloud data.
10. **Deploy and report**: `ikon deploy`, the same checks on the deployed address, and a result that
   lists the features that came over, the write count against the export's mutations, and what did
   not convert: the user accounts always, and the old rows when there was no export of them, so the
   app starts empty.

## Read in this order

1. A small export (a few screens and tables, one author, the source in hand): only the list in "A small export: the whole path" above (`ikon docs convert --section "A small export"`), which needs no other file; do not open `steps.md`. Large exports and a live site with no source only: `steps.md` steps 0 to 8, in order, one at a time as the work reaches them.
2. The profile file beside it that matches the export: `lovable.md`, `replit.md` or `nextjs.md` (`ikon docs convert/replit` prints the Replit one; `convert/lovable`, `convert/nextjs` the others).
3. A large export only: steps 4, 5 and 6 of `steps.md` before the first build: the backend, the writes, the traps.
4. Guide `databases`, "Dapper and raw SQL", for the tables.
5. Pattern `url-path-route-state` for screens that follow the address bar.
6. Pattern `endpoint-and-mcp-tool` for an API route another program calls.
7. For each feature of the app (a habit week, live captions, roles), run `ikon docs --search "<its nouns>"` and `ikon docs _start --section "By kind of app"`, and start from the named pattern before reading guides.

An IKON app is one C# app: each screen of the export becomes C# `view.*` calls, each API route or
server action a method on the app class, each table a table in the app's Postgres.

**Where each part of an export goes** (one screen; the `steps.md` sections are for a large export, and the small-export list covers the same):

| In the export | Becomes | Open |
|---|---|---|
| A page or component, Tailwind classes | C# `view.*` calls, classes kept in the v4 spelling | step 2, guide `theming` |
| shadcn tokens, `tailwind.config`, CSS variables | `IkonTheme` keys | `tokens.md` |
| A route (`/items/:id`, `app/x/page.tsx`) | state in the address bar | pattern `url-path-route-state` |
| An API route or server action | a method on the app class | step 4 |
| An API route another program calls | an `[HttpGet]` or `[HttpPost]` endpoint | step 4, pattern `endpoint-and-mcp-tool` |
| A table, Supabase, Prisma or SQL | a table in the app's Postgres | guide `databases` ("Dapper and raw SQL"), step 4 |
| An RLS policy (`auth.uid() = user_id`) | a `WHERE` on `ReactiveScope.UserId` | `lovable.md`, rule 3 of step 4 |
| `supabase.functions.invoke` | a method on the app class, or `Emerge.Run<T>` if it calls an LLM | `lovable.md` |
| `supabase.auth` | `[Surface.Auth] Methods` | step 4b, `lovable.md` |
| Sign-in, a GitHub or Google login | `[Surface.Auth] Methods` | step 4b |
| An OpenAI or other model call | `Emerge.Run<T>()` or the matching generator | AGENTS.md "AI services" |
| A cron job or scheduled function | a `[Scheduled]` method with `Daily`, `Weekdays`, `Weekly`, `EveryHours` or `EveryMinutes` | guide `endpoints-webhooks` |
| A file upload or storage bucket | a `CloudFilePrivate` asset | guide `asset-system` |

The reasons behind the rewrite, what the result is and the nine-step path for a large export are in `steps.md` (`ikon docs convert/steps --section "The full path"`).

## Where the sources are

- **A folder the person named.** Read it in place.
- **A `reference/<name>/` folder in the app.** Studio put the handed-over sources there, committed
  with the app. Read it in place and leave it there. Nothing under `reference/` compiles.
- **A repository link.** Clone it beside the app, never under `app/`, where everything compiles as
  the app.
- **A live site and no source.** Do step 0b first. A site at `*.lovable.app` or `*.replit.app` has
  its source available, so ask for it before building from a site walk.

The IKON tool also writes this playbook into the app's own
`docs/Ikon.Agentic.Docs/playbooks/convert/`, beside the guides. The two copies are the same text, and
`ikon docs` refreshes the app's copy. Before there is an app, the coding agent has it as the
`ikon-convert` skill of the IKON plugin, which `ikon install skills` adds.

## Where the app goes

Create the app in a new folder, with the `ikon new` command from step 2 (`--private` and
`--org-id` as there):

- **You may write beside the export:** run `ikon new <Name> --minimal` from the folder that holds the
  export's folder.
- **You may write only inside the export's folder** (the parent holds other people's folders): run
  `ikon new <Name> --minimal --project-dir ./ikon-app` in the export's folder.

Never create it in the export's own folder with `--project-dir .`, because the two use the same
folder names (a Next.js export's `app/`, a Vite export's `public/`). When the export is a git
repository, an app created inside it does not get a repository of its own: `ikon new` makes no
commit, and `ikon save`, `pull`, `restore` and `revert` refuse. The export stays where it is:
`ikon new` does not touch it, the old source is the reference to port from, and deleting it is the
person's decision.

## Step 0: Fingerprint the source and read its profile

Decide the profile from the files, then read the profile file before step 1. It is in the same
folder as this file, wherever this file was loaded from (a plugin's skill folder,
`~/.claude/skills/`, `~/.agents/skills/`, or the app's `docs/Ikon.Agentic.Docs/playbooks/convert/`). It names the files to
read first and the mappings particular to that source.

| Signal | Profile | Read |
|---|---|---|
| `lovable-tagger` in `package.json`; or `supabase/` beside `components/ui/`, usually with `src/integrations/supabase/` | **Lovable** | `lovable.md` |
| `.replit`, `replit.md` or `attached_assets/`; `@replit/vite-plugin-*` in `package.json`. `artifacts/` and `lib/` at the root with `[agent] stack = "PNPM_WORKSPACE"` in `.replit` is the workspace layout | **Replit** | `replit.md` |
| `next.config.*`; or `app/layout.tsx` or `pages/_app.tsx` with `next` in `package.json` | **Next.js** | `nextjs.md` |
| `tailwind.config.*` or a `package.json`, and none of the above | **Generic** | the common path below |
| None of these | Not a web app export. Say so and ask what the files are. | |

A repository archive from GitHub wraps everything in one top-level folder, so look inside it. When
a repository holds several apps, ask which one to convert rather than guessing.

Steps 0b to 8 are in `steps.md`, beside this file; `ikon docs convert/steps` prints it (`--section "Step 4b"` for one step).
