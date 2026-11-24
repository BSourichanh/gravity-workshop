# `gravity` : `ecosystem_install.py` & `--migration-plan`

- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev` *(aucun commit sur `main`, aucun `git push` ni tag)*
- **Spec source :** `specs/archive/2026-11-23-consolidation-cli-lifecycle.md` *(atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done` *(livré sur `dev` commit `a84e03c`)*

---

## Contexte & Objectif
Aujourd'hui, installer ou mettre à jour les 5 dépôts Gravity clonés exige 5 commandes manuelles sans garantie d'ordre (`gravity` Core en premier) ni rafraîchissement automatique de `$GRAVITY_HOME/core/modules.json`. Par ailleurs, `plugin/scripts/init_env.py` signale les 4 dossiers legacy (`~/.gemini/gravity-bridge`, `~/.gemini/gravity-metrics`, `~/.gemini/gravity-workflow`, `~/.gravity`) sans fournir d'inventaire détaillé ni de commandes sûres pour migrer manuellement.

L'objectif est double :
1. Ajouter l'orchestrateur local hors-ligne `scripts/ecosystem_install.py` à la racine du dépôt `gravity` (hors `plugin/`).
2. Ajouter l'option 100 % lecture seule `--migration-plan` (+ `--shell {auto,powershell,bash}`) à `plugin/scripts/init_env.py`.

---

## Décisions figées

### 1. Orchestrateur local hors-ligne (`scripts/ecosystem_install.py`, 100 % stdlib Python 3.10+)
- **Emplacement :** racine du dépôt (`scripts/ecosystem_install.py`, hors `plugin/`). Zéro appel réseau (`git clone`/`git pull` interdits), zéro modification de `~/.gemini/config/config.json`, `subprocess.run(..., shell=False)` strict.
- **Ordre topologique fixe :** `["gravity", "gravity-workflow", "gravity-metrics", "gravity-architect", "gravity-bridge"]`.
  - À l'installation / mise à jour : `gravity` Core est toujours traité en premier.
  - À la désinstallation (`--uninstall`) : ordre inversé (`gravity` Core en dernier).
- **Sélection des modules (mutuellement exclusifs `--tier` vs `--modules`) :**
  - `--tier 1` *(Essentiel)* : `gravity`, `gravity-workflow`
  - `--tier 2` *(Pilotage)* : `gravity`, `gravity-workflow`, `gravity-metrics`
  - `--tier 3` *(Suite complète, défaut)* : les 5 dépôts
  - `--modules m1,m2` : sous-ensemble explicite, ordonné selon l'ordre topologique.
