# Task — `gravity-architect` : Optimisation ROI `waves.py` (plomberie, créations & `--strict-blast-radius`)

- **Task ID :** `TASK-ARCH-04`
- **Spec ID :** `SPEC-ARCH-03`
- **Spec source :** `specs/2026-12-04-waves-boilerplate-anchors-and-strict-export.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `1`
- **Nom de vague :** `Optimisation ROI waves.py`
- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Optimiser le validateur `plugin/core/waves.py` pour éviter le sur-découpage en vagues sur les nouveaux projets : exclure la plomberie et les assets sans logique métier du quota `<= 5` fichiers code, rendre l'ancre hybride (`::` ou `~L`) optionnelle uniquement pour les créations de fichiers dans un `repo_root` résolu, et propager `--strict-blast-radius` lors de `--export-wave` (`CODE-04-18`).

## Décisions figées
- Décision 1 : Dans `is_non_code_file (~L36-L46)`, exclure aussi les fichiers plomberie/assets (`__init__.py`, `.gitignore`, `.gitattributes`, `.editorconfig`, `.shared_manifest.json`, extensions `.svg`, `.png`, `.ico`, `.webp`) tout en gardant tous les `.py` métier et manifests structurants (`plugin.json`, `module.json`, `mcp_config.json`, `hooks.json`) dans le quota `<= 5`.
- Décision 2 : Dans `validate_waves (~L309-L319)`, si `project_specs` fournit un `repo_root` résolu pour `target_project`, n'exiger une ancre hybride (`::` ou `~L`) que si le dépôt et le fichier cible relatif sûr (sans `..`, sans symlink) existent déjà sur disque ; conserver le comportement fail-closed actuel dès qu'aucun `repo_root` n'est résolu ou que le fichier existe.
- Décision 3 : Ajouter `strict_blast_radius: bool = False` à `export_wave (~L447-L476)` en le transmettant à `validate_waves`, et passer `strict_blast_radius=args.strict_blast_radius` dans `main() (~L601-L605)`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/core/waves.py` *(code)*
  - `tests/test_waves.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5`)*
- **Exclu :** tout autre fichier hors périmètre ci-dessus

## Ancres exactes
- `plugin/core/waves.py::is_non_code_file (~L36-L46)` — *exclure plomberie/boilerplate (`__init__.py`, `.gitignore`, `.gitattributes`, `.editorconfig`, `.shared_manifest.json`, `.svg`/`.png`/`.ico`/`.webp`) du quota code*
- `plugin/core/waves.py::validate_waves (~L309-L319)` — *rendre l'ancre hybride optionnelle pour un fichier code inexistant dans un `repo_root` résolu (avec garde anti-traversée/anti-symlink)*
- `plugin/core/waves.py::export_wave (~L447-L476)` — *ajouter `strict_blast_radius: bool = False` et le propager à `validate_waves`*
- `plugin/core/waves.py::main (~L601-L605)` — *transmettre `strict_blast_radius=args.strict_blast_radius` à `export_wave`*
- `tests/test_waves.py` — *ajouter tests unitaires `AC-1`, `AC-2`, `AC-3` sans casser les tests existants*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity-architect`), 100 % stdlib Python 3.10+, `< 800 L`/fichier `.py`, UTF-8 sans BOM, LF, zéro chemin absolu machine.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AC-1` : plomberie et assets excluent du quota `5` fichiers code, manifests structurants et `.py` métier toujours comptés.
- [ ] `AC-2` : ancre optionnelle sur création de fichier vérifiable dans `repo_root`, obligatoire sur fichier existant ou sans `repo_root`.
- [ ] `AC-3` : `gravity-architect/plugin/core/waves.py --export-wave <N> --strict-blast-radius` échoue si un appelant hors périmètre existe.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 ../gravity/scripts/sync_shared.py --check --repos gravity-architect && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir diff de `waves.py`, résumé des tests ajoutés/passés et confirmation de l'entrée `CHANGELOG.md`.
