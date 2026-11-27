# Task — `gravity` : Documentation Architecture Hexagonale & DDD pragmatique

- **Task ID :** `TASK-DOC-01b`
- **Spec ID :** `SPEC-DOC-01`
- **Spec source :** `specs/2026-11-27-hexagonal-ddd-documentation.md`
- **Acceptance Criteria Covered :** `AC-2`
- **Date / Statut :** `2026-11-27` — done *(commit `main` : `b21477e`)*
- **Vague :** `3`
- **Nom de vague :** `Documentation Hexagonal & DDD`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `main`
- **Dépendances :** `aucune`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Documenter la lecture **Domain-Driven Design (DDD)** et **Architecture Hexagonale (Ports & Adapters)** de l'écosystème Gravity dans la documentation publique de `gravity` (`docs/architecture.md`, `docs/repo-standard.md`, `docs/README.md`), en expliquant la correspondance avec l'architecture existante (*Bounded Contexts*, *Shared Kernel* `gravity_shared`, ports `SPI`, adapteurs) et la règle pragmatique KISS/YAGNI.

## Décisions figées
- **Posture pragmatique (KISS/YAGNI) :** présenter DDD & Architecture Hexagonale comme un guide d'architecture utile lorsque la complexité métier ou le nombre d'adapteurs le justifie, jamais comme une obligation lourde sur les scripts simples.
- **Zéro impact code :** aucune modification de `.py`, `plugin/rules/AGENTS.md` ou `plugin/_shared/`.
- **Liens relatifs intègres :** `plugin/scripts/validate.py --strict` vérifie tous les liens Markdown de `docs/*.md`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `docs/architecture.md` *(doc publique, 0 code)*
  - `docs/repo-standard.md` *(doc publique, 0 code)*
  - `docs/README.md` *(doc publique, 0 code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `AGENTS.md`, `plugin/rules/AGENTS.md`, `docs/{getting-started,user-journey,command-cheatsheet,troubleshooting-and-lifecycle}.md`, tout code Python.

## Ancres exactes
- `docs/architecture.md (~L70-L77)` — *ajouter `## 6. Lecture DDD & Architecture Hexagonale pragmatique` (Bounded Contexts, Shared Kernel `gravity_shared`, Ports `SPI-1..4`, Adapteurs CLI/MCP/Hooks/$GRAVITY_HOME et critères KISS/YAGNI)*
- `docs/repo-standard.md (~L55-L64)` — *ajouter un point pragmatique Hexagonal/DDD sous `## 3. Règles d'ingénierie & qualité logicielle`*
- `docs/README.md (~L16-L22)` — *actualiser la ligne descriptive de `architecture.md` pour refléter l'ajout DDD / Architecture Hexagonale*
- `CHANGELOG.md (~L1-L20)` — *ajouter une entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Travail exclusif en `git worktree` isolé sur branche dédiée à partir de `main` (zéro commit/push/tag par les workers).
- UTF-8 sans BOM, fins de ligne LF (`\n`), liens Markdown relatifs valides.
- Conservation stricte de la parité `plugin/_shared/` (`sync_shared.py --check`).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `docs/architecture.md` expose la cartographie DDD/Hexagonale de Gravity et la règle de proportionnalité KISS/YAGNI.
- [ ] `docs/repo-standard.md` et `docs/README.md` restent cohérents et sans lien cassé.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir les fichiers modifiés, le diff résumé, la confirmation `CHANGELOG.md` et la sortie exacte des 4 commandes de vérification.