- **Modes d'action & options :**
  - `--check` *(mode lecture seule par défaut si aucun autre verbe n'est passé)* : invoque `<repo>/install.py --check`.
  - `--install`, `--update` *(ajoute `--force`)*, `--uninstall`.
  - Options propagées : `--dry-run`, `--scope {global,workspace}`, `--workspace PATH`, `--method {copy,agy}`, `--strict`, `--skip-validate`.
  - `--repos-root PATH` *(défaut : dossier parent du dépôt `gravity`, résolu relativement)*, `--json`.
- **Fail-closed & post-étape :**
  - Si un dépôt demandé ou son `install.py` est introuvable sous `--repos-root`, retourner une erreur structurée explicite (code non nul) sans ignorer silencieusement.
  - Hors `--check`, `--dry-run` et `--uninstall` (et si `--scope global` ou défaut), rafraîchir `$GRAVITY_HOME/core/modules.json` via `plugin/scripts/init_env.py --json` (`--status --json` en `--check`/`--dry-run` si pertinent).

### 2. Plan de migration legacy 100 % lecture seule (`plugin/scripts/init_env.py --migration-plan`)
- **CLI :** ajouter `--migration-plan` dans le groupe mutuellement exclusif avec `--status` et `--check` (compatible `--json`, `--gravity-home`, `--plugins-dir`) + `--shell {auto,powershell,bash}` (défaut `auto` selon `os.name`).
- **Inspection lecture seule :** réutiliser `detect_legacy_homes()` et `resolve_module_home()` de `plugin/core/registry.py`. Pour chaque dossier legacy présent (`~/.gemini/gravity-bridge`, `~/.gemini/gravity-metrics`, `~/.gemini/gravity-workflow`, `~/.gravity`) :
  - Compter les fichiers et octets avec garde anti-boucle (ne jamais suivre de symlink sortant, plafond sûr).
  - Détecter les collisions fichier par fichier avec `$GRAVITY_HOME/<target_module>/` (`conflict: true` + liste bornée des collisions).
- **Sortie en 4 étapes non destructives :**
  1. Sauvegarde horodatée vers `~/gravity-legacy-backup/<name>-<YYYYMMDD>/`.
  2. Copie sans écrasement vers `$GRAVITY_HOME/<target_module>/` (`Copy-Item` / `cp -n` + alerte manuelle si `conflict: true`).
  3. Vérification `python scripts/init_env.py --check`.
  4. Commande de nettoyage commentée `#` uniquement (jamais exécutée ni non-commentée par défaut).
- **Strictement zéro écriture disque** (pas de création de dossier, pas de copie, pas de `modules.json`).

### 3. Skill, docs & tests isolés
- Mentionner `--migration-plan` sous `/gravity doctor` dans `plugin/skills/gravity/SKILL.md` (ne pas alourdir `plugin/rules/AGENTS.md` déjà à `963 o`).
- Mettre à jour `docs/repo-standard.md` (documenter le contrat CLI commun à 11 drapeaux sur les `install.py`), `README.md` et `CHANGELOG.md` (`## [Unreleased]`).
- Ajouter `tests/test_ecosystem_install.py` (5 dépôts stubs dans `TemporaryDirectory`, ordre topologique install/uninstall, `--tier 1/2/3`, `--update` -> `--force`, dépôt manquant fail-closed) et `tests/test_migration_plan.py` (collisions et non-collisions PowerShell/bash/JSON, assertion zéro écriture disque).

---

## Périmètre
- **Inclus :**
  - `scripts/ecosystem_install.py` (orchestrateur local hors-ligne).
  - `plugin/scripts/init_env.py` (`--migration-plan`, `--shell`).
  - `plugin/skills/gravity/SKILL.md`, `docs/repo-standard.md`, `README.md`, `CHANGELOG.md`.
  - `tests/test_ecosystem_install.py`, `tests/test_migration_plan.py`.
- **Exclu :**
  - Option `--guide` (`/gravity help`) et contrôle liens Markdown dans `validate.py` (Phase 5).
  - `scripts/audit_ecosystem.py` (Phase 6).
  - Serveur MCP App Dashboard (Phase 4).
  - Bump SemVer / merge `main` / tag / `git push`.

## Fichiers probables
- `scripts/ecosystem_install.py` — *nouveau orchestrateur multi-repos hors-ligne*
- `plugin/scripts/init_env.py` — *ajout `--migration-plan` et `--shell`*
- `plugin/skills/gravity/SKILL.md` — *mention `--migration-plan` sous `/gravity doctor`*
- `docs/repo-standard.md`, `README.md`, `CHANGELOG.md` — *contrat CLI commun + documentation*
- `tests/test_ecosystem_install.py`, `tests/test_migration_plan.py` — *tests `unittest` 100 % isolés*

---

## Invariants à respecter (`../gravity/AGENTS.md`)
- Branche **`dev`** obligatoire ; *Conventional Commits* ; Git & versioning gérés par le chef d'orchestre uniquement (sous-agents/workers `swarm` ne committent/poussent/taguent jamais).
- **KISS, YAGNI, DRY, SOLID, CUPID** ; **100 % stdlib Python 3.10+** dans `plugin/`, `scripts/`, `install.py` et `tests/` ; **UTF-8 sans BOM**, **LF**.
- **Stockage centralisé & sûreté legacy :** zéro fichier créé dans les workspaces cibles ; anciens dossiers (`~/.gemini/gravity-*`, `~/.gravity`) inspectés en lecture seule stricte et jamais modifiés/déplacés/supprimés.
- `plugin/scripts/validate.py` (`ALLOWED_LOCAL_MODULES`) reste vert ; `plugin/plugin.json` reste à 9 champs.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `scripts/ecosystem_install.py` respecte l'ordre topologique (`gravity` 1er à l'install/update, dernier au `--uninstall`), `shell=False`, `--tier 1/2/3`, `--modules`, `--check` défaut, et rafraîchit `core/modules.json`.
- [ ] `plugin/scripts/init_env.py --migration-plan` fonctionne en `--shell powershell`, `--shell bash` et `--json`, détecte les collisions, et n'effectue strictement aucune mutation disque.
- [ ] `tests/test_ecosystem_install.py` et `tests/test_migration_plan.py` passent en isolation totale (`TemporaryDirectory`, zéro accès `~/.gemini/`).
- [ ] Commandes passées avec `0` erreur après la dernière édition :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

---

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Transmission possible via `/gravity-bridge` :** après **feu vert humain unique** avant tout `dispatch=true`.
- **Retour attendu pour `gravity-studio` :** fournir via `reply_thread` (ou à l'utilisateur) la liste des fichiers modifiés/créés, le hash commit sur `dev`, le résultat exact des 3 vérifications obligatoires et l'entrée `CHANGELOG.md`.
