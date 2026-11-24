# Harmonisation CLI install.py --no-fix-python

- **Dépôt cible :** `gravity-bridge` (`../gravity-bridge`)
- **Branche attendue :** `dev` *(après `43a5c2d`)*
- **Specs sources :** `specs/archive/2026-11-23-consolidation-cli-lifecycle.md`, `specs/archive/2026-11-23-dette-technique-srp-dry.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-24` — `done`

---

## Contexte & Objectif
`../gravity/scripts/audit_ecosystem.py` exige un contrat CLI uniforme de **11 drapeaux** dans `install.py` sur les 5 dépôts Gravity. `gravity-bridge/install.py` est actuellement à `10/11` (seul `--no-fix-python` manque).

## Décisions figées (`install.py`, `tests/test_install.py`, `CHANGELOG.md`)
- **`install.py` :**
  - Ajouter `--no-fix-python` (`action="store_true"`) dans `build_parser()` et propager `no_fix_python: bool = False` vers `install_plugin(...)`.
  - Conditionner l'appel `validate_mod.fix_python_cmd(staged)` (actuellement L402) par `if not no_fix_python:` ainsi que la ligne `[DRY-RUN]` correspondante (L391).
- **`tests/test_install.py` :** étendre les tests pour vérifier que `--no-fix-python` ignore bien `fix_python_cmd` (en laissant `"command": "python3"` intact dans la copie installée / via mock, sans modifier le dépôt source).
- **`CHANGELOG.md` :** ajouter une ligne concise sous `## [Unreleased]`.

## Périmètre & Exclus
- **Exclus :** NE PAS toucher à `plugin/` (`plugin.json` reste `"0.3.0"`, ne pas refactorer `store.py`), ni faire de `git commit` ou `git push` ; 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF strict.

## Critères d'acceptation & Vérifications obligatoires
- [x] `python plugin/scripts/validate.py --strict` → `0` erreur, `0` avertissement.
- [x] `agy plugin validate ./plugin --strict` → `Validation passed`.
- [x] `python -m unittest discover -s tests -p "test_*.py" -v` → tout vert (`>= 67` tests).
- [x] `python -B ../gravity/scripts/audit_ecosystem.py --repos gravity-bridge` → `install 11/11`, `0` erreur sur `install.py`.

## Transmission & Retour (`gravity-studio`)
- **Retour obligatoire via `reply_thread(..., close=True, dispatch=False)`** *(0 sous-dispatch en `depth=1`)* : fichiers modifiés + `git status --short`, résultats/comptages exacts des 4 commandes (dont sortie `audit_ecosystem.py --repos gravity-bridge`) et entrée `CHANGELOG.md`.
## Clôture & Vérification
- **Fil Bridge :** `thr-20261123-e7fbdc`
- **Commit `dev` :** `14558f5` *(poussé vers `origin/dev` après `43a5c2d` : `CHANGELOG.md`, `install.py`, `tests/test_install.py`)*
- **Installation locale :** `ecosystem_install.py --update --modules gravity-bridge` OK (registre `5/5 valid`)
- **Vérification atelier :**
  - `python -B plugin/scripts/validate.py --strict` : PASS (`0` erreur, `0` avertissement)
  - `agy plugin validate ./plugin --strict` : PASS
  - `python -B -m unittest discover -s tests -p "test_install.py" -v` : `13/13` OK (`68/68` suite complète rapportés par l'agent)
  - `audit_ecosystem.py --repos gravity-bridge` : `install 11/11`, `0` erreur sur `install.py` (rapporté `thr-20261123-e7fbdc`, vérification globale 5 dépôts à suivre)
  - Encodage UTF-8 sans BOM + LF strict : OK (`3/3` fichiers)
