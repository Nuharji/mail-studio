# Changelog

## Unreleased
- Knowunity design: **its own app icon with Pavi**, the new mascot of the Studio AI (a round blue glow ball with big eyes,
  a waving arm and a star on its antenna) on the lilac tile, with the app's letters as a white badge — in the Dock /
  taskbar; in the window Pavi peeks out of the big logo tile (applogo.js, the same in every app).

## 0.3.0 — 2026-12-12
- New: **the layouts are now really built differently**, not just other corners: **Modern** has one bar for menu and
  options and the tools as a dock below the work area; **CLI** puts the menu as a status line at the bottom (like tmux)
  and starts the options bar with a prompt; **Focus** has one slim bar and the tool rail waits at the left edge until you
  point at it; **Mirrored** has the options bar below the work area; **Proton** shows the menus as a list in a sidebar on
  the left, with the big action button on top. **Custom** combines all of it (menu bar top / bottom / sidebar / pill, one
  or two bars, options bar top / bottom, tool rail left / right / bottom / floating, corners „Pill“). The previews in the
  layout picker show the new structure.
- New: **Knowunity** theme and layout, in the style of the Knowunity app: dark night blue with its lilac accent (dark
  letters on lilac), pill buttons standing on a ledge, the menus as a floating pill tab bar at the bottom, the work area
  and panels as big rounded cards, heavy headings. The app logo follows the theme.

## 0.2.1 — 2026-11-30
- Fixed: with many open tabs the right panel / dock no longer gets pushed out of the window (layouts with the panels beside the work area, e.g. Focus, Proton, Custom).

## 0.2.0 — 2026-11-17
- New: theme **Proton** — dark violet-grey with a violet accent, and the app logo in the violet fade of the Proton apps (menu bar, start page, Dock / taskbar).
- New: layout **Proton** — one calm frame: menu, tool bar, rail and side panels share the frame color without lines, the panels sit on the left, the work area is a rounded sheet inside the frame; roomy, no status bar. Works with every theme.

## 0.1.0 — 2026-11-16
**First version** — Mail Studio, the e-mail program of the Studio family (Pre-Alpha).
- IMAP / SMTP accounts with presets for iCloud, Gmail, Outlook, Yahoo, GMX, WEB.DE, Telekom, Posteo, mailbox.org, AOL,
  freenet and Proton Mail (Bridge); passwords in the system keychain.
- Folders, message list, search, flags, archive / junk / delete / move; HTML mail without scripts, remote images on request.
- Write, reply, forward, attachments (also drag & drop), drafts on the server; offline cache for reading.
- `mailto:` links; MCP server (`--mcp`): mail_accounts, mail_folders, mail_list, mail_read, mail_search, mail_draft.
- All Studio themes and layouts, logo follows the theme, German / English, customizable shortcuts.
