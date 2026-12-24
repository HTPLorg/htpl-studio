# HTPL Studio

HTPL Studio is the lightweight IDE for HTPL, the Hyper Text Programming Language. Learn, write, run, preview and debug HTPL in one place.

![HTPL Studio welcome](screenshots/welcome.png)

## Download HTPL Studio 1.1.1

The HTPL v1.2.0 runtime is bundled, so Run, Preview, the debugger, Learn exercises and gadgets work without a separate HTPL install. Verify your download against the SHA-256 below, or against [SHA256SUMS.txt](https://github.com/HTPLorg/htpl-studio/releases/download/v1.1.1/SHA256SUMS.txt) in the release.

| Platform | Download | SHA-256 |
| --- | --- | --- |
| Windows x64 installer | [HTPL-Studio-1.1.1-Setup.exe](https://github.com/HTPLorg/htpl-studio/releases/download/v1.1.1/HTPL-Studio-1.1.1-Setup.exe) | `e7fd6903ef5d3787024494a4ef01f7a895f469ec6c4b2b0192f156fd9bfe4902` |
| Linux x86_64 tarball | [htpl-studio-1.1.1-linux-x64.tar.gz](https://github.com/HTPLorg/htpl-studio/releases/download/v1.1.1/htpl-studio-1.1.1-linux-x64.tar.gz) | `cc963c11fc8cb30a3af090117ef87d19c59d4efdbc86e7e70fa20cd41cd2fc07` |
| Debian / Ubuntu package | [htpl-studio_1.1.1_amd64.deb](https://github.com/HTPLorg/htpl-studio/releases/download/v1.1.1/htpl-studio_1.1.1_amd64.deb) | `fb46f11f54d10ae3feff4fc7775c391de60563773fb56b9fdd9c2d2160d0c1a3` |
| macOS arm64 disk image | [htpl-studio-1.1.1-macos-arm64.dmg](https://github.com/HTPLorg/htpl-studio/releases/download/v1.1.1/htpl-studio-1.1.1-macos-arm64.dmg) | `828975744837a0c41d6910c7f9e6a791ff37d6b35190176c4337275024528363` |
| macOS arm64 zip | [htpl-studio-1.1.1-macos-arm64.zip](https://github.com/HTPLorg/htpl-studio/releases/download/v1.1.1/htpl-studio-1.1.1-macos-arm64.zip) | `5e3fe908252bcf0446e86f6a421ba962c263018bbb7ec7c30b7d0b01e459735e` |

All files are also on the [v1.1.1 release page](https://github.com/HTPLorg/htpl-studio/releases/tag/v1.1.1).

## Install

- Windows: run the installer. It is per user and needs no administrator rights. Needs 64-bit Windows 10 or 11 with the Microsoft Edge WebView2 runtime, preinstalled on current Windows.
- Linux: extract the tarball and run `./htpl-studio`, or install the `.deb` package. Needs 64-bit Linux with WebKitGTK 4.1 and GTK 3 (on Debian and Ubuntu: `libwebkit2gtk-4.1-0`).
- macOS: open the `.dmg` and drag HTPL Studio.app into Applications. For arm64 Macs running macOS 11 or newer.

## Unsigned builds

These builds are not code signed with a paid developer certificate yet. Windows SmartScreen may warn on first run: choose More info, then Run anyway. The macOS build is ad-hoc signed only and not notarised, so Gatekeeper will warn that the developer cannot be verified: right-click HTPL Studio.app, choose Open, then Open again, or use System Settings, Privacy and Security, Open Anyway on newer macOS. Only do this if the SHA-256 of your download matches the table above.

## What is inside

- Familiar IDE layout with explorer, tabs, breadcrumbs, minimap, command palette and status bar
- Syntax highlighting, autocomplete, diagnostics, hover, go to definition and formatting
- Run, build, check, test, prove, profile and coverage with clickable errors
- Integrated terminal and live preview
- Debugger with breakpoints, stepping, variables, watch and call stack
- Git status, diff, staging, commit, branches, history and blame
- Gadget manager and six project templates
- HTPL Learn inside Studio: 41 interactive lessons from beginner to expert, with predict-the-output questions, fill-in-the-blank checks, gradual hints, runnable exercises checked by real output, search, resume and level projects
- Sign in with HVCREALM, Learn progress sync, completion and proctored exam certificates with QR verification
- English and Hindi interface, themes, settings and offline docs

![HTPL Learn](screenshots/learn.png)
![HTPL Studio editor](screenshots/editor.png)
![HTPL certificate](screenshots/certificate.png)

## Certificates

The completion certificate is issued only after all 41 HTPL Learn lessons are recorded complete. The proctored certificate is issued only after passing the proctored exam. Every certificate carries a QR code that opens its public verification page.

## Honest limits

- No DAP debugger adapter yet; debugging uses HTPL trace and journal hooks inside Studio.
- No extension API, remote development or AI assistant panel yet.
- The gadget manager shows the real registry catalogue, which is young; it never pads the list.
- Unsigned builds warn in SmartScreen and Gatekeeper. Verify the SHA-256 before running.
- Interface localisation covers the main chrome in English and Hindi; deeper panel text is still English.
- Studio never downloads or installs an update silently; it only tells you when a newer version exists.

## Links

- HTPL: https://htpl.hvcrealm.com
- HTPL on GitHub: https://github.com/HTPLorg/htpl
- Halo UI: https://haloui.pages.dev
- Gadget registry: https://registry.htpl.hvcrealm.com

## Maintainer

Harshvardhan Chopra (@hvcrealm)

Copyright (c) 2026 Harshvardhan Chopra (@hvcrealm)

Licensed under MITNC-1.0. See [LICENSE](LICENSE).
