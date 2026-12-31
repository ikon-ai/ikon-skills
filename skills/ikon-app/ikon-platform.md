# IKON platform overview

What the IKON platform provides, how an app is built and run, how pricing works, and the questions asked most often. Facts are as of 2026-12-15. An item marked *coming* is in development and not yet available.

## 1. In short

You know your field and the problem you want solved. A coding agent can now write the app for it quickly. Running that app is still the hard part: hosting, realtime audio, security, databases, sign-in, AI providers and billing usually come from separate vendors that someone has to connect and look after. IKON is all of that in one platform built for coding agents, with one subscription and one bill. Your time goes into your own problem, and IKON handles the technical work that does not move it forward.

- **Code is replacing configuration.** Coding agents have made custom software cheap to write. Running it is still expensive: hosting, databases, sign-in, AI providers, realtime, audio and video, security, billing and operations. IKON has built that part and operates it, so a team writes only what is specific to its own problem.
- **One program instead of a stack.** The state, the logic and the screens of an app are written together in C#. There is no separate frontend, backend and API to design and keep in sync.
- **One subscription.** It covers hosting, databases, file storage, sign-in (SSO on Business and Enterprise), nearly 300 AI models, audio and video, telephony, email, payments, usage tracking and spend limits. There are no third-party accounts or API keys to set up, apart from the merchant account a payment provider requires. Credits are prepaid, so usage never turns into a surprise bill.
- **Built for coding agents.** The APIs, the documentation, the `ikon` tool and the build warnings are written for an agent to use, and the `ikon` tool manages everything, from creating and deploying apps to plans and credits. Build with Claude Code, Codex, Cursor, Antigravity or IKON Studio.
- **Every app is live and multi-user.** An app runs in the cloud. People on the web and on phones, AI agents and devices join the same running instance and share its state, from one person to tens of thousands. The app keeps working when they leave.
- **Familiar technology.** Compiled C# and .NET 10 on the server, React on the web, Flutter on phones, PostgreSQL and git.
- **Global, based in Finland.** IKON is a Finnish company, and its backend and the backend's data run in Finland. Apps can run around the world, close to their users, and the developer chooses where each app's data is kept. An organisation that has to keep everything in the EU can do so (section 10).
- **Your choice of where it runs.** In IKON's cloud, or on your own servers as part of IKON's cloud (Private Hosts).

## 2. From configuration to code

- Programming used to be slow and expensive. A company bought a packaged system and configured it as far as the system allowed. Where it still did not fit, the company changed its own process.
- Coding agents changed the cost. Software that fits one company's process exactly is now affordable, and so are many small apps for specialised needs.
- The code was never the whole cost. Each new app also needs somewhere to run, a database, sign-in, AI access, security and someone to operate it.
- IKON provides these once, for every app, so the team can spend its time on the problem it is solving and the domain it knows.
- Apps on one platform share sign-in, billing, security and governance, so each additional app is cheap to add and run.

## 3. One program instead of a stack

- A conventional web app is several projects: a database schema, a backend with an API, a frontend with its own copy of the state, and the code that keeps them in sync. Adding one feature means changing all of them.
- An IKON app is one C# program. The state, the logic and the screen of a feature are written together, often in one file. The frontend and the backend are not separate, so there is no API to design between them.
- Writing one is closer to writing a desktop application than a web application. The program draws its screen from its own state, and the platform delivers that screen to every browser and phone.
- For engineers: this is server-driven UI, with shared multi-user state, native clients, media and AI built in.

A complete app, shared live by everyone who opens it:

```csharp
return await App.Run(args);

public record SessionIdentity();
public record ClientParameters();

[App]
public class CounterApp(IApp<SessionIdentity, ClientParameters> app)
{
    private UI UI { get; } = new(app, new IkonTheme());

    // One value on the server, shared by everyone who is connected
    private readonly Reactive<int> _counter = new(0);

    public async Task Main()
    {
        UI.Root([Page.Default], content: view =>
        {
            view.Column(["items-center gap-4 p-6"], content: view =>
            {
                view.Text([Text.Body], text: $"Count: {_counter.Value}");
                view.Button([Button.PrimaryMd], text: "Increment",
                    onClick: async () => _counter.Value++);
            });
        });
    }
}
```

