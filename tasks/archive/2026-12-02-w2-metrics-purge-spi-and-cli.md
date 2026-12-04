# Task — `gravity-metrics` : Exposition SPI-1 (`dashboard_provider`, `module.json`) & CLI `purge`

- **Task ID :** `TASK-UX-21`
- **Spec ID :** `SPEC-UX-08`
- **Spec source :** `specs/2026-12-02-dashboard-metrics-purge.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-7`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `2`
- **Nom de vague :** `SPI/CLI Purge Wiring, Dashboard UI & Phase Guardrails`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-02-w1-metrics-purge-watermark-engine`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Brancher le moteur `apply_purge` / `purge_state.json` (livré par `TASK-UX-19`) sur les adapteurs entrants de `gravity-metrics` :
1. Déclarer `"purge"` dans `plugin/config/module.json::dashboard.actions`.
2. Exposer `cleared_before`, `cleared_before_epoch` et `suppressed_cids` dans `dashboard_provider.py::get_live_meta_view` (et `purge_state` dans `get_metrics_view`), et dispatcher `--action purge --scope <scope> --confirm` dans `dashboard_provider.py::run_action`.
3. Ajouter la sous-commande CLI `purge` (`--scope {all,history,pending,ignored}`, `--confirm` / `--yes`, `--json`) dans `plugin/scripts/cli.py`.

## Décisions figées
- `dashboard_provider.py` est actuellement à `794 L` : déléguer toute la logique métier à `store.apply_purge` / `lifecycle.load_purge_state` et conserver strictement **`dashboard_provider.py <= 800 L`** (`< 800 L` souhaité).
- **Compatibilité signature `get_live_meta_view` :** dans `tests/test_dashboard_provider.py::test_live_meta_view_filters_worktrees_signature_and_symlinks` (`~L473-L524`), n'ajouter `_stat_token(m_home / "purge_state.json")` aux `sig_parts` de `get_live_meta_view` que lorsque `purge_state.json` existe (préserve la signature rétrocompatible à l'absence et invalide immédiatement dès que `purge_state.json` est créé ou modifié).
- Dans `dashboard_provider.py::run_action` et `cli.py` : exiger explicitement `--confirm` (ou `--yes` en CLI) et `--scope` valide (*fail-closed* si absent ou inconnu) avant toute purge.
- Dans `cli.py`, lors d'un `unignore` ou `start`, s'assurer que la suppression dans `purge_state.json` est bien levée (déjà géré dans `lifecycle.py` via `TASK-UX-19`, vérifié en test bout-en-bout).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/config/module.json` *(code)*
  - `plugin/scripts/dashboard_provider.py` *(code)*
  - `plugin/scripts/cli.py` *(code)*
  - `tests/test_dashboard_provider.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `plugin/metrics/*` *(livrés en Vague 1)*, `plugin/_shared/`.

## Ancres exactes
- `plugin/config/module.json::dashboard.actions (~L31-L38)` — *ajouter `"purge"` dans `dashboard.actions[]`.*
- `plugin/scripts/dashboard_provider.py::get_metrics_view (~L403-L454)`, `run_action (~L590-L645)` & `get_live_meta_view (~L703-L734)` — *ajouter `_stat_token(m_home / "purge_state.json")` dans `get_metrics_view` (et `purge_state` dans le payload), exposer `cleared_before`, `cleared_before_epoch`, `suppressed_cids` dans `get_live_meta_view` (avec `_stat_token(purge_path)` conditionnel), parser `--scope` / `--confirm` dans `main()` / `run_action()` et dispatcher `"purge"` vers `store.apply_purge` (`< 800 L`).*
- `plugin/scripts/cli.py::build_parser (~L527-L695)` — *ajouter la sous-commande `purge` (`--scope` choix `all|history|pending|ignored`, défaut `all`, `--confirm` / `--yes`, `--json`) délégant à `store.apply_purge`.*
- `tests/test_dashboard_provider.py` — *tester `--action purge --scope ... --confirm` (et rejet sans `--confirm` ou `scope` invalide), propagation `cleared_before_epoch`/`suppressed_cids` dans `live-meta`, non-résurrection après `remove` quand `brain/<cid>` existe, et sous-commande CLI `purge --json`.*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree.*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM / LF, `dashboard_provider.py < 800 L`, contrat `module.json` v1 valide, `plugin/_shared/` intact.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `"purge"` déclaré dans `module.json::dashboard.actions` et validé par `validate.py --strict`.
- [ ] `dashboard_provider.py --action purge --scope <scope> --confirm --json` fonctionne pour les 4 portées et échoue en *fail-closed* sans `--confirm` ou sur `scope` invalide.
- [ ] `dashboard_provider.py --view live-meta --json` expose `cleared_before`, `cleared_before_epoch` et `suppressed_cids` tout en gardant `dashboard_provider.py < 800 L`.
- [ ] `cli.py purge --scope <scope> --confirm --json` fonctionne et reste cohérent avec `dashboard_provider.py`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `dashboard_provider.py`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
