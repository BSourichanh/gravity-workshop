# Task — `gravity-metrics` : Verrouillage Cas B `4_phases` & `/gravity-workflow` en Production

- **Task ID :** `TASK-UX-18`
- **Spec ID :** `SPEC-UX-07`
- **Spec source :** `specs/archive/2026-12-02-gravity-workflow-production-phase.md`
- **Acceptance Criteria Covered :** `AC-4`, `AC-5`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `1`
- **Nom de vague :** `W1 — Alignement 4 phases /gravity-workflow`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Dans `gravity-metrics`, `_PLAN_PROMPT_RE` dans `plugin/metrics/milestone_analyzer.py` ne reconnaît que `tasks` au pluriel (pas `/gravity-architect task`), `is_architect` dans `transcript_index.py` matche les commandes `/gravity-architect` nues/consultatives, `is_4_phases` peut encore se déclencher sans `/gravity-architect <sujet>` préalable (ce qui fausse les benchmarks), et un `USER_INPUT` `/gravity-workflow` non consultatif en session 4 phases n'ancre pas `first_prod_step` avant `edit_file`/`swarm`/`run_workflow`. Il faut appliquer le verrouillage strict **Cas B** tout en préservant le mode `2_phases` autonome et la limite `< 800 L` sur `milestone_analyzer.py` (`792 L`) et `transcript_index.py` (`767 L`).

## Décisions figées
- Décision 1 (`AC-4`) : Dans `transcript_index.py::_get_transcript_index`, durcir `is_architect = is_gravity and clean_prompt.lower().startswith("/gravity-architect")` (exclut nu et consultatifs) et exposer `"is_workflow": is_gravity and clean_prompt.lower().startswith("/gravity-workflow")` sur `USER_INPUT`.
- Décision 2 (`AC-4`, Cas B) : Dans `milestone_analyzer.py`, étendre `_PLAN_PROMPT_RE` à `(?:handoff|tasks?|plan)`, verrouiller **`is_4_phases = has_architect`** (aucune session sans `/gravity-architect <sujet>` non consultatif ne bascule en `4_phases`), inclure `e.get("is_workflow")` dans `tool_prod_steps`, et borner `Planification`/`Production` à `step_index >= first_arch_step` lorsque `first_arch_step is not None`.
- Décision 3 (`AC-5`) : Modifications strictement minimales garantissant `transcript_index.py < 800 L` et `milestone_analyzer.py < 800 L`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/metrics/transcript_index.py` *(code)*
  - `plugin/metrics/milestone_analyzer.py` *(code)*
  - `tests/test_session_continuity_and_phases.py` *(test, non-code)*
  - `tests/test_capture_start_and_pending.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/scripts/dashboard_provider.py`, `plugin/hooks/*`, `plugin/_shared/`.

## Ancres exactes
- `plugin/metrics/transcript_index.py::_get_transcript_index (~L330-L413)` — *durcir `is_architect = is_gravity and clean_prompt.lower().startswith("/gravity-architect")` (exclut `/gravity-architect` nu/consultatif), calculer `is_workflow = is_gravity and clean_prompt.lower().startswith("/gravity-workflow")` sur `USER_INPUT`, et exposer `"is_workflow": is_workflow` dans chaque entrée indexée (conserver `< 800 L`, actuellement `767 L`)*
- `plugin/metrics/milestone_analyzer.py::_PLAN_PROMPT_RE (~L37-L40)` — *étendre `(?:handoff|tasks|plan)` en `(?:handoff|tasks?|plan)` pour reconnaître `/gravity-architect task` au singulier*
- `plugin/metrics/milestone_analyzer.py::_analyze_milestones_window (~L249-L309)` — *verrouiller **`is_4_phases = has_architect`** (Cas B : aucune session sans `/gravity-architect <sujet>` non consultatif ne bascule en `4_phases`, libère 3 lignes), inclure `e.get("is_workflow")` dans `tool_prod_steps`, et filtrer les steps de `Planification`/`Production` sur `step_index >= first_arch_step` lorsque `first_arch_step is not None` (sans altérer le repli `2_phases` autonome de `test_lifecycle_and_ux_v050.py:251`, et conserver `< 800 L`, actuellement `792 L`)*
- `tests/test_session_continuity_and_phases.py (~L304-L425)` — *ajouter tests vérifiant : (a) session 4 phases `/gravity-architect spec ...` -> `/gravity-architect task ...` (singulier) -> `/gravity-workflow ...` (avec appel LLM avant `edit_file`) ventile `Planification` dès `task` et `Production` dès `/gravity-workflow` ; (b) session avec `/gravity-workflow`, `swarm`, `update_steps` ou `/gravity-architect status` **sans** `/gravity-architect <sujet>` ne déclenche jamais `4_phases` (`is_4_phases=False`, repli `2_phases`) ; (c) steps antérieurs à `/gravity-architect <sujet>` ne déclenchent pas `Planification`/`Production`*
- `tests/test_capture_start_and_pending.py::test_ac4_pending_surfaces_all_active_captures_in_conception_ro (~L79-L83)` — *mettre à jour l'attendu de `ac400003` `/gravity-architect audit ro` de `"Conception"` à `"Production"` car `audit` est consultatif sous Cas B*
- `CHANGELOG.md` — *entrée `Fixed` sous `## [Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM / LF, `plugin/**/*.py < 800 L` (`transcript_index.py` et `milestone_analyzer.py` impérativement `< 800` lignes), 0 modification de `dashboard_provider.py`, `hooks/` ou `_shared/`, `git` réservé au chef d'orchestre.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AC-4` : `is_architect` durci, `is_workflow` indexé, `is_4_phases = has_architect` (Cas B strict), `/gravity-architect task` singulier reconnu en `Planification`, `/gravity-workflow` non consultatif ancre `first_prod_step` en 4 phases, steps antérieurs à `first_arch_step` exclus, mode `2_phases` préservé.
- [ ] `AC-5` : `transcript_index.py < 800 L`, `milestone_analyzer.py < 800 L`, 100 % des tests unitaires verts.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur (`python3` sous Linux/macOS, `python` sous Windows) :
  ```bash
  python3 ../gravity/scripts/sync_shared.py --check --repos gravity-metrics
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications, nombre de lignes des fichiers modifiés et confirmation de l'entrée `CHANGELOG.md`.
