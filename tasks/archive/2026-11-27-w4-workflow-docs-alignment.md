# Task — `gravity-workflow` : Alignement `docs/` sur `policy/` (16 modules), `SPI-3` pur et `SPI-1`

- **Task ID :** `TASK-DOC-02d`
- **Spec ID :** `SPEC-DOC-02`
- **Spec source :** `specs/2026-11-27-docs-consistency-and-dev-alignment.md`
- **Acceptance Criteria Covered :** `AC-4`
- **Date / Statut :** `2026-11-27` — done *(commit `dev` : `5fcc74a`)*
- **Vague :** `4`
- **Nom de vague :** `Alignement documentaire & bascule dev`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-27-w1-workflow-spi-health-and-p1`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Corriger les contradictions doc ↔ code relevées dans `gravity-workflow/docs/` (`CODE-02-5`, `CODE-02-14`) : aligner `docs/safety-and-hooks.md` sur les 16 sous-modules SRP réels de `plugin/hooks/policy/` (+ `__init__.py`), le retrait du mode `fast` et le stockage centralisé `$GRAVITY_WORKFLOW_HOME` sans `is_gravity_workspace()` ni `"verification": "unsafe"` persisté ; aligner `docs/modes-and-routing.md` sur `SPI-3` pur (sans `history.jsonl`), `--engine` et `evo_engine.py` ; et actualiser `docs/architecture.md` (8 modules `python_ast*.py`, vues `SPI-1` `["workflow", "health"]`, `style-examples.md`, Hexagonal/DDD sur `06-engineering-principles.md`).

## Décisions figées
- Décision 1 : Dans `docs/safety-and-hooks.md`, remplacer « 7 sous-modules SRP » (`L15`) par les 16 sous-modules SRP (+ `__init__.py` = 17 fichiers, en nommant les 8 `python_ast*.py`, `js_eval.py`, `stdin_inspect.py`), retirer `fast` et décrire fidèlement :
  - `session_start_caveman.py` (`SessionStart` `"enabled": false`) : lit d'abord `$GRAVITY_WORKFLOW_HOME/workspaces/<slug>-<sha256_8>/profile.json` puis repli RO local, actif sur tout dépôt sans `is_gravity_workspace()`.
  - `post_tool_format.py` (`PostToolUse`) : ne lit pas `profile.json` (mode éphémère `--no-verify` jamais persisté).
  - `stop_session_logger.py` (`Stop`) : s'applique sur tout dépôt sans `is_gravity_workspace()` et écrit dans `runs.jsonl` centralisé via `state_writer.append_run_log()`.
- Décision 2 : Dans `docs/modes-and-routing.md`, documenter `--engine swarm|run_workflow` (`L21`) et `execution_engine: "swarm"` (`L67`), supprimer la lecture directe `$GRAVITY_METRICS_HOME/data/history.jsonl` (`L71-L72`) au profit du contrat `SPI-3` (`_shared.signal_bus` -> `$GRAVITY_HOME/signals/session-metrics/<slug>.json`), et mentionner `plugin/observability/evo_engine.py` (`evolve_on_stop`, `compute_metrics_delta`).
- Décision 3 : Dans `docs/architecture.md`, lister les 8 modules `python_ast*.py` (`L43`), mentionner `skills/caveman/references/style-examples.md` (`L32-L33`), les vues `["workflow", "health"]` du provider `SPI-1` (`L20`/`L80`), et la portée Hexagonal/DDD pragmatique de `06-engineering-principles.md` (`L100`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `docs/safety-and-hooks.md`, `docs/modes-and-routing.md`, `docs/architecture.md` *(docs `.md`, 0 fichier code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** tout fichier `.py` ou `.json` (déjà couverts en Vague 1 par `TASK-ARCH-02c`).

## Ancres exactes
- `docs/safety-and-hooks.md (~L15, ~L34-L43)` — *actualiser vers 16 sous-modules SRP `policy/`, retirer `fast`, aligner `SessionStart`/`PostToolUse`/`Stop` sur le stockage centralisé réel*
- `docs/modes-and-routing.md (~L21, ~L67, ~L71-L72)` — *ajouter `--engine` et `execution_engine`, remplacer la lecture `history.jsonl` par `SPI-3` `_shared.signal_bus` et mentionner `evo_engine.py`*
- `docs/architecture.md (~L20, ~L32-L33, ~L43, ~L80, ~L100)` — *lister les 8 modules `python_ast*.py`, mentionner `["workflow", "health"]`, `style-examples.md` et Hexagonal/DDD sur `06-engineering-principles.md`*
- `CHANGELOG.md (~L8-L69)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, UTF-8 sans BOM, LF, aucune divergence avec le code réel de `plugin/hooks/` et `plugin/observability/`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `docs/safety-and-hooks.md` reflète exactement les 16 sous-modules `policy/` et le comportement réel des hooks (`SessionStart` off, centralisé, sans `fast` ni `"verification": "unsafe"`).
- [ ] `docs/modes-and-routing.md` ne mentionne plus de lecture directe `history.jsonl` dans `metrics_signals.py`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 ../gravity/scripts/sync_shared.py --check --repos gravity-workflow && python3 plugin/scripts/validate.py --strict && python3 plugin/scripts/validate.py --workspace workspace-template --strict && agy plugin validate ./plugin --strict && python3 plugin/scripts/test_unit.py && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des corrections documentaires, résultat exact des vérifications et confirmation `CHANGELOG.md`.