- Open it in two browsers and on a phone, and press the button in one. The number changes in all of them.
- No API, client-side state or synchronisation code is written for that.
- The same file runs on a developer's machine and in the cloud, from the first run.
- There is no rewrite between the prototype and production. The app shown in the first demo is the one that goes into production.

## 4. What every app has from day one

Each item on the left can be assembled from separate services. On IKON it is already there. An item marked (Team), (Business) or (Enterprise) needs that plan or a higher one.

| Need | Usually assembled from | On IKON |
|---|---|---|
| Hosting and deploy | A cloud account, containers, CI, TLS, domains | `ikon deploy`. Custom domains: one for one app on Solo, one for each app on Team and up to three for each app on Business. Compute sizes from 256 MB to 4 GB of memory, and larger on request, changed with one command. The plan sets the largest size |
| Database | A provisioned Postgres, backups, migrations, connection secrets | Managed PostgreSQL with pgvector and plain SQL, created on first use on a shared server. One command moves it to a larger tier or a dedicated server, or it moves by itself as it grows. Dedicated tiers have 7-day point-in-time recovery |
| File storage | An object storage bucket, its access keys and an upload service | Storage for any kind of file in every app, through a simple API, with no size limit |
| Sign-in | An auth vendor or your own code | Google, Microsoft, Apple, Facebook, a one-time email code and passkeys, declared in the app's configuration. Guest access can be turned on |
| Enterprise SSO | An SSO vendor's enterprise tier | (Business) Your customers' own identity provider over OpenID Connect (Microsoft Entra, Google Workspace, Okta, Keycloak), so people sign in with their work account. SCIM provisioning on Enterprise |
| AI models | An account, key, SDK and bill per provider | Nearly 300 models, ready to use with no keys of your own: text, image, video, speech, music, embeddings, OCR, web search. Changing the model is a one-word change |
| Speech | A speech-to-text vendor, a text-to-speech vendor and audio streaming code | Speech recognition and speech generation, streamed in both directions, with turn detection for spoken conversations |
| Your own models | A gateway of your own | (Enterprise) Your own provider keys, and your own model endpoints, such as a self-hosted model |
| AI rules for the organisation | A model gateway with policies of your own | Admins choose the allowed AI providers and models, cap each model's monthly spend, and can limit calls to chosen routes, such as Claude only through AWS in the EU. The rules apply to the coding agents too. When a provider retires a model, calls move to its successor and the organisation is told in advance |
| AI agents in the app | An agent framework, storage for conversations, tool plumbing | Personas, tools, helper agents, stages, a credit cap per conversation and rollback. Conversations are kept in the app's database, and tools can come from any MCP server. AI agents can also use the app's own screens, and actions such as paying can be kept for people only |
| Answers from your own data | A vector database, an embedding pipeline, a retriever | Search with embeddings and reranking in the app's PostgreSQL, and plain-language questions answered from the app's own database |
| AI labelling | Watermarking and notices of your own | Generated images carry a C2PA mark and an invisible watermark, and a ready component shows the notice the EU AI Act's Article 50 asks for |
| Usage and cost | Your own metering and caps | Every AI call goes through IKON, so each call is metered. Spend limits per user, app and organisation are checked before the call |
| Shared live state | A WebSocket layer, sync logic, conflict handling | Every connected client sees the same state, with no extra code |
| Audio and video | Signalling, relay servers, a media server, codecs, reconnection | Built in. Audio and video reach the app itself, so the app can listen, transcribe, mix and speak |
| Low-latency data | A UDP or WebRTC data channel per platform | An unreliable low-latency channel in every SDK, with automatic fallback |
| Background work | A queue, workers, a scheduler, retries | The app is a long-running process, with scheduled methods and pipelines |
| Other clients and devices | A second client stack and a protocol | SDKs for C#, TypeScript, C++, Rust and Dart, down to microcontrollers: on an ESP32 the C++ client needs about 100 KB of flash. Unity apps join through the C# SDK |
| Phone and messaging | An account per channel | SMS, phone calls with an AI that listens and speaks, WhatsApp on your own number, email in and out, push notifications. Phone numbers come from 46elks in the EU or from Twilio, each bought with one command |
| Payments | A payment integration plus entitlements | Payments through Stripe, subscriptions, offers and entitlements |
| Integrations | An OAuth app per service | Tested connectors for Google Workspace, Microsoft 365 and Teams, Slack, GitHub, HubSpot, IMAP mail, and a browser the app can control. Their keys go in the app's own secrets. Anything else can be called directly, with full network access |
| APIs for other systems | An API layer | HTTP endpoints, webhooks and MCP tools, declared with an attribute on a method, so other systems and AI agents can call the app. Nothing is reachable from outside until the app declares it |
| Devices and sensors | A gateway and a protocol of your own | TCP, UDP and TLS ports declared in the app's configuration, so a device can send data without an IKON SDK |
| Signing and strong identity | A signing vendor | (Team) eID document signing and step-up sign-in |
| Privacy | Your own implementation | Consent records, user-data erasure, data export, a tamper-evident audit log |
| Version control | A git host and its access setup | A git repository per app, hosted by IKON. (Team) Your own GitHub or GitLab repository can be connected |
| Phone apps | A separate mobile codebase | A Flutter client that connects to the same app and shares its state. The `ikon` tool releases it to Google Play, with an AI-written store listing and screenshots, and uploads the iOS build to App Store Connect |
| Search engines | Server-side rendering for a client app | Public pages are prerendered for search engines and link previews, with `sitemap.xml` and `robots.txt`. The first screen shows before the connection opens |
| Releases | Staging environments, a release process, monitoring | For 24 hours after a release, IKON checks the sessions that run the new version and reports whether it passed. One command rolls back to the previous version. Staging copies have their own data, and test links let chosen people try a version |
| Finding what broke | A logging and error stack | Admins get an email when an app crashes, and a daily digest of new and growing errors. Autopilot, the app's record of issues, groups errors and user reports into suggested fixes. Sessions, people and cost are reported per app, and how often each button is used |
| User feedback | A feedback tool | A feedback button in every app, with screenshots and voice notes, turned on, with no deploy, for testers, signed-in users or everyone |
| Abuse protection | A bot-detection service | IKON Guard compares each person's use of the app with normal use. It slows down scraping or asks for a human check, and emails the admins |

