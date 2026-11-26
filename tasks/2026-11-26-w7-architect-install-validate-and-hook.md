# Task — `gravity-architect` : `install.py` & `validate.py` minces sur `_shared`, `pre_invocation_architect` & docs EN

- **Task ID :** `TASK-ARCH-02`
- **Spec ID :** `SPEC-ARCH-01`
- **Spec source :** `specs/2026-11-26-spec-arch-01-architect-refonte-and-spi.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `7`
- **Nom de vague :** `M4 Architect — Installer, Validator & Hook`
- **Dépôt cible :** `gravity-architect` (../gravity-architect)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w6-architect-anti-drift-waves-guardrails, 2026-11-26-w5-gravity-shared-signal-bus-and-spi`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Remplacer `gravity-architect/install.py` (`562` L `[main]` / `726` L `[dev]`) par un lanceur mince (`~70` L) sur `_shared.installer_core` (rétablissant la parité `_is_symlink_or_junction` et `_is_lock_oserror` Windows), slimmer `plugin/scripts/validate.py` (`524` L `[main]` / `876` L `[dev]` -> `< 300` L) sur `_shared.validator_core`, porter `hooks/pre_invocation_architect.py` et `hooks.json` depuis `dev` sur `_shared.hook_runtime`, aligner `plugin.json`, `SKILL.md <= 160` car. et documentation publique 100 % EN.

## Décisions figées
- Décision 1 : Conserver les 11 flags CLI (`C11`) dans `install.py` via `_shared.installer_core`.
- Décision 2 : `plugin/hooks.json` garde `"python3"` en source (`C12`) ; `SKILL.md` description `<= 160` car. et docs publiques (`README.md`, `plugin/README.md`, `plugin/skills/gravity-architect/references/workflows-and-hygiene.md`) en EN.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `install.py` *(code, 1/5)*
  - `plugin/scripts/validate.py` *(code, 2/5)*
  - `plugin/hooks/pre_invocation_architect.py` *(code, 3/5)*
  - `plugin/hooks.json` *(code/config JSON, 4/5)*
  - `plugin/plugin.json` *(code/config JSON, 5/5)*
  - `plugin/skills/gravity-architect/SKILL.md`, `plugin/skills/gravity-architect/references/workflows-and-hygiene.md`, `README.md`, `plugin/README.md`, `tests/test_init_and_install.py` *(docs & tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** portage WIP `git_collector`/`renderers` et `dashboard_provider.py` (`TASK-ARCH-03a/b`).

## Ancres exactes
- `install.py::main (~L1-L562)` — *déléguer à `_shared.installer_core` (`~70` L) avec parité Windows `_is_symlink_or_junction` / `_is_lock_oserror`*
- `plugin/scripts/validate.py::validate_plugin (~L1-L524)` — *déléguer à `_shared.validator_core` et ne conserver que les contrôles templates/hooks Architect (`< 300` L)*
- `plugin/hooks/pre_invocation_architect.py::main (~L1-L110)` — *new file sur `refonte/socle` : portage `[dev] ~L24-L128` branché sur `_shared.hook_runtime` (0-token)*
- `plugin/hooks.json::hooks (~L1-L25)` — *new file sur `refonte/socle` : portage `[dev]` avec `"python3"`*
- `plugin/plugin.json::suggestedPrompts (~L1-L25)` — *valider 9 champs (`description <= 160` car., 3 `suggestedPrompts <= 100` car.)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `install.py ~70` L, `validate.py < 300` L, posture RO stricte.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `validate.py --strict` et `agy plugin validate ./plugin --strict` verts ; `pre_invocation_architect.py` émet `terminate` 0-token sur `/gravity-architect` nu.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest tests/test_init_and_install.py tests/test_hooks_and_status.py
  python3 plugin/scripts/validate.py --strict
  ```

## Retour attendu pour l'atelier
Fournir tailles `install.py`/`validate.py`, résultats tests + `validate --strict` et confirmation `CHANGELOG.md`.
