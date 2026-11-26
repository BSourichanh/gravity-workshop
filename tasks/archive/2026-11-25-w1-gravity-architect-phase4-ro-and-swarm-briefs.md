# Task — `gravity-architect` : `waves.py` multi-dépôts, RO Phase 4 (`CHANGELOG.md`) & briefs `/swarm`

- **Vague :** `1`
- **Dépôt cible :** `gravity-architect` (`../gravity-architect`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-audit-05-remediation.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Lors de l'audit `#05`, la racine a édité directement `../gravity*/CHANGELOG.md` en Phase 4 (`AUD-05-04`) faute d'inclusion dans les `target_files` des builders worktree, les workers `/swarm` n'ont pas reçu le hook `SessionStart` Caveman (`AUD-05-05`), et le `dip-reviewer` a deviné des noms de tasks inexistants tout en utilisant `rg` absent (`AUD-05-06`). De plus, `core/waves.py` bloque à tort plusieurs tasks d'une même vague ciblant un même nom de fichier (`CHANGELOG.md`) dans des dépôts différents car `wave_file_owner` n'inclut pas `target_proj`.

## Décisions figées
- Décision 1 : Dans `plugin/core/waves.py::validate_waves`, scoper `wave_file_owner` par `(raw_wave, target_proj, nf)` (`dict[tuple[int, str, str], str]`) pour autoriser les fichiers homologues (`CHANGELOG.md`, `README.md`) entre dépôts distincts d'une même vague tout en conservant la collision intra-dépôt.
- Décision 2 : Expliciter dans `plugin/templates/task-template.md` et `references/workflows-and-hygiene.md` que `CHANGELOG.md` doit figurer dans `## Périmètre` / `target_files` des tasks (fichier non-code, hors plafond `<= 5` fichiers code) et être produit par les builders en worktree afin d'interdire toute édition directe `CHANGELOG.md` depuis la racine en Phase 4.
- Décision 3 : Documenter dans `references/workflows-and-hygiene.md` les consignes `/swarm` : inclure une directive Caveman 1 ligne dans chaque `brief`, transmettre les chemins exacts des `tasks/*.md` au `reviewer`, préférer `grep -rn` sur Linux/POSIX, et tester `wave_runner.py` via son harnais AST (`PyCF_ALLOW_TOP_LEVEL_AWAIT`).
- Décision 4 : Ne pas modifier `SKILL.md` (`5 910 / 6 000 o`), `plugin/templates/AGENTS.md` (`2 481 / 2 500 o`), ni `plugin/rules/AGENTS.md` (`<= 513 o`) pour préserver les budgets D4.
- Décision 5 : Mettre à jour `tests/test_waves.py::test_target_files_collision_normalizes_anchors_and_prefixes` en collision intra-dépôt (`target_project="alpha"` pour `t1` et `t2`), et ajouter un test vérifiant que `alpha` et `beta` peuvent tous deux cibler `CHANGELOG.md` en Vague 1 sans collision ni consommation du quota `<= 5` fichiers code.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus (`1` fichier code + templates/docs + test + `CHANGELOG.md`) :**
  - `plugin/core/waves.py`
  - `plugin/templates/task-template.md`
  - `plugin/skills/gravity-architect/references/workflows-and-hygiene.md`
  - `tests/test_waves.py`
  - `CHANGELOG.md`
- **Exclu :** `plugin/skills/gravity-architect/SKILL.md` (`5 910 / 6 000 o`), `plugin/templates/AGENTS.md` (`2 481 / 2 500 o`), `plugin/rules/AGENTS.md` (`<= 513 o`).

## Ancres exactes
- `plugin/core/waves.py::validate_waves (~L114-L116, ~L157-L166)` — *clé `wave_file_owner` = `(raw_wave, target_proj, nf)` (`dict[tuple[int, str, str], str]`)*
- `plugin/templates/task-template.md (~L20-L39)` — *mentionner `CHANGELOG.md` non-code en `## Périmètre` et adapter l'exemple vérifs multi-OS / `python3`*
- `plugin/skills/gravity-architect/references/workflows-and-hygiene.md (~L7-L15, ~L37-L46, ~L69-L73)` — *ajouter RO strict Phase 4 (`CHANGELOG.md` en worktree), directive Caveman 1 ligne `/swarm`, chemins exacts `tasks/*.md` au `reviewer` et `grep -rn` Linux*
- `tests/test_waves.py::test_target_files_collision_normalizes_anchors_and_prefixes (~L101-L120)` — *passer `t1`/`t2` sur `target_project="alpha"` (collision intra-dépôt) et ajouter test `CHANGELOG.md` multi-dépôts Vague 1 non-code sans collision*
- `CHANGELOG.md` — *ajouter entrée sous `[Unreleased]`*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3, `plugin/core/waves.py <= 650` lignes, budgets stricts (`SKILL.md <= 6 000 o`, `rules/AGENTS.md <= 513 o`, `templates/AGENTS.md <= 2 500 o`), UTF-8 LF sans BOM.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `validate_waves` autorise `CHANGELOG.md` (ou tout fichier homologue) entre dépôts distincts sur une même vague tout en rejetant les collisions intra-dépôt.
- [ ] `task-template.md` et `workflows-and-hygiene.md` couvrent `CHANGELOG.md` worktree, Caveman 1 ligne `/swarm`, chemins exacts `reviewer` et `grep -rn`.
- [ ] `test_waves.py` valide la non-collision multi-dépôts sur `CHANGELOG.md` avec `5` fichiers code sans dépassement du plafond.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir les fichiers modifiés, le résumé des tests ajoutés/passés, le résultat exact des vérifications et la confirmation de l'entrée `CHANGELOG.md`.
