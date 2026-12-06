# bearing

A lightweight native macOS app that gives Safari a vertical tab sidebar and a command bar for searching tabs, plus more tab habits if the planning keeps them.

Status: **planning**. Nothing is built yet. The plan lives in this repo's GitHub issues, as a wayfinder map with one issue per open decision.

## Idea

- Native Swift menu-bar app: no scripting runtime to install, no browser extension.
- Drives Safari through AppleScript. The goal is to need as few macOS permissions as possible.
- No third-party network calls by default. Tab domains are not sent anywhere to fetch favicons.

## Candidate features (not yet decided)

- Hover sidebar with tab list and favorites
- ⌘T command bar: search tabs, open URL, web search, prefix shortcuts
- ⌃Tab most-recently-used tab switcher
- Profile hotkeys (⌃1 / ⌃2)
- Auto-close throwaway tabs (e.g. OAuth callbacks)
- Auto-archive stale tabs, searchable from ⌘T
- Command-bar actions (copy URL, close tabs to the right, ...)
- Pinned sites per profile
