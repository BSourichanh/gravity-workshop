# Task — `gravity-workflow` : Typage `[EXTRACTED]` / `[INFERRED]` dans `context_pack.py`

- **Task ID :** `TASK-AST-02`
- **Spec ID :** `SPEC-AST-01`
- **Spec source :** `specs/2026-12-01-ast-code-graph-and-blast-radius.md`
- **Acceptance Criteria Covered :** `AC-4, AC-5`
- **Date / Statut :** `2026-12-01` — `done`
- **Vague :** `1`
- **Nom de vague :** `AST Code Graph, Blast Radius & Context Confidence`
- **Dépôt cible :** `gravity-workflow` (../gravity-workflow)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Actuellement, `plugin/workflows/context_pack.py` extrait des tranches de code via `ast.parse` ou plages de lignes brutes sans indiquer au worker si l'extrait est prouvé structurellement par l'AST ou s'il repose sur un repli heuristique/dynamique. L'objectif est d'annoter chaque section du Context Pack avec `[EXTRACTED]` ou `[INFERRED]` sans casser la compatibilité existante ni dépasser le budget de `24 000` octets UTF-8.

## Décisions figées
- Décision 1 : `[EXTRACTED]` qualifie les tranches Python dont les symboles/imports sont résolus via `ast.parse` sans appel dynamique suspect dans les nœuds extraits.
- Décision 2 : `[INFERRED]` qualifie les tranches reposant uniquement sur des plages `~L` brutes, un repli `SyntaxError`, un fichier non-Python, ou contenant des appels dynamiques (`getattr`, `setattr`, `importlib.import_module`, `__import__`, `subprocess.*`, `eval`, `exec`).
- Décision 3 : conserver la signature et le comportement rétrocompatible de `extract_python_slices` (introduire un helper structuré dédié pour la provenance si besoin) et préserver les garde-fous anti-traversal, anti-symlink et la troncature Markdown sûre à `max_bytes <= 24 000`.

## Périmètre (`1 <= 5` fichier code hors tests/docs)
- **Inclus :**
  - `plugin/workflows/context_pack.py` *(code)*
  - `tests/test_context_pack.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** toute modification de `gravity-architect` ou `gravity_shared`.

## Ancres exactes
- `plugin/workflows/context_pack.py::extract_python_slices (~L140-L182)` — *identifier la provenance `[EXTRACTED]` vs `[INFERRED]` (imports/symboles AST vs plages `~L` brutes, `SyntaxError`, appels dynamiques)*
- `plugin/workflows/context_pack.py::build_context_pack (~L237-L288)` — *rendu du badge `[EXTRACTED]` / `[INFERRED]` par section + légende 1 ligne, respect strict `max_bytes <= 24 000` octets*
- `tests/test_context_pack.py` — *tests unitaires `[EXTRACTED]` vs `[INFERRED]`, appels dynamiques, `SyntaxError`, non-Python, plafond `24 000` octets*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % bibliothèque standard Python 3.10+, UTF-8 sans BOM, fins de ligne LF.
- `plugin/workflows/context_pack.py` reste bien en deçà du seuil `800` lignes.
- Zéro `git commit`, `git push` ou `git tag` depuis le worktree / worker.

## Critères d'acceptation & Vérifications obligatoires
- [ ] Les sections issues d'ancres symboles AST valides sans appel dynamique portent `[EXTRACTED]`.
- [ ] Les sections sur plages `~L` seules, `SyntaxError`, non-Python ou contenant des appels dynamiques portent `[INFERRED]`.
- [ ] Le fichier généré reste `<= 24 000` octets UTF-8 et referme proprement ses fences Markdown en cas de troncature.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 plugin/scripts/test_unit.py && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
