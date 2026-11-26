# Task — `gravity-architect` : Garde-fous anti-dérive `waves.py`, `Spec source` & `AUD-05-09`

- **Task ID :** `TASK-ARCH-01`
- **Spec ID :** `SPEC-GOV-02`
- **Spec source :** `specs/2026-11-26-spec-gov-02-architect-anti-drift-guardrails.md`
- **Acceptance Criteria Covered :** `AC-2`
- **Date / Statut :** `2026-11-26` — `ready`
- **Vague :** `6`
- **Nom de vague :** `M2/M4 Garde-fous Architect`
- **Dépôt cible :** `gravity-architect` (../gravity-architect)
- **Branche attendue :** `refonte/socle`
- **Dépendances :** `aucune` *(M2 `TASK-WS-02` done)*
- **Profil workflow :** `deep`

---

## Contexte & Objectif
Porter `plugin/core/waves.py` et `plugin/scripts/atelier_status.py` depuis `archive/pre-refonte-dev` (`673a582`) sur `gravity-architect/refonte/socle`, durcir `io_utils.py::parse_artifact_file` (extraction `Spec ID`, `Spec source`, `Acceptance Criteria Covered`, `wave_name` et en-têtes bilingues FR/EN) et `waves.py::validate_waves` (vérification fail-closed que `Spec source` existe et a `status == validated`, tout en reconnaissant l'identifiant d'atelier `gravity-workshop` / `workspace_root.name` / `projects_cfg.get("atelier_id")` comme `Dépôt cible` valide sans l'ajouter à `projects.json["projects"]`), ajouter la détection `AUD-05-09` dans `atelier_status.py`, et aligner `plugin/templates/{spec,task}-template.md` avec `gravity-workshop`.

## Décisions figées
- Décision 1 : Conserver la compatibilité stricte avec les tests `test_waves.py` / `test_hooks_and_status.py` de `dev` tout en rendant la validation `Spec source` active dès qu'un contexte workspace/`specs_dir` est disponible (et activable par paramètre explicite).
- Décision 2 : Parité octet-pour-octet entre `gravity-architect/plugin/templates/{spec,task}-template.md` et `gravity-workshop/{specs,tasks}/_TEMPLATE.md` (`_TEMPLATE_DRIFT_PAIRS` dans `delta.py`).
- Décision 3 : `waves.py::validate_waves` accepte l'identifiant d'atelier lui-même (`gravity-workshop`, `workspace_root.name` ou `projects_cfg.get("atelier_id")`) comme `Dépôt cible` valide pour les tâches de gouvernance atelier (`TASK-WS-03`), tout en maintenant `projects.json["projects"]` strictement réservé aux 4 dépôts produits afin de ne pas perturber `sync_tracking.py` ni `audit_ecosystem.py`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/core/io_utils.py` *(code, 1/5)*
  - `plugin/core/waves.py` *(code, 2/5)*
  - `plugin/scripts/atelier_status.py` *(code, 3/5)*
  - `plugin/core/delta.py` *(code, 4/5)*
  - `plugin/templates/spec-template.md`, `plugin/templates/task-template.md` *(templates `.md`, non-code)*
  - `tests/test_waves.py`, `tests/test_hooks_and_status.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` en worktree)*
- **Exclu :** `install.py` / `validate.py` / `pre_invocation_architect.py` (`TASK-ARCH-02`), `dashboard_provider.py` (`TASK-ARCH-03b`).

## Ancres exactes
- `plugin/core/io_utils.py::parse_artifact_file (~L485-L538)` — *ajouter `SPEC_ID_RE`, `SPEC_SOURCE_RE`, `AC_LINE_RE`, `WAVE_NAME_RE`, alias EN dans `STATUS_LINE_RE`..`ANCHORS_LINE_RE` et `_extract_targets_and_anchors` (réf. `[dev] ~L477-L639`)*
- `plugin/core/waves.py::validate_waves (~L1-L407)` — *new file sur `refonte/socle` : portage `[dev]` + contrôle fail-closed `Spec ID` / `Spec source` (`status == validated`), support `atelier_id` (`gravity-workshop` / `workspace_root.name`) et émission `wave_name` dans `wave_plan_v1`*
- `plugin/scripts/atelier_status.py::collect_atelier_status (~L1-L269)` — *new file sur `refonte/socle` : portage `[dev]` + alerte `AUD-05-09` sur tâches `ready` périmées/orphelines*
- `plugin/core/delta.py::collect_project_hygiene_alerts (~L111-L176)` — *aligner `_TEMPLATE_DRIFT_PAIRS` et détection dérive templates depuis `[dev] ~L20-L25, ~L528-L578`*

## Invariants à respecter
- Branche `refonte/socle`, 100 % stdlib Python 3.10+, `< 650` L par fichier, posture RO sur les dépôts suivis, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `waves.py --check-waves --workspace ../gravity-workshop` passe sans erreur sur `TASK-WS-03` (`gravity-workshop` / `atelier_id`) et rejette toute task sans `Spec source` `validated`, toute collision `(wave, repo)` ou `> 5` fichiers code.
- [ ] `atelier_status.py` signale `AUD-05-09` sur tâche `ready` obsolète et 0 alerte `_TEMPLATE_DRIFT_PAIRS`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 -m unittest discover -s tests -p "test_*.py"
  python3 plugin/scripts/validate.py --strict
  ```

## Retour attendu pour l'atelier
Fournir résumé des durcissements (`io_utils`, `waves`, `atelier_status`, `delta`, templates), résultats tests `test_waves.py`/`test_hooks_and_status.py` et confirmation `CHANGELOG.md`.
