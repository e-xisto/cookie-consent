# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [3.1.3] - 2026/12/28

### Changed

- Banner titles are now `<div class="cookie-consent-title">` instead of `<h3>`, so they no longer alter the heading outline (SEO) of the host page. Custom CSS targeting `.cookie-consent-modal h3` must use `.cookie-consent-title`
- README: CDN examples point to the current version and `CookieConsent.openPopup()` is documented

### Fixed

- On mobile, the accept buttons are no longer taller than the rest: all banner buttons now have the same height (38px)

---

## [3.1.2] - 2026/10/27

### Changed

- Dev playground (`npm run dev`) now runs on esbuild's serve mode (`scripts/dev.js`) instead of Parcel 1, same port (1234)
- Upgraded `esbuild` to `^0.28.2`; `dist` bundles rebuilt with it (same behaviour, slightly different minified output)
- `.nvmrc` updated to Node `v24.22.1`

### Removed

- `parcel-bundler` dev dependency, which pulled in all the vulnerable packages reported by Dependabot (`node-forge`, `request`, `tough-cookie`, `postcss`, `@babel/traverse`, `browserify-sign`, `braces`, `ws`, `elliptic`, `serve-static`, `send`, `pbkdf2`, `form-data`)
- Unused runtime dependencies `locales` and `texts`

---

## [3.1.1] - 2026/08/14

### Added

- Live playground link at the top of the README: https://cookie-consent-playground.netlify.app/

### Changed

- Banner notice text in `en`, `ca`, `de`, `fr`, `it`, `nl` and `pt` now matches the shorter Spanish copy (no implied consent by browsing)

### Fixed

- Closing the banner with `disablePageInteraction` now clears the inline `overflow: hidden` instead of forcing `overflow: visible`

---

## [3.1.0] - 2026/08/13

### Added

- `hideFromBots` config option (`boolean`, default `true`): stops plugin execution when a bot/crawler is detected (user agent or `navigator.webdriver`), so the modal content is not indexed

### Changed

- Default layout is now `box` (was `box wide`) and default position is `bottom right` (was `middle center`)
- Banner buttons always appear in this order across all layouts: Accept, Reject, Manage
- `box wide` and `bar` layouts split banner actions: Accept/Reject on the left, Manage cookies on the right
- `box` layout banner is 80px narrower (`max-width` 400px)
- Default accept/reject buttons now share the same style: background `#30363c`, white text
- Default manage cookies button uses background `#eaeff2` and text `#2c2f31`
- Spanish defaults for accept/reject buttons are now "Aceptar todas" and "Rechazar todas"
- Spanish banner notice text rewritten (no implied consent by browsing)
- Accept button no longer uses `text-transform: uppercase`
- Banner button labels now use bold font weight
- Preferences panel buttons are always "Accept selected" then "Accept all", left-aligned, in every layout
- Preferences panel "Accept selected" uses the same primary colors as "Accept all"
- Production bundles now minify the banner HTML/CSS template (esbuild does not minify template-literal contents by itself)

### Fixed

- Cloud layout: opening "Manage cookies" now expands the preferences panel to full width instead of squeezing it beside the notice text

---

## [3.0.0] - 2026/08/11

### Added

- `disablePageInteraction` config option (`boolean`, default `false`): when `true`, the modal blocks page scroll by setting `body { overflow: hidden }` while the banner is visible.

### Changed

- **Breaking:** page scroll is no longer blocked by default. Existing integrations that relied on the implicit scroll-lock must explicitly set `disablePageInteraction: true`.

### Removed

- Residual `inline` layout suffix handling (`box inline`, `cloud inline`, `bar inline`). Scroll locking is controlled only by `disablePageInteraction`.

---

## [2.6.0] - 2026/08/11

### Added

- Per-locale CDN builds: `dist/cookie-consent.{locale}.js` for `en`, `es`, `de`, `fr`, `ca`, `it`, `nl`, `pt` (same API, single language only)

### Changed

- Production build now uses esbuild (minified IIFE) instead of Parcel; `dist/cookie-consent.js` still includes all locales for CDN backward compatibility


