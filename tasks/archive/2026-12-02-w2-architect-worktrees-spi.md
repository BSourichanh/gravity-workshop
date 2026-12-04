# Task — `gravity-architect` : Collecte RO & SPI des worktrees secondaires actifs

- **Task ID :** `TASK-UX-29`
- **Spec ID :** `SPEC-UX-10`
- **Spec source :** `specs/2026-12-02-gravity-field-reliability.md`
- **Acceptance Criteria Covered :** `AC-5`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `2`
- **Nom de vague :** `Backends Dual Mode, .md RO & Worktrees`
- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-02-w1-architect-cli-sync-and-hook`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Rendre visibles dans l'atelier et le Dashboard (`Projets`) les worktrees Git secondaires actifs des dépôts suivis, via une collecte strictement en lecture seule dans `gravity-architect`, afin que l'utilisateur retrouve instantanément où vivent les branches en cours.

## Décisions figées
- Utiliser `git -C <repo> worktree list --porcelain` avec timeout court (`<= 2 s`), borné à `<= 12` worktrees secondaires par dépôt (en excluant le checkout principal), en capturant `path`, `branch`, `head`, `dirty` (`git status --porcelain` borné ou `None` si timeout).
- Exposer la liste `worktrees` dans chaque projet retourné par `dashboard_provider.build_architect_payload()` en respectant `MAX_PAYLOAD_BYTES` via `_enforce_payload_budget()`.
- Lecture seule stricte (`0` création/suppression de worktree).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/core/git_collector.py` *(code)*
  - `plugin/scripts/dashboard_provider.py` *(code)*
  - `tests/test_worktrees_spi.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/scripts/{sync_tracking,validate,init_workspace}.py`, `../gravity/plugin/mcp/ui/views_js.py` *(couvert par `TASK-UX-32`)*.

## Ancres exactes
- `plugin/core/git_collector.py::collect_project_snapshot (~L448-L526)` — *ajout helper RO `collect_project_worktrees(repo_dir)` borné et timeout-safe*
- `plugin/scripts/dashboard_provider.py::_build_cycle_phases (~L442)` & `build_architect_payload (~L520-L590)` — *attacher `worktrees` par projet dans la payload SPI-1*
- `tests/test_worktrees_spi.py` — *couverture unitaire (repo sans worktree, avec worktree secondaire propre/dirty, timeout/erreur tolérés)*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `"python3"`, fichiers `< 800 L`, RO stricte.
- Ne pas exécuter `git commit`/`git push` depuis le worktree.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `collect_project_worktrees()` liste les worktrees secondaires actifs (branche, chemin, état propre/WIP) sans toucher aux dépôts ni inclure le checkout principal.
- [ ] `dashboard_provider.build_architect_payload()` expose `worktrees` dans chaque entrée projet en respectant `MAX_PAYLOAD_BYTES`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des validations et confirmation de l'entrée `CHANGELOG.md`.
