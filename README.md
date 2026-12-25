# HTPL Studio 1.1.1

The lightweight code editor and IDE made for HTPL. Write, organise and
run HTPL code in one place: workspace, file tree, editor with syntax
highlighting and intelligent autocomplete from the HTPL language
server, live errors, one-click Run, Build, Check, Test and Prove,
built-in terminal, visual debugger, Git integration, gadget manager,
project templates, live preview, Chronicle futures visualiser,
offline documentation and an interactive Learn system with 41 lessons
(beginner, intermediate and expert): predict the output, fill in the
blank, gradual hints, runnable exercises checked by real output,
search, resume and level projects tied to the six templates.

Maintainer: Harshvardhan Chopra (@hvcrealm)
Copyright (c) 2026 Harshvardhan Chopra (@hvcrealm)
Licence: HTPL Studio License 1.0. HTPL Studio is proprietary software, not open source and not source-available. See LICENSE. The HTPL programming language remains under MITNC-1.0.
CodeMirror 6 and xterm.js are MIT licensed; see THIRD-PARTY-NOTICES.md.

## Learn folders

Learn exercises, examples and playground files save automatically in
`Documents/HTPL Studio/Learn`, so Run Exercise and Check Exercise work
without opening a folder first. Untitled files and a first run with
nothing open use `Documents/HTPL Studio/Scratch`. Learn level projects
are created in `Documents/HTPL Studio/Projects`, or in the folder you
already have open. On Windows this is under your user Documents folder;
on macOS and Linux it is under `~/Documents`.

Learn respects the language you pick. English shows English side panel
text only. Hindi shows Hindi titles, notes, buttons and feedback, with
code and technical terms left as they are. Lessons use ordered step
cards for reading, trying, predicting, filling blanks, fixing bugs,
debugging and the exercise, with progress, gradual hints and one clear
next action.

## Editor

The editor includes HTPL syntax highlighting with interpolation colour,
snippet and builtin autocomplete, hover help for tags, builtins and
declared names, inline diagnostics with a Problems panel, a clickable
minimap, clickable file and symbol breadcrumbs, find and replace,
multi-cursor, bracket matching and jump, code folding, format on save,
dirty tab indicators with a Save, Discard or Cancel close dialog,
unsaved recovery, zoom and font size controls, and a helpful welcome
screen.

Generate Comment is local and offline. Select code, or put the cursor
in a block, then use Edit, Generate Comment, the command palette, the
editor right-click menu, or Ctrl+Alt+C. Studio shows a preview you can
edit, inserts a comment above the code and an end comment below it,
keeps your original code unchanged, and one Undo removes the comments.
No network or AI service is used. English mode writes an English
comment and Hindi mode writes a Hindi comment.

## Run on Linux

Download `htpl-studio-1.1.1-linux-x64.tar.gz`, extract it, then run it, or install `htpl-studio_1.1.1_amd64.deb` on Debian and Ubuntu:

```sh
cd htpl-studio-1.1.1-linux-x64
./htpl-studio
```

Requirements: 64-bit Linux with WebKitGTK 4.1 and GTK 3 runtime
libraries (on Debian and Ubuntu: `libwebkit2gtk-4.1-0`). The bundled
`htpl` binary sits beside the Studio binary; Studio uses it by
default and can be pointed at a system HTPL in Settings.
Optional install: `./install.sh` copies Studio to
`~/.local/share/htpl-studio` and adds a desktop entry.

## Run on Windows

Download `HTPL-Studio-1.1.1-Setup.exe` and run it. The installer is
per user and needs no administrator rights. Requirements: 64-bit
Windows 10 or 11 with the Microsoft Edge WebView2 runtime
(preinstalled on current Windows). The build is unsigned, so
SmartScreen may warn on first run; choose More info, then Run
anyway, only if the SHA-256 in SHA256SUMS.txt matches your download.

## Run on macOS

Download `htpl-studio-1.1.1-macos-arm64.dmg`, open it and drag
HTPL Studio.app into Applications. For arm64 Macs running macOS 11
or newer. This build is ad-hoc signed only and not notarised, so
Gatekeeper will warn that the developer cannot be verified:
right-click HTPL Studio.app, choose Open, then Open again, or use
System Settings, Privacy and Security, Open Anyway on newer macOS.
Only do this if the SHA-256 matches SHA256SUMS.txt.

## Browser demo

Open `ui/studio.html` through any static file server to try the
interface with the sample workspace in memory. The demo is labelled
as a demo, touches no real files, and simulates processes and
language help. The native shell is the real product.

## Updates

Studio can read a `version.json` manifest and tell you when a newer
version exists. It never downloads or installs an update silently.
Set the manifest URL in Settings; `version.json` in this package is
the manifest to publish.

## Honest limits

- No DAP debugger adapter yet; debugging uses HTPL trace and journal
  hooks inside Studio.
- No extension API or remote development yet. Generate Comment is
  local rule based analysis, not an AI assistant.
- The gadget manager shows the real registry catalogue, which is
  young; it never pads the list.
- Unsigned builds warn in SmartScreen and Gatekeeper.
- Learn activity answer options can still contain English lesson
  sentences in Hindi mode. Hindi titles, notes, buttons, questions
  and feedback are shown in Hindi.

## HTPL Auth address

HTPL account sign-in is through HVCREALM only. The first htpl-auth
Worker deployment is its workers.dev link in the HTPL Cloudflare
account, not `auth.htpl.hvcrealm.com`, because `hvcrealm.com` is in a
separate Cloudflare account. After deployment, set the exact Worker
link in `ui/auth-config.js` as `window.HTPL_AUTH_BASE_URL`, or set the
`HTPL_AUTH_BASE_URL` environment variable for the native shell. No
Studio code rewrite is needed. Until the link is set, Studio shows
sign-in as not connected yet and the local editor keeps working.
