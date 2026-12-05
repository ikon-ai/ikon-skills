# IKON: what it is and why build on it

Read this when someone asks what IKON is, what it can do, what it is good for, or why they would
build on it, before or after they have an app. Answer the question they asked in their own terms:
connect what follows to what they want to build, pick the two or three points that matter for it,
and offer to start (`ikon new`, in SKILL.md). Say only what this file says. Never make up a price,
a feature, a customer or a number. For anything not covered here, `ikon docs --search <words>`
searches the developer guides once the tool is installed.

## In one paragraph

IKON is a platform for building and running apps with a coding agent. Coding agents have made
writing software cheap. Running it is still a lot of work: hosting, a database, sign-in, AI
providers, realtime, audio and video, security, billing and operations. IKON has built all of that
and operates it, so the app contains only what is specific to the person's own idea, and the agent
spends its effort on the product. A conventional web app runs only when a request comes in. An IKON app keeps running between
requests.

## The highlights

- **One program instead of a stack.** An IKON app's state, logic and screens are written together in
  C#. There is no separate frontend, backend and API to design and keep in sync. Writing one feels
  closer to writing a desktop app than a web app: the program draws its screen from its own state,
  and the platform delivers that screen to every browser and phone.
- **Live and multi-user from the first line.** An app runs in the cloud as a long-running program.
  Web, phone and device clients join the same running app and share its state: press a button on a
  phone and the browser shows the change at once, with no sync code written for it.
- **It keeps working when people leave.** Timers, loops, scheduled methods and AI agents keep
  running after the last tab closes. An idle app stops by itself and starts again when someone
  joins, a webhook arrives, a device connects or a scheduled method is due.
- **One subscription covers it all.** It includes hosting, databases, sign-in, 200+ AI models, audio and video,
  telephony, email, payments, usage tracking and spend limits. No third-party accounts or API keys
  to set up, apart from the merchant account a payment provider requires.
- **Built for coding agents.** The APIs, the documentation, the `ikon` tool and the build warnings
  are written for an agent to use. It works with Claude Code, Codex, Antigravity, GitHub Copilot,
  Cursor and IKON Studio, and the app is the same whichever built it.
- **Much less code.** In IKON's own comparisons, real applications needed roughly 10 to 40 times less
  application code than their conventional equivalents, counting only the code a team writes.
- **Familiar technology.** C# and .NET 10 on the server, React on the web, Flutter on phones,
  PostgreSQL and git. Existing C# libraries and NuGet packages work as they are.
- **European.** IKON is a Finnish company. Apps, databases and files are hosted in the EU by default,
  and an organisation can keep its AI requests on EU routes.

## What every app has from day one

| Need | On IKON |
|---|---|
| Hosting and deploy | `ikon deploy`, with a custom domain per app |
| Database | Managed PostgreSQL with pgvector, created on first use, with daily backups and 7-day point-in-time recovery |
| Sign-in | Google, Microsoft, Apple, Facebook, email link and passkeys, chosen in the app's configuration |
| Enterprise SSO | Your customers' own identity provider (Microsoft Entra, Google Workspace, Okta, Keycloak) with SCIM provisioning, on the Enterprise plan |
| AI | 200+ models for text, images, video, speech, music, embeddings, OCR and web search. Switching models is a one-word change |
| Spend control | Every AI call is metered, and spend limits per user, app and organisation are checked before the call |
| Shared live state | Every connected client sees the same state, with no extra code |
| Audio and video | Built in, in the browser and on phones. The audio and video reach the app itself, so it can listen, transcribe, mix and speak |
| Background work | The app is a long-running process with scheduled methods and pipelines |
| Phone and messaging | SMS, phone calls, WhatsApp, email in and out, push notifications |
| Payments | Payments, subscriptions, offers and entitlements |
| Integrations | Google Workspace, Microsoft 365 and Teams, Slack, GitHub, IMAP mail, Procountor, and a browser the app can control |
| APIs for other systems | HTTP endpoints, webhooks and MCP tools, each declared with an attribute on a method |
| Other clients and devices | SDKs for C#, TypeScript, C++, Rust and Dart, down to microcontrollers, so an existing product, game or device can join an app |
| Phone apps | A Flutter client that connects to the same app and shares its state |
| Privacy | Consent records, user-data erasure, data export and a tamper-evident audit log |
| Version control | A git repository per app, hosted by IKON; your own GitHub or GitLab repository can be connected |
| Finding what broke | Logs grouped into named issues per app version, and sessions, people and costs reported per app |

