# Task — `gravity-metrics` : Mode continu & ventilation d'activité step-by-step

- **Task ID :** `TASK-UX-30`
- **Spec ID :** `SPEC-UX-10`
- **Spec source :** `specs/2026-12-02-gravity-field-reliability.md`
- **Acceptance Criteria Covered :** `AC-2`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `2`
- **Nom de vague :** `Backends Dual Mode, .md RO & Worktrees`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-02-w1-metrics-reopen-and-cli-json`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Implémenter le mode dual `session_mode: "cycle" | "continuous"` côté moteur `gravity-metrics` : lorsqu'une session est continue (`/goal`, échanges pairs Diaulos actifs ou flag explicite `--continuous`/`--no-phases`), remplacer le découpage mono-intervalle `first_*_step` par une ventilation d'activité step-by-step sans verrou monotone.

## Décisions figées
- Extraire la logique dans un nouveau module dédié `plugin/metrics/continuous_phases.py` afin de garder `milestone_analyzer.py` strictement `< 800 L`.
- Détection auto du mode `"continuous"` : explicite (`session_mode="continuous"` / `--no-phases` / `--full` sans `/gravity-architect`), ou présence de `/goal`, ou échanges Diaulos actifs (`<bridge-message>` / `bridge.py send`) sans cycle `/gravity-architect` séquentiel unique.
- En mode `"continuous"`, chaque step attribue ses tokens, appels LLM et durée active à l'une des 4 activités (`conception`, `planification`, `production`, `validation`) d'après les outils, chemins écrits et sous-agents du step — sans ordre imposé ni frontière `first_*_step`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/continuous_phases.py` *(code, nouveau module)*
  - `plugin/metrics/milestone_analyzer.py` *(code)*
  - `plugin/metrics/collector.py` *(code)*
  - `tests/test_continuous_phases.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/metrics/{lifecycle,store,transcript_index,markdown_report}.py`, `plugin/scripts/*`.

## Ancres exactes
- `plugin/metrics/milestone_analyzer.py::_analyze_milestones_window (~L235-L350)` & `_compute_session_milestones (~L408-L435)` — *dispatch léger (`<= 15 L`) vers `continuous_phases.py` quand `session_mode == "continuous"` (garder `< 800 L`)*
- `plugin/metrics/collector.py::collect_run_metrics (~L143)`, `_compute_session_milestones (~L471)` & payload `(~L543)` — *propager `session_mode` et la ventilation continue*
- `tests/test_continuous_phases.py` — *couverture unitaire (auto-détection `/goal` & Diaulos, ventilation sans verrou monotone, conservation du mode `"cycle"` sur lots classiques)*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `"python3"`, `milestone_analyzer.py < 800 L`, rétrocompatibilité totale des entrées `history.jsonl` existantes.
- Ne pas exécuter `git commit`/`git push` depuis le worktree.

## Critères d'acceptation & Vérifications obligatoires
- [ ] En mode `"cycle"`, le comportement existant des 4 phases séquentielles est 100 % préservé.
- [ ] En mode `"continuous"`, une session alternant conception → code → validation → conception → code ventile chaque step vers la bonne activité sans écraser les retours arrière.
- [ ] `milestone_analyzer.py` reste `< 800` lignes.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `milestone_analyzer.py`, résumé des tests ajoutés/passés, résultat exact des validations et confirmation de l'entrée `CHANGELOG.md`.
