# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.8.1] – 2026–12–15

### Changed

- Updated Thorium Web to 1.8.1;
- Updated Estonian translation.

### Fixed

- Regional browser languages now resolve to a supported locale: base language first (`en-GB` → English), then the first regional variant (`pt` → Brazilian Portuguese), and the first preferred language wins.

## [1.8.0] – 2026–12–14

### Added

- Read aloud for EPUB and WebPub publications via Thorium Web 1.8.0, with the sentence and word being read highlighted, available as an action with a mini player and an expanded player;
- Read aloud can start from a press on the content, reattach after navigating away while reading, and keep the screen awake;
- Read aloud settings: voice (including voices for the publication’s other languages, language override, volume and pitch), highlight (presets, sentence and word styles, highlight themes per reading theme), prosody (presets, rate, pauses) and verbosity (what is read and how content is announced from its role, how notes, page breaks, glossary and bibliography references are read, abbreviation expansion);
- Volume, rate, sleep timer and settings actions in the read aloud players;
- “Le Rouge et le Noir” (multilingual French/English EPUB) on the homepage.

### Changed

- Updated Thorium Web to 1.8.0 and Readium dependencies (`@readium/navigator` 2.19.1, `@readium/shared` 2.11.0, `@readium/navigator-html-injectables` 2.11.3);
- Updated Next.js to 16.3.6, React to 19.3.1, i18next to 26 and react-i18next to 17;
- Thorium Web and Readium dependencies are now pinned to patch ranges (`~`), as their minor releases can contain breaking changes;
- Cover URLs are now proxied through a `resolveCoverUrl` resolver as Thorium Web no longer does it by default;
- Settings are now tied to the publication and follow storage strategies: global (shared by all publications), glocal (per publication, starting from the last value used) or local (per publication only);
- `popover` and `modal` layout constraints accept a `{ width, height }` object to set a max-height;
- A docker with a single option is no longer shown;
- Updated translations.

### Fixed

- Tooltips no longer render unpositioned after a quick close, and `Escape` blurs a focused button or link while its tooltip is shown;
- A breakpoint restored from the store is no longer reset to `null` on load;
- Action popovers in collapsible bars are anchored to their own button;
- Locales that don’t exist, such as `pt`, are no longer requested;
- Action icons fall back to their tooltip label as accessible name, and audio playback actions have accessible names;
- Loading a newer publication is no longer overwritten by an older load, and manifest errors no longer leave it loading forever;
- Bottom sheets with a `content-height` detent now move focus into themselves when opened;
- Modal and fullscreen sheets now show above a popover they are opened from;
- Audio: single-file audiobooks (e.g. m4b) are no longer reported at their start or end from the first second, and previous/next track is disabled on the first/last track;
- Audio: the selected sleep timer preset stays highlighted while the timer runs;
- Audio: the cover fetch is no longer aborted on unmount, which broke later loads of the same URL in Chromium.

## [1.7.0] – 2026–10–07

### Added

- Divina support (comics, manga, webtoons) via Thorium Web 1.7.0, with “Pepper & Carrot: Fresh Start” as an example publication.

### Changed

- Updated Thorium Web to 1.7.0 and Readium dependencies (`@readium/navigator` 2.11.1, `@readium/shared` 2.7.0, `@readium/navigator-html-injectables` 2.8.5);
- Updated Danish, English, French, Spanish and Swedish translations.

## [1.6.0] – 2026–08–31

### Added

- Docked actions can now be reserved (`docked.reserved`) so their slot can’t be popped out or evicted by other actions;
- Added `docked.reopenOnLoad` to control whether a docked action should reopen if never manipulated by the user;
- Added `sheet.fallbackSheet`, used when a default `dockedStart`/`dockedEnd` sheet has no slot available;

### Changed

- `dockedStart`/`dockedEnd` can now be used as `defaultSheet`;
- `width`, `minWidth`, `maxWidth` (`docking` and `layout.defaults.dockingWidth`) now accept strings with an explicit unit (`px`, `%`, `em`, `rem`, `vh`, `vw`);
- Updated Arabic, Spanish and Swedish translations.

### Fixed

- Docked panels should now remember the user’s chosen width.

## [1.5.5] – 2026–07–24

### Changed

- The app is now relying on the Timeline API for EPUB/WebPub (scroll affordances, running head, current toc entry).

## [1.5.4] – 2026–06–24