## Good fits

IKON is at its best when an app has to do more than answer requests:

- **AI that takes part.** An AI agent that joins a call, listens and speaks, watches a camera, or
  keeps working on a task overnight.
- **Voice and video.** Calls, meetings, classrooms and broadcasts, with the AI in the conversation.
- **Shared, live work.** Boards, editors, games, dashboards and control rooms that several people
  use at once.
- **Devices and the physical world.** Sensors, machines and microcontrollers that join the same app
  as the people using it.
- **Internal tools for a company.** Many small apps that share sign-in, billing, security and
  governance, so each extra app is cheap to add and run.
- **Turning an existing web app into an IKON app.** The `ikon-convert` skill moves an app exported
  from an app builder, or a React and Tailwind app, onto IKON.

It is in production today for video meetings, a voice-first AI classroom, calls inside a messenger,
video chat, camera analysis, and a SaaS product that bills real subscriptions.

## How an agent builds on it

- **One tool.** `ikon new`, `run`, `browse`, `deploy`, `db`, `docs`, `costs` and the rest. The agent
  never needs a cloud console.
- **Documentation for agents in every app.** More than 80 guides and about 180 tested code patterns
  sit in the app's folder, with an index the agent reads first. Each guide is checked against the
  code whenever an API it names changes.
- **Build warnings that teach.** Each of IKON's build warnings names a mistake and how to fix it.
- **The agent tests what it built.** `ikon run --ai mock` runs the app without spending on AI, and
  `ikon browse` lets the agent use the running app as text: read the screen, tap, type and take a
  screenshot.
- **Tested with agents new to IKON.** IKON runs trials where a coding agent gets only the `ikon` tool
  and an app idea, and changes the platform wherever the agent loses time.

## Security, by design

- **Little to steal in the browser.** It receives drawing instructions over an encrypted
  connection. No database credentials, AI provider keys or business logic reach it.
- **No database exposed to clients,** so there are no client-side access rules to get wrong.
- **AI keys stay in the platform.** The app's code never sees a provider key, and quotas and spend
  limits are checked before a model is called.
- **Isolation.** By default each running app gets its own container, with its own process, file
  system and network.
- **Approval gates and audit.** A function can require a person's approval before it runs, and
  administrative actions are recorded in a hash-chained audit log.
- **Encrypted, with post-quantum key exchange.** Client connections use TLS and DTLS, and TLS uses
  hybrid post-quantum key exchange with every client that supports it.

## Connectivity

Audio, video and data reach every client, in the browser, in Flutter and in every SDK. When a direct
connection fails, the reliable channel falls back to a WebSocket, and then to a proxy on port 443, so a client on a
network that allows only HTTPS still connects, and IKON runs the relay servers that get clients
through firewalls and mobile networks. One app holds tens of thousands of connected clients on a
large enough server, and up to 100,000 in IKON's load tests; a larger audience is split across
shards.

## Ownership and export

- **The code is yours.** An IKON app is an ordinary C# project in a git repository you can clone at
  any time.
- **The data can be exported:** the app's configuration, a dump of each database, its files and its
  user directory.
- **The models are replaceable.** Nothing in an app is tied to one AI provider.

## Pricing

Everything is paid in IKON credits: AI calls, the time an app runs, databases and storage, traffic
and messages. The Pro and Business plans are monthly and include credits, Enterprise is agreed per
customer, and extra credits can be bought at any time and do not expire. AI is usually the largest
part, and every AI call is visible in one place and can be capped per user, app and organisation.
`ikon plan list` shows the plans and what each costs, and `ikon credits` the balance.

## IKON Studio

People who would rather not use a terminal can build in IKON Studio in the browser: they describe
the app, and AI agents plan, build, run and test it, using the running app before calling it done.
Studio can also use the person's own coding agent on their own computer, which IKON Desktop sets up
without a terminal.
