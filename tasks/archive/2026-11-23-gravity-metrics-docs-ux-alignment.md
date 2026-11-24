# Alignement UX (prompts + README)

- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-parcours-utilisateur-docs-ux.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
Dans le cadre de l'alignement UX multi-modules, chaque plugin adopte un format homogène de `suggestedPrompts` (`<= 100` car., format `/cmd — résumé`) et un encart concis « Démarrage 2 min & Place dans l'écosystème » pointant vers le hub documentaire unique `gravity/docs/`.

## Décisions figées
- **`plugin/plugin.json` (`9` champs officiels inchangés, `version` conservée à `"0.5.0"`, sans BOM, LF) :**
  Remplacer `suggestedPrompts` par exactement ces 3 chaînes (`<= 100` car. chacune) :
  1. `"/gravity-metrics — Capturer les métriques et ouvrir le dashboard coûts/cache"`
  2. `"/gravity-metrics pending — Lister les sessions en attente d'archivage"`
  3. `"Analyser les coûts, économies de cache et tendances de mes sessions Gravity"`
- **Encart standard « Démarrage 2 min & Place dans l'écosystème » (6–8 lignes max) :**
  - Dans `README.md` *(en anglais, cohérent avec la langue du fichier)* : en-tête court *Quick Start (2 min) & Ecosystem Fit* (Palier 2 *Pilotage*, prérequis `gravity` Core, rôle en 1 phrase, 1re commande `/gravity-metrics` + mention MCP App unifiée `gravity`, liens vers `https://github.com/BSourichanh/gravity/blob/main/docs/{getting-started,user-journey,command-cheatsheet,troubleshooting-and-lifecycle}.md`).
  - Dans `plugin/README.md` *(en français)* : encart *Démarrage 2 min & Place dans l'écosystème* avec les mêmes informations et les 4 liens hub `gravity/docs/`.

## Périmètre
- **Inclus :** `plugin/plugin.json` (`suggestedPrompts` uniquement), `README.md`, `plugin/README.md`, `CHANGELOG.md` (`## [Unreleased]`).
- **Exclu :** ne modifier aucun fichier Python (`metrics/`, `mcp/`, `hooks/`, `scripts/`), ni `plugin/rules/AGENTS.md`, ni `plugin/skills/gravity-metrics/SKILL.md`, ni la `version` (`0.5.0`) ; pas de `git commit` ni `git push`.

## Invariants à respecter
- Branche `dev` propre sans commit/push ; UTF-8 sans BOM ; LF strict ; `plugin/plugin.json` à 9 champs exacts ; `AGENTS.md <= 2 500 o` ; `plugin/rules/AGENTS.md <= 600 o`.

## Critères d'acceptation & Vérifications obligatoires
- [x] `python plugin/scripts/validate.py --strict` → 0 erreur, 0 avertissement.
- [x] `agy plugin validate ./plugin --strict` → `Validation passed`.
- [x] `python -m unittest discover -s tests -p "test_*.py" -v` → tout vert.

## Clôture & Vérification
- **Fil Bridge :** `thr-20261123-b88dd8` (`done`, vérifié indépendamment par l'atelier).
- **Commit `dev` :** `2371ce9` poussé sur `origin/dev` (`docs(ux): harmonize suggestedPrompts and add Quick Start hub links`).
- **Vérifications :** `validate.py --strict` PASS, `agy plugin validate --strict` PASS, `unittest` `67/67` OK, 4/4 fichiers UTF-8 sans BOM / LF strict.
- **Installation locale :** `ecosystem_install.py --update --modules gravity-metrics` OK (`core/modules.json` `5/5 valid`).
