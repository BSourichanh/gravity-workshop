# Task — `gravity-metrics` : Contrat UI `by_workspace`/contexte, confinement `audits/` & hooks

- **Task ID :** `TASK-AUD-02`
- **Spec ID :** `SPEC-AUD-01`
- **Spec source :** `specs/2026-11-30-ecosystem-audit-hardening-and-perf.md`
- **Acceptance Criteria Covered :** `AC-3`
- **Date / Statut :** `2026-11-30` — `done`
- **Vague :** `1`
- **Nom de vague :** `Durcissement P0 Backend, SPI & Compagnons`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
`gravity-metrics` présente 2 constats P0 (`by_workspace` et KPIs pression contexte manquants dans `dashboard_provider.py` forçant l'UI à fabriquer `llm_calls * 1000` ; `discover_audit_roots` dans `audits_reader.py` ne contrôlant pas les symlinks sur les segments parents jusqu'à `ws_path`) ainsi que 2 P1 dans les hooks (`stop_auto_record.py` scellant prématurément avant `last_prod_step` ou sur échec ; `pre_invocation_metrics.py` ignorant les préfixes `/gravity-workflow quick|standard|deep`).

## Décisions figées
- Décision 1 : Conserver `plugin/scripts/dashboard_provider.py` (`787 L` actuelles) strictement `< 800 L` en réutilisant/factorisant les agrégations en place (et ajouter `from __future__ import annotations`).
- Décision 2 : Rejeter tout symlink/jonction sur chaque segment de chemin entre `ws_path` et `ws_path / "audits" / "agents"` dans `discover_audit_roots`, et bloquer `<root_id>:code/` avant lecture disque.
- Décision 3 : Conserver la rétrocompatibilité des schémas JSON existants de `dashboard_provider.py` en ajoutant les champs sans casser les clés existantes.

## Périmètre (`4` fichiers code `<= 5` hors tests/docs)
- **Inclus :**
  - `plugin/scripts/dashboard_provider.py` *(code, `< 800 L`)*
  - `plugin/metrics/audits_reader.py` *(code)*
  - `plugin/hooks/stop_auto_record.py` *(code)*
  - `plugin/hooks/pre_invocation_metrics.py` *(code)*
  - `tests/test_dashboard_provider.py` *(test, non-code)*
  - `tests/test_audits_reader.py` *(test, non-code)*
  - `tests/test_stop_auto_record_and_analytics.py` *(test, non-code)*
  - `tests/test_capture_start_and_pending.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/metrics/store.py`, `plugin/metrics/milestone_analyzer.py`, `plugin/_shared/*`.

## Ancres exactes
- `plugin/scripts/dashboard_provider.py::_aggregate_by_project (~L146-L181)`, `_compute_kpis (~L184-L204)`, `get_metrics_view (~L376-L390)`, `read_audit (~L480-L500)`, `main (~L740-L760)` — ajouter `useful_tokens`/`total_tokens`/`workspace_kind` à `by_project`, émettre `by_workspace` réel, exposer `max_context_tokens`/`context_alerts_count`/`context_critical_count` dans `_compute_kpis`, honorer `ctx.get("gravity_home")`, rejeter `:code/` dans `audit_id`, et ajouter `truncated: True` + re-boucle si `session-detail` dépasse le budget.
- `plugin/metrics/audits_reader.py::discover_audit_roots (~L145-L166)` — vérifier `is_symlink_or_junction` sur tous les segments parents de `ws_path` à `root_path` (`ws_path`, `ws_path / "audits"`, `ws_path / "audits" / "agents"`).
- `plugin/hooks/stop_auto_record.py::_analyze_window (~L112-L160)` — n'activer `explicit_validation_cmd` que lorsque la commande de validation intervient sur un step strictement postérieur à `last_prod_step` et retourne un code de sortie `0` (et consolider le scan JSONL en une passe si trivial).
- `plugin/hooks/pre_invocation_metrics.py::_match_capture_policy (~L586-L604)` — décaper les préfixes de profil/mode (`quick`, `standard`, `deep`, `unsafe`, `slow`, `fast`) en plus de `evo`/`--no-verify` avant de vérifier `exclude_subcommands` et `consultative_bypass`.
- `tests/test_dashboard_provider.py` — tests `by_workspace`, tokens `by_project`, KPIs pression contexte, `ctx.gravity_home`, `:code/`.
- `tests/test_audits_reader.py` — test rejet symlink sur segments parents `ws_path/audits`.
- `tests/test_stop_auto_record_and_analytics.py` — test rejet validation pré-production ou code de sortie != 0.
- `tests/test_capture_start_and_pending.py` — test préfixes `/gravity-workflow quick|standard|deep` avec `SPI-2`.
- `CHANGELOG.md` — entrée `[Unreleased]` en worktree.

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, `"python3"` conservé.
- `plugin/scripts/dashboard_provider.py < 800 L`, zéro écriture workspace hors `$GRAVITY_HOME/metrics/`.
- Git & versioning réservés au chef d'orchestre uniquement.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AC-3` : `by_workspace`, `useful_tokens`/`total_tokens` et KPIs contexte émis par `dashboard_provider.py` (`< 800 L`) ; `discover_audit_roots` rejette tout symlink parent ; `stop_auto_record.py` ne scelle pas avant `last_prod_step` ou sur code != 0 ; `pre_invocation_metrics.py` décapite `quick|standard|deep|unsafe|slow|fast`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `plugin/scripts/dashboard_provider.py`, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
