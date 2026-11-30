# Changelog

Format: `## [Unreleased]` / `## [x.y.z] - YYYY-MM-DD` with Added, Changed, Fixed, Removed, Known Issues.

## [Unreleased] — 0.1.0
### Added
- Header icons stand vertically right beside the window when it is too narrow for the title and the icons
  (owner 2026-11-21, PaTiShared).
- Locking or unlocking the window (••• menu, slash command or settings) now answers with a chat line,
  e.g. "Window locked." (PaTiShared, owner 2026-11-07).
- Theme **Soft Fantasy** (PaTiShared, owner wish 2026-10-19): calm slate blue, grey and violet with a muted
  lavender accent — the fourth choice in the settings and in PaTiSuite.
- Themes (owner wish 2026-10-03): Settings → Window → Theme — Default (the PaTi look as before), WoForever (warm brown, gold/bronze) or Dracula (dark, purple/pink/cyan accents). Colours only; layout, secure buttons and behaviour are unchanged. Saved per character in this addon (`theme`, unknown values → Default); Restore Defaults returns to Default. PaTiSuite can switch all PaTi windows at once.
- New addon "Party Social" (owner wish 2026-10-02): a panel of up to 12 buttons (4/6/8/10/12 shown), each with one
  action or none. One click = exactly one emote or one message; nothing automatic.
- Action library (`Actions.lua`): emotes WAVE, HELLO, BOW, SALUTE, THANK, CHEER, APPLAUD, LAUGH, DANCE, JOKE via
  `DoEmote` — offered only if the token is in the client's own emote list (`EMOTEn_TOKEN`); predefined messages via
  `SendChatMessage` to SAY (hello), PARTY (thanks, go, wait, stop, help, ready) and RAID (wait). PARTY only in a
  group, RAID only in a raid (button greyed out, reason in the tooltip); never another channel instead.
- Layout horizontal (compact row, wraps only when the screen is too narrow) or vertical; Collapse/Expand; panel
  opacity; registered for the optional PaTiSuite control panel.
- Settings: language, scale, lock, opacity, layout, number of buttons, the action of each button.
- `PaTiSocialDB`, schema 1: position, locked, collapsed, scale, language, opacity, layout, slotCount, slots (12 keys,
  NONE = empty); unknown or broken values are repaired on login. Restore Defaults keeps the position.
- `/psocial`, `/patisocial` with show, hide, lock, unlock, reset, settings, debug, version. English texts, German
  translation. MIT license.
- Icon (owner-provided, PaTiSuite style: golden speech bubble and two figures): `Media/icon.tga` for the AddOns list,
  platform images in `assets/`.
### Changed
- The window can also be moved in combat (it has no secure buttons; PaTiShared `SetCombatMovable`, hardening 2026-10-02). A broken saved position falls back to the default instead of breaking the login.
### Fixed
- Hardening: a broken SavedVariables save (not a table, a broken schema or scale) no longer breaks the login; only the broken value is replaced, every valid setting (also `false`) stays, and the migration is idempotent (tests/robustness_spec.lua).
### Known Issues
- Not tested in game yet (`INGAME_TESTING.md`). The Forever client's emote list, `DoEmote` and `SendChatMessage`
  behaviour (SAY needs a hardware event in modern clients — a click is one) are unconfirmed.
- Buttons show text (no per-action icons).