### The code a team still writes

The platform does the generic work, so the code a team writes is about its own product:

| The app does | A conventional stack needs | The IKON app's code holds |
|---|---|---|
| People in a call with an AI that hears, transcribes and speaks | WebRTC signalling, a media server, relay servers, codecs, reconnection, speech vendors, a long-running process for the AI, state sync between the call and the app | Who is in the room, what the AI listens for and what it says |
| Shared live state that an AI agent also acts on | A WebSocket layer, a presence service, sync and conflict handling, a worker that calls the model and writes back | The shared state. The AI agent reads and writes it like any other participant |
| Work that continues after everyone leaves | A queue, workers, a scheduler, retries, and a deploy and monitoring of their own | An ordinary method in the app |
| Devices, people and AI agents in one app | A device protocol, a gateway, a second client stack, state plumbing between them | The device joins the app as an SDK client, with the same state |
| Approval and audit inside an automated workflow | A policy engine, an approval screen and its routing, an audit log, retries around the person's decision | `[RequireApproval]` on the function. The platform pauses the call, asks the approver and records the decision |

### Also included

- **Typed AI answers.** An AI call returns a C# type directly, and ready-made patterns, such as picking the best of several answers, improve quality.
- **More than generation for images, video and 3D.** Editing, upscaling, cutting out objects, image to video, and text or photo to 3D models that can be rigged and animated.
- **Decisions and moderation.** Yes or no, scores and choices with calibrated probabilities, and moderation scores per category.
- **State that survives restarts** with no database code: a persistent value is saved and shared by itself.
- **About 90 ready UI components,** charts, tables, a rich text editor, a calendar and drag and drop among them, with theming and accessibility support.
- **31 languages.** Sign-in screens, emails and the built-in components come translated.
- **One call notifies a person everywhere:** an in-app inbox, push, email, SMS, Telegram and WhatsApp, with quiet hours.
- **Team chat with AI members.** Channels, threads and direct messages, where AI agents take part like people.
- **Phone sensors,** including background location tracking, motion sensors and recordings that upload when the network returns.
- **Apps inside apps.** One app can show another app's live screens.
- **Sign in on the web from a phone,** with a link or a QR code.
- **Embedding.** Chosen websites can show the app in an iframe. An app can be limited to the company's own email domains, or to invited people.
- **Permissions per customer.** The app declares its permissions, and each customer organisation decides who holds them, with no deploy.
- **Internal apps for a company** (Enterprise). New apps can wait for approval, employees can propose apps, approved apps go into an internal catalogue, and leaders get an overview of usage and cost per app.
- **Spend limits a coding agent cannot overrun.** Caps per session, per guest and per agent run, and a person has to type the amount to make a large credit purchase.
- **Every change records who made it,** a person or an AI agent and its model.
- **AI-written release notes** for each audience, shown inside the app.
- **Handing an app to a client.** An app moves to another organisation with its address, data, files and secrets.
- **IKON Connect.** With the person's permission, an app can use their own computer: their coding agent, Chrome, files and local programs such as CAD tools.
- **Automation.** Deploys run in CI with one service token, and every `ikon` command can give JSON output.

