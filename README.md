# TW-Detect-Language

**English** · [Français](README.fr.md)

![Status](https://img.shields.io/badge/status-experimental-orange)
![TiddlyWiki](https://img.shields.io/badge/TiddlyWiki-%E2%89%A55.3.5-blue)

Source of the [TiddlyWiki](https://tiddlywiki.com) plugin `$:/plugins/nikorion/detect-language` (Detect Language). It opens a wiki in the visitor's language: when the browser language matches a language plugin installed in the wiki, the whole interface appears in that language from the start. A language chosen by hand always wins, and nothing detected is ever saved.

This README is for whoever wants to change the plugin. How to use it is in the plugin's own readme (`src/detect-language/language/<lang>/readme.tid`).

## Installation

**Live demo**: [https://nikorion.github.io/TW-Detect-Language/](https://nikorion.github.io/TW-Detect-Language/) — it opens in your browser's language when it is French, German or Spanish, in English otherwise.

**From the nikorion plugin library** (TiddlyWiki then offers each new version as an update):

1. On [nikorion.github.io/TW-Plugin-Library](https://nikorion.github.io/TW-Plugin-Library/), drag the **nikorion plugin library** button onto your wiki (once per wiki).
2. Open *Control Panel → Plugins → Get more plugins → Open plugin library*, choose the nikorion tab and install **Detect Language**.

**By hand**: download [`TW-Detect-Language-Plugin.json`](https://nikorion.github.io/TW-Detect-Language/TW-Detect-Language-Plugin.json) and drag it onto your wiki.

Then install the language plugins you want to offer (Languages tab of the official library). Requires TiddlyWiki ≥ 5.3.5.

## Getting started

```bash
pnpm install
pnpm dev      # dev wiki with hot reload; the URL (random free port) is printed on start
pnpm build    # dist/TW-Detect-Language-Plugin.json and the demo in docs/
```

The dev wiki takes the Folio theme from the local sources of [TW-Themes](https://github.com/nikorion/TW-Themes). The demo does not hold it: it loads the published theme when it opens (`demo/online-theme.tid`), and opens with Vanilla if it cannot.

The dev wiki (`wiki/`) loads French, German and Spanish. Its Demo page shows the browser language, the wiki language and where it comes from (detected or chosen by hand), lets you choose a language and go back to the browser's. The published demo shows it too, after the plugin itself. The dev wikis of the other nikorion plugins load this plugin too, through [tw-dev](https://github.com/nikorion/tw-dev).

## Source layout

| Path (under `src/detect-language/`) | Role |
|---|---|
| `plugin.info` | plugin metadata |
| `modules/startup.js` | the detection, run at every load |
| `readme.tid`, `history.tid`, `licence.tid` | plugin info tabs, in the wiki's language |
| `language/<lang>/` | the readme, history and licence texts, one folder per language |

## How it works

- **A default value, not a choice.** `modules/startup.js` picks the closest installed language plugin for the browser language (exact tag, then primary subtag, `fr-CA` → `fr-FR`, then `en-GB`). It does not write `$:/language`: it bakes a shadow `$:/language` into a small in-memory plugin, `$:/temp/nikorion/detect-language`, the way the core bakes its `$:/info/…` tiddlers. A language chosen by hand is a real `$:/language` tiddler, so it overrides the shadow. `$:/temp/` tiddlers are never saved or synced, so nothing detected reaches a saved wiki. The in-memory plugin has its own plugin type, so the Control Panel does not list it, and `plugin-priority` 1000, so its shadow wins over the core's default.
- **Order at startup.** The module runs after the core's `info` module, which fills `$:/info/browser/language` from `navigator.language`, and before the core's `startup` module, which builds the language switcher. Both are declared in `exports.after` and `exports.before`.
- **Why not a startup action.** The core reads `$:/language` once when it builds its language switcher, then runs the startup actions, then discards the pending change events. A startup action that sets the language therefore comes too late, and the interface stays in English: see the next section.

## Planned fix in TiddlyWiki

This plugin works around a TiddlyWiki regression that is worth fixing upstream. Not reported yet.

**The defect.** Since v5.3.7, a startup action that changes `$:/language` no longer changes the interface language. This breaks the core's own `$:/_Startup/SetLanguage`, used by tiddlywiki.com and the full edition. A startup action that changes `$:/theme` is very likely broken the same way (same mechanism; not tested).

**Its origin.** Commit [`c3695765a`](https://github.com/TiddlyWiki/TiddlyWiki5/commit/c3695765a), pull request [#8950](https://github.com/TiddlyWiki/TiddlyWiki5/pull/8950), March 2025, fixed issue [#8946](https://github.com/TiddlyWiki/TiddlyWiki5/issues/8946): a startup action using `<<now>>` crashed the wiki, because `$tw.language` did not exist yet. The fix moved the startup actions after the creation of the language switcher and the theme manager, in `core/modules/startup/startup.js`. Since then:

1. the switchers read `$:/language` and `$:/theme` once, when they are built;
2. the startup actions run;
3. `$tw.wiki.clearTiddlerEventQueue()` discards the pending change events, before the switchers' change listeners receive them.

**Checked on 2026-12-02**, with TiddlyWiki 5.4.1 in Chrome set to French and `fr-FR` installed: after `$:/_Startup/SetLanguage`, `$:/language` is `$:/languages/fr-FR` but the interface is still English; forcing `$tw.languageSwitcher.switchPlugins()` turns it French. The source of `startup.js` was unchanged on upstream `master` at that date (local clone updated to `36e5a481a`, 2026-12-01). A search of the issues ("StartupAction language", "browser language") found no report.

**The fix to propose.** Keep the current order, so that startup actions still get translated strings (month names of `<<now>>`, for example), and deliver the change events made by the startup actions to the listeners instead of discarding them: for example, dispatch the pending events synchronously just before `clearTiddlerEventQueue()`. Each switcher then switches only if its controller tiddler really changed. To check while writing it: that no other listener misbehaves on these events before the first render. Rejected: moving the startup actions back before the switchers (startup actions would see English strings again), or calling `switchPlugins()` unconditionally after them (a patch, not a fix).

**Steps.**

1. Search the upstream issues and pull requests again.
2. Open an issue describing the regression, with a minimal wiki: `fr-FR` installed and the `$:/_Startup/SetLanguage` action.
3. Write the fix on a branch of the fork ([nikorion/TiddlyWiki5](https://github.com/nikorion/TiddlyWiki5), local clone `C:\projects\tw\TiddlyWiki\TiddlyWiki5`), test it in a browser for both `$:/language` and `$:/theme`, then open the pull request.

**For this plugin afterwards.** Keep it even once the fix is released: a startup action can only *write* `$:/language`, which is then saved with the wiki. This plugin gives a default that is never saved and gives way to a manual choice.

## License

MIT — see `LICENSE`.
