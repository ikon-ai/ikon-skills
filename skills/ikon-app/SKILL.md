---
name: ikon-app
description: Build an app on IKON (ikonai.com), set up, repair or sign in to the IKON tool, or explain what IKON is and what it can do. Use when the person asks for an IKON app, asks about IKON, names IKON, or works in a folder holding ikon-config.toml.
---

# Build an IKON app

An IKON app is a C# program whose UI, AI calls, sign-in, database and hosting come from IKON. The
`ikon` command does all of it: creating, running, checking, deploying. `ikon help` lists every verb
and `ikon <verb> --help` explains one. Do the steps below in order, and skip the ones already done.

When the person asks what IKON is, what it can do or why to use it, read `ikon-platform.md` beside
this file and answer from it, and relate the answer to what they want to build.

## 1. Check the tool

Run `ikon status --format json`.

- **`ikon` is not found**: install it (step 2).
- **Any `environments[].state` other than `logged-in`**: sign in (step 3).
- **It fails, or a later command fails in a way the error does not explain**: run `ikon doctor`. Each
  failed check ends with a `fix:` command; run those. If that does not help, run the installer again
  (step 2): it repairs an existing install.

## 2. Install or repair

The installer puts .NET, Node.js, Git and the IKON tool in the person's home folder, so it needs no
administrator rights. Running it again repairs or updates them.

- macOS and Linux: `curl -fsSL https://ikonai.com/install.sh | bash -s -- --no-login`
- Windows PowerShell: `& ([scriptblock]::Create((irm https://ikonai.com/install.ps1))) --no-login`
- Windows, from Git Bash or another POSIX shell:
  `powershell -NoProfile -ExecutionPolicy Bypass -Command "& ([scriptblock]::Create((irm https://ikonai.com/install.ps1))) --no-login"`

It takes a few minutes. Your shell keeps its old PATH, so until a new terminal opens, call the tool
by its full path: `~/.local/share/ikon/bin/ikon` on macOS and Linux,
`%USERPROFILE%\.dotnet\tools\ikon.exe` on Windows. Then go back to step 1.

## 3. Sign in

Run `ikon login --format json` in the background. It prints one JSON object per line and waits up
to 15 minutes:

1. `{"event":"verification","url":...,"codes":[{"environment":...,"code":...}]}`: show the person
   the URL and the code, and ask them to open the URL and confirm that the page shows the same code.
   It opens no browser itself.
2. `{"event":"approved"}`, then `{"event":"signed-in",...}`: done. Run `ikon status --format json`
   again to see the account and organisation.

When nothing can run in the background, ask the person to run `ikon login` in their own terminal.

A new account gets an organisation of its own. With several, `ikon new` takes `--org-id`, or
`ikon default set --org-id <id>` sets the one it uses.

## 4. Credits

AI calls and hosting use the organisation's credits. `ikon credits` shows the balance and
`ikon plan list` the plans. Never buy credits or change the plan: `ikon credits buy` and
`ikon plan set` charge the person's card, so tell them the command and let them run it.

## 5. Create the app

For an existing web app (Lovable, Replit, Next.js, React), use the `ikon-convert` skill instead.

```bash
ikon new <Name> --minimal
```

`<Name>` is the app's name, and the app goes in `./<Name>` (`--project-dir .` puts it in the
current folder). `--private` lets in only people given a role; `ikon new --help` lists the other
options. To start from a sample chat assistant, use `--sample` instead of `--minimal`.

Then work in the app's folder and follow its `AGENTS.md`, which says how to read the guides
(`ikon docs`), run the app (`ikon run`), look at it (`ikon browse`) and deploy it (`ikon deploy`).