## 5. How an IKON app runs

- **One program per app instance, in its own container.** The platform starts instances, places them on servers and stops idle ones.
- **One instance per person, or one for everyone.** One line of the app's code decides whether each person gets an instance of their own, each room or team gets one, or everyone shares one.
- **Clients join the instance.** A browser, a phone app, a desktop program or a device connects to the same running instance. A change made on the phone shows in the browser at once.
- **Multi-user by default.** State is shared by everyone in the instance unless the app marks it as belonging to one person or one screen.
- **It keeps working when people leave.** Timers, loops and AI agents keep running. An app can keep its instance running for up to 12 hours for a long job. It also runs scheduled methods.
- **Idle instances stop and start again.** An instance with nobody in it and no work to do stops after 15 minutes. It starts again in a second or two when a person joins, an HTTP or MCP request arrives, a webhook or a device connects, or a scheduled method is due.
- **A full server.** The container is a Debian image with .NET, Node and ffmpeg, with full outbound network access. An app can bring its own programs and system packages and start other processes next to its own. On Enterprise, an app can also be built from its own Dockerfile on top of IKON's server image. Its work does not have to fit inside a serverless function's time limit.
- **Scale.** One app instance on a large enough server holds tens of thousands of connected clients, and up to 100,000 in the best case, measured in IKON's load tests. A larger audience is split across shards.

## 6. Familiar technology

- **C# and .NET 10.** An app is an ordinary, compiled .NET project, so it runs fast. It references NuGet packages and your own libraries, so existing C# code and skills can be reused.
- **React and Flutter on the client.** The web client is React with Radix components, and the phone client is Flutter. A custom React component covers what the built-in ones do not, such as 3D or a canvas.
- **The UI layer** is IKON's own. The app describes its screens in C# as a tree of components. Each client draws them with its own native components.
- **Reactive state.** A screen redraws when a value it reads changes. The platform works out what changed and sends that to each client.
- **Styling** uses Crosswind, IKON's own styling system. It follows Tailwind v4's class names, so people and coding agents already know most of it. It adds theme-aware classes and classes for animation, and the same styles work in the browser and in Flutter. Styles are written next to the component they style.
- **PostgreSQL**, with Dapper or EF Core.
- **Git.** Every app has a git repository hosted by IKON, used through `ikon save`, `ikon history` and `ikon restore`. Your own GitHub or GitLab repository can be connected and kept in sync with it.

## 7. Built for coding agents

An agent gets more done on IKON because most of the system already exists behind one documented API, and the platform tells the agent when its code is wrong.

