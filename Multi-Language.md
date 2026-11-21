# Multi-Language

FunSync ships with full UI translations in eight languages. The interface auto-detects your OS locale on first launch, and you can change it any time without restarting.

## Supported languages

| Code | Name | Notes |
|---|---|---|
| `en` | English | Default / fallback |
| `zh` | 中文 | Simplified, covers `zh-CN`, `zh-Hans`, `zh-HK`, etc. |
| `ja` | 日本語 | Japanese |
| `ko` | 한국어 | Korean |
| `de` | Deutsch | German |
| `es` | Español | Castilian / Latin American — covers `es-ES`, `es-MX`, etc. |
| `fr` | Français | French |
| `ru` | Русский | Russian — full Slavic plural rules (one/few/many/other) |

Regional variants collapse to the base language (e.g. `zh-TW`, `zh-HK`, `zh-Hans-CN` all map to `zh`).

## First-launch prompt

The first time you open FunSync, it reads your OS locale (Electron's `app.getLocale()`). If that maps to a supported language other than English, a small toast appears at the top: *"中文 detected. Switch interface to 中文?"* with **Switch** / **Keep English** buttons.

The prompt is one-shot. After you respond (either way), it doesn't appear again — FunSync sets a `player.languageSelected` flag so it knows you've made a deliberate choice.

If you dismissed accidentally, you can switch from Settings at any time.

## Changing language

**Settings (⚙) → Appearance → Language** — pick from the dropdown. The dropdown shows native names so you can spot your language even if the current UI is in something unfamiliar.

When you change languages:

- The Settings modal itself updates live (area names, headers, buttons, hints).
- Every open panel updates straight away (v0.10.0), including the script editor toolbar's tooltips and dropdowns.
- All toasts going forward use the new language.
- The Help area's About line, GitHub / License button labels, etc. all flip.

No restart required.

## Web Remote mirrors the desktop

If you have a phone connected via the [[Web Remote]] (`http://<PC-IP>:5123/remote/`), it auto-fetches the desktop's current language when it loads. Reload the phone to pick up a desktop-side language change — there's no separate language picker on the phone, by design (option-2 scope from the i18n rollout).

## What's translated

- **Everywhere** in the desktop UI: nav bar, library cards, the video options dialog, modals, toasts, settings panel, script editor toolbar, VR window, EroScripts panel, web remote window, feedback dialog, Help area.
- **The pop-out windows** too: the pop-out player and the pop-out editor have their own translations (v0.10.0).
- **Key names** in the `?` shortcut list and in Settings use your language's words (for example Strg and Umschalt in German, v0.10.0).
- **The pattern library's** 78 pattern names and descriptions.
- **HereSphere/DeoVR endpoints** stay English (those are machine-to-machine APIs).
- **Brand names** stay literal: FunSync, Handy, Buttplug.io, Intiface, TCode, Autoblow, HereSphere, DeoVR, EroScripts, GitHub.
- **Technical identifiers** stay literal: axis codes (`L0`, `R1`, etc.), file extensions, ICU placeholder syntax.

## What about plurals?

Locale bundles use [ICU MessageFormat](https://formatjs.io/docs/core-concepts/icu-syntax/) for counts:

- **English / German / French / Spanish**: `one` and `other` forms.
- **Russian**: full `one` / `few` / `many` / `other` (1 кошка / 2-4 кошки / 5-20 кошек / many).
- **Chinese / Japanese / Korean**: only `other` (no morphological plurals).

A regression test (`tests/unit/locale-key-parity.test.js`) keeps every locale in sync — no key can ship that exists only in English.

## Contributing translations

Every new string lands in all eight languages at once. The translations are machine-assisted with hand-tuning, and most of the newest strings are machine translations, so corrections are welcome. French uses "vous" throughout. Native-speaker polish is welcome — open a PR against `renderer/locales/<lang>.json` on GitHub. The locale-parity test catches missing keys or broken placeholders before they merge, so structural mistakes are hard to make.

If you find awkward wording in your language, the easiest fix is to:

1. Open `renderer/locales/<lang>.json` on GitHub.
2. Edit the value, keeping `{placeholder}` substitutions and ICU plural syntax intact.
3. Submit a PR — CI runs the parity test automatically.

## How language is stored

Your choice persists in the same `config.json` that holds your other settings (in `%APPDATA%/funsync-player/` on Windows, `~/.config/funsync-player/` on Linux). The key is `settings.player.language`. Settings export/import preserves it.
