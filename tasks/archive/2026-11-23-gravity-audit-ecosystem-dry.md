# Détecteur DRY audit_ecosystem.py

- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-dette-technique-srp-dry.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
Les 5 dépôts Gravity restent autonomes sans import inter-dépôts. Pour prévenir toute dérive silencieuse (`install.py`, `validate.py`, budgets `AGENTS.md` D4, `suggestedPrompts`, versions `plugin.json` ↔ `CHANGELOG.md`, dette monolithique `> 800 L`), ce lot crée un détecteur lecture seule autonome côté `gravity` : **`scripts/audit_ecosystem.py`**.

## Décisions figées
- **Hors `plugin/` (`scripts/audit_ecosystem.py`) :** 100 % stdlib Python 3.10+, 100 % lecture seule, `shell=False`, zéro dépendance runtime entre plugins.
- **CLI :** `--repos-root <dir>` *(défaut : parent de `gravity`)*, `--repos <csv>` *(défaut : les 5 dépôts `TOPOLOGICAL_ORDER`)*, `--json`, `--strict` *(échoue aussi sur avertissements)*.
- **Contrôles effectués sur chaque dépôt :**
  1. **Contrat CLI `install.py` (11 drapeaux) :** inspection AST vérifiant la déclaration des 11 drapeaux (`--scope`, `--workspace`, `--target`, `--method`, `--force`, `--skip-validate`, `--strict`, `--no-fix-python`, `--dry-run`, `--check`, `--uninstall`).
  2. **Contrat `validate.py` :** présence de `plugin/scripts/validate.py`, support `--strict`, contrôles `plugin.json` (9 champs) + `config/module.json` + stdlib-only + UTF-8/LF, et `--fix-python-cmd` sur les plugins exposant des manifests exécutables (`hooks.json`, `mcp_config.json`, `sidecar.json`).
  3. **Budgets D4, `AGENTS.md`, `plugin.json` ↔ `CHANGELOG.md`, `suggestedPrompts` & seuils taille Python :**
     - `AGENTS.md` racine `<= 2 500 o` (UTF-8 sans BOM, LF, 3 sections `##`).
     - `plugin/rules/AGENTS.md` (`warn` si `> 600 o`, `error` si `> 1 000 o`, 0 frontmatter YAML ; exception documentée `gravity-workflow`).
     - `plugin/plugin.json` : 9 champs officiels, `version` synchronisée avec la dernière release `## [X.Y.Z]` de `CHANGELOG.md`, 3 `suggestedPrompts <= 100 c` (`/cmd — résumé` si préfixé par `/`).
     - **Alerte dette monolithique sur `plugin/**/*.py` :** `warn` si `> 800 L`, `error` si `> 1 500 L`, avec exemption documentée pour les bundles HTML/JS/CSS de `plugin/mcp/ui/*.py` (chaînes frontend embarquées) afin de détecter sans faux positif les vrais monolithes Python.
- **Sortie & codes :** tableau console lisible ou JSON CI-ready ; code `0` si conforme, `1` si erreur (ou avertissement sous `--strict`).

## Périmètre
- **Inclus :** `scripts/audit_ecosystem.py`, `tests/test_audit_ecosystem.py` *(100 % isolé sur `TemporaryDirectory`, zéro lecture des vrais dépôts frères)*, documentation dans `docs/repo-standard.md` et `README.md`, entrée `CHANGELOG.md` (`## [Unreleased]`).
- **Exclu :** NE PAS modifier `plugin/plugin.json` (`0.2.0`), `plugin/rules/AGENTS.md` (`499 o`), ni `plugin/skills/gravity/SKILL.md` ; pas de `git commit`/`git push`.

## Critères d'acceptation & Vérifications obligatoires
- [x] `python scripts/audit_ecosystem.py` audite proprement les 5 dépôts sans écrire ni lancer de sous-processus destructif.
- [x] Commandes passées avec 0 erreur depuis `../gravity` :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Transmission & Retour (`gravity-studio`)
- **Retour via `reply_thread(..., close=True, dispatch=False)`** *(0 sous-dispatch en `depth=1`)* : fichiers créés/modifiés + `git status`, sortie résumée d'`audit_ecosystem.py` sur l'écosystème courant, résultats/comptages exacts des 3 commandes et entrée `CHANGELOG.md`.

## Clôture & Vérification
- **Fil Bridge :** `thr-20261123-8da1b3`
- **Commit `dev` :** `b64544d` *(poussé vers `origin/dev`)*
- **Installation locale :** `ecosystem_install.py --update --modules gravity` OK (`v0.2.0` in-place, `Strict plugin validation passed`, registre `5/5 valid`)
- **Vérification atelier :**
  - `python plugin/scripts/validate.py --strict` : PASS (`0` erreur, `0` avertissement)
  - `agy plugin validate ./plugin --strict` : PASS
  - `python -m unittest discover -s tests -p "test_*.py" -v` : `62/62` OK
  - `python -B scripts/audit_ecosystem.py` : exécuté sur les 5 dépôts (`RC=1` sur dérives réelles : drapeaux `install.py` `--strict`/`--no-fix-python`, `workflow` `suggestedPrompts[1]` `107 c`, monolithes `workflow/safety_policy.py` `5 384 L`, `metrics/collector.py` `2 975 L`, `bridge/core/store.py` `2 032 L`)
  - Encodage UTF-8 sans BOM + LF strict : OK (`5/5` fichiers)
