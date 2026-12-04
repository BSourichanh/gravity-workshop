# Task — `gravity-architect` : Correctifs CLI, opt-in `--close-metrics`, `--add` frère & garde-fou `PreInvocation`

- **Task ID :** `TASK-UX-27`
- **Spec ID :** `SPEC-UX-10`
- **Spec source :** `specs/2026-12-02-gravity-field-reliability.md`
- **Acceptance Criteria Covered :** `AC-2`, `AC-3`, `AC-4`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `1`
- **Nom de vague :** `Socle Diaulos, Metrics, CLI & Reviewer`
- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Corriger les frictions terrain constatées sur `gravity-architect` : supprimer la clôture automatique prématurée de `gravity-metrics` sur `--ack-editorial` (opt-in `--close-metrics`), uniformiser les contrats CLI (`validate.py --workspace`, shim `scripts/waves.py`, `--add` refusant un chemin mort quand `../<arg>` existe), et ajouter un rappel `PreInvocation` non bloquant sur `/gravity-architect "<instruction>"` tout en documentant la séparation **Cycle Atelier** vs **Session continue**.

## Décisions figées
- `sync_tracking.py` n'appelle `_maybe_close_gravity_metrics()` que si `--close-metrics` est passé explicitement (jamais sur un `--ack-editorial` seul).
- `validate.py` accepte `--workspace <DIR>` (défaut `.`).
- `plugin/scripts/waves.py` est un shim minimal (`<= 25 L`) déléguant directement à `core/waves.py` (`0` duplication).
- `init_workspace.py --add <arg>` vérifie l'existence du chemin résolu avant d'écrire `projects.json` ; si absent du CWD mais présent en frère `../<arg>`, échoue *fail-closed* en proposant `../<arg>` (opt-in `--allow-missing` pour pré-enregistrer un dépôt futur).
- `pre_invocation_architect.py` reste un *passthrough* non bloquant sur `/gravity-architect "<instruction>"` (hors sous-commandes `init|add|sync|status|spec|task|archive|audit`) et injecte l'état réel (`active_specs`, `active_tasks`, `dirty_repos`) en rappelant la séparation `specs/` vs `tasks/` (sans format fusionné « micro-spec »).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/scripts/sync_tracking.py` *(code)*
  - `plugin/scripts/validate.py` *(code)*
  - `plugin/scripts/waves.py` *(code, nouveau shim)*
  - `plugin/scripts/init_workspace.py` *(code)*
  - `plugin/hooks/pre_invocation_architect.py` *(code)*
  - `plugin/skills/gravity-architect/SKILL.md` *(doc skill, non-code)*
  - `tests/test_cli_and_hooks.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/core/git_collector.py`, `plugin/scripts/dashboard_provider.py` *(couverts par `TASK-UX-29` en Vague 2)*.

## Ancres exactes
- `plugin/scripts/sync_tracking.py::run_sync (~L90-L166)`, `_maybe_close_gravity_metrics (~L192-L215)` & `main (~L229-L250)` — *ajouter `close_metrics: bool = False` et flag CLI `--close-metrics`*
- `plugin/scripts/validate.py::validate_plugin (~L232-L236)` & `main (~L237-L242)` — *supporter `--workspace <DIR>`*
- `plugin/core/waves.py::main` — *cible directe du nouveau shim `plugin/scripts/waves.py`*
- `plugin/scripts/init_workspace.py::add_projects_to_workspace (~L231-L300)` & `main (~L339-L370)` — *contrôle d'existence chemin + suggestion frère `../<arg>` + `--allow-missing`*
- `plugin/hooks/pre_invocation_architect.py::main (~L16-L45)` — *rappel d'état réel `active_specs`/`active_tasks`/`dirty_repos` en passthrough sur instruction libre*
- `plugin/skills/gravity-architect/SKILL.md (~L8-L25)` — *documenter `<PLUGIN_DIR>/core/waves.py`, Cycle Atelier vs Session continue, et autonomie mandatée sur `dev` (sans pause intermédiaire, arrêt sur `Porte 6`)*
- `tests/test_cli_and_hooks.py` — *couverture unitaire des 5 comportements*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `"python3"`, `_shared/` intact (`DEC-ARCH-01`).
- Ne pas exécuter `git commit`/`git push` depuis le worktree.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `sync_tracking.py --ack-editorial` ne déclenche plus `_maybe_close_gravity_metrics()` sans `--close-metrics`.
- [ ] `validate.py --workspace . --strict` et `scripts/waves.py --help` fonctionnent avec RC=0.
- [ ] `init_workspace.py --add Foo` échoue *fail-closed* si `Foo` n'existe pas dans CWD et propose `../Foo` si présent (`--allow-missing` accepté).
- [ ] `pre_invocation_architect.py` injecte le rappel `specs/tasks` en passthrough non bloquant sur `/gravity-architect "ajouter..."` tout en conservant le statut RO sur appel nu.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des validations et confirmation de l'entrée `CHANGELOG.md`.
