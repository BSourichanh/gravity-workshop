# Task — `gravity-workflow` : `worktree_ops.py`, `patch_apply`, `swarm_wave`, `wave_runner` & `review_pipeline`

- **Task ID :** `TASK-WF-03`
- **Spec ID :** `SPEC-WF-01`
- **Spec source :** `specs/2026-11-26-spec-wf-01-workflow-monoliths-and-hooks.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `done` *(commit `refonte/socle` : `5f52683`)*
- **Vague :** `9`
- **Nom de vague :** `M5 Workflow — Worktrees, Swarm & Wave Runner`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w8-workflow-profile-evo-and-signals`
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Porter `workflows/{patch_apply,swarm_wave,wave_runner}.py` depuis `archive/pre-refonte-dev` (`cab1056`) sur `gravity-workflow/refonte/socle`, extraire `workflows/worktree_ops.py` (`< 350` L) pour ramener `patch_apply.py` (`954` L `[dev]`) sous `< 550` L, unifier le repli Snap Linux (`~/gravity-worktrees`, `EC-6`) et le nettoyage protégé `try/finally` dans `worktree_ops.py` + `swarm_wave.py`, et mettre à jour `wave_runner.py` & `review_pipeline.py` avec la vraie progression `waves`/`tasks` (`"0/0"` au lieu de `"0/8"`).

## Décisions figées
- Décision 1 : `execution_engine="swarm"` par défaut ; `swarm_wave.py` émet des briefs `<= 700` car. avec directive Caveman 1 ligne et n'applique que sur `PASS` explicite (zéro `git commit`/`git push` automatique).
- Décision 2 : Protection stricte contre la suppression de la racine workspace, `.git` ou `.agents` dans `cleanup_worktree_best_effort`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/workflows/worktree_ops.py` *(code, 1/5)*
  - `plugin/workflows/patch_apply.py` *(code, 2/5)*
  - `plugin/workflows/swarm_wave.py` *(code, 3/5)*
  - `plugin/workflows/wave_runner.py` *(code, 4/5)*
  - `plugin/workflows/review_pipeline.py` *(code, 5/5)*
  - `tests/test_swarm_wave.py`, `tests/test_wave_runner.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `evals/run_suite.py` (`TASK-WF-04c`), `state_writer.py` (`TASK-WF-02`).

## Ancres exactes
- `plugin/workflows/worktree_ops.py::resolve_worktree_base (~L1-L340)` — *new file : extrait de `patch_apply.py` (`[dev] ~L140-L372` : `_is_snap_agy`, `resolve_worktree_base`, `_is_protected_cleanup_target`, `create_repo_worktree`, `cleanup_worktree_best_effort`)*
- `plugin/workflows/patch_apply.py::apply_verified_patch (~L1-L540)` — *new file sur `refonte/socle` : portage `[dev] ~L375-L954` sans la partie `worktree_ops` (< 550 L)*
- `plugin/workflows/swarm_wave.py::prepare_wave (~L1-L440)` — *new file sur `refonte/socle` : portage `[dev] ~L23-L439` branché sur `worktree_ops.py` & Snap `EC-6`*
- `plugin/workflows/wave_runner.py::resolve_wave_tasks (~L1-L620)` — *new file sur `refonte/socle` : portage `[dev] ~L35-L620` avec vraie progression `"0/0"`*
- `plugin/workflows/review_pipeline.py::_safe_update_live (~L152-L630)` — *aligner avec `worktree_ops.py` et vraie progression `"0/0"` (`[dev] ~L1-L577`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 650` L par module, repli Snap `~/gravity-worktrees`.

## Critères d'acceptation & Vérifications obligatoires
- [x] Tous les modules `workflows/*.py` font `< 650` L chacun ; repli Snap `~/gravity-worktrees` vérifié.
- [x] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [x] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_swarm_wave.py tests/test_wave_runner.py
  ```

## Retour attendu pour l'atelier
Fournir tailles finales `workflows/*.py`, résultat `test_swarm_wave`/`test_wave_runner` et confirmation `CHANGELOG.md`.
