# BrickBookmark

English · [简体中文](index.md)

> A refined, efficient, unobtrusive browser bookmark manager — like a well-crafted desk object: it never steals the show, yet every touch feels like quality.

---

## Meet BrickBookmark in One Line

**BrickBookmark** is a bookmark manager that **works the moment you install it — no registration, no login required**. A sidebar gives you one-click access to your frequently used bookmarks, while the full management page handles folders, tags, batch organization, and "bookmark health maintenance". Optional account sign-in unlocks announcements, update checks, and in-app feedback. Supports Chrome / Edge / Firefox and other major browsers; Chromium browsers also get a New Tab dashboard.

## Why BrickBookmark

Most bookmark tools on the market share one problem: **your bookmarks end up in someone else's cloud**. They either force you to create an account and host your data on their servers, put core features behind a paywall, or only solve the narrow case of "collapsing my open tabs". BrickBookmark takes a different path — **local-first, free and open source, treating your bookmarks as a long-term asset**.

| Dimension | BrickBookmark | Cloud bookmark tools (e.g. Raindrop) | Lightweight tools (OneTab / Toby) | Browser built-in |
|---|---|---|---|---|
| Data storage | **On your machine, zero upload by default** | Cloud, account required | Mostly local | Local |
| Paywall | **Free, open source, no subscription** | Subscription for premium features | Partly paid | Free |
| Dead-link check / duplicate merge / title refresh | **Built-in toolbox** | Rarely available | No | No |
| Accidental-delete protection | **Recycle bin, 24h recoverable** | Some have it | No | No |
| Encrypted backup | **`.bbmk` encrypted export** | Mostly plain export | No | No |
| Polish & accessibility | OKLCH design system, WCAG AA | Excellent | Plain | Basic |

### Highlight 1: Ready the moment you install — zero sign-up, zero distractions

It just works after installation: no registration, no login, no upload. Open the sidebar and your frequently used bookmarks are there in an instant — even offline. Bookmarks, tags, notes, and settings all live locally in your browser. No ads, no tracking, and no "create an account before you can see your own data" gimmicks.

### Highlight 2: A "health check" toolbox for your bookmark library

Like any asset, a bookmark library can "get sick": dead links, duplicate entries, stale titles. BrickBookmark ships with three built-in tools:

- **Link checker** — batch-detects dead links with real-time progress; you can stop it anytime
- **Duplicate finder** — normalizes URLs to spot duplicates and merges them in one click (along with tags and notes)
- **Title refresher** — batch-fetches page titles and updates bookmark titles after you confirm

This is maintenance capability that mainstream tools (Raindrop / Toby / OneTab, etc.) generally lack.

### Highlight 3: Undo for accidental deletions

Deleted bookmarks go to the **recycle bin** and can be restored anytime within 24 hours — or permanently removed. The regret of a bookmark vanishing the moment you delete it, as with the native manager, simply doesn't happen here.

### Highlight 4: Portable, encrypted backups

The `.bbmk` encrypted backup format lets you safely take your bookmark library out of the browser and restore it anytime; HTML export keeps cross-browser migration effortless — switch browsers without leaving your collection behind.

### Highlight 5: A restrained, considered experience

- OKLCH color system with four themes (Light Green / Dark / Forest / Light), with natural light-dark transitions
- WCAG 2.1 AA contrast, keyboard-accessible dialogs and menus, and support for reduced-motion preferences
- 11 UI languages (Simplified Chinese, Traditional Chinese, English, Japanese, German, Spanish, Brazilian Portuguese, French, Russian, Korean, Indonesian), automatically following your browser language

## Features at a Glance

> Everything you'd expect from a complete bookmark manager:

- **Bookmarks** — list / grid / folder-tree views, global search with four sort rules, pinning, batch move / tag / delete, notes and tags
- **New Tab** (Chromium only) — greeting and date, unified search (bookmarks / URLs / your browser's default search engine), pinned and frequent bookmark grid, recent list
- **Folders** — tree navigation, multi-color markers, drag-and-drop sorting, recycle bin protection
- **Encrypted folders** — AES-256-GCM local encryption, unlocked with a password or recovery code, stored on your device only and never uploaded
- **Tags** — create / edit / delete with colors, tag merging, filter by tag
- **Tools** — import / export (cross-browser HTML and `.bbmk`), link checker, duplicate finder, title refresher
- **Account** (optional) — sign-up / login, GitHub / Google third-party sign-in and binding (X and Edge pending configuration), update check and in-app feedback
- **Settings** — four themes, font size, default sorting, 11 languages, maintenance actions

## Security & Privacy

- **Local by default**: core features collect, store, or upload no personal data; no ads, analytics, or tracking components
- **Minimal permissions**:
  - Chromium (Chrome / Edge): `bookmarks`, `storage`, `tabs`, `favicon`, `sidePanel`, `search` (only to hand New Tab search queries to your browser's default search engine), `identity` (only for third-party sign-in authorization)
  - Firefox: `bookmarks`, `storage`, `tabs`, `identity` (the sidebar is provided by `sidebar_action`, site icons are generated locally, and `favicon` / `sidePanel` / `search` are not requested)
  - Host access is optional and requested per domain only when you actively run link checking or title refresh
- **Optional server features**: account login, third-party account binding, update checks, and feedback require explicit opt-in and are fully encrypted over HTTPS; the server is operated by the developer and hosted in Hong Kong, China, so enabling these features involves cross-border data transfer. When not in use, no personal data is transmitted (the management page does auto-fetch product announcements, which contain no personal data). The Firefox build also requests data-collection consent before login, registration, third-party sign-in, binding, or feedback submission; if declined, no network request is sent
- **Predictable network behavior**: apart from the server interactions above, network requests are only sent to the sites you choose when you actively run link checking or title refresh
- **Uninstall = erase**: all local data is deleted when the extension is removed
- **Privacy policy**: full disclosure in the [privacy policy (Chrome)](privacy/V1.1.0/Chrome/PRIVACY.en.md), with [Edge](privacy/V1.1.0/Edge/PRIVACY.en.md) and [Firefox](privacy/V1.1.0/Firefox/PRIVACY.en.md) versions.

## Download & Support

- **Download**:
	- **Official Releases**
		- [1.1.0](https://github.com/brick9527/brick_bookmark_profile/releases/tag/v1.1.0) (Latest stable)
		- [1.0.0](https://github.com/brick9527/brick_bookmark_profile/releases/tag/v1.0.0) (Previous)
	- **Chrome Web Store**: [Details](https://chromewebstore.google.com/detail/fjceacmceeocajhjeljmdhhdffegmbbe?utm_source=item-share-cb)
	- **Firefox Add-ons**: [Details](https://addons.mozilla.org/zh-CN/firefox/addon/brickbookmark/)
- **Donate**: [ko-fi@brick9527](https://ko-fi.com/brick9527)
- **Issues & Feedback**:
	- [Issue](https://github.com/brick9527/brick_bookmark_profile/issues)
	- Email: brick9527@foxmail.com

## About the Author

**brick9527**, an independent developer.

He was once a full-stack web developer; though he has since changed careers and his daily work has drifted far from code, his passion for building and creating has never faded. He doesn't chase grand visions — he simply wants to make something good, polish it into a deliverable, dependable piece of work, and hope that every use feels effortless and trustworthy. That is exactly what BrickBookmark means to him.

If you have any questions or suggestions while using it, feel free to open an [Issue](https://github.com/brick9527/brick_bookmark_profile/issues) or write to him at brick9527@foxmail.com.

---

*BrickBookmark — keep your bookmark library healthy, and make every saved link easy to find again.*