### Fixed

- Fixed the case where the `useTheming` hook would struggle to handle an audiobook without a cover, resulting in an incomplete auto theme. It now falls back to `colorScheme` in that specific case;
- Corrected sizing of the fallback cover for such audio publications;
- Resolved Publication’s Timeline API struggling with media fragments containing decimals, due to `LocatorLocations.time()` using `parseInt` instead of `parseFloat` in TS-Toolkit, resulting in Previous/Next playback controls not working as expected.

## [1.5.3] – 2026–06–04

### Added

- Added a check for trusted events in Keyboard Peripherals to ignore synthetic key events

## [1.5.2] – 2026–05-27

### Fixed

- Fixed an issue where keyboard peripheral input would be hijacked by a previously focused `iframe` after navigation
- Added a navigation lock so that FramePool Managers do not become overwhelmed with quick-fire navigation

## [1.5.1] – 2026–05–21

### Fixed

- Fixed screen reader announcements in audiobook player
- Fixed shortcut preferences for docking and fullscreen actions

## [1.5.0] – 2026–05–11

### Added

- Shortcuts have been re-enabled after migrating to Readium Navigator’s Peripheral API

### Changed

- Line height presets are now compensated depending on the publication language
- Zoom-in/out are now mapped to font-size/zoom callbacks

### Fixed

- Audiobook cover is now resolved against `baseUrl` instead of `window.location`
- Pagination arrows do no longer lose focus on navigation

## [1.4.1] – 2026-04-27

### Added

- Implemented container-based breakpoints
- Locales `ar`, `es`, and `et` are now supported

### Changed

- Collapsible `true` now checks the available space and collapses icons automatically
- Hyphen state is no longer reset (`null`) on change to `publisher` text-alignment
- audiobook volume is disabled for iOS

## [1.4.0] – 2026-04-23

### Added

- Support for RTL and CJK
- New ligatures and ruby annotations settings
- Settings are automatically filtered out depending on the script and writing mode of the publication
- RTL and CJK font collections in default preferences

### Changed

- Availability and usage of settings is now checked before submitting preferences to the Navigator on instantiation
- Table of Contents’ tree is now displayed in the direction of the publication
- Scroll Affordances are now displayed in the direction of the publication

### Fixed

- The paginated arrows will now be disabled correctly at the start and end of publications with a RTL progression-direction
- Audio Progression bar is now direction LTR in all languages, like playback controls

## [1.3.0] – 2026-04-16

### Added

- Support for audiobooks – through Thorium Web `1.3.0`
- WebPublications are now exposed
- Two new containers are available, `compactPopover` (audio specific) and `Modal`
- Two new variants for settings are available: `SliderWithPresets` and `PresetsGroup`

### Changed

- Actions are now using profile-based keys, per Thorium Web `1.3.1` change
- Updated spacing presets
- The docking system will not check if the key/component is available and clean up the panels if it is not
- Numberfield now listens for input change to enable/disable buttons when the value change

### Fixed

- Resolves a bug where `useWebkitPatch` fires continuously in scroll
- Fixes bottom sheet snapping and fallback scrim
- Corrects application of `onHover` theme color for `hover` state
- Slider now gets the formatted value for output

## [1.2.0] – 2026-03-20

### Changed

- Updated Thorium Web to `1.2.0`
- Updated Thorium Web imports to `reader` scope instead of `epub`
- Updated routes’ `pages` to handle Publication and processed errors
- Switched `CustomReader` component to ReaderWrapper

### Fixed

- Reuse of i18n when already instantiated
- Jump to Position now protect against empty position in positions list

## [1.1.5] – 2026-03-03

### Changed

- Updated Thorium Web to `1.1.5`, which adds the restriction settings for content protection through preferences

## [1.1.4] – 2026-10-14

### Changed

- Updated Thorium Web to `1.1.4` (quick fix to WebPub that does not apply to the current version of the playground)

## [1.1.3] – 2026-02-10

### Added

- Support for custom fonts through preferences in font family setting

### Changed

- Migrated to NextJS 16

## [1.1.2] – 2026-01-29

### Added

- Enabled Italian locale

### Fixed

- Fixed a memory leak in Timeline hook

## [1.1.1] – 2026-01-23

### Changed

- Updated Thorium Web to `1.1.1`, updated i18n 

## [1.1.0] – 2026-01-19

