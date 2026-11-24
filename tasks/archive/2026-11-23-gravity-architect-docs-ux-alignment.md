# Alignement UX (prompts + README)

- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-parcours-utilisateur-docs-ux.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
Dans le cadre de l'alignement UX multi-modules, `gravity-architect` adopte le format homogène de `suggestedPrompts` (`<= 100` car., `/cmd — résumé`) et ajoute un encart concis « Démarrage 2 min & Place dans l'écosystème » pointant vers le hub documentaire unique `gravity/docs/`.

## Décisions figées
- **`plugin/plugin.json` (`9` champs officiels inchangés, `version` conservée à `"0.5.0"`, sans BOM, LF) :**
  Remplacer `suggestedPrompts` par exactement ces 3 chaînes (`<= 100` car. chacune) :
  1. `"/gravity-architect init — Créer un atelier Hot/Cold de conception multi-projets"`
  2. `"/gravity-architect sync — Synchroniser les dépôts suivis via micro-delta"`
  3. `"/gravity-architect audit — Auditer code et architecture en lecture seule"`
- **Encart standard « Démarrage 2 min & Place dans l'écosystème » (6–8 lignes max) :**
  - En tête de `README.md` et `plugin/README.md` : **Palier 3 — Multi-projets** *(prérequis : `gravity` Core)*, rôle en 1 phrase, première commande (`/gravity-architect init` puis `/gravity-architect sync`), et liens directs vers les 4 guides `https://github.com/BSourichanh/gravity/blob/main/docs/{getting-started,user-journey,command-cheatsheet,troubleshooting-and-lifecycle}.md`.
- **PIÈGE VALIDATEUR CRITIQUE (`plugin/scripts/validate.py` -> `PRIVATE_LEAK_RES`) :**
  Dans `plugin/` (y compris `plugin/README.md`), ne JAMAIS mentionner de nom de projet frère interdit (`gravity-m...` etc.) ni de terme générique banni : n'utiliser que `gravity` / `gravity/docs/` !

## Périmètre
- **Inclus :** `plugin/plugin.json` (`suggestedPrompts` uniquement), `README.md`, `plugin/README.md`, `CHANGELOG.md` (`## [Unreleased]`).
- **Exclu :** ne modifier aucun fichier Python (`core/`, `scripts/`, `install.py`), ni `plugin/rules/AGENTS.md` (`513 o`), ni `plugin/skills/gravity-architect/SKILL.md`, ni la `version` (`0.5.0`) ; pas de `git commit` ni `git push`.

## Critères d'acceptation & Vérifications obligatoires
- [x] `python plugin/scripts/validate.py --strict` → 0 erreur, 0 avertissement.
- [x] `agy plugin validate ./plugin --strict` → `Validation passed`.
- [x] `python -m unittest discover -s tests -p "test_*.py" -v` → tout vert.

## Clôture & Vérification
- **Fil Bridge :** `thr-20261123-aa3220` (`done`, vérifié indépendamment par l'atelier).
- **Commit `dev` :** `a5b579d` poussé sur `origin/dev` (`docs(ux): harmonize suggestedPrompts and add Quick Start hub links`).
- **Vérifications :** `validate.py --strict` PASS, `agy plugin validate --strict` PASS, `unittest` `34/34` OK, 4/4 fichiers UTF-8 sans BOM / LF strict.
- **Installation locale :** `ecosystem_install.py --update --modules gravity-architect` OK (`core/modules.json` `5/5 valid`).
