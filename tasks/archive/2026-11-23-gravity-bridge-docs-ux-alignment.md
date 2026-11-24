# Alignement UX (prompts + README)

- **Dépôt cible :** `gravity-bridge` (`../gravity-bridge`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-parcours-utilisateur-docs-ux.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
Dans le cadre de l'alignement UX multi-modules, `gravity-bridge` adopte le format uniforme de `suggestedPrompts` (`<= 100` car., format `/cmd — résumé`) et ajoute un encart concis « Démarrage 2 min & Place dans l'écosystème » pointant vers le hub documentaire unique `gravity/docs/`.

## Décisions figées
- **`plugin/plugin.json` (`9` champs officiels inchangés, `version` conservée à `"0.3.0"`, sans BOM, LF) :**
  Remplacer `suggestedPrompts` par exactement ces 3 chaînes (`<= 100` car. chacune) :
  1. `"/gravity-bridge workspaces — Lister les dépôts liés à la boîte inter-projets"`
  2. `"/gravity-bridge read — Consulter les fils et messages en attente"`
  3. `"/gravity-bridge status — Inspecter l'état des relais et sidecars actifs"`
- **Encart standard « Démarrage 2 min & Place dans l'écosystème » (6–8 lignes max) :**
  - En tête de `README.md` et `plugin/README.md` : Palier 3 *Multi-projets*, prérequis `gravity` Core, rôle en 1 phrase, première commande (`python install.py --link <chemin>` puis `/gravity-bridge workspaces`), et liens directs vers les 4 guides `https://github.com/BSourichanh/gravity/blob/main/docs/{getting-started,user-journey,command-cheatsheet,troubleshooting-and-lifecycle}.md`.

## Périmètre
- **Inclus :** `plugin/plugin.json` (`suggestedPrompts` uniquement), `README.md`, `plugin/README.md`, `CHANGELOG.md` (`## [Unreleased]`).
- **Exclu :** ne modifier aucun fichier Python (`core/`, `mcp/`, `scripts/`), ni `plugin/rules/AGENTS.md`, ni `plugin/skills/gravity-bridge/SKILL.md`, ni la `version` (`0.3.0`) ; pas de `git commit` ni `git push`.

## Invariants à respecter
- Branche `dev` propre sans commit/push ; UTF-8 sans BOM ; LF strict ; `plugin/plugin.json` à 9 champs exacts ; `AGENTS.md <= 2 500 o` ; `plugin/rules/AGENTS.md <= 600 o`.

## Critères d'acceptation & Vérifications obligatoires
- [x] `python plugin/scripts/validate.py --strict` → 0 erreur, 0 avertissement.
- [x] `agy plugin validate ./plugin --strict` → `Validation passed`.
- [x] `python -m unittest discover -s tests -p "test_*.py" -v` → tout vert.

## Clôture & Vérification
- **Fil Bridge :** `thr-20261123-ea1ec8` (`done`, vérifié indépendamment par l'atelier).
- **Commit `dev` :** `43a5c2d` poussé sur `origin/dev` (`docs(ux): harmonize suggestedPrompts and add Quick Start hub links`).
- **Vérifications :** `validate.py --strict` PASS, `agy plugin validate --strict` PASS, `unittest` `67/67` OK, 4/4 fichiers UTF-8 sans BOM / LF strict.
- **Installation locale :** `ecosystem_install.py --update --modules gravity-bridge` OK (`core/modules.json` `5/5 valid`).