### Changed

- Updated Thorium Web to `1.1.0`, updated import paths and styling
- Switched sepia and paper themes

## [1.0.8] – 2025-12-03

### Fixed

- Fixed `font-size`/`zoom` where an image, video, or audio element in a global div could disable the user setting entirely

## [1.0.7] - 2025-11-10

### Added

- Some Reader Preferences such as running head, progression, navigation arrows and scroll affordances can now be set through a new Reader Settings Panel

### Changed

- Default order of spacing settings in their subpanel has been updated

### Fixed

- Styling of the pagination component in scroll has been fixed and is no longer shifted when missing a previous link
- Remaining positions in resource has been fixed to account for resources with a single position available

## [1.0.6] - 2025-10-14

### Fixed

- When on layout presets, pressing escape will now close the sheet properly
- Resolves an edge case where radio group would not be tabbable if its value could not be found in the items list
- Fixes the Safari glitch on tab-focus of the bottom sheet

## [1.0.5] - 2025-10-08

### Added

- Spacing presets in settings
- automatic support for visual keyboard arrow navigation in radio group settings

### Changed

- Spacing presets are used as default instead of publisher styles toggle
- Spacing settings are now resettable
- Simplified font-weight setting
- Default line lengths are now 40, 55, and 70 characters
- Validation of allowed domains is now done through an API route, and not client-side
- All environment variables are now private

### Fixed

- Expand button will no longer shrink if the table of contents entry is particularly long and wraps several lines
- Resource and total progressions are now updated correctly on location change

## [1.0.4] - 2025-09-19

### Added

- preference for progression in the bottom bar
- preference for running head in the top bar
- preference for document title in the browser’s tab
- support for theme-color (browser’s address bar)
- environment variable for asset prefix

### Changed

- updated layout presets values
- gap and padding of radio items
- preferences are now settable @ runtime

### Fixed

- logic for finding the first focusable element in sheets
- layout shift of the draggable bottom sheet when focusing elements within its scroller

## [1.0.3] - 2025-09-03

### Changed

- paragraph spacing + indent settings have now a default variant of numberfield
- new grid styling for radio items
- Slider label is clipped when overflowing instead of wrapping
- the Docked Sheet now scrolls into view instead of focusing so that it does not steal focus when open
- the bottom sheet now snaps to its larger point if keyboard navigation is detected within the modal – this gets around a Safari bug where it would scroll the container in addition to the scroller on focus
- ReadiumCSS has been updated to beta version 19

### Fixed

- the bottom sheet now autofocuses properly on opening
- the bottom sheet’s artifact of focus on opening has been resolved in Safari for Jump to Position Action
- layout shift of the selected ToC entry has been resolved
- The line-length inconsistency between auto and 1 column, and 2 columns when there is just enough space for 1, has been fixed

## [1.0.1] - 2025-08-21

### Added

- Lithuanian, Portuguese Brazilian, and Tamil locales for Thorium Web core components.

### Changed

- Focuses the selected entry in the ToC when displayed in a docked sheet.
- Middleware was removed and replaced with redirect in `next.config.js`. `.env` file was moved to the root directory, allowed domains are now handled through `usePublication` hook.

### Fixed

- Fixes a regression with the pagination component layout in Scroll UI.

## [1.0.0] - 2025-08-01

### Fixed

- Support for Fixed-Layout EPUB following `@readium/shared` v2.0.0.

## [1.0.0-beta.8] - 2025-07-31

### Added

- Support for internationalisation.
- Back link to homepage/library.

### Changed

- Redesigned homepage with a grid of Publications.
- Redesigned scroll UI.
- Migrated from `book` parameter to route with a book identifier (e.g. /read/[identifier]).
- Layout Strategies are now presets. ([#2](https://github.com/readium/playground/issues/2))
- Column component has been improved to take into account the actual count applied through the `EpubNavigator` Preferences API.
- Increased the range for font-size, with a max of `400%` instead of `250%`.

### Fixed

- Corrected initialization of the `lineLength` state.
- Fixed bottom sheet glitch in Safari on animation enter.

## [1.0.0-beta.2] - 2025-06-20

### Changed

- The `theme` state was separated for reflowable and fixed layout EPUB, since preferences allow a different set of themes for each.

### Fixed

- Fix light theme which was not applied properly.
- Fix regression in theme component where using arrow keys to navigate between themes.