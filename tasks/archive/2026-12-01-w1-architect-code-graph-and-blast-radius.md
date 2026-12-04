# Task — `gravity-architect` : Moteur AST `code_graph.py`, audit God Nodes et blast radius `waves.py`

- **Task ID :** `TASK-AST-01`
- **Spec ID :** `SPEC-AST-01`
- **Spec source :** `specs/2026-12-01-ast-code-graph-and-blast-radius.md`
- **Acceptance Criteria Covered :** `AC-1, AC-2, AC-3, AC-5`
- **Date / Statut :** `2026-12-01` — `done`
- **Vague :** `1`
- **Nom de vague :** `AST Code Graph, Blast Radius & Context Confidence`
- **Dépôt cible :** `gravity-architect` (../gravity-architect)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Doté d'aucune analyse AST des dépôts cibles, `gravity-architect` ne détecte ni les *God Nodes* (fort fan-in/fan-out, cycles d'imports), ni les appelants hors périmètre avant le lancement d'une vague. L'objectif est d'ajouter un moteur AST Python 100 % stdlib dans `plugin/core/code_graph.py`, un CLI d'audit lecture seule `plugin/scripts/code_graph_audit.py` et un contrôle de *blast radius* dans `plugin/core/waves.py` (warning par défaut, bloquant sous `--strict-blast-radius`).

## Décisions figées
- Décision 1 : `code_graph.py` est local à `gravity-architect/plugin/core/` (pas dans `gravity_shared/`) et strictement `<= 450` lignes.
- Décision 2 : `waves.py` reste strictement `<= 650` lignes (budget imposé par `tests/test_core_structure.py`) en déléguant toute la logique AST à `code_graph.py`.
- Décision 3 : dans `validate_waves`, le blast radius alimente `warnings[]` par défaut, et bascule dans `errors[]` uniquement avec `strict_blast_radius=True` (`--strict-blast-radius`).
- Décision 4 : `code_graph_audit.py` est 100 % lecture seule, anti-symlink via `_shared.path_safety.is_symlink_or_junction`, sans écriture dans le dépôt audité, et enregistré dans `install.py::EXEC_SCRIPTS`.

## Périmètre (`4 <= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/core/code_graph.py` *(code)*
  - `plugin/core/waves.py` *(code)*
  - `plugin/scripts/code_graph_audit.py` *(code)*
  - `install.py` *(code)*
  - `plugin/skills/gravity-architect/SKILL.md` *(doc/skill, non-code)*
  - `tests/test_code_graph.py` *(test, non-code)*
  - `tests/test_waves.py` *(test, non-code)*
  - `tests/test_core_structure.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** toute modification de `gravity-workflow` ou `gravity/shared/gravity_shared`.

## Ancres exactes
- `plugin/core/code_graph.py::build_python_graph (~L1-L400)` — *graphe imports/appelants Python stdlib, détection God Nodes/cycles et `evaluate_waves_blast_radius`*
- `plugin/core/waves.py::validate_waves (~L239-L429)` — *appel mince à `evaluate_waves_blast_radius` (`warnings` / `strict_blast_radius`), fichier total `<= 650` lignes*
- `plugin/core/waves.py::build_parser (~L542-L552)` — *ajout du flag `--strict-blast-radius`*
- `plugin/core/waves.py::main (~L560-L632)` — *affichage des warnings blast radius et transmission `strict_blast_radius`*
- `plugin/scripts/code_graph_audit.py::main (~L1-L220)` — *CLI RO `--repo`, `--json`/`--md`, `--top`, `--fan-in-warn`, `--fan-out-warn`*
- `install.py::EXEC_SCRIPTS (~L20-L27)` — *ajout `"scripts/code_graph_audit.py"`*
- `plugin/skills/gravity-architect/SKILL.md (~L39-L43)` — *référencer `code_graph_audit.py` dans `audit [repo|all]` en conservant `<= 160` lignes*
- `tests/test_code_graph.py` — *couverture unitaire graphe, God Nodes, cycles, blast radius, anti-symlink, `SyntaxError`, CLI*
- `tests/test_waves.py` — *tests warnings blast radius par défaut et échec sous `strict_blast_radius=True`*
- `tests/test_core_structure.py` — *ajout `"code_graph.py"` dans `CORE_MODULES` et vérification `"scripts/code_graph_audit.py"`*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % bibliothèque standard Python 3.10+, UTF-8 sans BOM, fins de ligne LF.
- Tous les modules `plugin/core/*.py` strictement `<= 650` lignes (`test_core_structure.py`).
- Zéro `git commit`, `git push` ou `git tag` depuis le worktree / worker.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `code_graph.py` parse les dépôts Python en lecture seule sans planter sur `SyntaxError` ni suivre les symlinks/junctions.
- [ ] `code_graph_audit.py` produit `--json` et `--md` avec God Nodes (fan-in/fan-out), cycles et modules isolés.
- [ ] `waves.py --check-waves` émet des `warnings` blast radius non bloquants par défaut et échoue avec `--strict-blast-radius` si appelants hors `target_files`.
- [ ] `waves.py` reste `<= 650` lignes et `test_core_structure.py` passe intégralement.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `waves.py` et `code_graph.py`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
