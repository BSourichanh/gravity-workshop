# Garde-fous anti-dérive `gravity-architect` (`Spec source`, `waves.py`, `AUD-05-09`)

- **Spec ID :** `SPEC-GOV-02`
- **Date :** 2026-11-26
- **Statut :** `validated`
- **Critères d'acceptation :** `AC-2`
- **Projets impactés :** `gravity-architect` | `gravity-workshop`
- **Tasks :** [`2026-11-26-w6-architect-anti-drift-waves-guardrails.md`](../tasks/archive/2026-11-26-w6-architect-anti-drift-waves-guardrails.md)

---

## 1. Problème & Critères de succès
- **Problème (`R2`, `EC-3`, `Porte 1`, `Porte 4`):** Sur `main` (`d1dc3c9`), `core/waves.py` et `scripts/atelier_status.py` sont absents (présents uniquement sur `archive/pre-refonte-dev`), `io_utils.py::parse_artifact_file` ne reconnaît ni `Spec ID` ni `Spec source` ni `Acceptance Criteria Covered` ni les en-têtes EN, `waves.py` ne bloque pas une task sans spec `validated`, et `atelier_status.py` ne signale pas les tâches `ready` déjà couvertes ou orphelines (`AUD-05-09`).
- **Exigences & contrats couverts :** `R2`, `AC-2`, `#12`, `#15`, `EC-3`, `C9`, `C10`, `Porte 1`, `Porte 2`, `Porte 4`.
- **Résultat mesurable :**
  1. `io_utils.py` et `waves.py` portés sur `gravity-architect/refonte/socle` et durcis pour rejeter (`exit 1`) toute task active sans `Spec ID`, `Spec source` existant avec `Statut: validated`, ou `Acceptance Criteria Covered` non vide, tout en acceptant l'identifiant d'atelier lui-même (`gravity-workshop` / `workspace_root.name` / `projects_cfg.get("atelier_id")`) comme `Dépôt cible` valide dans `validate_waves` sans modifier `projects.json["projects"]`.
  2. Support bilingue FR/EN des champs Markdown de tâche et propagation optionnelle de `wave_name` dans `wave_plan_v1` (`C9`).
  3. `atelier_status.py` émet l'alerte d'hygiène `AUD-05-09` lorsqu'une task `ready` pointe sur une spec archivée/superseded ou des ancres déjà appliquées.
  4. Parité stricte entre `gravity-workshop/{specs,tasks}/_TEMPLATE.md` et `gravity-architect/plugin/templates/{spec,task}-template.md` (`_TEMPLATE_DRIFT_PAIRS` dans `delta.py`).

## 2. Capacités existantes vérifiées
- Implémentations de référence sur `archive/pre-refonte-dev` (`673a582`) : `plugin/core/io_utils.py`, `plugin/core/waves.py` (407 L), `plugin/scripts/atelier_status.py` (269 L), `plugin/core/delta.py` (`_TEMPLATE_DRIFT_PAIRS`).
- Conception M1 : [`docs/conception/01-cahier-des-charges.md`](../docs/conception/01-cahier-des-charges.md) (`#12`, `#15`, `EC-3`, `C9`, `C10`) et [`05-gouvernance-pm-et-plan-execution.md`](../docs/conception/05-gouvernance-pm-et-plan-execution.md) (§ 2 `Porte 1`, `Porte 4`).

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Portage sélectif `waves.py` + `atelier_status.py` + validation fail-closed `Spec source` dans `io_utils.py`/`waves.py`** | Déterministe, 0 dépendance, bloque toute tâche orpheline avant `/swarm` | Nécessite de maintenir la rétro-compatibilité des tests existants (`specs_dir` optionnel si appelé sans workspace) | **Retenue** |
| B — Contrôle uniquement documentaire sans rejet dans `waves.py` | Aucun code à adapter | Laisse passer des dérives IA en production | Rejetée |

## 4. Architecture retenue
- **`io_utils.py::parse_artifact_file` :** ajout des regexes `SPEC_ID_RE`, `SPEC_SOURCE_RE`, `AC_LINE_RE`, `WAVE_NAME_RE` et alias EN (`Status`, `Target project`, `Wave`, `Dependencies`, `Expected branch`, `Workflow profile`, `Exact anchors`).
- **`waves.py::validate_waves` :** conserve la règle `<= 5` fichiers code, `max 1` task/dépôt/vague, DAG sans cycle `wave(dep) < wave(task)`, ancres `::`/`~L`, reconnaît l'identifiant d'atelier (`gravity-workshop` / `workspace_root.name` / `projects_cfg.get("atelier_id")`) comme `Dépôt cible` valide (tout en gardant `projects.json["projects"]` exclusivement pour les 4 dépôts produits afin de préserver `sync_tracking.py` et `audit_ecosystem.py`), et ajoute la résolution fail-closed de `Spec source` lorsque `workspace_root`/`specs_dir` (ou `spec_map`) est fourni (`status == "validated"` requis).
- **`atelier_status.py` + `delta.py` :** ajoute le détecteur `AUD-05-09` (tâches `ready` dont la spec est `superseded`/`archived` ou obsolètes) et vérifie `_TEMPLATE_DRIFT_PAIRS`.

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity-architect.md`](../tracking/projects/gravity-architect.md) et [`docs/conception/00-INDEX.md`](../docs/conception/00-INDEX.md).
- Tous les fichiers `plugin/*.py` modifiés restent strictement `< 650` L et 100 % stdlib Python 3.10+.

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-ARCH-01` | `6` *(done)* | `gravity-architect` | [`2026-11-26-w6-architect-anti-drift-waves-guardrails.md`](../tasks/archive/2026-11-26-w6-architect-anti-drift-waves-guardrails.md) | Portage & durcissement `io_utils.py`, `waves.py` (`Spec source == validated`), `atelier_status.py` (`AUD-05-09`), `delta.py` + parité templates |
