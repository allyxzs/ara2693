# Contributing to ARA 2693 · Seasons Chronicler · Horizons

Thanks for helping chronicle the seasons. This project is **local-first**: one static `index.html`, no backend, no tracking, no network calls, and all favorites, notes, and quiz progress stay in the visitor's own browser.

## Ground rules

1. **Local-first stays.** Never add analytics, remote fonts, CDNs, or APIs. New features must work offline from a plain file and from GitHub Pages.
2. **i18n parity.** Every user-visible string exists in English, Portuguese (pt-BR), and Spanish with the same keys. If you add a fact, quiz question, or label in one language, add it in all three in the same change.
3. **Seasonal honesty.** Always state hemisphere and latitude for seasonal claims, keep solstice and equinox dates approximate ("around 21 June"), and separate astronomy from phenology and weather.
4. **Accessibility.** Keep contrast high, targets large, and every control reachable by keyboard.

## Before you commit

Run the test suite:

```bash
node tests/run.mjs
```

It must pass cleanly. The tests check the horizon formulas, the trilingual content, and the local-first guarantees.

## Good contributions

- New seasonal facts with a source you can cite in the commit message.
- Clearer explanations of axial tilt, twilight, day length, or shadow geometry.
- Scenario write-ups in `examples/` following the existing EN + PT/ES summary format.
- Accessibility and wording fixes in any of the three languages.

## Commit style

Small, focused commits with imperative English messages, for example `Add equinox fact in three languages`. One topic per commit keeps history readable and contributions countable.
