# Harmonisation CLI install.py --strict

- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev` *(après `2371ce9`)*
- **Specs sources :** `specs/archive/2026-11-23-consolidation-cli-lifecycle.md`, `specs/archive/2026-11-23-dette-technique-srp-dry.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-24` — `done`

---

## Contexte & Objectif
`../gravity/scripts/audit_ecosystem.py` exige un contrat CLI uniforme de **11 drapeaux** dans `install.py` sur les 5 dépôts Gravity. `gravity-metrics/install.py` est actuellement à `10/11` (seul `--strict` manque).

## Décisions figées (`install.py`, `tests/test_install.py`, `CHANGELOG.md`)
- **`install.py` :**
  - Ajouter `--strict` (`action="store_true"`) dans `build_parser()` : force la validation stricte (prévaut sur `--skip-validate` si combinés, i.e. `effective_skip_validate = bool(args.skip_validate and not args.strict)`).
  - Exécuter `run_plugin_validation(plugin_src)` en lecture seule dans `check_environment(..., strict=args.strict)` lorsque `--strict` est passé (retourne `1` en cas d'échec, affiche `Strict validation: PASSED (0 error, 0 warning)` sinon).
  - Passer `--strict` à `agy plugin validate` dans `install_agy` (si ce n'est pas déjà le cas).
- **`tests/test_install.py` :** étendre les tests pour couvrir `--dry-run --strict --skip-validate` et `--check --strict` (zéro écriture disque).
- **`CHANGELOG.md` :** ajouter une ligne concise sous `## [Unreleased]`.

## Périmètre & Exclus
- **Exclus :** NE PAS toucher à `plugin/` (`plugin.json` reste `"0.5.0"`, ne pas refactorer `collector.py`), ni faire de `git commit` ou `git push` ; 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF strict.

## Critères d'acceptation & Vérifications obligatoires
- [x] `python plugin/scripts/validate.py --strict` → `0` erreur, `0` avertissement.
- [x] `agy plugin validate ./plugin --strict` → `Validation passed`.
- [x] `python -m unittest discover -s tests -p "test_*.py" -v` → tout vert (`>= 67` tests).
- [x] `python -B ../gravity/scripts/audit_ecosystem.py --repos gravity-metrics` → `install 11/11`, `0` erreur sur `install.py`.

## Transmission & Retour (`gravity-studio`)
- **Retour obligatoire via `reply_thread(..., close=True, dispatch=False)`** *(0 sous-dispatch en `depth=1`)* : fichiers modifiés + `git status --short`, résultats/comptages exacts des 4 commandes (dont sortie `audit_ecosystem.py --repos gravity-metrics`) et entrée `CHANGELOG.md`.
## Clôture & Vérification
- **Fil Bridge :** `thr-20261123-dcf2b1`
- **Commit `dev` :** `e70bf7d` *(poussé vers `origin/dev` après `2371ce9` : `CHANGELOG.md`, `install.py`, `tests/test_install.py`)*
- **Installation locale :** `ecosystem_install.py --update --modules gravity-metrics` OK (`v0.5.0` in-place, registre `5/5 valid`)
- **Vérification atelier :**
  - `python -B plugin/scripts/validate.py --strict` : PASS (`0` erreur, `0` avertissement)
  - `agy plugin validate ./plugin --strict` : PASS
  - `python -B -m unittest discover -s tests -p "test_install.py" -v` : `7/7` OK (`68/68` suite complète rapportés par l'agent)
  - `python -B ../gravity/scripts/audit_ecosystem.py --repos gravity-metrics` : `install 11/11`, `0` erreur sur `install.py` (alerte monolithique préexistante hors lot sur `plugin/metrics/collector.py` `2 975 L`)
  - Encodage UTF-8 sans BOM + LF strict : OK (`3/3` fichiers)
