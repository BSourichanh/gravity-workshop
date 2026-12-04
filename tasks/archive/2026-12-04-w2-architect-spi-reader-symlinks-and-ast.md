# Task — `gravity-architect` : Lecteur `_shared`, symlinks pré-resolve & AST blast radius

- **Task ID :** `TASK-AUD-11`
- **Spec ID :** `SPEC-AUD-02`
- **Spec source :** `specs/2026-12-04-audit-04-security-perf-contracts.md`
- **Acceptance Criteria Covered :** `AC-5`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `2`
- **Nom de vague :** `Caches Live, Bootstrap MCP & Lecteur Architect`
- **Dépôt cible :** `gravity-architect` (../gravity-architect)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-04-w1-gravity-shared-capture-reader-and-audit-hardening`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Supprimer les lectures directes hors SPI des fichiers internes de `gravity-metrics` (`CODE-04-9`) via `_shared.metrics_captures`, corriger les contrôles symlink exécutés après `.resolve()` (`CODE-04-6`), transmettre `hook_cwd` sur `/gravity-architect` nu (`CODE-04-9`), éliminer les faux positifs du blast radius symbolique et tolérer l'UTF-8 BOM AST (`CODE-04-10`), et invalider `sig_parts` sur les changements `.git/worktrees` (`CODE-04-10`).

## Décisions figées
- Décision 1 : Dans `pre_invocation_architect.py` et `sync_tracking.py`, remplacer les lectures directes de `active_captures.json` / `history.jsonl` par `_shared.metrics_captures` ; dans `sync_tracking.py`, isoler l'environnement passé à `cli.py` (retirer `GRAVITY_METRICS_HOME` et `GRAVITY_HOME` quand `gemini_home` est passé).
- Décision 2 : Dans `pre_invocation_architect.py`, transmettre `cwd=hook_cwd` à `collect_atelier_status`, et valider `is_symlink_or_junction` sur le `Path` brut **avant** `.resolve()` (ainsi que dans `waves.py::_extract_project_specs` et `main`).
- Décision 3 : Dans `code_graph.py`, lire les sources Python via `read_bytes()` pour `ast.parse` (tolérance UTF-8 BOM), restreindre le matching symbolique du blast radius aux fichiers qui importent réellement un module cible, et ajouter `exclude_tests: bool = False`.
- Décision 4 : Dans `dashboard_provider.py::get_architect_view`, ajouter des stat tokens `.git/worktrees` dans `sig_parts` afin d'invalider le cache lors de la création/suppression/modification d'un worktree.
- Décision 5 : Mettre à jour `plugin/skills/gravity-architect/references/workflows-and-hygiene.md` pour refléter `--close-metrics` opt-in.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/core/code_graph.py` *(code)*
  - `plugin/core/waves.py` *(code)*
  - `plugin/hooks/pre_invocation_architect.py` *(code)*
  - `plugin/scripts/sync_tracking.py` *(code)*
  - `plugin/scripts/dashboard_provider.py` *(code)*
  - `plugin/skills/gravity-architect/references/workflows-and-hygiene.md` *(doc skill, non-code)*
  - `tests/test_code_graph.py` *(test, non-code)*
  - `tests/test_hooks_pre_invocation.py` *(test, non-code)*
  - `tests/test_sync_tracking.py` *(test, non-code)*
  - `tests/test_dashboard_provider.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5`)*
- **Exclu :** `plugin/_shared/*` *(synchronisé dans le worktree via `sync_shared.py --apply --repos gravity-architect`)*.

## Ancres exactes
- `plugin/core/code_graph.py::compute_blast_radius (~L202-L240, ~L326-L382)` — *limiter le blast radius symbolique aux fichiers importeurs, lire `read_bytes()`, ajouter `exclude_tests`*
- `plugin/core/waves.py::_extract_project_specs (~L67-L91, ~L550-L618)` — *vérifier `is_symlink_or_junction` sur `Path` brut avant `.resolve()`*
- `plugin/hooks/pre_invocation_architect.py::_collect_instruction_state (~L26-L70, ~L140-L221, ~L267-L318)` — *consommer `_shared.metrics_captures`, check symlink pré-`.resolve()`, passer `cwd=hook_cwd` à `collect_atelier_status`*
- `plugin/scripts/sync_tracking.py::_resolve_metrics_cid (~L167-L210)` — *consommer `_shared.metrics_captures` et nettoyer `GRAVITY_METRICS_HOME`/`GRAVITY_HOME` de `env` quand `gemini_home` est passé*
- `plugin/scripts/dashboard_provider.py::get_architect_view (~L519-L578)` — *ajouter stat tokens `.git/worktrees` dans `sig_parts`*
- `tests/test_code_graph.py` — *tester absence de faux positifs sur `main` sans import et tolérance UTF-8 BOM*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity-architect`), 100 % stdlib Python 3.10+, zéro `shell=True`, tous `.py < 800 L`, `sync_shared.py --check` PASS, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `sync_tracking.py` et `pre_invocation_architect.py` utilisent `_shared.metrics_captures` et isolent `env`.
- [ ] Blast radius `main` ne remonte plus les fichiers sans import ; `sig_parts` détecte les worktrees ; symlinks vérifiés avant `.resolve()`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 ../gravity/scripts/sync_shared.py --check --repos gravity-architect && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés et confirmation de l'entrée `CHANGELOG.md`.
