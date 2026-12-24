# Third-party notices

HTPL Studio own code is MITNC-1.0, source-available, not OSI Open
Source. Maintainer: Harshvardhan Chopra (@hvcrealm).
Copyright (c) 2026 Harshvardhan Chopra (@hvcrealm).

The embedded surfaces below keep their own licences. MITNC-1.0
does not change them.

- CodeMirror 6 packages (`codemirror`, `@codemirror/*`, `@lezer/*`):
  MIT licence, copyright Marijn Haverbeke and contributors.
  Bundled in `ui/vendor/codemirror.bundle.js`.
- xterm.js (`@xterm/xterm` 6.0.0, `@xterm/addon-fit` 0.11.0):
  MIT licence, copyright The xterm.js authors.
  Bundled in `ui/vendor/xterm.bundle.js`, stylesheet copied to
  `ui/vendor/xterm.css` with its licence header intact.
- Rust crates used by the native shell, including `portable-pty`
  (MIT or Apache-2.0), `tao`, `wry`, `rfd`, `serde_json` and
  `libc`: each under its own MIT, Apache-2.0 or similar licence as
  recorded in `native/Cargo.lock` and the crate sources.
- qrcode-generator 1.4.4 (`ui/vendor/qrcode.js`): MIT licence,
  copyright (c) 2009 Kazuhiko Arase. Used to draw the certificate
  verification QR code. The word QR Code is a registered trademark
  of DENSO WAVE INCORPORATED.
