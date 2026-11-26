# Task — `gravity-workflow` : Provenance `sources.json` dans `install.py`

- **Vague :** `1`
- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `quick`
- **Spec source :** `specs/2026-11-25-gravity-update-v1.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Enregistrer automatiquement la provenance du dépôt local `gravity-workflow` dans `$GRAVITY_HOME/core/sources.json` lors d'une installation ou mise à jour globale réussie via `install.py`, afin que `/gravity update` puisse retrouver le clone Git associé sans couplage ni écriture dans le dossier plugin installé.

## Décisions figées
- Helper autonome 100 % stdlib dans `install.py` (zéro import vers `gravity`), écriture atomique (`NamedTemporaryFile` + `os.replace`, UTF-8 sans BOM, LF) dans `$GRAVITY_HOME/core/sources.json` (défaut `~/.gemini/gravity/core/sources.json`, priorité à `os.environ.get("GRAVITY_HOME")`).
- Enregistrement déclenché uniquement si `rc == 0`, `not args.dry_run`, `args.scope == "global"`, `args.target is None` et `not getattr(args, "workspace_only", False)` (jamais sur `--check` ni `--uninstall`).
- Champs enregistrés sous `sources["gravity-workflow"]` : `plugin_name`, `repo_dir`, `repository` (lu depuis `plugin/plugin.json`), `install_method`, `target_dir`, `git_branch`, `git_sha`, `installed_version`, `installed_at` (UTC ISO-8601). Tolérer proprement l'absence de `git` ou d'un `.git` (valeurs `None`, sans faire échouer l'install).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `install.py`, `tests/test_install.py`, `CHANGELOG.md`.
- **Exclu :** `plugin/`, `workspace-template/`, `tests/test_uninstall.py`, aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `install.py::main (~L1714-L1759)` — ajouter un helper atomique `_record_install_source(...)` appelé après succès de `install_agy` / `install_copy` en scope global réel (`not args.dry_run and args.scope == "global" and args.target is None and not getattr(args, "workspace_only", False)`).
- `tests/test_install.py::TestGravityInstaller (~L39-L120)` — vérifier l'écriture atomique de `$GRAVITY_HOME/core/sources.json` en mode global et sa non-écriture en `--dry-run`, `--scope workspace`, `--target` ou `--uninstall`.
- `CHANGELOG.md` — ajouter l'entrée sous `[Unreleased]`.

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.8+, UTF-8 sans BOM, LF `\n`, zéro modification dans `plugin/` ni `workspace-template/`.
- Zéro fichier écrit dans `~/.gemini/config/plugins/gravity-workflow/`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `install.py` met à jour `$GRAVITY_HOME/core/sources.json` sur install global réel sans casser les autres entrées `sources`.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  python plugin/scripts/validate.py --workspace workspace-template --strict
  agy plugin validate ./plugin --strict
  python plugin/scripts/test_unit.py
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`), sortie exacte des 5 commandes et entrée `CHANGELOG.md` proposée.
