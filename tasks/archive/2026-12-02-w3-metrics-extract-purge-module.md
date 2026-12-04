# Task — `gravity-metrics` : Extraction `plugin/metrics/purge.py` (`store.py < 800 L`)

- **Task ID :** `TASK-UX-23`
- **Spec ID :** `SPEC-UX-08`
- **Spec source :** `specs/2026-12-02-dashboard-metrics-purge.md`
- **Acceptance Criteria Covered :** `AC-2`, `AC-7`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `3`
- **Nom de vague :** `Store Modularization (< 800 L)`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-02-w2-metrics-purge-spi-and-cli`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
`audit_ecosystem.py --verify-parallel --strict` signale `plugin/metrics/store.py` à `876 L > 800 L` après l'ajout du moteur `apply_purge`. Extraire proprement les primitives de purge et nettoyage signaux dans un module dédié `plugin/metrics/purge.py` (SRP), tout en ré-exportant `PURGE_SCOPES`, `apply_purge`, `_purge_all_reports`, `_purge_session_signals` et `_refresh_or_remove_project_signal` depuis `plugin/metrics/store.py` afin de préserver 100 % de rétrocompatibilité et ramener `store.py < 800 L`.

## Décisions figées
- Créer `plugin/metrics/purge.py` (100 % stdlib Python 3.10+, `< 300 L`) accueillant `PURGE_SCOPES`, `_purge_all_reports`, `_purge_session_signals`, `_refresh_or_remove_project_signal`, `_is_capture_running` (ou helpers associés) et `apply_purge`.
- Ré-exporter ces symboles dans `plugin/metrics/store.py` (`from .purge import ...`) et garder `store.py` strictement **`< 760 L`** (well below `800 L`).
- Zéro changement de comportement ou de contrat externe (tous les imports existants `from metrics.store import apply_purge, PURGE_SCOPES` continuent de fonctionner).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/purge.py` *(code)*
  - `plugin/metrics/store.py` *(code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `plugin/_shared/`, `plugin/scripts/`, `tests/` *(sauf ajustement mineur uniquement si nécessaire)*.

## Ancres exactes
- `plugin/metrics/purge.py::apply_purge (~L1-L220)` — *nouveau module cohésif portant `PURGE_SCOPES`, `apply_purge` et les helpers de purge reports/signals.*
- `plugin/metrics/store.py::apply_remove (~L570-L876)` — *déléguer vers `metrics.purge`, ré-exporter `PURGE_SCOPES`/`apply_purge`/helpers et ramener `store.py < 760 L`.*
- `CHANGELOG.md` — *mentionner l'extraction `plugin/metrics/purge.py` dans `[Unreleased]`.*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM / LF, `store.py < 800 L`, `purge.py < 800 L`, `plugin/_shared/` intact.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `plugin/metrics/store.py` strictement `< 800 L` et `plugin/metrics/purge.py < 800 L`.
- [ ] Tous les symboles `PURGE_SCOPES`, `apply_purge`, `_purge_all_reports`, `_purge_session_signals`, `_refresh_or_remove_project_signal` restent importables depuis `metrics.store`.
- [ ] Entrée `[Unreleased]` mise à jour dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombres de lignes exacts de `store.py` et `purge.py`, résultat des vérifications et confirmation de `CHANGELOG.md`.
