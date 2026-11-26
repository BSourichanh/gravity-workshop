# Task — `gravity-workflow` : Inclusion untracked `_read_worktree_patch` & garde worktree (`ACT-05-02`)

- **Vague :** `1`
- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-audit-05-p0-hardening-v1.md`
- **Date / Statut :** `2026-11-25` — `done` (`cab1056`)

---

## Contexte & Objectif
Corriger l'anomalie P0 `AUD-05-02` qui a provoqué la perte de 2 nouveaux fichiers non suivis (`swarm_wave.py` et `tests/test_swarm_wave.py`) lors de `w4-workflow` (`3cf1e7e0`, commit incomplet `880970f`). `_read_worktree_patch()` lançait `git diff` sans `git add -N`, tandis que `apply_verified_patch(..., cleanup_worktree=True)` détruisait le worktree sans vérifier que tous les fichiers modifiés/non suivis du worktree figuraient dans le patch appliqué.

## Décisions figées
- Décision A1 : livrer uniquement `ACT-05-02` dans `patch_apply.py` et `swarm_wave.py` (sans modifier `hooks/`, `wave_runner.py`, `review_pipeline.py`, `profile_engine.py` ni `docs/`, différés en Lots B–E).
- Ne jamais inclure `.gravity_verified.patch` ni les répertoires dans `EXCLUDED_TREE_DIRS` (`.git`, `__pycache__`, etc.) lors de l'enregistrement `git add -N`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus (`2` fichiers code + `2` tests + `1` doc) :** `plugin/workflows/patch_apply.py`, `plugin/workflows/swarm_wave.py`, `tests/test_validators.py`, `tests/test_swarm_wave.py`, `CHANGELOG.md`.
- **Exclu :** `plugin/hooks/`, `plugin/workflows/wave_runner.py`, `plugin/workflows/review_pipeline.py`, `plugin/observability/`, `docs/`, aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `plugin/workflows/patch_apply.py::_read_worktree_patch (~L450-L496)` — avant `git -C raw_ws diff`, ajouter un helper interne `_stage_untracked_intent(raw_ws)` qui interroge `git -C raw_ws ls-files --others --exclude-standard -z`, exclut `.gravity_verified.patch` et tout chemin traversant `EXCLUDED_TREE_DIRS`, et exécute `git -C raw_ws add -N -- <files>` (par lots sûrs) afin que tout nouveau fichier apparaisse dans le diff unifié.
- `plugin/workflows/patch_apply.py::apply_verified_patch (~L375-L447)` — avant `cleanup_worktree_best_effort(...)`, si `worktree_path` est un worktree Git valide, vérifier via `git -C <wt> status --porcelain -z` (hors `.gravity_verified.patch` et `EXCLUDED_TREE_DIRS`) si des fichiers modifiés/non suivis du worktree sont absents de `extract_changed_files_from_diff(patch_text)` ; si oui, émettre un `[WARN]` explicite listant les fichiers non couverts et **conserver le worktree** (ne pas appeler `cleanup_worktree_best_effort`).
- `plugin/workflows/swarm_wave.py::extract_wave_diffs (~L260-L304)` — supprimer le `git add -N .` aveugle (déléguer l'intention d'ajout filtrée à `_read_worktree_patch`), vérifier fail-closed que `changed_files` n'est pas vide quand le worktree contient des changements réels, et renforcer `reviewer_briefs[tid]` pour exiger explicitement la revue du fichier `.patch` extrait (pas seulement de l'arbre du worktree).
- `tests/test_validators.py` & `tests/test_swarm_wave.py` — couvrir :
  1. `_read_worktree_patch()` sur un worktree contenant un fichier suivi modifié, un nouveau fichier non suivi et `.gravity_verified.patch` → le nouveau fichier est présent dans le diff retourné, `.gravity_verified.patch` est exclu.
  2. `apply_verified_patch(..., cleanup_worktree=True)` → préserve le worktree avec `[WARN]` si un fichier modifié/untracked du worktree manque au `.patch`, et supprime normalement le worktree lorsque tous les fichiers sont couverts.
  3. `extract_wave_diffs()` inclut les nouveaux fichiers sans embarquer `.gravity_verified.patch`, et le brief reviewer mentionne explicitement l'audit du `.patch`.
- `CHANGELOG.md (~L1-L25)` — ajouter une entrée sous `## [Unreleased]` (`### Fixed`).

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3 ; UTF-8 sans BOM, LF `\n`.
- Respecter strictement la limite de taille/qualité validée par `plugin/scripts/validate.py --strict`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Tout nouveau fichier non suivi dans un worktree est capturé par `_read_worktree_patch()` sans embarquer `.gravity_verified.patch`.
- [ ] `apply_verified_patch()` ne supprime jamais un worktree contenant des fichiers absents du patch appliqué.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  python plugin/scripts/validate.py --workspace workspace-template --strict
  agy plugin validate ./plugin --strict
  python plugin/scripts/test_unit.py
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`), sortie exacte des 5 commandes de validation/tests et entrée `CHANGELOG.md` proposée.
