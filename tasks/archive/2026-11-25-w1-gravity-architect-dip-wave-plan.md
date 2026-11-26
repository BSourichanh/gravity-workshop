# Task — `gravity-architect` : Export DIP `wave_plan_v1` & autonomie Phase 3

- **Vague :** `1`
- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-module-responsibilities-dip.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Découpler `gravity-architect` de l'implémentation interne de `gravity-workflow` en faisant d'Architect le compilateur unique des vagues d'atelier vers un manifeste JSON neutre (`wave_plan_v1`), tout en rendant sa documentation/templates autonomes si `gravity-workflow` n'est pas installé.

## Décisions figées
- `parse_artifact_file()` extrait `expected_branch` (`Branche attendue`).
- `core/waves.py` résout `repo_id -> (path, default_dev_branch)` depuis `projects.json`, valide `workflow_profile` (`quick | standard | deep` lorsque renseigné) et expose `export_wave()` + `--export-wave <N>` (`--out <PATH>` optionnel) produisant le contrat JSON `wave_plan_v1` en mode *fail-closed* (bloque vague vide, erreur `validate_waves`, `repo_root` manquant ou statut `draft`/`done`/`archived`/`cancelled`).
- Retrait des mentions internes `gravity-workflow` (`wave_runner.py` en dur, `caveman ultra`, `last_verified.patch`, watchdogs `15m`/`6m`, `skip_separate_planner=True`, `apply_on_pass=True`, `$GRAVITY_HOME/workflow/worktrees/`) hors templates/skills/README ; Phase 3 documente l'export neutre `wave_plan_v1` (moteur optionnel recommandé) + repli natif autonome (worktrees + sous-agents natifs / `/swarm`).
- Ne **pas** modifier `plugin/rules/AGENTS.md` (budget testé `<= 513 o`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** 2 fichiers code (`plugin/core/io_utils.py`, `plugin/core/waves.py`), templates/skills/README (`plugin/templates/task-template.md`, `plugin/templates/AGENTS.md`, `plugin/skills/gravity-architect/SKILL.md`, `plugin/skills/gravity-architect/references/workflows-and-hygiene.md`, `plugin/README.md`) et tests (`tests/test_waves.py`, `tests/test_sync_tracking.py`, `tests/test_init_and_install.py`).
- **Exclu :** `plugin/rules/AGENTS.md`, `plugin/scripts/validate.py`, `plugin/scripts/sync_tracking.py`.

## Ancres exactes
- `plugin/core/io_utils.py::parse_artifact_file (~L470-627)` — *ajouter `BRANCH_LINE_RE` et exposer `expected_branch` dans le dict retourné.*
- `plugin/core/waves.py::validate_waves (~L44-250)` — *résoudre `id -> path/default_dev_branch` depuis `projects.json`, valider `workflow_profile` si présent, ajouter `export_wave()` et les flags CLI `--export-wave`/`--out` (`build_parser`, `main`).*
- `plugin/templates/task-template.md` — *retirer la référence interne `caveman ultra` / `last_verified.patch` (`~L39`) et garder le champ `Profil workflow` (`~L7`).*
- `plugin/templates/AGENTS.md` — *remplacer `wave_runner.py` par un libellé générique d'exécution par vagues (`wave_plan_v1` / sous-agents natifs ou `/swarm`, `~L4-6`, budget `<= 2 500 o`).*
- `plugin/skills/gravity-architect/SKILL.md` — *découpler Phase 3 de `wave_runner.py` / détails internes workflow (`~L15,L27,L46`, budget `<= 6 000 o`).*
- `plugin/skills/gravity-architect/references/workflows-and-hygiene.md` — *documenter export `wave_plan_v1`, moteur workflow optionnel et repli autonome natif sans watchdogs/flags internes (`~L5-14,L72`).*
- `plugin/README.md` — *aligner la présentation Phase 3 sur le contrat neutre `wave_plan_v1` et le repli natif (`~L14,L19,L36-37`).*
- `tests/test_waves.py` — *couvrir `expected_branch`, validation `workflow_profile`, `export_wave()`/`--export-wave` (succès `wave_plan_v1` + rejets fail-closed).*
- `tests/test_sync_tracking.py` — *vérifier compatibilité de `parse_artifact_file()` avec `expected_branch`.*
- `tests/test_init_and_install.py` — *adapter les assertions sur `templates/AGENTS.md` (`~L823`) et `SKILL.md`/`workflows-and-hygiene.md` (`~L871-888`) vers `wave_plan_v1` / contrat neutre, sans relâcher les contrôles budgets.*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3, UTF-8 sans BOM et fins de ligne LF.
- Budgets stricts : `plugin/rules/AGENTS.md <= 513 o` (intouché), `plugin/skills/gravity-architect/SKILL.md <= 6 000 o`, `plugin/templates/AGENTS.md <= 2 500 o`.
- Aucun import vers un module externe (`validate.py::ALLOWED_LOCAL_MODULES`).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `core/waves.py --export-wave 1` produit un JSON `wave_plan_v1` valide et échoue proprement (rc=1) sur vague vide, erreur DAG, profil invalide, `repo_root` absent ou statut `draft`/`done`/`archived`/`cancelled`.
- [ ] Aucune référence à `wave_runner.py`, `last_verified.patch`, `caveman ultra` ou `skip_separate_planner` dans `plugin/templates/`, `plugin/skills/` et `plugin/README.md`.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des 3 vérifications et entrée `CHANGELOG.md` proposée.
