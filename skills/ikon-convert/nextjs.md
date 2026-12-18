# Next.js profile

A Next.js app mixes rendering and backend in one codebase: pages, server components, API routes
and server actions. The App Router (`app/` or `src/app/`) and the Pages Router (`pages/`) differ in
file layout and in how the backend is written, so find out which one the export uses first, or
both.

## Read first

Skip a row whose file the export does not have. A small app has only a handful of these files,
and a starter has most of them.

| File | What it is |
|---|---|
| `next.config.*` | Redirects, rewrites, image domains, environment variables exposed to the client, and the plugins wrapped around the config (a PWA service worker, bundle analysis). The redirects become navigation; the plugins are left behind. |
| `app/layout.tsx`, `app/**/page.tsx` | App Router screens. A `layout.tsx` is a shell shared by its subtree; a `page.tsx` is a screen. One partial class per screen. A folder in parentheses, `(marketing)`, groups routes without a URL segment; `[id]` is a route parameter; `[locale]` at the top with an i18n `middleware.ts` means every route is translated. |
| `app/**/loading.tsx`, `error.tsx`, `not-found.tsx`, a `notFound()` call inside a page | The loading, error and missing states of a subtree. They become the `Skeleton.*`, `Alert.*` and `EmptyState.*` renders of the screen, which AGENTS.md asks for anyway; a page without them shows the framework's defaults, which the app still needs as states of its own. |
| `app/layout.tsx` with `next/font` | The font the whole app renders in (`Geist`, `Inter` from `next/font/google`). It becomes the theme's `font-body` and `font-heading`; a Google Fonts family is bundled by name. |
| `prisma/seed.ts`, a Drizzle seed script | Often the only data the app ever shows, and sometimes a row a write depends on (a first user that posts are filed under). Step 1 lists it; rule 8 of step 4 says how it comes over. |
| `app/**/@slot/`, `(.)route/` | A parallel route with an intercepting route: a page shown as a modal over another. It is a Dialog in the screen's partial class, not a route. |
| `app/**/route.ts` | API routes. Each is deleted or becomes an endpoint by rule 5 of step 4. OAuth callbacks and OTP endpoints under `app/api/auth/` are the auth system (rule 6). |
| Files with `'use server'`: `actions.ts`, `action.ts`, or a function inside a page | Server actions. Each becomes a method, one to one (rule 1). This is the closest analogue IKON has. A `next-safe-action` client wrapping them carries the zod schema (the method's validation) and an auth middleware (a check on `app.CurrentClientContext is { IsAnonymous: false }` in the method; `[RequireLogin]` guards only a `[Function]` the client calls, not a method a C# handler calls directly). |
| `pages/**/*.tsx`, `pages/_app.tsx` | Pages Router screens. `getServerSideProps` and `getStaticProps` are the data the screen needs: held state (rule 2). |
| `pages/api/**` | Pages Router API routes. Same rule as `route.ts`. |
| `middleware.ts` | Auth redirects and locale routing. The redirects become a surface with `Guests = "off"` and its sign-in wall; locale routing becomes the app's own navigation, with the strings from `locales/*.ts` (the `frontend-fundamentals` guide covers i18n). |
| `prisma/schema.prisma` (and `prisma.config.ts` from Prisma 7), `drizzle/*`, `db/schema.ts` | The entities. |
| `lib/server/*` or `lib/*`: `db.ts`, `auth/`, `payment.ts`, `mail.ts`, `upload.ts` | The services behind the actions: the database client, the session and OAuth code (Lucia, Auth.js, NextAuth, `arctic`, `@oslojs/*`), Stripe, Resend, UploadThing. Each maps to a platform service (rule 5). |
| `auth.ts`, `app/api/auth/[...nextauth]/route.ts` | NextAuth. Becomes `[Surface.Auth]` in `ikon-config`. |
| `emails/*.tsx` | Transactional email templates (react-email). The text and the moment each is sent are features to inventory; sending is `app.Email`. |
| `content/**/*.md`, `velite.config.ts`, `contentlayer.config.*` | Markdown content with a schema. The files go under `private/` and are read with `app.Files.Private`; the schema is a C# record. |
| `robots.ts`, `sitemap.ts`, `manifest.json`, `sw.ts` | SEO and PWA. SEO becomes the boot snapshot and SEO configuration the `parallax-overview` guide describes; the service worker is left behind. |
| `.env.example`, `example.env`, `.env.vault` | Which secrets and services the app needs. |
| `tailwind.config.*`, `app/globals.css` | The theme. Many Next.js apps use shadcn too; `tokens.md` applies. A `prefers-color-scheme: dark` block in `globals.css` is the `.dark` case of step 2, unless every page paints over it, which makes the app one look. |

## Mappings particular to Next.js

- **File-based routes become one page state and one partial class per route.** `/posts`,
  `/posts/[id]` and `/posts/new` are a `ClientReactive<string>` page created with
  `ClientReactive.Create` from `app.Navigation.CurrentPath`, which already holds a deep link's path
  on the client's first frame, and kept in sync by `PathChangedAsync` (it fires for the client's own moves, not for the app's `SetPathAsync`: call the route function beside it), with `view.Link(href:)` for every
  `next/link`. The `url-path-route-state` pattern is the whole shape. A browser keeps its rule of
  returning when `SetPathAsync` returns false; only a client whose `ContextType` is not `Browser`,
  which has no URL bar and always gets false, switches the page anyway. A C# SDK client a person
  uses therefore connects as `Native`: as `Browser` it still gets false and the rule never routes it.
  Do this first, because every screen depends on it. The export usually has no navigation of its
  own between its routes, and a list whose items do not link to the item page is an export defect
  to fix (step 1).
- **A `min-h-screen` page column** becomes content inside the shell's `ScrollArea`. The shell
  owns the viewport (`h-screen`), as AGENTS.md asks, and a page centred with `justify-center`
  keeps its centring with a minimum height of the viewport minus the shell's bar.
- **A server component that fetches** (`async function Page() { const rows = await db.query... }`)
  is held state rendered by the screen's partial class: the query runs in a method or a lifecycle
  callback, and the render reads the reactive. The render never fetches (step 6, first trap).
- **A client component** (`'use client'`) with `useState` becomes `ClientReactive<T>` for view
  state, or `UserReactive<T>` for a draft that should survive a reload.
- **A `route.ts` that only the app's own frontend called** is deleted, and its body becomes a
  method. One that served a webhook or another system stays as `[HttpPost]` or `[HttpGet]`: a
  Stripe webhook does, an OAuth callback does not (the platform signs the user in). Its URL
  changes, because the app's host is new, so the sender is pointed at the new one; its path can stay,
  since the platform serves endpoints under `/api` (declare `/stripe/webhook` for what was
  `/api/stripe/webhook`), and
  a caller outside the platform needs `Auth = EndpointAuth.Public` or a grant URL, since endpoints
  default to `EndpointAuth.Grant`. An `[Mcp]` tool defaults to `EndpointAuth.User` instead, so a
  public read-only tool needs `Auth = EndpointAuth.Public`.
- **A server action** becomes a method with the same arguments; `revalidatePath`,
  `revalidateTag` and the `redirect()` after a write are deleted, because a changed reactive
  re-renders on its own and the handler navigates. A `<Form action={createPost}>` or
  `next/form` is a form whose submit calls the method.
- **NextAuth, Lucia or a hand-rolled session** (`getServerSession`, `useSession`, `signIn()`,
  `getCurrentSession()`, a `Session` table with cookies) becomes `[Surface.Auth] Methods` and
  `ClientFunctions.LoginShowAsync`, which opens the sign-in screen with every method in the entered surface's `Methods` list, email included (`LoginAsync(provider)` only sends the user to one OAuth provider and does nothing for `email`); `session.user.id` is `ReactiveScope.UserId`. The platform has no GitHub sign-in, so a GitHub login becomes the `email` method's one-time code. The `Session` and
  `EmailVerificationCode` tables are dropped, and the app's own `User` columns (plan, settings)
  stay as an entity keyed by `ReactiveScope.UserId`.
- **Stripe** (checkout sessions, a customer id on the user, the webhook) becomes `app.Payments`
  with its entitlement check; **UploadThing or S3 presigned uploads** become `view.FileUpload` with
  the asset-storage start hook; **Resend or SendGrid** become `app.Email`.
- **`next/image`** becomes `view.Image` over files in `public/`. The app's content policy blocks images
  from other sites, so copy the remote images of `images.domains` into `public/`. If a
  site's images change, list the site in `[ContentPolicy] AllowedOrigins` in `ikon-config.toml` instead.
- **`next/link` and `useRouter`** become the app's navigation; `searchParams` become query
  parameters the `app-structure` guide describes.
- **ISR, `generateStaticParams` and the `metadata` export** become the boot snapshot and SEO
  configuration the `parallax-overview` guide describes; there is no build-time rendering step.
- **Vercel cron (`vercel.json` `crons`)** becomes `[Scheduled]` methods (`0 5 * * *` is `Daily = "05:00", TimeZone = "UTC"`, `0 */6 * * *` is `EveryHours = 6`), whose intervals are at least an hour (a shorter one is
  slowed to an hour); a job that ran more often usually belongs in the code a request runs, and only work that must run unattended is a loop started from `Main` (rule 7 of step 4). A job that mails every user lists them with `GetAllProfilesAsync` on a `ClientProfiles` the app holds (`private ClientProfiles Profiles { get; } = new(app);`), which returns only people who have opened the app and throws `BackendPageCapException` past its `maxResults` (1000 by default) rather than truncating, so an app with more users passes a larger `maxResults`. Edge runtime declarations are
  left behind.
- **Prisma and Drizzle** become EF Core entities over the app's default Postgres; `prisma migrate`
  history becomes EF Core `ikon db migrate add`. Rows export from the old database and load into the app's
  (rule 8).
