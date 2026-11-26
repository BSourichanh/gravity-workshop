# Task — `gravity` : Moteur `/gravity update`, `sources.json` & `--pull`

- **Vague :** `1`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-gravity-update-v1.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Implémenter le moteur complet `/gravity update` côté Core (`plugin/core/updater.py`), enregistrer la provenance source dans `$GRAVITY_HOME/core/sources.json` depuis `install.py` (en durcissant le repli in-place Windows contre WinError 32/33), exposer les drapeaux CLI dans `plugin/scripts/init_env.py` sans dépasser le seuil de 1 500 lignes, exclure `core/sources.json` des bundles portables dans `plugin/core/bundle.py`, et ajouter l'option opt-in `--pull` à `scripts/ecosystem_install.py`.

## Décisions figées
- Provenance stockée exclusivement dans `$GRAVITY_HOME/core/sources.json` (`core/sources.json` ajouté à `_STRICT_EXCLUDED_EXACT` dans `plugin/core/bundle.py`), zéro fichier ajouté dans `~/.gemini/config/plugins/<mod>/`.
- `plugin/core/updater.py` 100 % stdlib et data-driven (découverte via `core.registry.discover_modules`, zéro nom de module compagnon codé en dur).
- Politique Git *fail-isolated* par dépôt sur branche courante trackée : `git fetch` + `git pull --ff-only` (`GIT_TERMINAL_PROMPT=0`, `shell=False`, timeouts stricts) ; `dirty`, `detached`, `no_upstream`, `diverged`, `unlinked`, `error_fetch`, `error_pull` sautés sans bloquer les dépôts propres.
- Réinstallation ciblée (`update_available` tiré ou `local_drift` ou `--force`) avec compagnons d'abord et `core` (`gravity`) en dernier (`cwd=repo_dir`), puis refresh `core/modules.json` par subprocess frais et note explicite de redémarrage MCP `gravity_dashboard` si `core` mis à jour.
- `scripts/ecosystem_install.py` reste hors-ligne par défaut et accepte `--pull` (interdit avec `--check` ou `--uninstall`).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `plugin/core/updater.py`, `plugin/core/bundle.py`, `plugin/scripts/init_env.py`, `install.py`, `scripts/ecosystem_install.py`, tests (`tests/test_updater.py`, `tests/test_bundle.py`, `tests/test_init_env.py`, `tests/test_install.py`, `tests/test_ecosystem_install.py`) et `CHANGELOG.md`.
- **Exclu :** `plugin/scripts/validate.py`, `plugin/skills/gravity/SKILL.md`, `plugin/rules/AGENTS.md` et `docs/` (traités en Vague 2), aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `plugin/core/updater.py::run_update (~L1-L1)` — créer le module SRP (`< 500 L`) gérant `sources.json`, `--link` / `--repos-root`, inspection Git RO (`--check-updates` / `--offline`), `git pull --ff-only` *fail-isolated*, réinstall `--force --strict` (compagnons puis `core`), refresh `modules.json` par subprocess frais et rapport humain/JSON.
- `plugin/core/bundle.py::_STRICT_EXCLUDED_EXACT (~L22-L28)` — ajouter `"core/sources.json"` pour exclure les chemins locaux machine des bundles portables.
- `plugin/scripts/init_env.py::build_parser (~L1330-L1390)` — ajouter `--update`, `--check-updates`, `--force`, `--modules`, `--link`, `--repos-root`, `--offline` et câbler vers `core.updater` (rester `< 1 450 L`).
- `install.py::install_copy (~L372-L386)` — gérer les verrous Windows `OSError` (WinError 5/32/33, `EACCES`/`EPERM`/`EBUSY`) en fallback in-place, et dans `install.py::main (~L588-L658)` enregistrer atomiquement `gravity` dans `$GRAVITY_HOME/core/sources.json` sur install global réel (`not dry_run`, `scope == "global"`, `target is None` sauf `GRAVITY_HOME` défini).
- `scripts/ecosystem_install.py::orchestrate (~L233-L367)` — ajouter `--pull` dans `build_parser (~L409-L494)` (refusé avec `--check`/`--uninstall`), exécuter `git fetch` + `git pull --ff-only` *fail-isolated* avant les installeurs, et inclure `pull_results` dans le JSON et le rapport humain.
- `tests/test_updater.py` — couvrir `sources.json`, `--link`, `--repos-root`, tous les états Git (`up_to_date`, `update_available`, `local_drift`, `dirty`, `detached`, `no_upstream`, `diverged`, `unlinked`, `ahead`), `--check-updates`, `--offline`, `--force`, ordre `core` en dernier et avertissement MCP.
- `tests/test_ecosystem_install.py` — couvrir `--pull` (incompatibilité `--check`/`--uninstall`, pull propre, dépôt dirty sauté sans bloquer).
- `tests/test_install.py` — couvrir écriture `sources.json` (`global` réel vs `dry_run` / `workspace` / `--target`).
- `tests/test_bundle.py` — vérifier exclusion de `core/sources.json` à l'export.
- `tests/test_init_env.py` — couvrir parsing et dispatch `--update` / `--check-updates` (`--json`).
- `CHANGELOG.md` — ajouter une entrée concise sous `[Unreleased]`.

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF `\n`, `"python3"` préservé dans `plugin/`.
- Zéro dépendance codée en dur vers les modules compagnons dans `plugin/`.
- `plugin/scripts/init_env.py` doit rester strictement `< 1 500` lignes ; `plugin/core/updater.py` `< 800` lignes.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `/gravity update` (`init_env.py --update` / `--check-updates`) inspecte Git, tire en `--ff-only`, isole les dépôts impropres, réinstalle ciblé avec `core` en dernier et rafraîchit `modules.json`.
- [ ] `gravity/install.py` enregistre `$GRAVITY_HOME/core/sources.json` atomiquement en global réel et gère les verrous Windows in-place.
- [ ] `scripts/ecosystem_install.py --pull` fonctionne en opt-in sans régression hors-ligne.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`), sortie exacte des 3 commandes et entrée `CHANGELOG.md` proposée.