- **One tool.** The `ikon` tool has commands such as `new`, `run`, `browse`, `deploy`, `db`, `docs` and `costs`. It also manages the account: plans, credits, spend limits and invoices. The agent never needs a cloud console.
- **Documentation written for agents.** About 90 guides and 190 patterns (worked code examples) are included in every app's folder, with instructions the agent reads first. `ikon docs --search` finds the part it needs. A guide is checked against the code again whenever an API it names changes.
- **Taught in context.** Agents learn IKON's APIs from that documentation, so they do not depend on what a model happened to be trained on.
- **Build warnings point out mistakes.** Each of IKON's 64 build warnings names a mistake and how to fix it.
- **The agent can test what it built, without cost.** `ikon run --ai mock` runs the app without spending on AI models, and email, SMS and WhatsApp messages go to local files instead of being sent. `ikon browse` lets the agent use the running app, locally or deployed, through a text version of its screen: it reads the screen, taps, types and takes a screenshot. It can also play a recording as the camera or microphone, open several users at once, and show the screen as an AI agent sees it.
- **A feature stays in one place.** One language and one project hold the logic, the screen and its styling. An agent reads less and has fewer files to keep consistent.
- **Tested with agents new to IKON.** IKON runs trials in which a coding agent gets only the `ikon` tool and an app idea. Where the agent loses time, the platform or its documentation is changed.

In IKON's own comparisons, real applications needed roughly 10 to 40 times less application code than their conventional equivalents, counting only the code a team writes.

### Is it a Claude Code plugin?

- IKON has one, for Claude Code, Codex, Antigravity and GitHub Copilot: it teaches the agent to install the `ikon` tool, sign in and create an app. The plugin only sets up the agent. IKON is where the result runs, together with the services it needs.
- With a plugin alone, the agent still has to choose a host, a database, an auth vendor, a media vendor and model keys, and someone has to operate them.
- Claude Code is one way to build an IKON app. Codex, Cursor, Antigravity and IKON Studio are others, and the app is the same whichever of them built it.

## 8. Connectivity and encryption

- **Audio and video work in every app,** both capture and playback, in the browser and in Flutter. Browsers, on phones too, use WebRTC, with nothing for the user to set up. Video-call apps in production on IKON use this same built-in support.
- **A low-latency channel in every SDK.** It may drop a message instead of delaying the ones behind it. It uses UDP in C#, C++ and Rust, and a WebRTC data channel in the browser and Flutter. When that channel is not open, or a message is too large for it, the message goes over the reliable channel.
- **Connections fall back automatically.** The reliable channel tries a direct connection, then a WebSocket, then a WebSocket through a proxy on port 443. A client on a network that allows only HTTPS still connects.
- **IKON runs the relay and proxy servers** that get clients connected through firewalls, company networks and mobile carriers.
- **Client connections are encrypted.** Browsers, phones and the SDKs use TLS over TCP and WebSocket, and DTLS over UDP and WebRTC.
- **Post-quantum ready.** TLS connections over TCP use hybrid post-quantum key exchange (ML-KEM-768 with X25519) with every client that supports it. An app can be set to accept only the connection types that offer it.
- **Any client can join.** An existing app, game or device can join an IKON app as an SDK client.

## 9. Security

- **Little to steal in the client.** The browser receives drawing instructions over an encrypted connection. It holds the person's sign-in and no database credentials, AI provider keys or business logic.
- **No database exposed to the client.** The client cannot query the data, so there are no client-facing access rules to get wrong.
- **Secrets stay on the server.** The keys an app uses for outside services are kept as the app's secrets and never reach the client.
- **AI keys stay in the platform.** The app's code never sees a provider key. Prompts are built on the server. Quotas and spend limits are checked before a model is called.
- **AI data.** IKON does not store prompts or answers. Models can be filtered to providers that keep no data.
- **Isolation.** By default, each app instance runs in its own container with its own process, file system and network namespace. Isolation between customers has been part of the design from the start.
- **Sign-in.** Passkeys are supported. On Business and Enterprise, customers connect their own identity provider over OpenID Connect, with SCIM provisioning on Enterprise.
- **Audit.** Administrative and security-relevant actions are recorded in a hash-chained log kept for 13 months. An organisation can read its own events.
- **Approval gates.** A function can require a person's approval before it runs. The platform pauses the call, asks the approver and keeps a record.
- **Signed deployments** (Enterprise). An organisation signs its app deployments with its own keys, and the platform refuses a deployment whose signature does not match.
- **Continuously validated.** An automated validation system runs day and night in IKON's CI. It deploys test apps and uses them to test the platform, the `ikon` tool and every SDK. The runs include stress and load tests.
- **Certification.** SOC 2 and ISO 27001 certification is in progress.

