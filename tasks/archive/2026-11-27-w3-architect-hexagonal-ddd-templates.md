# Task — `gravity-architect` : Enrichissement pragmatique des gabarits Spec & Audit

- **Task ID :** `TASK-DOC-01c`
- **Spec ID :** `SPEC-DOC-01`
- **Spec source :** `specs/2026-11-27-hexagonal-ddd-documentation.md`
- **Acceptance Criteria Covered :** `AC-3`, `AC-5`
- **Date / Statut :** `2026-11-27` — done *(commit `main` : `4053ef5`)*
- **Vague :** `3`
- **Nom de vague :** `Documentation Hexagonal & DDD`
- **Dépôt cible :** `gravity-architect` (../gravity-architect)
- **Branche attendue :** `main`
- **Dépendances :** `aucune`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Enrichir avec parcimonie les gabarits `plugin/templates/spec-template.md` et `plugin/templates/audit-code-template.md` de `gravity-architect` afin que les conceptions et audits de code vérifient l'isolation domaine / ports / adapteurs lorsque la complexité le justifie, tout en restant alignés byte-à-byte avec `gravity-workshop`.

## Décisions figées
- **Texte exact `plugin/templates/spec-template.md` sous `## 4. Architecture retenue` (~L24-L26) :**
  `*Flux, contrats de données, cas limites, comportement fail-closed et plan de tests. Si le domaine métier est riche ou multi-adapteurs, expliciter les frontières (domaine / ports / adapteurs) sans sur-ingénierie (KISS/YAGNI).*`
- **Texte exact `plugin/templates/audit-code-template.md` sous `## 2. Qualité d'ingénierie (KISS / YAGNI / DRY / SOLID / CUPID)` (~L16-L19), ajouter comme 3e puce :**
  `- **Frontières domaine & découplage (Hexagonal / DDD pragmatique) :** *Si le domaine est complexe ou multi-adapteurs, séparation domaine / ports / adapteurs vérifiée sans sur-ingénierie sur les scripts simples.*`
- **Zéro impact code :** aucun script Python, règle `AGENTS.md`, ni `plugin/_shared/` modifié.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/templates/spec-template.md` *(template plugin, 0 code)*
  - `plugin/templates/audit-code-template.md` *(template plugin, 0 code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `AGENTS.md`, `plugin/rules/AGENTS.md`, `plugin/scripts/`, `plugin/core/`, `plugin/_shared/`.

## Ancres exactes
- `plugin/templates/spec-template.md (~L24-L26)` — *remplacer la ligne d'aide sous `## 4. Architecture retenue` par le texte exact figé*
- `plugin/templates/audit-code-template.md (~L16-L19)` — *ajouter la 3e puce `Frontières domaine & découplage` dans `## 2. Qualité d'ingénierie`*
- `CHANGELOG.md (~L1-L20)` — *ajouter une entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Travail exclusif en `git worktree` isolé sur branche dédiée à partir de `main` (zéro commit/push/tag par les workers).
- UTF-8 sans BOM, fins de ligne LF (`\n`), parité stricte `plugin/_shared/`.
- Ne pas introduire de contrainte bloquante contraire à KISS/YAGNI.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `plugin/templates/spec-template.md` et `plugin/templates/audit-code-template.md` intègrent exactement les formulations figées (UTF-8 sans BOM, LF).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 ../gravity/scripts/sync_shared.py --check --repos gravity-architect && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir les fichiers modifiés, la confirmation de la parité textuelle attendue pour `TASK-DOC-01a`, la confirmation `CHANGELOG.md` et les résultats exacts des 4 commandes.
