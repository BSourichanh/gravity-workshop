# Harmonisation CLI install.py (11/11)

- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev` *(après `a5b579d`)*
- **Specs sources :** `specs/archive/2026-11-23-consolidation-cli-lifecycle.md`, `specs/archive/2026-11-23-dette-technique-srp-dry.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-24` — `done`

---

## Contexte & Objectif
`../gravity/scripts/audit_ecosystem.py` exige un contrat CLI uniforme de **11 drapeaux** dans `install.py` sur les 5 dépôts Gravity. `gravity-architect/install.py` est actuellement à `9/11` (`--strict` et `--no-fix-python` manquants).

## Décisions figées (`install.py`, `tests/test_init_and_install.py`, `CHANGELOG.md`)
- **`install.py` :**
  - Ajouter `--strict` (`action="store_true"`) dans `build_parser()` : force la validation stricte (prévaut sur `--skip-validate` si combinés, i.e. `effective_skip_validate = bool(args.skip_validate and not args.strict)`), exécute `run_plugin_validation(plugin_src)` en lecture seule dans `check_environment(..., strict=args.strict)` (retourne `1` si échec, affiche `Strict validation: PASSED (0 error, 0 warning)` sinon), et passe `--strict` à `agy plugin validate` dans `install_agy` si non déjà présent.
  - Ajouter `--no-fix-python` (`action="store_true"`) dans `build_parser()` : drapeau de parité CLI écosystème documenté comme no-op (`gravity-architect` n'expose aucun manifeste exécutable `hooks.json`/`mcp_config.json`/`sidecars` à réécrire sous Windows).
- **`tests/test_init_and_install.py` :** étendre les tests pour couvrir `--dry-run --strict --no-fix-python` et `--check --strict` (zéro écriture disque).
- **`CHANGELOG.md` :** ajouter une ligne concise sous `## [Unreleased]`.

## Périmètre & Exclus
- **Exclus :** NE PAS toucher à `plugin/` (`plugin.json` reste `"0.5.0"`, zéro terme privé), ni faire de `git commit` ou `git push` ; 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF strict.

## Critères d'acceptation & Vérifications obligatoires
- [x] `python plugin/scripts/validate.py --strict` → `0` erreur, `0` avertissement.
- [x] `agy plugin validate ./plugin --strict` → `Validation passed`.
- [x] `python -m unittest discover -s tests -p "test_*.py" -v` → tout vert (`>= 34` tests).
- [x] `python -B ../gravity/scripts/audit_ecosystem.py --repos gravity-architect` → **`PASS`**, `install 11/11`, `0` erreur, `0` avertissement.

## Transmission & Retour (`gravity-studio`)
- **Retour obligatoire via `reply_thread(..., close=True, dispatch=False)`** *(0 sous-dispatch en `depth=1`)* : fichiers modifiés + `git status --short`, résultats/comptages exacts des 4 commandes (dont sortie `audit_ecosystem.py --repos gravity-architect`) et entrée `CHANGELOG.md`.
## Clôture & Vérification
- **Fil Bridge :** `thr-20261123-6469f2`
- **Commit `dev` :** `b4d309e` *(poussé vers `origin/dev` après `a5b579d` : `CHANGELOG.md`, `install.py`, `tests/test_init_and_install.py`)*
- **Installation locale :** `ecosystem_install.py --update --modules gravity-architect` OK (`v0.5.0` in-place, registre `5/5 valid`)
- **Vérification atelier :**
  - `python -B plugin/scripts/validate.py --strict` : PASS (`0` erreur, `0` avertissement)
  - `agy plugin validate ./plugin --strict` : PASS
  - `python -B -m unittest discover -s tests -p "test_init_and_install.py" -v` : `11/11` OK (`35/35` suite complète rapportés par l'agent)
  - `audit_ecosystem.py --repos gravity-architect` : `PASS` (`install 11/11`, `0` erreur, `0` avertissement — rapporté `thr-20261123-6469f2`, vérification globale 5 dépôts à suivre)
  - Encodage UTF-8 sans BOM + LF strict : OK (`3/3` fichiers)
