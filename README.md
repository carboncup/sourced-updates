# sourced. — update log

Only what's updated. No code, no roadmap — just the changes shipped to sourced.

## 2026-12-19

### Members-only access

- **sourced. now requires an account.** The marketing landing page is gone: signed-out visitors land on sign-in, and every app route returns them to where they were headed after signing in.
- **All content APIs are gated.** Feeds, explore, search, brands, profiles, collections, notifications, saved posts, uploads and admin endpoints return 401 without an active session; suspended or banned sessions get 403.
- **Uploaded images are private too.** `/api/images/*` requires a member session and is privately cached after the check.
- **Public surface reduced to essentials.** Only sign-in, registration, the session lookup, runtime config and health stay public. The site sends `noindex, nofollow` and `robots.txt` disallows all crawling.
- **Auth pages tidied.** Removed the redundant back-to-home link and kept the theme switch.

## 2026-12-18

### Minimal landing

- **Top ticker banner removed.** The scrolling `No ads` strip is gone, so the landing page opens straight from the header into the hero.
- **Unused ticker styles removed.** Dropped the marquee animation and its reduced-motion rule from the stylesheet.

### UI preview tidy-up

- **Preview footer simplified.** Removed the local preview address and update-log link from the bottom of the preview.

## 2026-12-17

### Monochrome redesign + light, dark and system themes

- **Stricter black-and-white interface.** The whole UI is now strictly monochrome — black, white and neutral greys only — with a cooler, quieter editorial layout and no chromatic accent.
- **Theme switch.** Choose **System**, **Light** or **Dark** at any time.
- **System is the default.** It follows your device's light or dark setting and updates live if that setting changes while the page is open.
- **Available everywhere.** Theme controls live in the landing header, the sign-in and sign-up pages, the desktop sidebar, the mobile top bar, and **Settings → Appearance**.
- **Appearance previews.** Settings → Appearance shows a split System preview plus Light and Dark cards, and names the theme currently being shown.
- **Settings reordered.** Appearance is now section 01, followed by Profile, Password, Blocked accounts, Session and Danger zone.
- **Details polished.** Theme-aware favicon and browser chrome colour, contrast-safe dialogs and photo overlays, and a pre-paint script so the saved theme applies without a flash on load.
