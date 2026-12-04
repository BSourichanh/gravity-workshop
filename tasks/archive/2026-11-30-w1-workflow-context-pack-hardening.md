# Task — `gravity-workflow` : Durcissement `context_pack.py` & nettoyage `swarm_wave.py`

- **Task ID :** `TASK-AUD-04`
- **Spec ID :** `SPEC-AUD-01`
- **Spec source :** `specs/2026-11-30-ecosystem-audit-hardening-and-perf.md`
- **Acceptance Criteria Covered :** `AC-5`
- **Date / Statut :** `2026-11-30` — `done`
- **Vague :** `1`
- **Nom de vague :** `Durcissement P0 Backend, SPI & Compagnons`
- **Dépôt cible :** `gravity-workflow` (`../gravity-workflow`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
`context_pack.py` (`SPEC-WF-02`) rate les plages de lignes séparées par virgule (`~L62-L81, ~L191-L205`), ignore les symboles secondaires sur une même puce, tronque `## Ancres exactes` sur les sous-titres `###`, omet les décorateurs Python dans l'extraction AST (`@dataclass`/`@property`), ne vérifie pas `dest.is_symlink()` avant écriture et peut couper un bloc ```` ``` ```` sans le refermer. Parallèlement, `swarm_wave.py` conserve l'import mort `BUILDER_HYGIENE_DIRECTIVE`, duplique `_run_git` et écrase `--verify-summary` sans clé.

## Décisions figées
- Décision 1 : Conserver `context_pack.py` `< 300 L` avec séparation stricte domaine pur / adapteur I/O.
- Décision 2 : Réutiliser `worktree_ops._run_git` dans `swarm_wave.py` et préserver 100 % de la rétrocompatibilité CLI `prepare`/`diff`/`cleanup`.

## Périmètre (`2` fichiers code `<= 5` hors tests/docs)
- **Inclus :**
  - `plugin/workflows/context_pack.py` *(code)*
  - `plugin/workflows/swarm_wave.py` *(code)*
  - `tests/test_context_pack.py` *(test, non-code)*
  - `tests/test_swarm_wave.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/workflows/patch_apply.py`, `plugin/workflows/worktree_ops.py`, `plugin/_shared/*`.

## Ancres exactes
- `plugin/workflows/context_pack.py::parse_task_anchors (~L13-L60)`, `extract_python_slices (~L115-L145)`, `build_context_pack (~L200-L235)` — supporter les plages multiples séparées par virgules et symboles secondaires par puce, remplacer `(?=\n##|\Z)` par `(?=\n## |\Z)` (ou `^## `), inclure `decorator_list` dans `start_lineno` AST, rejeter `dest.is_symlink()`, et fermer toute fence Markdown ouverte lors de la troncature par octets.
- `plugin/workflows/swarm_wave.py::_run_git (~L45-L68)` & `_parse_verify_summaries (~L390-L396, ~L554-L568)` — supprimer l'import mort `BUILDER_HYGIENE_DIRECTIVE`, déléguer `_run_git` à `worktree_ops._run_git`, et gérer proprement `--verify-summary` multi-tâches / non-écrasement.
- `tests/test_context_pack.py` — tests plages virgules, `###` dans ancres, décorateurs `@dataclass`, symlink `output_path`, fermeture fence sur troncature.
- `tests/test_swarm_wave.py` — tests `--verify-summary` multi-tâches et `_run_git`.
- `CHANGELOG.md` — entrée `[Unreleased]` en worktree.

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `"python3"` conservé.
- Tous les fichiers `plugin/**/*.py < 800 L`.
- Git & versioning réservés au chef d'orchestre uniquement.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AC-5` (`gravity-workflow`) : plages virgules, multi-symboles, `###`, décorateurs AST, anti-symlink `output_path`, fence fermée, `_run_git` dédupliqué.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
