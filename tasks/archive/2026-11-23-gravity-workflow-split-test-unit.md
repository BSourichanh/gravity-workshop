# Éclatement SRP test_unit.py

- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-dette-technique-srp-dry.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
Avant de découper `plugin/hooks/safety_policy.py` (`5 384 L`), nous devons scinder le fichier monolithique `plugin/scripts/test_unit.py` (`2 371 L`) en modules de tests thématiques dans `tests/test_*.py`, tout en gardant un fin lanceur rétrocompatible `plugin/scripts/test_unit.py` (`<= 50 L`) afin de disposer d'un oracle rapide et lisible à iso-couverture exacte (`0` test perdu).

## Décisions figées
- **Iso-couverture stricte (0 test perdu ou ignoré) :** chaque classe et méthode de test présente aujourd'hui dans `plugin/scripts/test_unit.py` doit être migrée et exécutée dans `tests/`.
- **Découpage cible par domaine dans `tests/`** *(sans modifier les 3 fichiers existants `test_install.py`, `test_metrics_signals.py`, `test_uninstall.py`)* :
  - `tests/test_safety_paths.py`
  - `tests/test_safety_shell.py`
  - `tests/test_safety_python_ast.py`
  - `tests/test_safety_inline_scripts.py`
  - `tests/test_profile_engine.py`
  - `tests/test_caveman.py`
  - `tests/test_hooks_runtime.py`
  - `tests/test_validators.py`
  - `tests/test_sidecar_widget.py`
  - *(Helper commun léger `tests/_unit_helpers.py` si nécessaire pour éviter la duplication de `sys.path`/fixtures.)*
- **Lanceur rétrocompatible `plugin/scripts/test_unit.py` (`<= 50 L`) :** exécute la découverte `unittest` sur les nouveaux `tests/test_*.py` unitaires (en excluant les longs tests E2E `test_install.py` / `test_uninstall.py` ou via un pattern/loader ciblé afin que `python plugin/scripts/test_unit.py` conserve un rôle rapide identique à avant, tandis que `unittest discover -s tests -p "test_*.py" -v` exécute l'ensemble `unit + metrics + install/uninstall`).
- **Attention D4 / Garde-fous :** `plugin/scripts/validators/plugin_validator.py` vérifie `ALLOWED_LOCAL_MODULES` / `local_mods` dans `plugin/` : `plugin/scripts/test_unit.py` minimal ne doit importer que stdlib (`unittest`, `sys`, `pathlib`). Ne modifier aucune règle de sécurité ni `.agents/rules/01-safety-boundaries.md`.

## Périmètre
- **Inclus :**
  - Création des fichiers `tests/test_*.py` couvrant 100 % des tests de l'ancien `plugin/scripts/test_unit.py`.
  - Remplacement de `plugin/scripts/test_unit.py` par un lanceur mince `<= 50 L` 100 % stdlib.
  - Mise à jour `CHANGELOG.md` (`## [Unreleased]`) et `docs/validation-and-development.md` (si nécessaire).
- **Exclu :**
  - **NE PAS modifier `plugin/hooks/safety_policy.py`** *(ce refacto viendra dans le lot suivant une fois cet oracle en place)*.
  - NE PAS modifier `plugin/plugin.json` (`0.3.0`), `templates/`, `.agents/rules/`, ni `test_install.py`/`test_uninstall.py`/`test_metrics_signals.py`.
  - NE PAS faire de `git commit` ni `git push`.

## Invariants à respecter
- Branche `dev` propre sans commit/push ; 100 % stdlib Python 3.10+ ; UTF-8 sans BOM ; LF strict ; zéro `Module XX` ; zéro écriture hors `TemporaryDirectory` durant les tests.

## Critères d'acceptation & Vérifications obligatoires
- [x] Somme des tests unitaires migrés exacte (`35` cas de `test_unit.py`, `>= 71` cas au total sur `unittest discover -s tests`).
- [x] Commandes passées avec 0 erreur depuis `../gravity-workflow` :
  ```powershell
  python plugin/scripts/validate.py --strict
  python plugin/scripts/validate.py --workspace workspace-template --strict
  agy plugin validate ./plugin --strict
  python plugin/scripts/test_unit.py
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Clôture & Vérification
- **Fil Bridge :** `thr-20261123-0b44e0` (`done`, vérifié indépendamment par l'atelier).
- **Commit `dev` :** `96536bf` poussé sur `origin/dev` (`refactor(tests): split test_unit.py into domain modules under tests/`).
- **Vérifications :** `validate.py --strict` PASS, `validate.py --workspace workspace-template --strict` PASS, `agy plugin validate --strict` PASS, `test_unit.py` (`43/43` OK, `32 L`), `unittest discover` (`74/74` OK), 14/14 fichiers UTF-8 sans BOM / LF strict.
- **Installation locale :** `ecosystem_install.py --update --modules gravity,gravity-workflow` OK (`core/modules.json` `5/5 valid`).