## [2.5.0] - 2026/08/11

### Added

- `layout` config option to control the banner shape: `box`, `box wide` (default), `cloud`, `bar`
- `position` config option to place the banner in any of 9 screen positions: `top/middle/bottom` × `left/center/right`
- `bar` layout renders a full-width horizontal strip; auto-adapts shadow direction based on `top`/`bottom` position
- Interactive playground (`src/index.html`) with live layout/position picker and config code preview

### Fixed

- Primary action button border was rendering black because `btnPrimaryBorder` was missing from default options — now defaults to the same value as `btnPrimaryBackground`


## [2.4.0] - 2026/07/22

### Added

- `wait_for_update` in Consent Mode default (500 ms) for advanced consent timing
- `ads_data_redaction` when `ad_storage` is denied

### Fixed

- Avoid Consent Mode `update` and GTM consent events on first visit before the user interacts with the banner


## [2.3.2] - 2024/04/10

### Fixed

- Set default Consent Mode

### Added

- Google Tag Manager code for test


## [2.3.1] - 2024/04/09

### Changed

- Updated to Google Consent Mode V2 requirements


## [2.3.0] - 2024/04/04

### Changed

- Adjust modal styles for google CLS optimization 


## [2.2.1] - 2024/04/04

### Fixed

- Duplicated buttons id
- Ajust modal height to 100dvh


## [2.2.0] - 2023/07/24

### Changed

- Refactor eraseAllCookies function


## [2.1.1] - 2023/07/20

### Added

- Google Tag Manager Consent Modes custom events


## [2.1.0] - 2023/07/18

### Added

- Google Tag Manager Consent Modes custom events


## [2.0.4] - 2023/07/18

### Added

- Possibility of customize border color for primary button


## [2.0.3] - 2023/06/20

### Fixed

- Fix eraseAllCookies function


## [2.0.2] - 2023/06/20

### Fixed

- Unified delete cookies in acceptCookies function


## [2.0.1] - 2023/06/20

### Fixed

- Google Tag Manager update event


## [2.0.0] - 2023/06/20

### Fixed

- Google Tag Manager consent settings


## [1.1.0] - 2023/06/20

### Fixed

- Delete all cookies when change configuration

## [1.0.24] - 2023/05/8

### Fixed

- Change locale "ca_es" to "ca"

## [1.0.23] - 2023/05/4

### Fixed

- Check if 'cookie_consent' cookie exists in localStorage

## [1.0.22] - 2023/04/3

### Fixed

- Check if 'cookie_consent' cookie exists instead of 'strictlyNecessaryCookies'

## [1.0.21] - 2023/03/31

### Fixed

- "Rechazar" text

## [1.0.20] - 2023/03/31

### Added

- Reject all button

## [1.0.10]

### Fixed

- Modal scroll auto on Y asis
- Spacing first title when we click "manage cookies"

## [1.0.9]

### Fixed

- Modal max height

## [1.0.8]

### Changed

- Modal z-index

## [1.0.7]

### Changed

- Initial values off

## [1.0.6]

### Added

- Doc example y readme updated

### Fixed

- Check correctly first interaction

## [1.0.5]

### Fixed

- Modal height when we press "manage cookies" on mobile devices.
- Checkbox visibility on Safari.

### Changed

- Primary action button (accept all cookies) more obvious.
- Removed margin from X asis in button block on mobile devices.


## [1.0.4]

### Fixed

- Open modal on first load
- Initial load all true


## [1.0.3]

- Fixed cookiesPolicyLink


## [1.0.2]

- Italian
- French
- Catalan
- Portugese
- Dutch


## [1.0.1]

- German


## [1.0.0]

### Added
- Selection selected if any
- File import all locales
- Button open popup
- Open popup after loading event
- Temprary default colors (TODO set some nicer colors)
- Default english noticeText, added a mention to cookie policy page with link
- Colors added
- Replace cookiesPolicyLink in noticeText
- Default English texts
- First working version without colors
- Documentation wip
- Styles
- Added spanish locale


### Changed
- Only one object in cookies