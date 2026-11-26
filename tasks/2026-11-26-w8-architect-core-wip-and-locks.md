# Task — `gravity-architect` : Portage WIP `ed9e78e` (`CHANGELOG.md`, retrait `archives/`), `wave_name` & verrous `_shared`

- **Task ID :** `TASK-ARCH-03a`
- **Spec ID :** `SPEC-ARCH-01`
- **Spec source :** `specs/2026-11-26-spec-arch-01-architect-refonte-and-spi.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `8`
- **Nom de vague :** `M4 Architect — Core WIP & Shared I/O`
- **Dépôt cible :** `gravity-architect` (../gravity-architect)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w7-architect-install-validate-and-hook`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Porter sélectivement les améliorations de `archive/pre-refonte-wip` (`ed9e78e` : liens directs `CHANGELOG.md` dans `git_collector.py` & `renderers.py`, retrait `archives/` dans `init_workspace.py`, `sync_tracking.py` et suppression `plugin/templates/archives-readme.md`) ; ajouter le champ optionnel `wave_name` dans `core/waves.py` (`wave_plan_v1`) ; et migrer `init_workspace.py` et `sync_tracking.py` sur `_shared.atomic_io` et `_shared.file_lock`.

## Décisions figées
- Décision 1 : Ne pas merger `ed9e78e` aveuglément ; inspecter `git show archive/pre-refonte-wip:...` et porter uniquement les changements validés.
- Décision 2 : Nettoyer toute référence résiduelle `gravity-studio` dans `tests/test_sync_tracking.py` et `templates/`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/core/waves.py` *(code, 1/5)*
  - `plugin/core/git_collector.py` *(code, 2/5)*
  - `plugin/core/renderers.py` *(code, 3/5)*
  - `plugin/scripts/init_workspace.py` *(code, 4/5)*
  - `plugin/scripts/sync_tracking.py` *(code, 5/5)*
  - `plugin/templates/archives-readme.md` *(suppression doc, non-code)*, `tests/test_sync_tracking.py`, `tests/test_waves.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `dashboard_provider.py` et `config/module.json` (`TASK-ARCH-03b`).

## Ancres exactes
- `plugin/core/waves.py::export_wave (~L256-L329)` — *(porté/durci en W6 / TASK-ARCH-01) émettre `wave_name` dans `wave_plan_v1` et valider sa propagation depuis `io_utils.py`*
- `plugin/core/git_collector.py::extract_latest_changelog_section (~L106-L448)` — *porter liens directs `CHANGELOG.md` depuis `archive/pre-refonte-wip` (`ed9e78e`)*
- `plugin/core/renderers.py::_build_project_card_meta_body (~L442-L572)` — *porter rendu lien direct `CHANGELOG.md` depuis `ed9e78e` (`~L472`)*
- `plugin/scripts/init_workspace.py::init_workspace (~L1-L359)` — *retirer création `archives/` (`ed9e78e`) et adopter `_shared.atomic_io`/`_shared.file_lock` sur `ateliers.json`*
- `plugin/scripts/sync_tracking.py::main (~L1-L239)` — *aligner retrait `archives/` (`ed9e78e`) et adopter `_shared.atomic_io`/`_shared.file_lock`*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 650` L par module, posture RO stricte sur dépôts suivis.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `wave_plan_v1` inclut `wave_name` ; `init_workspace` & `sync_tracking` utilisent `_shared.atomic_io` / `_shared.file_lock` ; `archives-readme.md` retiré.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir résumé portage WIP `ed9e78e`, résultats `unittest` et confirmation `CHANGELOG.md`.
