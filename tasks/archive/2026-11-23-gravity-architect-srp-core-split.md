# Découpage SRP plugin/core/

- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Spec source :** `specs/2026-11-23-dette-technique-srp-dry.md` *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done`

---

## Contexte & Objectif
`plugin/scripts/sync_tracking.py` (`3 640 L`) et `plugin/scripts/init_workspace.py` (`~889 L`) concentrent I/O atomiques, découverte de dépôts, collecte Git lecture seule, veilles, calcul de deltas éditoriaux, rendu Markdown et CLI. Ce lot extrait **6 modules SRP cohésifs** sous `plugin/core/` en gardant `sync_tracking.py` (`<= 250 L`) et `init_workspace.py` (`<= 450 L`) comme **façades 100 % rétrocompatibles**.

## Décisions figées
- **Iso-comportement & rétrocompatibilité 100 % :** aucune signature CLI, nom de symbole public/testé ni format JSON/Markdown ne change. `sync_tracking.py` et `init_workspace.py` ré-exportent tous les symboles importés par `tests/test_sync_tracking.py` et `tests/test_init_and_install.py`.
- **6 sous-modules cibles (`plugin/core/` <= 650 L chacun) :**
  1. `plugin/core/__init__.py`
  2. `plugin/core/io_utils.py` (I/O UTF-8 sans BOM/LF, écriture conditionnelle `_write_json_if_changed`/`_write_md_if_changed`, sanitisation chemins `MACHINE_ABS_PATH_RE`, `default_architect_home`, `resolve_workspace_root`, `resolve_public_mode`)
  3. `plugin/core/discovery.py` (découverte RO de dépôts, `discover_repositories`, `inspect_project_dir`, extraction pyproject/README/role, construction entrées `projects.json` et rendu carte)
  4. `plugin/core/git_collector.py` (`run_readonly_cmd`, `collect_project_snapshot`, parsing porcelain, manifestes plugin/MCP/sidecar, parsing `CHANGELOG.md` / SemVer)
  5. `plugin/core/watches.py` (veilles plateforme `agy` / releases GitHub / mode `--offline`)
  6. `plugin/core/delta.py` (diff éditorial Hot/Cold, `editorial_state.json`, `--ack-editorial`)
  7. `plugin/core/renderers.py` (rendu snapshot/delta Markdown, blocs `<!-- AUTO:START/END -->`)
- **Piège validateur à traiter explicitement :**
  - Mettre à jour `ALLOWED_LOCAL_MODULES` dans `plugin/scripts/validate.py` pour inclure `"core"`, `"io_utils"`, `"discovery"`, `"git_collector"`, `"watches"`, `"delta"`, `"renderers"` (et `REQUIRED_DIRS` avec `"core"`).
  - Vérifier que `install.py` copie récursivement `plugin/core/`.
  - **Zéro fuite interdite dans `plugin/` :** respecter strictement `PRIVATE_LEAK_RES` de `validate.py` (zéro chemin personnel, zéro référence aux dépôts frères, zéro `Module XX`).

## Périmètre
- **Inclus :**
  - Extraction `plugin/core/{__init__,io_utils,discovery,git_collector,watches,delta,renderers}.py` (`<= 650 L` / fichier).
  - Façades `plugin/scripts/sync_tracking.py` (`<= 250 L`) et `plugin/scripts/init_workspace.py` (`<= 450 L`).
  - Mise à jour `plugin/scripts/validate.py`, `tests/` (vérifier rétrocompatibilité complète + test éventuel de structure/tailles), `README.md`, `CHANGELOG.md` (`## [Unreleased]`).
- **Exclu :**
  - NE PAS modifier `plugin/plugin.json` (`0.5.0`), `plugin/rules/AGENTS.md` (`513 o`), ni `plugin/skills/gravity-architect/SKILL.md`.
  - NE PAS modifier les comportements CLI de `sync_tracking.py` ou `init_workspace.py`.
  - NE PAS faire de `git commit` ni `git push`.

## Invariants à respecter
- Branche `dev` propre sans commit/push ; 100 % stdlib Python 3.10+ ; UTF-8 sans BOM ; LF strict ; `AGENTS.md <= 2 500 o` ; `plugin/rules/AGENTS.md <= 600 o`.

## Critères d'acceptation & Vérifications obligatoires
- [x] `sync_tracking.py <= 250 L`, `init_workspace.py <= 450 L`, chaque module `plugin/core/*.py <= 650 L`.
- [x] Commandes passées avec 0 erreur depuis `../gravity-architect` :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Clôture & Vérification
- **Fil Bridge :** `thr-20261123-eed42e` (`done`, vérifié indépendamment par l'atelier).
- **Commit `dev` :** `f99108c` poussé sur `origin/dev` (`refactor(core): split sync_tracking and init_workspace into SRP plugin/core modules`).
- **Vérifications :** `validate.py --strict` PASS, `agy plugin validate --strict` PASS, `unittest` **`34/34` OK**, `sync_tracking.py` `239 L`, `init_workspace.py` `359 L`, `plugin/core/*.py <= 610 L`, UTF-8 sans BOM / LF strict.
- **Installation locale :** `ecosystem_install.py --update --modules gravity,gravity-architect` OK (`core/modules.json` `5/5 valid`).
