# Task — `gravity` : Moteur de validation unifié `validator_core.py` (incl. Snap non caché & `--json`)

- **Task ID :** `TASK-SHARED-04`
- **Spec ID :** `SPEC-SHARED-02`
- **Spec source :** `specs/2026-11-26-spec-shared-02-installer-validator-sync.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `4`
- **Nom de vague :** `M3 Socle Partagé — Validator Core`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `2026-11-26-w1-gravity-shared-primitives`
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Créer `shared/gravity_shared/validator_core.py` unifiant les contrôles `validate.py` des 4 dépôts (`plugin.json` 9 champs `C3`, `module.json` `C2`, `SKILL.md <= 160` car., `--fix-python-cmd` `C12`, BOM/LF/chemins personnels, analyse AST stdlib Python 3.10+, dry-run hooks & MCP), tout en intégrant les actions de suivi M1 : autoriser `"_shared"` et `"dashboard_provider"` dans `ALLOWED_LOCAL_MODULES`, supporter `--json`, et isoler `/snap/bin/agy plugin validate ./plugin --strict` dans un répertoire temporaire non caché sous `$HOME` (`EC-6`).

## Décisions figées
- Décision 1 : `ALLOWED_LOCAL_MODULES` par défaut inclut `"_shared"` et `"dashboard_provider"` (`sub_orch_m1/handoff.md:58`).
- Décision 2 : Support `--json` aligné avec `--strict`, `--fix-python-cmd`, `--plugin-root`.
- Décision 3 : Copie temporaire non cachée sous `$HOME` (jamais `/tmp`) pour `/snap/bin/agy plugin validate`, avec suppression garantie en bloc `finally` (`EC-6`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `shared/gravity_shared/validator_core.py` *(code, 1/5)*
  - `tests/test_shared_validator.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** formalisation des champs `SPI-1..3` dans `validate_module_contract` (`TASK-SHARED-05`).

## Ancres exactes
- `shared/gravity_shared/validator_core.py::validate_plugin_tree (~L1-L620)` — *new file : `Report`, `check_stdlib_only`, `validate_plugin_manifest`, `validate_module_contract`, `fix_python_cmd`, `run_agy_plugin_validate` (réf. `gravity/plugin/scripts/validate.py ~L79-L896` & `gravity-workflow/plugin/scripts/validators/base.py ~L88-L737`)*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 650` L, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] AST stdlib vérifié via `sys.stdlib_module_names` + compatibilité Python 3.10, autorisant `_shared` et `dashboard_provider`.
- [ ] Essai réel ou simulé `agy plugin validate` sous chemin non caché `$HOME` avec nettoyage `finally` réussi.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -I -m unittest tests/test_shared_validator.py
  ```

## Retour attendu pour l'atelier
Fournir `validator_core.py`, résultat `test_shared_validator.py` (incluant test `_shared` + Snap non caché + `--json`) et confirmation `CHANGELOG.md`.
