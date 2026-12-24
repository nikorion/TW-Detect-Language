# TW-Detect-Language

[English](README.md) · **Français**

![Status](https://img.shields.io/badge/status-experimental-orange)
![TiddlyWiki](https://img.shields.io/badge/TiddlyWiki-%E2%89%A55.3.5-blue)

Sources du plugin [TiddlyWiki](https://tiddlywiki.com) `$:/plugins/nikorion/detect-language` (Detect Language). Il ouvre un wiki dans la langue du visiteur : quand la langue du navigateur correspond à un plugin de langue installé dans le wiki, toute l'interface s'affiche dans cette langue dès l'ouverture. Une langue choisie à la main l'emporte toujours, et rien de ce qui est détecté n'est enregistré.

Ce README s'adresse à qui veut modifier le plugin. Son mode d'emploi est dans le readme du plugin lui-même (`src/detect-language/language/<lang>/readme.tid`).

## Installation

**Démo en ligne** : [https://nikorion.github.io/TW-Detect-Language/](https://nikorion.github.io/TW-Detect-Language/) — elle s'ouvre dans la langue de votre navigateur si c'est le français, l'allemand ou l'espagnol, en anglais sinon.

**Depuis la bibliothèque de plugins nikorion** (TiddlyWiki propose ensuite chaque nouvelle version en mise à jour) :

1. Sur [nikorion.github.io/TW-Plugin-Library](https://nikorion.github.io/TW-Plugin-Library/), glissez le bouton **Bibliothèque de plugins nikorion** sur votre wiki (une fois par wiki).
2. Ouvrez *Panneau de contrôle → Plugins → Obtenir d'autres plugins → Ouvrir la bibliothèque de plugins*, choisissez l'onglet nikorion et installez **Detect Language**.

**À la main** : téléchargez [`TW-Detect-Language-Plugin.json`](https://nikorion.github.io/TW-Detect-Language/TW-Detect-Language-Plugin.json) et glissez-le sur votre wiki.

Installez ensuite les plugins de langue que vous voulez proposer (onglet Langues de la bibliothèque officielle). Nécessite TiddlyWiki ≥ 5.3.5.

## Prise en main

```bash
pnpm install
pnpm dev      # wiki de dev avec rechargement à chaud ; l’URL (port libre aléatoire) s’affiche au démarrage
pnpm build    # dist/TW-Detect-Language-Plugin.json et la démo dans docs/
```

Le wiki de dev prend le thème Folio dans les sources locales de [TW-Themes](https://github.com/nikorion/TW-Themes). La démo ne le contient pas : elle charge le thème publié à son ouverture (`demo/online-theme.tid`), et s'ouvre avec Vanilla si elle n'y parvient pas.

Le wiki de dev (`wiki/`) charge le français, l'allemand et l'espagnol. Sa page Demo affiche la langue du navigateur, celle du wiki et son origine (détectée ou choisie à la main), permet de choisir une langue puis de revenir à celle du navigateur. La démo publiée la montre aussi, après le plugin lui-même. Les wikis de dev des autres plugins nikorion chargent aussi ce plugin, grâce à [tw-dev](https://github.com/nikorion/tw-dev).

## Organisation des sources

| Chemin (sous `src/detect-language/`) | Rôle |
|---|---|
| `plugin.info` | métadonnées du plugin |
| `modules/startup.js` | la détection, lancée à chaque ouverture |
| `readme.tid`, `history.tid`, `licence.tid` | onglets d'information du plugin, dans la langue du wiki |
| `language/<lang>/` | les textes du readme, de l'historique et de la licence, un dossier par langue |

## Fonctionnement

- **Une valeur par défaut, pas un choix.** `modules/startup.js` choisit, pour la langue du navigateur, le plugin de langue installé le plus proche (étiquette exacte, puis langue principale, `fr-CA` → `fr-FR`, puis `en-GB`). Il n'écrit pas `$:/language` : il place un shadow `$:/language` dans un petit plugin créé en mémoire, `$:/temp/nikorion/detect-language`, comme le cœur le fait pour ses tiddlers `$:/info/…`. Une langue choisie à la main est un vrai tiddler `$:/language`, qui l'emporte donc sur le shadow. Les tiddlers `$:/temp/` ne sont jamais enregistrés ni synchronisés : rien de détecté n'arrive dans un wiki enregistré. Le plugin en mémoire a son propre type de plugin, si bien que le Panneau de contrôle ne l'affiche pas, et une `plugin-priority` de 1000, si bien que son shadow l'emporte sur la valeur par défaut du cœur.
- **Ordre au démarrage.** Le module passe après le module `info` du cœur, qui remplit `$:/info/browser/language` à partir de `navigator.language`, et avant le module `startup` du cœur, qui construit le sélecteur de langue. Les deux sont déclarés dans `exports.after` et `exports.before`.
- **Pourquoi pas une action de démarrage.** Le cœur lit `$:/language` une seule fois en construisant son sélecteur de langue, puis lance les actions de démarrage, puis jette les changements en attente. Une action de démarrage qui règle la langue arrive donc trop tard, et l'interface reste en anglais : voir la section suivante.

## Correctif prévu dans TiddlyWiki

Ce plugin contourne une régression de TiddlyWiki qui mérite d'être corrigée dans TiddlyWiki lui-même. Elle n'est pas encore signalée.

**Le défaut.** Depuis la v5.3.7, une action de démarrage qui change `$:/language` ne change plus la langue de l'interface. C'est ce qui casse l'action `$:/_Startup/SetLanguage` du cœur, utilisée par tiddlywiki.com et l'édition complète. Une action de démarrage qui change `$:/theme` est très probablement cassée de la même façon (même mécanisme ; non testé).

**Son origine.** Le commit [`c3695765a`](https://github.com/TiddlyWiki/TiddlyWiki5/commit/c3695765a), pull request [#8950](https://github.com/TiddlyWiki/TiddlyWiki5/pull/8950), de mars 2025, corrigeait le ticket [#8946](https://github.com/TiddlyWiki/TiddlyWiki5/issues/8946) : une action de démarrage qui utilisait `<<now>>` faisait planter le wiki, faute d'objet `$tw.language`. Le correctif a déplacé les actions de démarrage après la création du sélecteur de langue et du gestionnaire de thème, dans `core/modules/startup/startup.js`. Depuis :

1. les sélecteurs lisent `$:/language` et `$:/theme` une seule fois, à leur construction ;
2. les actions de démarrage s'exécutent ;
3. `$tw.wiki.clearTiddlerEventQueue()` jette les changements en attente, avant que les écouteurs des sélecteurs les reçoivent.

**Vérifié le 2026-12-02**, avec TiddlyWiki 5.4.1 dans Chrome réglé en français et `fr-FR` installé : après `$:/_Startup/SetLanguage`, `$:/language` vaut `$:/languages/fr-FR` mais l'interface reste en anglais ; forcer `$tw.languageSwitcher.switchPlugins()` la passe en français. Le code de `startup.js` n'avait pas changé sur la branche `master` officielle à cette date (clone local mis à jour en `36e5a481a`, 2026-12-01). Une recherche dans les tickets (« StartupAction language », « browser language ») n'a rien trouvé.

**Le correctif à proposer.** Garder l'ordre actuel, pour que les actions de démarrage reçoivent toujours les textes traduits (les noms de mois de `<<now>>`, par exemple), et transmettre aux écouteurs les changements faits par les actions de démarrage au lieu de les jeter : par exemple, distribuer les évènements en attente de façon synchrone juste avant `clearTiddlerEventQueue()`. Chaque sélecteur ne bascule alors que si son tiddler de contrôle a vraiment changé. À vérifier en l'écrivant : qu'aucun autre écouteur ne réagit mal à ces évènements avant le premier affichage. Écartés : remettre les actions de démarrage avant les sélecteurs (elles reverraient les textes en anglais), ou appeler `switchPlugins()` sans condition après elles (une rustine, pas une correction).

**Étapes.**

1. Refaire une recherche dans les tickets et les pull requests officiels.
2. Ouvrir un ticket qui décrit la régression, avec un wiki minimal : `fr-FR` installé et l'action `$:/_Startup/SetLanguage`.
3. Écrire le correctif sur une branche du fork ([nikorion/TiddlyWiki5](https://github.com/nikorion/TiddlyWiki5), clone local `C:\projects\tw\TiddlyWiki\TiddlyWiki5`), le tester dans un navigateur pour `$:/language` et pour `$:/theme`, puis ouvrir la pull request.

**Pour ce plugin, ensuite.** Le garder même une fois le correctif publié : une action de démarrage ne peut qu'*écrire* `$:/language`, qui est alors enregistré avec le wiki. Ce plugin donne une valeur par défaut, jamais enregistrée, qui cède la place à un choix manuel.

## Licence

MIT — voir `LICENSE`.
