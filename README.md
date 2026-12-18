# sourced. — update log

Only what's updated. No code, no roadmap — just the changes shipped to sourced.

## 2026-12-18

### Minimal landing

- **Top ticker banner removed.** The scrolling `No ads` strip is gone, so the landing page opens straight from the header into the hero.
- **Unused ticker styles removed.** Dropped the marquee animation and its reduced-motion rule from the stylesheet.
- **Links point to the renamed account.** Repo links now use **github.com/carboncup**.

### Source published + preview tidy-up

- **Source code is now public.** The full app — React client, Cloudflare Worker API, D1 schema and setup guide — lives at **github.com/carboncup/sourced**.
- **UI preview tidied.** Removed the local preview address and update-log link from the bottom of the preview.

## 2026-12-17

### Monochrome redesign + light, dark and system themes

- **Stricter black-and-white interface.** The whole UI is now strictly monochrome — black, white and neutral greys only — with a cooler, quieter editorial layout and no chromatic accent.
- **Theme switch.** Choose **System**, **Light** or **Dark** at any time.
- **System is the default.** It follows your device's light or dark setting and updates live if that setting changes while the page is open.
- **Available everywhere.** Theme controls live in the landing header, the sign-in and sign-up pages, the desktop sidebar, the mobile top bar, and **Settings → Appearance**.
- **Appearance previews.** Settings → Appearance shows a split System preview plus Light and Dark cards, and names the theme currently being shown.
- **Settings reordered.** Appearance is now section 01, followed by Profile, Password, Blocked accounts, Session and Danger zone.
- **Details polished.** Theme-aware favicon and browser chrome colour, contrast-safe dialogs and photo overlays, and a pre-paint script so the saved theme applies without a flash on load.
