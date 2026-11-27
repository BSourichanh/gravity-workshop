# Task — `gravity` : Exposition des 4 phases et progression dans `live_provider`

- **Task ID :** `TASK-UX-05`
- **Spec ID :** `SPEC-UX-01`
- **Spec source :** `specs/2026-11-27-dashboard-ux-phases-auto-metrics.md`
- **Acceptance Criteria Covered :** `AC-3`
- **Date / Statut :** `2026-11-27` — `done`
- **Vague :** `2`
- **Nom de vague :** `Filet auto-clôture, analytics tokens & phases Live`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
En session Live, `gravity/plugin/dashboard/providers/live_provider.py` et `live_progress.py` n'exposent pas la progression des 4 phases du cycle (`conception`, `planification`, `production`, `validation`) ni la répartition des tokens/agents par phase. Ce lot enrichit `live_progress.py` et `live_provider.py` tout en restant rétrocompatible et sous le plafond `MAX_PAYLOAD_BYTES = 450_000`.

## Décisions figées
- Ajouter un calcul léger des 4 phases (`build_live_phases`) dans `live_progress.py` à partir de l'état `workflow`/`architect` et des signaux transcript/agents déjà collectés (`conception`, `planification`, `production`, `validation`, avec `status`, `tokens`, `useful_tokens`, `agents`, `duration_s`).
- Attacher `phase` à chaque entrée agent (`_build_agent_entry`) et exposer `phases` + `current_phase` dans `selected_session` / `workflow` retournés par `get_live_session_state`.
- Conserver `build_live_progress` (`"0/0"` par défaut) intact pour ne casser aucun contrat existant.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/live_progress.py` *(code)*
  - `plugin/dashboard/providers/live_provider.py` *(code)*
  - `tests/test_live_phases.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `mcp/ui/*.py` (traités en Vague 3), `mcp/server.py`, `_shared/`.

## Ancres exactes
- `plugin/dashboard/providers/live_progress.py::build_live_progress (~L439-L474)` — *ajouter `build_live_phases` pour les 4 phases sans modifier la signature de `build_live_progress`*
- `plugin/dashboard/providers/live_provider.py::_build_agent_entry (~L247-L268)` — *attribuer `phase` (`conception|planification|production|validation`) par agent*
- `plugin/dashboard/providers/live_provider.py::get_live_session_state (~L489-L613)` — *exposer `phases` et `current_phase` dans le payload Live et inclure leur signature*
- `tests/test_live_phases.py` — *tests unitaires `build_live_phases`, attribution phase par agent et budget `450_000` B*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, zéro `git commit`/`push`/`tag` par le builder/worker.
- 100 % bibliothèque standard Python 3.10+, UTF-8 sans BOM, LF.
- Respect du plafond `MAX_PAYLOAD_BYTES = 450_000` via `enforce_payload_budget` et du mode strict lecture seule des providers.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `get_live_session_state` expose `phases` (4 étapes ordonnées) et `current_phase`, ainsi que `phase` par agent.
- [ ] `build_live_progress` conserve son comportement par défaut (`"0/0"` hors vague active).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && python3 -m unittest discover -s tests -v
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
