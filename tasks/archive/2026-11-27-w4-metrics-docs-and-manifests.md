# Task — `gravity-metrics` : Alignement manifestes, CLI docs (`dev`/`evo`) et `CHANGELOG.md`

- **Task ID :** `TASK-DOC-02e`
- **Spec ID :** `SPEC-DOC-02`
- **Spec source :** `specs/2026-11-27-docs-consistency-and-dev-alignment.md`
- **Acceptance Criteria Covered :** `AC-5`
- **Date / Statut :** `2026-11-27` — done *(commit `dev` : `a5bbc12`)*
- **Vague :** `4`
- **Nom de vague :** `Alignement documentaire & bascule dev`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-27-w1-metrics-spi-health-and-live-meta`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Corriger les dérives de manifestes, guides CLI et `CHANGELOG.md` relevées dans `gravity-metrics` (`CODE-02-7`, `CODE-02-11`) : bascule `refonte/socle` -> `dev` dans `AGENTS.md`, alignement `plugin.json` sur la délégation dashboard `gravity` Core et le rôle strictement RO de `/gravity-metrics`, remplacement `mode auto` -> `mode evo` dans `module.json`, ajout des flags `--force`, `--purge-state` et `--if-exists` dans `README.md`/`plugin/README.md`/`SKILL.md`, et déduplication `### Changed` + correction taille `dashboard_provider.py` dans `CHANGELOG.md`.

## Décisions figées
- Décision 1 : Dans `plugin/plugin.json`, garder les 9 champs officiels et `description <= 160` car. (délégation vers le dashboard unifié `gravity` Core `open_gravity_dashboard` au lieu de « widget MCP App interactif ») ; corriger le 1er prompt suggéré (`L10`) pour indiquer clairement la consultation RO (`Ouvrir le dashboard coûts/cache en lecture seule`, `<= 100` car., en préservant les exactement `3` prompts non vides).
- Décision 2 : Dans `plugin/config/module.json` (`L5`), mettre à jour `"role"` vers `"mode evo"` sans altérer `dashboard.views` (`["metrics", "session-detail", "audit-detail", "health", "live-meta"]` posé par `TASK-ARCH-02b`).
- Décision 3 : Dans `CHANGELOG.md` sous `## [Unreleased]`, fusionner les deux blocs `### Changed` (`L15-L22` et `L34-L60`) en un seul bloc `### Changed`, corriger la mention `< 550` lines de `dashboard_provider.py` (`L51`) en `< 800` lines, et ajouter l'entrée `[TASK-DOC-02e]`. Conserver la référence historique `TASK-MET-03d` à `refonte/socle`.

## Périmètre (`<= 5` fichiers code/JSON hors tests/docs)
- **Inclus :**
  - `plugin/plugin.json` *(JSON manifeste, 1/2)*
  - `plugin/config/module.json` *(JSON manifeste, 2/2)*
  - `AGENTS.md`, `README.md`, `plugin/README.md`, `plugin/skills/gravity-metrics/SKILL.md` *(docs, non-code)*
  - `CHANGELOG.md` *(déduplication `### Changed` + entrée `[Unreleased]` en worktree, non-code)*
- **Exclu :** tout fichier `.py` runtime ou test (`plugin/metrics/`, `plugin/scripts/`).

## Ancres exactes
- `plugin/plugin.json (~L5, ~L10)` — *remplacer `widget MCP App interactif` par délégation `gravity` Core (`<= 160` car.) et clarifier le 1er prompt en RO*
- `plugin/config/module.json (~L5)` — *remplacer `mode auto` par `mode evo` dans `role`*
- `AGENTS.md (~L9)` — *basculer `refonte/socle` -> `dev` (`<= 2 500` o)*
- `README.md (~L116-L122)` — *ajouter `[--force]` sur `add`/`record` et `[--purge-state] [--if-exists]` sur `remove`*
- `plugin/README.md (~L48)` — *ajouter `[--purge-state] [--if-exists]` sur `remove`*
- `plugin/skills/gravity-metrics/SKILL.md (~L20-L21)` — *ajouter `[--force]` sur `record`/`add` et `[--purge-state] [--if-exists]` sur `remove` (`<= 6 000` o)*
- `CHANGELOG.md (~L8-L60)` — *fusionner la double section `### Changed`, corriger `< 550` -> `< 800` lines pour `dashboard_provider.py` et ajouter l'entrée `[Unreleased]`*

## Invariants à respecter
- Branche `dev`, `AGENTS.md <= 2 500` o, `SKILL.md <= 6 000` o (`description <= 160` car.), `plugin.json` 9 champs officiels (`3` `suggestedPrompts`, sans BOM), UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `plugin.json`, `module.json`, `AGENTS.md`, `README.md`, `plugin/README.md` et `SKILL.md` sont alignés sur l'état réel (`dev`, `evo`, RO, `--force`, `--purge-state`, `--if-exists`).
- [ ] `CHANGELOG.md` ne contient qu'une seule section `### Changed` sous `## [Unreleased]`.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 ../gravity/scripts/sync_shared.py --check --repos gravity-metrics && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, tailles UTF-8 (`AGENTS.md`, `SKILL.md`), résultat exact des vérifications et confirmation `CHANGELOG.md`.