## 10. Where data is kept

IKON serves customers around the world. An app runs close to its users (section 11), and each organisation chooses where its data is kept and which routes its AI requests take.

- IKON is a Finnish company, based in Helsinki. IKON's own backend and its data are in Finland.
- An app's database and files are kept where the developer chooses. The default is the EU.
- An organisation, a workspace or an app can limit AI model requests to chosen regions, such as the EU. A model with no route in those regions, including every model served only globally, is then refused, so this setting narrows the choice of models.
- For organisations that have to keep everything in the EU, the model catalogue lists the region of every route, so an EU limit leaves only models served in the EU, and IKON prefers a European supplier where a good one exists, for example for dedicated servers and electronic signatures. More European server providers are being added (*coming*).
- Some features, such as certain AI models and telephony, use providers outside the EEA. The app's developer chooses whether to use them.
- An Enterprise Agreement can make EU data residency a contractual commitment.

## 11. Where your apps run

- **IKON's cloud** is the default, with nothing to operate.
- **Close to your users** (Team). An app can run in regions around the world and serve each person from the nearest one. The developer chooses where the app's database and files are kept, and on Enterprise an app's servers and data can stay in one country, such as Finland. IKON opens new regions as customers need them.
- **Private Hosts** (by agreement). Servers you choose, in any data centre or cloud account, join IKON's cloud through a small IKON program and run only your apps. You choose which of these you host yourself: the app servers, the file storage (any S3-compatible storage) and the databases (your own PostgreSQL). IKON still runs the rest of the platform: deployment, routing, domains, sign-in, AI access and billing.

Whichever you choose:

- **The code is yours.** An IKON app is an ordinary C# project, and you can clone its repository at any time.
- **The data can be exported.** An export holds the app's configuration, a dump of each database, its files and its user directory.
- **The models are replaceable.** Nothing in an app is tied to one AI provider. The models can change while the app, its data and its workflows stay.

## 12. How pricing works

- **Credits.** Everything is paid in IKON credits: AI, hosting, databases, file storage and messaging.
- **Plans.** Explore, Solo, Team and Business include credits every month. Enterprise is agreed per customer. Extra credits can be bought at any time.
- **See it in the tool.** `ikon plan list` shows the plans and what each costs, and `ikon credits` the balance.
- **Prepaid.** Usage is paid from credits bought in advance, so it never becomes a surprise bill, however much an app grows. When the credits run out, usage pauses until more are added, or automatic top-up buys more if it is turned on.

| What uses credits | Charged for |
|---|---|
| AI models | Each call, at the provider's list price plus a platform margin |
| Running an app | The time its instances run. An idle instance stops |
| A published app | A monthly fee |
| Database and files | The database tier, and stored gigabytes |
| Network | Outgoing traffic, and traffic between cloud regions, per gigabyte |
| Messaging and signing | Each email, text message, call, WhatsApp message and signature |

- **AI is usually the largest cost.** How much it costs depends on how much the app's users use AI.
- **Spend is easy to see and to cap.** Every AI call goes through IKON, so all AI spend is visible in one place. Usage is reported per app and per kind of usage, without any code in the app. Limits per user, app and organisation are checked before a call is made.

## 13. IKON Studio

- Describe the app, and AI agents plan, build, run and test it. They use the running app and judge it before they call it done.
- Studio runs in the browser. It needs no local coding agent, terminal or cloud account.
- A person can also use their own coding agent, on their own subscription with that agent's vendor. IKON Desktop sets that up without a terminal.
- **For a company's internal apps** (Enterprise). Studio is one place where employees build and run internal tools, with organisation roles, an audit history and spend limits. Nobody sets up a coding agent, a host and a database for each employee. The apps and their data stay in one place that the organisation controls.
- **White label** (Enterprise). An organisation runs Studio under its own brand and address.

## 14. Good fits

IKON is at its best when an app has to do more than answer requests:

