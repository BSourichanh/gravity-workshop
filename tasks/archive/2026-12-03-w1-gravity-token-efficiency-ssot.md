# Task — `gravity` : Noyau SSOT `token_efficiency.py` (`SPI-4`)

- **Task ID :** `TASK-UX-11-W1`
- **Spec ID :** `SPEC-UX-11`
- **Spec source :** `specs/2026-12-03-token-efficiency-autocompact-and-dashboard-fixes.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`
- **Date / Statut :** `2026-12-03` — `done`
- **Vague :** `1`
- **Nom de vague :** `Socle SSOT Efficacité Token & Autocompact`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Créer le noyau domaine pur stdlib Python 3.10+ `shared/gravity_shared/token_efficiency.py` (`SPI-4`, 0 I/O) et le projeter dans `plugin/_shared/token_efficiency.py` afin de fournir un calcul unique, déterministe et partagé entre `gravity` (Live) et `gravity-metrics` (Collector/History) pour `auto_compact_count` vs `manual_compact_count` et les indicateurs d'efficacité token (zéro métrique budgétaire USD).

## Décisions figées
- Décision 1 : Noyau pur sans accès filesystem/réseau ni état global, exposé via `new_efficiency_acc()`, `update_efficiency_acc(acc, obj)` et `finalize_efficiency(acc, *, root_useful_tokens=None, total_useful_tokens=None)`.
- Décision 2 : Détection déterministe `manual_compact_count` vs `auto_compact_count` sur `type == "CHECKPOINT"` : si un `USER_INPUT` contenant le mot-clé slash `/compact` (hors `<SYSTEM_MESSAGE>`) figure dans les `2` steps précédents avec au plus `1` `SYSTEM_MESSAGE` entre eux → `manual_compact_count += 1`, sinon `auto_compact_count += 1` (`compaction_count = auto + manual`).
- Décision 3 : Projection SSOT via `python3 scripts/sync_shared.py --apply --repos gravity` (les autres dépôts `gravity-metrics`, `gravity-workflow`, `gravity-architect` recevront la projection en Vague 2).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `shared/gravity_shared/token_efficiency.py` *(code, nouveau)*
  - `plugin/_shared/token_efficiency.py` *(code, projeté par `sync_shared.py`)*
  - `plugin/.shared_manifest.json` *(métadonnée SHA-256 non-code)*
  - `tests/test_shared_token_efficiency.py` *(test, nouveau, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/dashboard/providers/*`, `plugin/mcp/ui/*`, autres dépôts `../gravity-*`.

## Ancres exactes
- `shared/gravity_shared/token_efficiency.py::new_efficiency_acc/update_efficiency_acc/finalize_efficiency (~L1-L260)` — *implémenter le noyau pur efficacité token, autocompact/manuel, spikes cache > 30k, bascules modèle, pression contexte <= 24 pts et ventilation erreurs `api_503` / `hook_denial` / `tool_error`*
- `scripts/sync_shared.py::collect_ssot_files (~L58-L82)` — *vérifier la prise en charge automatique de `token_efficiency.py` et mettre à jour `plugin/_shared/` via `--apply --repos gravity` (fichier non modifié)*
- `tests/test_shared_token_efficiency.py` — *couvrir `auto_compact` vs `manual_compact` (avec `SYSTEM_MESSAGE` intermédiaire), ventilation `productive`/`meta`/`text_only`, `new_tokens_per_mutation`, `model_switch`, `cache_spike > 30_000` hors post-compaction, `turns_over_250k`, `context_series <= 24`, `error_breakdown` et `image_reads_root_count`*
- `CHANGELOG.md (~L1-L40)` — *ajouter entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity`), 100 % stdlib Python 3.10+, `< 800 L`, UTF-8 sans BOM, LF, KISS/DRY/SOLID.
- `sync_shared.py --check --repos gravity` PASS, zéro dépendance vers `dashboard/` ou `mcp/`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `auto_compact_count` vs `manual_compact_count` et `compaction_count` exacts et déterministes (`AC-1`).
- [ ] Tous les indicateurs d'efficacité token calculés sans aucune métrique USD (`AC-2`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, SHA-256 `token_efficiency.py`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
