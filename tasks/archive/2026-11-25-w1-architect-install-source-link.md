# Task — `gravity-architect` : Provenance `sources.json` dans `install.py`

- **Vague :** `1`
- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `quick`
- **Spec source :** `specs/2026-11-25-gravity-update-v1.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Enregistrer automatiquement la provenance du dépôt local `gravity-architect` dans `$GRAVITY_HOME/core/sources.json` lors d'une installation ou mise à jour globale réussie via `install.py`, afin que `/gravity update` retrouve le dépôt Git associé sans écriture dans le dossier plugin installé.

## Décisions figées
- Helper autonome 100 % stdlib dans `install.py` (zéro import vers `gravity`), écriture atomique (`NamedTemporaryFile` + `os.replace`, UTF-8 sans BOM, LF) dans `$GRAVITY_HOME/core/sources.json` (`os.environ.get("GRAVITY_HOME")` ou `~/.gemini/gravity`).
- Déclenché uniquement si `rc == 0`, `not args.dry_run`, `args.scope == "global"`, `args.target is None` (jamais sur `--check` ni `--uninstall`).
- Champs enregistrés sous `sources["gravity-architect"]` : `plugin_name`, `repo_dir`, `repository`, `install_method`, `target_dir`, `git_branch`, `git_sha`, `installed_version`, `installed_at` (UTC ISO-8601), tolérant l'absence de `git`/`.git`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `install.py`, `tests/test_init_and_install.py`, `CHANGELOG.md`.
- **Exclu :** `plugin/`, aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `install.py::main (~L580-L600)` — ajouter `_record_install_source(...)` appelé après succès en scope global réel (`not args.dry_run and args.scope == "global" and args.target is None`).
- `tests/test_init_and_install.py` — couvrir l'enregistrement atomique dans `$GRAVITY_HOME/core/sources.json` (install global réel vs `--dry-run` / `--scope workspace` / `--target` / `--uninstall`).
- `CHANGELOG.md` — ajouter l'entrée sous `[Unreleased]`.

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF `\n`.
- Zéro fichier écrit dans `~/.gemini/config/plugins/gravity-architect/`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `install.py` met à jour `$GRAVITY_HOME/core/sources.json` sur install global réel sans écraser les autres modules.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`), sortie exacte des 3 commandes et entrée `CHANGELOG.md` proposée.
