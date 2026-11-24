# `gravity-bridge` : contrat CLI commun `install.py`

- **Dépôt cible :** `gravity-bridge` (`../gravity-bridge`)
- **Branche attendue :** `dev` *(aucun commit sur `main`, aucun `git push` ni tag)*
- **Spec source :** `specs/archive/2026-11-23-consolidation-cli-lifecycle.md` *(atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done` *(livré sur `dev` commit `92abac9`)*

---

## Contexte & Objectif
Les installeurs de `gravity`, `gravity-metrics`, `gravity-architect` et `gravity-workflow` partagent un contrat CLI commun à 11 drapeaux (`--check`, `--dry-run`, `--force`, `--uninstall`, `--scope`, `--workspace`, `--target`, `--method`, `--plugin-root`, `--skip-validate`, `--strict`). Aujourd'hui, `gravity-bridge/install.py` (`474 L`) n'expose que `--strict`, `--target`, `--uninstall`, `--plugin-root`, `--dry-run`, `--no-validate` et ses options spécifiques de liaison (`--link`/`--unlink`).

L'objectif est d'aligner `gravity-bridge/install.py` sur le contrat CLI commun des 5 dépôts sans casser ni la liaison de workspaces ni les automatismes existants.

---

## Décisions figées

1. **Ajout des 6 drapeaux manquants dans `install.py` :**
   - `--check` : inspection **100 % lecture seule** (Python, `agy`, répertoire source, cible résolue, état installé/dérive éventuelle, zéro écriture disque).
   - `--force` : autorise l'écrasement d'une installation existante ou cible occupée.
   - `--scope {global,workspace}` : défaut `global` (`~/.gemini/config/plugins/gravity-bridge`) ; `workspace` cible `<workspace>/.agents/plugins/gravity-bridge` et exige `--workspace PATH` (erreur CLI code `2` sinon).
   - `--workspace PATH` : chemin du workspace cible pour `--scope workspace`.
   - `--method {copy,agy}` : copie directe stdlib (`copy`, défaut) ou délégation à `agy plugin install` (`agy`, limité à `--scope global` sans `--target`).
   - `--skip-validate` : ignore la validation pré-installation (hors `--strict`). Conserver **`--no-validate` comme alias rétrocompatible** (`dest="skip_validate"`) pour ne casser aucun script appelant existant.
2. **Préservation stricte des options Bridge existantes :**
   - Conserver intégralement `--link`, `--unlink`, `--slug`, `--home`, `--projects-dir`, `--sidecars-dir`, `--source`, `--source-project-id`, `--project-id`, `--configure-config`, `--no-configure-config`, `--config-path`.
3. **Adaptation Windows `python3` (si installation `copy`) :**
   - Préserver `"command": "python3"` dans `plugin/mcp_config.json` côté dépôt ; conserver la portabilité sur la copie installée via `validate.py --fix-python-cmd` / installeur.
4. **Tests unitaires isolés (`tests/test_install.py`) :**
   - Étendre `tests/test_install.py` dans `TemporaryDirectory` (zéro accès `~/.gemini/`) : `--check`, `--scope workspace --workspace <tmp>`, `--dry-run`, `--force`, `--skip-validate`, alias `--no-validate`, `--uninstall`, `--method agy` rejeté avec `--scope workspace`, et non-régression de `--link`/`--unlink`.

---

## Périmètre
- **Inclus :**
  - `install.py` (alignement sur les 11 drapeaux du contrat commun + alias `--no-validate`, mode `--check` lecture seule).
  - `tests/test_install.py` (couverture des nouveaux drapeaux et non-régression `--link`/`--unlink`).
  - `README.md`, `plugin/README.md`, `CHANGELOG.md` (sous `## [Unreleased]`, documentation du contrat `--check`, `--scope`, `--method`, `--force`, `--skip-validate`).
- **Exclu :**
  - Modification de `plugin/mcp/server.py`, `plugin/core/store.py` ou `plugin/scripts/sidecar_relay.py`.
  - Ajout de hook permanent (`hooks.json` interdit).
  - Release / bump SemVer / merge `main` / `git push` (gérés ultérieurement par le chef d'orchestre).

## Fichiers probables
- `install.py` — *ajout des 6 drapeaux communs, logique `--check`, `--scope`/`--workspace`, `--method`, `--force`, alias `--no-validate`*
- `tests/test_install.py` — *nouveaux cas `unittest` isolés dans `TemporaryDirectory`*
- `README.md`, `plugin/README.md`, `CHANGELOG.md` — *mise à jour documentation & notes*

---

## Invariants à respecter (`../gravity-bridge/AGENTS.md`)
- Branche **`dev`** obligatoire ; *Conventional Commits* ; Git & versioning gérés par le chef d'orchestre uniquement (sous-agents/workers `swarm` ne committent, ne poussent et ne taguent jamais).
- **100 % bibliothèque standard Python 3.10+** dans `plugin/`, `install.py` et `tests/` ; encodage **UTF-8 sans BOM** et fins de ligne **LF**.
- **KISS, YAGNI, DRY, SOLID, CUPID** ; **zéro hook permanent** (`hooks.json` interdit).
- **Zéro pollution des dépôts cibles :** aucun fichier hors `$GRAVITY_BRIDGE_HOME` / `$GRAVITY_HOME/bridge` / `~/.gemini/gravity/bridge/` (hors `--scope workspace` explicitement demandé vers `.agents/plugins/`).
- Conserver `"command": "python3"` dans `plugin/mcp_config.json` côté dépôt.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `python install.py --check` s'exécute en lecture seule stricte (code `0`, zéro mutation disque).
- [ ] Les 11 drapeaux (`--check`, `--dry-run`, `--force`, `--uninstall`, `--scope`, `--workspace`, `--target`, `--method`, `--plugin-root`, `--skip-validate`, `--strict`) et l'alias `--no-validate` fonctionnent sans régression sur `--link` / `--unlink`.
- [ ] `tests/test_install.py` couvre tous les nouveaux drapeaux dans `TemporaryDirectory` sans toucher `~/.gemini/`.
- [ ] Commandes passées avec `0` erreur après la dernière édition :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

---

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Transmission possible via `/gravity-bridge` :** après **feu vert humain unique** avant tout `dispatch=true`.
- **Retour attendu pour `gravity-studio` :** fournir via `reply_thread` (ou à l'utilisateur) la liste des fichiers modifiés, le hash commit sur `dev` (si validé par le chef d'orchestre), le résultat exact des 3 vérifications obligatoires et l'entrée `CHANGELOG.md`.
