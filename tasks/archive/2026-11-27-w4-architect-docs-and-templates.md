# Task — `gravity-architect` : Nettoyage `handoff`, découplage templates et bascule `dev`

- **Task ID :** `TASK-DOC-02c`
- **Spec ID :** `SPEC-DOC-02`
- **Spec source :** `specs/2026-11-27-docs-consistency-and-dev-alignment.md`
- **Acceptance Criteria Covered :** `AC-3`
- **Date / Statut :** `2026-11-27` — done *(commit `dev` : `04c823a`)*
- **Vague :** `4`
- **Nom de vague :** `Alignement documentaire & bascule dev`
- **Dépôt cible :** `gravity-architect` (../gravity-architect)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-27-w1-architect-spi-health-and-p1`
- **Profil workflow :** `quick`

---

## Contexte & Objectif
Éliminer les derniers reliquats `handoff` dans les documents/gabarits actifs de `gravity-architect` (`CODE-02-10`), découpler `plugin/templates/spec-template.md` et `plugin/templates/task-template.md` de `gravity-workshop` (`00-INDEX.md`, `refonte/socle` -> `dev`), et garantir la parité byte-à-byte exacte avec `gravity-workshop/{specs,tasks}/_TEMPLATE.md` (`TASK-DOC-02a`).

## Décisions figées
- Décision 1 (Parité byte-à-byte stricte avec `TASK-DOC-02a`) :
  - `plugin/templates/spec-template.md` (`L28`) : remplacer exactement par :
    `- Contrôle effectué contre les fiches projet dans [\`tracking/projects/\`](../tracking/projects/_TEMPLATE.md) et la documentation d'architecture de l'atelier.`
  - `plugin/templates/task-template.md` : `L11` -> `- **Branche attendue :** \`dev\`` ; `L12` -> `- **Dépendances :** \`aucune\` *(stems exacts de tasks actives dans \`tasks/\`, ex. \`YYYY-MM-DD-w1-<repo>-<slug>\`)*` ; `L37` -> `- *(Reprendre les invariants exacts du dépôt cible : branche \`dev\`, conventions Git, 100 % stdlib Python 3.10+, UTF-8/LF, tests et validations obligatoires.)*`.
- Décision 2 : `plugin/rules/AGENTS.md` est verrouillé à `<= 513` octets par `tests/test_core_structure.py:L129` et `tests/test_init_and_install.py:L1069`. Remplacer `handoff` par `task` à `L3` réduit sa taille à `510` octets (strictement conforme).
- Décision 3 : Conserver les mentions historiques de `handoff` dans les sections passées de `CHANGELOG.md` (`[0.1.0]`..`[0.4.0]`) et n'ajouter que l'entrée `[Unreleased]` en worktree.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `AGENTS.md`, `plugin/rules/AGENTS.md`, `plugin/templates/spec-template.md`, `plugin/templates/task-template.md`, `plugin/templates/impact-template.md` *(docs/templates `.md`, 0 fichier code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** tout fichier `.py` ou `.json` (déjà traités en Vague 1 par `TASK-ARCH-02a`).

## Ancres exactes
- `AGENTS.md (~L4)` — *remplacer `handoffs` par `tasks` (`<= 2 500` o)*
- `plugin/rules/AGENTS.md (~L3)` — *remplacer `handoff` par `task` (`<= 513` o strict)*
- `plugin/templates/spec-template.md (~L28)` — *retirer couplage `00-INDEX.md` en parité exacte avec `TASK-DOC-02a`*
- `plugin/templates/task-template.md (~L11-L12, ~L37)` — *basculer `refonte/socle` -> `dev` et exemple générique en parité exacte avec `TASK-DOC-02a`*
- `plugin/templates/impact-template.md (~L18)` — *remplacer `handoffs/` par `tasks/`*
- `CHANGELOG.md (~L8-L15)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, `AGENTS.md <= 2 500` o, `plugin/rules/AGENTS.md <= 513` o strict, UTF-8 sans BOM, LF, `_shared/` intact.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `0` reliquat `handoff`, `refonte/socle` ou `00-INDEX.md` dans `AGENTS.md`, `plugin/rules/AGENTS.md` et `plugin/templates/*.md`.
- [ ] Parité byte-à-byte exacte avec `gravity-workshop/{specs,tasks}/_TEMPLATE.md`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 ../gravity/scripts/sync_shared.py --check --repos gravity-architect && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, taille en octets de `plugin/rules/AGENTS.md`, résultat exact des vérifications et confirmation `CHANGELOG.md`.
