# Task — `gravity-workflow` : `GRAVITY_WORKTREE_BASE`, repli Linux Snap et hygiène `/swarm`

- **Vague :** `1`
- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-audit-05-remediation.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Sur Linux avec Antigravity installé via Snap (`/snap/bin/agy`), le confinement bloque la lecture du dossier caché `~/.gemini/gravity/workflow/worktrees/`, empêchant `agy plugin validate ./plugin --strict` dans les worktrees isolés (`AUD-05-03`). De plus, les notes d'exécution `/swarm` doivent rappeler `grep -rn` (au lieu de `rg`), une consigne Caveman 1 ligne en brief et la validation AST de `wave_runner.py` via `PyCF_ALLOW_TOP_LEVEL_AWAIT` (`AUD-05-05`, `AUD-05-06`).

## Décisions figées
- Décision 1 : Dans `resolve_worktree_base(worktree_base=None)`, appliquer la précédence : (1) argument `worktree_base`, (2) env `GRAVITY_WORKTREE_BASE`, (3) `resolve_workflow_home() / "worktrees"` / `GRAVITY_WORKFLOW_HOME` / `GRAVITY_HOME` / `~/.gemini/gravity/workflow/worktrees`.
- Décision 2 : Activer un repli automatique vers `(Path.home() / "gravity-worktrees").resolve()` **uniquement si** `sys.platform.startswith("linux")` ET `_is_snap_agy()` (`shutil.which("agy")` sous `/snap/` ou `os.path.realpath(...)` se terminant par `/snap`, idem `antigravity`) ET le chemin résolu à l'étape (3) se trouve dans un sous-répertoire caché sous `Path.home()` (ex. `~/.gemini/...`). Ainsi, les tests passant `GRAVITY_HOME=<tmp>/gravity_home` non caché conservent le comportement exact attendu.
- Décision 3 : Ajouter `"gravity-worktrees"` dans le jeu de noms protégés de `_is_protected_cleanup_target`.
- Décision 4 : Enrichir `BUILDER_HYGIENE_DIRECTIVE` et `references/05-workflows-and-routing.md` (`GRAVITY_WORKTREE_BASE`, repli Snap, `grep -rn` Linux, Caveman 1 ligne `/swarm`, test AST `PyCF_ALLOW_TOP_LEVEL_AWAIT`), sans modifier `SKILL.md` (`5 710 / 6 000 o`) ou en restant strictement `<= 6 000 o`.
- Décision 5 : Mettre à jour l'entrée `[Unreleased]` du changelog du dépôt en worktree (non-code).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus (`1` fichier code + docs + tests + changelog du dépôt) :**
  - `plugin/workflows/patch_apply.py`
  - `plugin/skills/gravity-workflow/references/05-workflows-and-routing.md`
  - `tests/test_wave_runner.py`
- **Exclu :** `plugin/skills/gravity-workflow/SKILL.md` (budget `5 710 / 6 000 o`), `plugin/workflows/wave_runner.py`, `plugin/hooks/`.

## Ancres exactes
- `plugin/workflows/patch_apply.py::BUILDER_HYGIENE_DIRECTIVE (~L29-L37)` — *ajouter rappel `grep -rn` POSIX/Linux*
- `plugin/workflows/patch_apply.py::resolve_worktree_base (~L139-L154)` — *ajouter priorité `GRAVITY_WORKTREE_BASE` + helper `_is_snap_agy()` / `_is_hidden_under_home()` pour repli `~/gravity-worktrees`*
- `plugin/workflows/patch_apply.py::_is_protected_cleanup_target (~L157-L180)` — *ajouter `"gravity-worktrees"` aux noms protégés*
- `plugin/skills/gravity-workflow/references/05-workflows-and-routing.md (~L50-L65)` — *documenter `GRAVITY_WORKTREE_BASE`, repli Snap Linux, Caveman 1 ligne en brief `/swarm`, `grep -rn` et test AST `PyCF_ALLOW_TOP_LEVEL_AWAIT`*
- `tests/test_wave_runner.py::test_create_repo_worktree_detached_and_protected_cleanup (~L73-L129)` — *préserver le cas `GRAVITY_HOME` non caché et ajouter tests `GRAVITY_WORKTREE_BASE`, repli Snap Linux sur dotdir caché et protection `gravity-worktrees`*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3, `SKILL.md <= 6 000 o`, `AGENTS.md <= 2 500 o`, UTF-8 LF sans BOM.
- `test_create_repo_worktree_detached_and_protected_cleanup` doit rester vert même sur hôte Linux Snap.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `GRAVITY_WORKTREE_BASE` surcharge toute autre base par défaut (hors arg explicite).
- [ ] Sous Linux Snap simulé (`_is_snap_agy` mocké), `~/.gemini/gravity/workflow/worktrees` bascule vers `~/gravity-worktrees`, tandis qu'un `GRAVITY_HOME` non caché reste inchangé.
- [ ] `_is_protected_cleanup_target` protège `~/gravity-worktrees`.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  python3 plugin/scripts/validate.py --workspace workspace-template --strict
  python3 plugin/scripts/test_unit.py
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir les fichiers modifiés, le résumé des tests ajoutés/passés, le résultat exact des vérifications et la confirmation de l'entrée `CHANGELOG.md`.
