# Task — `gravity-workflow` : `wave_runner.py` générique `wave_plan_v1` & doc `quick`

- **Vague :** `1`
- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-module-responsibilities-dip.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Supprimer le couplage implicite de `wave_runner.py` au format Markdown FR et aux conventions de dossiers d'un atelier `gravity-architect`, tout en alignant la documentation du profil `quick` dans `gravity-workflow` sur son comportement réel dans le code (`Builder` + `Reviewer flash`, `0` remédiation).

## Décisions figées
- `wave_runner.py` consomme un manifeste `args["wave_plan"]` (`dict` ou chemin JSON de schéma `"wave_plan_v1"`) ou `args["tasks"]` (liste de `dict` structurés contenant un `repo_root` explicite et `plan_file`/`plan`).
- Suppression des regex FR d'Architect (`_TARGET_REPO_RE`, `_BRANCH_RE`, `_PROFILE_RE`) et de toute supposition `WS_ROOT.parent / ...` ; résolution du plugin via `PLUGIN_ROOT` / `args["plugin_root"]` / module courant sans hardcoder `WS_ROOT.parent / "gravity-workflow"`.
- Validation *fail-closed* : rejet immédiat si `schema_version != "wave_plan_v1"`, si une entrée est une chaîne brute sans `repo_root`, si `repo_root` est absent/invalide, ou si `status` appartient à `{"draft", "done", "archived", "cancelled"}`.
- Unification documentaire `quick` : `quick` = `Builder` + `Reviewer flash` (`0` remédiation, `Planner` sauté) ; `--no-verify` / `unsafe` seul saute `Reviewer`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** 1 fichier code (`plugin/workflows/wave_runner.py`), docs/skills (`plugin/skills/gravity-workflow/SKILL.md`, `plugin/skills/gravity-workflow/references/05-workflows-and-routing.md`, `plugin/skills/gravity-workflow/references/08-session-learning.md`) et tests (`tests/test_wave_runner.py`).
- **Exclu :** `plugin/evals/cases.json`, `plugin/observability/profile_engine.py`, `plugin/workflows/review_pipeline.py`, `plugin/hooks/`.

## Ancres exactes
- `plugin/workflows/wave_runner.py::parse_task_spec (~L17-22,L54-80,L104-193,L392-564)` — *supporter `args["wave_plan"]` (`wave_plan_v1` dict ou JSON) et `args["tasks"]` structurés (`repo_root` obligatoire), retirer `_TARGET_REPO_RE`/`_BRANCH_RE`/`_PROFILE_RE` et le repli `WS_ROOT.parent`, ajouter garde fail-closed sur `schema_version`, `repo_root` et `status`.*
- `plugin/skills/gravity-workflow/SKILL.md` — *aligner `quick` sur `Builder` + `Reviewer flash` (`0` remédiation, `--no-verify` pour sauter `Reviewer`) et documenter le contrat neutre `wave_plan_v1` (`~L26,L35`, budget `<= 6 000 o`).*
- `plugin/skills/gravity-workflow/references/05-workflows-and-routing.md` — *aligner le tableau `quick` (`~L14`) et le routage `wave_runner.py` (`~L50-62`) sur `wave_plan_v1` / `tasks` structurés.*
- `plugin/skills/gravity-workflow/references/08-session-learning.md` — *retirer la mention couplée `(hors atelier gravity-architect)` et référencer le contrat générique d'orchestration (`~L27,L42`).*
- `tests/test_wave_runner.py` — *migrer les fixtures de `test_wave_runner_fail_isolated_routing_apply_and_timeout` (`~L274-433`) vers `wave_plan_v1` (dict + fichier JSON) et `args["tasks"]` structurés, et tester les rejets fail-closed (`schema_version`, `repo_root` manquant, `str` brut, `status` bloqué).*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3, UTF-8 sans BOM et fins de ligne LF.
- Budget `plugin/skills/gravity-workflow/SKILL.md <= 6 000 o`.
- Conserver `review_pipeline.py` et `profile_engine.py::LEVEL_PRESETS` inchangés.
- Préserver `plugin/scripts/validate.py --strict` et `--workspace workspace-template --strict`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `wave_runner.py` exécute un `wave_plan_v1` (dict ou fichier JSON) et des dicts `tasks` structurés en conservant l'isolation worktree, `quick=flash` / `standard=pro` et `apply_on_pass`.
- [ ] Aucun regex FR Architect ni supposition `WS_ROOT.parent` dans `wave_runner.py`.
- [ ] Documentation `SKILL.md` et `05-workflows-and-routing.md` 100 % cohérente avec `LEVEL_PRESETS["quick"]`.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  python3 plugin/scripts/validate.py --workspace workspace-template --strict
  agy plugin validate ./plugin --strict
  python3 plugin/scripts/test_unit.py
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des cas testés, résultat exact des 5 vérifications et entrée `CHANGELOG.md` proposée.
