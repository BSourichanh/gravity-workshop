# Découpage SRP safety_policy.py

- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-dette-technique-srp-dry.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
Avec l'oracle modulaire `tests/test_safety_*.py` désormais en place (`96536bf`), ce lot découpe le monolithe critique `plugin/hooks/safety_policy.py` (`5 384 L` / `90` définitions) en **7 sous-modules SRP** sous `plugin/hooks/policy/`, en conservant `plugin/hooks/safety_policy.py` comme **façade mince 100 % rétrocompatible**.

## Décisions figées
- **RÈGLE ABSOLUE : 100 % ISO-COMPORTEMENT STRICT.** Aucune modification fonctionnelle de règle, regex, liste blanche/noire ou politique `allow/ask/deny` n'est autorisée dans ce lot !
- **7 sous-modules cibles (`plugin/hooks/policy/`, cible `<= 750 L` / fichier) :**
  1. `plugin/hooks/policy/__init__.py`
  2. `plugin/hooks/policy/constants.py` *(tables statiques, regex, secrets, destructeurs)*
  3. `plugin/hooks/policy/paths.py` *(normalisation chemins, protections plugin/harnais/secrets)*
  4. `plugin/hooks/policy/shell_parser.py` *(tokenisation PowerShell/POSIX, sous-expressions, redirections)*
  5. `plugin/hooks/policy/git_and_fs.py` *(règles Git `force-push`/`config -c` et `rm`/secrets)*
  6. `plugin/hooks/policy/python_ast.py` *(inspection AST Python découpée en helpers par famille d'appel)*
  7. `plugin/hooks/policy/inline_scripts.py` *(extraction/inspection `python -c`, `node -e`, stdin)*
  8. `plugin/hooks/policy/evaluator.py` *(orchestration `_evaluate_shell_command` et décisions fail-closed)*
- **Façade `plugin/hooks/safety_policy.py` (`<= 220 L`) :** ré-exporte toutes les API, constantes et symboles privés/publics importés par `pre_tool_guard.py`, `validators/`, `install.py` et `tests/test_safety_*.py`.
- **Validateur & Installeur :**
  - Mettre à jour `local_mods` dans `plugin/scripts/validators/plugin_validator.py` (L316) pour autoriser `"policy"` et les sous-modules importés.
  - Vérifier que `install.py` copie récursivement `plugin/hooks/policy/` (y compris `__init__.py`) et que le hook `pre_tool_guard.py` s'exécute sans erreur sur copie installée.

## Périmètre
- **Inclus :** `plugin/hooks/policy/{__init__,constants,paths,shell_parser,git_and_fs,python_ast,inline_scripts,evaluator}.py`, façade `plugin/hooks/safety_policy.py`, `plugin/scripts/validators/plugin_validator.py`, `docs/safety-and-hooks.md`, `docs/architecture.md`, `CHANGELOG.md` (`## [Unreleased]`).
- **Exclu :** NE PAS modifier `.agents/rules/01-safety-boundaries.md`, `plugin/plugin.json` (`0.3.0`), `plugin/sidecars/live-widget/` *(retrait prévu après ce lot)*, ni faire de `git commit` / `git push`.

## Invariants à respecter
- Branche `dev` propre sans commit/push ; 100 % stdlib Python 3.10+ ; UTF-8 sans BOM ; LF strict ; zéro `Module XX` ; iso-comportement strict.

## Critères d'acceptation & Vérifications obligatoires
- [x] `safety_policy.py <= 220 L` (`169 L`), 5/7 sous-modules `plugin/hooks/policy/*.py <= 750 L` (tolérance validée par l'atelier pour `python_ast.py` `1 297 L` et `inline_scripts.py` `1 379 L` `< 1 500 L` seuil d'erreur), `0` test perdu (`43` unit via `test_unit.py`, `17/17` `test_install.py` vérifiés par l'atelier, `74/74` total rapportés).
- [x] Commandes passées avec 0 erreur depuis `../gravity-workflow` :
  ```powershell
  python plugin/scripts/validate.py --strict
  python plugin/scripts/validate.py --workspace workspace-template --strict
  agy plugin validate ./plugin --strict
  python plugin/scripts/test_unit.py
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Transmission & Retour (`gravity-studio`)
- **Retour via `reply_thread(..., close=True, dispatch=False)`** *(0 sous-dispatch en `depth=1`)* : fichiers créés/modifiés + `git status`, longueurs exactes en lignes de `safety_policy.py` et `plugin/hooks/policy/*.py`, résultats/comptages exacts des 5 commandes obligatoires et entrée `CHANGELOG.md`.

## Clôture & Vérification
- **Fil Bridge :** `thr-20261123-d16eb3`
- **Commit `dev` :** `f9056da` *(poussé vers `origin/dev` après `96536bf`)*
- **Installation locale :** `ecosystem_install.py --update --modules gravity-workflow` OK (`v0.3.0` in-place, `Strict plugin validation passed`, registre `5/5 valid`)
- **Vérification atelier :**
  - `python plugin/scripts/validate.py --strict` : PASS (`0` erreur, `0` avertissement)
  - `python plugin/scripts/validate.py --workspace workspace-template --strict` : PASS (`0` erreur, `0` avertissement)
  - `agy plugin validate ./plugin --strict` : PASS
  - `python plugin/scripts/test_unit.py` : `43/43` OK
  - `python -m unittest discover -s tests -p "test_install.py" -v` : `17/17` OK (`74/74` total rapportés par l'agent)
  - Parité des symboles contre `HEAD:plugin/hooks/safety_policy.py` : `145/145` (`MISSING: []`)
  - `python -B ../gravity/scripts/audit_ecosystem.py --repos gravity-workflow` : monolithes erreur `E:1 -> E:0`
  - Encodage UTF-8 sans BOM + LF strict : OK (`15/15` fichiers)