- **AI that takes part.** An AI agent that joins a call, listens and speaks, watches a camera, or keeps working on a task overnight.
- **Voice and video.** Calls, meetings, classrooms and broadcasts, with the AI in the conversation.
- **Shared, live work.** Boards, editors, games, dashboards and control rooms that several people use at once.
- **Devices and the physical world.** Sensors, machines and microcontrollers that join the same app as the people using it.
- **Internal tools for a company.** Many small apps that share sign-in, billing, security and governance, so each extra app is cheap to add and run.
- **An existing web app moved onto IKON.** An app exported from an app builder, or a React and Tailwind app, can be converted into an IKON app by a coding agent with IKON's `ikon-convert` skill.

## 15. Common questions

| Question | Answer |
|---|---|
| We already use a frontend host and a hosted database. Do we have to move? | No. Add the part they do not cover as an IKON app, and connect your product to it through an SDK |
| Claude Code can build anything. Why a platform? | Claude Code always builds on top of something. On a platform that already runs in production, it builds your product. Without one, it first has to build the infrastructure |
| Is IKON a Claude Code plugin? | It has one, which teaches the agent the `ikon` tool. IKON itself is the runtime, the services and the operations an app needs. Any coding agent can build for it |
| Can we build this ourselves? | Yes. A capable team can build everything in section 4. The question is whether that team should spend its time owning and operating it when its product is something else |
| Where is the frontend and where is the backend? | They are one program. Section 3 shows a complete app |
| Why C#? Our people write TypeScript | The coding agent writes most of the code. Having one language and one project is a large part of why the agent gets it right. Custom React components are supported, and the TypeScript SDK connects existing products |
| We have C# code and libraries already. Can we use them? | Yes. An app is a .NET 10 project and references your packages and libraries directly |
| The AI models do not know your framework | They learn it in context. The documentation, patterns and build warnings come with every app |
| How much does it cost? | A monthly plan with credits included, and usage in credits on top. AI usage is usually the largest part, and it can be capped per user and per app. Section 12 |
| Can we use our own AI provider keys? | Yes, on Enterprise. The provider bills you, and IKON charges a small platform fee. Your own model endpoints, such as a self-hosted model, can be added too |
| Can it run on our own servers? | Yes, with Private Hosts: your servers join IKON's cloud, and IKON runs the rest. Section 11 |
| What about lock-in? | The code is yours, the data can be exported, and the AI models are replaceable |
| How many users can one app hold? | Tens of thousands of connected clients on one instance, and up to 100,000 in the best case in IKON's load tests. Larger audiences are split across shards |
| Does the app run when nobody is using it? | Yes: while it has work to do, when a scheduled method is due, and when a webhook or a device connects |
| Can web and mobile users share one running app? | Yes. Both connect to the same running instance and see the same state |
| Can each user have their own instance? | Yes. One line of the app's code decides whether instances are per person, per room or shared |
| Can devices connect without an SDK? | Yes. An app can declare TCP, UDP and TLS ports that devices and sensors send data to |
| Where is our data? | IKON's backend and its data are in Finland. Each app's data is kept where the developer chooses, in the EU by default. AI requests can be limited to chosen regions, such as the EU, and IKON does not store prompts or answers |
| How is it secured? | No database or keys in the client, a container per instance by default, provider keys held by the platform, encrypted client connections, a hash-chained audit log. Section 9 |
| Do you have SOC 2 or ISO 27001? | Certification is in progress |
| Is it used in production? | Yes: video meetings, a voice-first AI classroom, calls inside a messenger, video chat, camera analysis, and a customer's SaaS product that bills real subscriptions |

## 16. Getting started

- Install the IKON tool. On macOS and Linux: `curl -fsSL https://ikonai.com/install.sh | bash`. On Windows, in PowerShell: `irm https://ikonai.com/install.ps1 | iex`. It installs what IKON needs in your home folder and signs you in.
- Or install the IKON plugin in your coding agent from https://github.com/ikon-ai/ikon-skills. It teaches Claude Code, Codex, Antigravity and GitHub Copilot to set up the tool and build an app.
- Then ask your coding agent for the app you want, or create one yourself with `ikon new <name>` and start your agent in its folder.
- https://github.com/ikon-ai/ikon-getting-started has the full guide. IKON Studio builds apps in the browser at https://ikonai.com.
