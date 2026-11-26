# Alignement renommage `gravity-studio` -> `gravity-workshop` (v1)

- **Date :** 2026-11-26
- **Statut :** `superseded` *(archivé M2 `TASK-WS-01` — absorbé dans `SPEC-WS-01` (`TASK-WS-01`), `SPEC-CORE-01`/`02` (`TASK-CORE-01b`, `TASK-CORE-04`), `SPEC-MET-01` (`TASK-MET-03a`) et `SPEC-WF-01` (`TASK-WF-04c`))*
- **Projets impactés :** `gravity` | `gravity-metrics` | `gravity-workflow`
- **Tasks :** absorbé dans `TASK-WS-01` (M2), `TASK-CORE-01b`/`04` (M4), `TASK-MET-03a` & `TASK-WF-04c` (M5)

---

## 1. Problème & Critères de succès
L'atelier de conception multi-projets a été renommé de `gravity-studio` vers `gravity-workshop` (`BSourichanh/gravity-workshop`). Les dépôts suivis (`../gravity`, `../gravity-metrics`, `../gravity-workflow`) contiennent encore `110` références à `gravity-studio` / `-studio` dans leur documentation, la classification `atelier` vs `code` et les evals `[manual]`.

### Critères de succès mesurables
1. **Résolution & classification atelier :** `gravity` (providers + UI MCP) et `gravity-metrics` (`workspace_resolver.py`) reconnaissent `gravity-workshop` / `*-workshop` en priorité tout en conservant la rétrocompatibilité `gravity-studio` / `*-studio` pour les sessions et archives existantes.
2. **Documentation & evals alignés :** `AGENTS.md`, `README.md`, `docs/*` et les cas `[manual]` (`CASE-13..17`, parité stricte `plugin/evals/cases.json` ↔ `workspace-template/.agents/gravity-workflow/evals/cases.json`) utilisent `gravity-workshop`.
3. **Zéro régression :** `validate.py --strict`, `agy plugin validate ./plugin --strict` et `unittest` verts à 100 % sur les 3 dépôts cibles.

---

## 2. Capacités existantes vérifiées
- `gravity-architect` (`../gravity-architect`) ne contient aucune référence hardcodée à `gravity-studio` (`0` hit) : aucune modification requise.
- Les détecteurs d'atelier vérifient déjà partiellement `projects.json` / `specs/` sur disque ; l'ajout de `-workshop` / `gravity-workshop` étend proprement la détection nominale sans casser les anciennes données `$GRAVITY_HOME/metrics/` ni les tests historiques.

---

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| A — Bascule vers `gravity-workshop` avec rétrocompatibilité `*-studio` | Zéro rupture sur historique métriques/audits existant | 1 condition supplémentaire (`-workshop` \|\| `-studio`) | **Retenue** |
| B — Remplacement strict sans rétrocompatibilité `*-studio` | Code minimal | Casse le classement des anciennes sessions `gravity-studio` | Rejetée |

---

## 4. Architecture & Ancres exactes par dépôt

### `gravity` (`../gravity`, 63 hits)
- **Docs :** `AGENTS.md (~L4)`, `README.md (~L9)`, `docs/README.md (~L18, ~L29)`, `docs/architecture.md (~L18-L20)`, `docs/repo-standard.md (~L73)`, `docs/roadmap.md (~L6)`, `docs/user-journey.md (~L28, ~L47-L48)`.
- **Code (supporter `gravity-workshop` / `-workshop` + rétrocompat `gravity-studio` / `-studio`) :**
  - `plugin/dashboard/providers/live_provider.py::_classify_workspace_kind (~L109-L117)`
  - `plugin/dashboard/providers/metrics_provider.py::_infer_workspace_kind (~L237-L244)`
  - `plugin/mcp/ui/charts_js.py (~L149)`
  - `plugin/mcp/ui/metrics_views_js.py (~L184, ~L293, ~L314, ~L602)`
- **Tests :** `tests/test_dashboard_providers.py`, `tests/test_live_and_metrics_actions.py`, `tests/test_mcp_server.py`, `tests/test_metrics_provider_pending.py`, `tests/test_ui_live_and_charts.py`.

### `gravity-metrics` (`../gravity-metrics`, 31 hits)
- **Doc :** `README.md (~L86)` (`non-studio` -> `non-atelier` / `non-workshop`).
- **Code (ajouter `"gravity-workshop"` + rétrocompat `"gravity-studio"` / `-studio`) :**
  - `plugin/metrics/workspace_resolver.py::KNOWN_GRAVITY_REPOS (~L14-L20)`
  - `plugin/metrics/workspace_resolver.py (~L284)`
- **Tests :** `tests/test_technical_and_workspace.py` (couvrir `gravity-workshop` en conservant la couverture rétrocompat `gravity-studio`).

### `gravity-workflow` (`../gravity-workflow`, 16 hits)
- **Doc :** `docs/evals-and-learning.md (~L21)`.
- **Evals (parité octet pour octet) :** `plugin/evals/cases.json (~L182-L244)` et `workspace-template/.agents/gravity-workflow/evals/cases.json (~L182-L244)`.

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`gravity.md`](../../tracking/projects/gravity.md), [`gravity-metrics.md`](../../tracking/projects/gravity-metrics.md) et [`gravity-workflow.md`](../../tracking/projects/gravity-workflow.md) :
  - Branches `dev` uniquement, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF `\n`, budgets `SKILL.md` / `AGENTS.md` respectés.
  - Après implémentation, mettre à jour [`tracking/projects/gravity-workflow.md`](../../tracking/projects/gravity-workflow.md) (`[manual] workshop`).

---

## 6. Découpage en tasks (vagues à créer après validation)
1. `gravity` (`<= 4` fichiers code + docs + tests) — support `-workshop` + rétrocompat `-studio` et alignement docs.
2. `gravity-metrics` (`1` fichier code + doc + tests) — support `gravity-workshop` + rétrocompat `gravity-studio` dans `workspace_resolver.py`.
3. `gravity-workflow` (`0` fichier code + doc + evals) — alignement `docs/evals-and-learning.md` et parité `cases.json`.
