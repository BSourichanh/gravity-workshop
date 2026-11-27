# Alignement documentaire, contrats réels et bascule vers `dev`

- **Spec ID :** `SPEC-DOC-02`
- **Date :** 2026-11-27
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`
- **Projets impactés :** `gravity-workshop` | `gravity` | `gravity-architect` | `gravity-workflow` | `gravity-metrics`
- **Tasks :** [`2026-11-27-w4-workshop-docs-consistency.md`](../../tasks/archive/2026-11-27-w4-workshop-docs-consistency.md) · [`2026-11-27-w4-gravity-docs-refresh.md`](../../tasks/archive/2026-11-27-w4-gravity-docs-refresh.md) · [`2026-11-27-w4-architect-docs-and-templates.md`](../../tasks/archive/2026-11-27-w4-architect-docs-and-templates.md) · [`2026-11-27-w4-workflow-docs-alignment.md`](../../tasks/archive/2026-11-27-w4-workflow-docs-alignment.md) · [`2026-11-27-w4-metrics-docs-and-manifests.md`](../../tasks/archive/2026-11-27-w4-metrics-docs-and-manifests.md)

---

## 1. Problème & Critères de succès

L'audit code & architecture du 2026-11-27 ([`2026-11-27-audit-code-ecosystem.md`](../../audits/code/2026-11-27-audit-code-ecosystem.md), constats `CODE-02-5` à `CODE-02-11` et `CODE-02-14`) a révélé plusieurs contradictions directes entre la documentation et le code réel post-M6, des références résiduelles à `refonte/socle` (alors que `M6` est fusionné sur `main` et que le développement courant se fait sur `dev`), ainsi que des sections publiques obsolètes dans les 4 plugins.

**Critères d'acceptation :**
- **AC-1 (`gravity-workshop`) :**
  - Retirer l'affirmation erronée d'un repli RO `history.jsonl` dans `metrics_signals.py` (`docs/contracts/storage-and-signals.md:37`, `docs/architecture/known-tech-debt.md:25`).
  - Corriger le chemin `plugin/mcp/widget_html.py` (et ajouter `ui/styles.py`, `discovery.py`, `pre_invocation_architect.py`, `validate.py`) dans `docs/reference/symbol-map.md`, aligner `gravity_metrics_action` (`SPI-1` 15 s) dans `docs/architecture/module-registry-and-ui.md:47`, et ajouter `anti-drift-gates` au graphe Mermaid de `docs/INDEX.md`.
  - Corriger `tracking/projects/*.md` (`### Pistes actives` sur `dev` avec les commits réels `ea80514`, `ca37891`, `9d38947`, `aa5b2b6`).
  - Basculer `refonte/socle` -> `dev` dans `AGENTS.md`, `docs/workflows/lifecycle-4-phases.md`, `docs/contracts/wave-execution-contract.md`, `tasks/_TEMPLATE.md`, `projects.json` (et ajouter `sync_shared.py --check` aux `verify_commands` de `gravity-workflow` et `gravity-metrics`).
  - Mettre à jour `templates/repo-standard.md` vers le modèle 3 couches (Hot/Warm/Cold), `Python 3.10+` (`scripts/` inclus) et retrait de `sidecar.json` ; respecter tous les budgets UTF-8 (`AGENTS.md <= 2 500` o, `ECOSYSTEM.md <= 6 000` o, `tracking/projects/*.md <= 3 500` o, Warm `<= 4 000` o).
- **AC-2 (`gravity`) :** Rafraîchir `docs/architecture.md` (§1/4/5 alignées `v0.3.0` / `ui.mode: none`), `docs/module-contract.md` (ajouter `dashboard` `SPI-1` et `capture_policy` `SPI-2`, corriger le tableau des 4 modules), `docs/roadmap.md` & `docs/README.md` (état post-M6, `$GRAVITY_HOME/signals/`), `docs/repo-standard.md` (retrait `sidecar.json`, ajout `update` et flags `audit_ecosystem`), ainsi que `AGENTS.md`, `plugin/plugin.json`, `plugin/rules/AGENTS.md`, `plugin/skills/gravity/SKILL.md` (`export`/`import`) et `CHANGELOG.md`.
- **AC-3 (`gravity-architect`) :** Nettoyer les reliquats `handoff` (`AGENTS.md`, `plugin/rules/AGENTS.md` en EN, `plugin/templates/impact-template.md`), découpler les templates génériques de `gravity-workshop` (`spec-template.md`, `task-template.md` sur `dev` sans stem propre à l'atelier), maintenir la parité byte-à-byte avec `gravity-workshop/{specs,tasks}/_TEMPLATE.md` et mettre à jour `CHANGELOG.md`.
- **AC-4 (`gravity-workflow`) :** Mettre à jour `docs/safety-and-hooks.md` (15 sous-modules `policy/` + `__init__.py`, comportement centralisé `SessionStart`/`PostToolUse`/`Stop`, retrait de `fast`), `docs/modes-and-routing.md:71` (`SPI-3` pur sans `history.jsonl`), `docs/architecture.md:43,100` (8 modules `python_ast*.py`, mention Hexagonal/DDD sur `06-engineering-principles.md`) et `CHANGELOG.md`.
- **AC-5 (`gravity-metrics`) :** Aligner `AGENTS.md` (`dev` au lieu de `refonte/socle`), `plugin/plugin.json` (délégation UI Core + prompt RO), `plugin/config/module.json` (`evo` au lieu de `auto`), `README.md`/`plugin/README.md`/`SKILL.md` (`--purge-state`, `--if-exists`, `[--force]`), dédupliquer `### Changed` et corriger la mention `dashboard_provider.py` dans `CHANGELOG.md`.

---

## 2. Capacités existantes vérifiées

- `gravity-workshop/docs/INDEX.md`, `docs/workflows/documentation-standard.md` et `projects.json` v6 définissent les budgets Hot/Warm/Cold vérifiés automatiquement par `sync_tracking.py` et `atelier_status.py`.
- `gravity-architect/plugin/core/delta.py::collect_atelier_hygiene_alerts()` vérifie la parité byte-à-byte des templates partagés entre `gravity-workshop` et `gravity-architect`.
- `gravity/scripts/audit_ecosystem.py --verify-parallel --strict` contrôle budgets `AGENTS.md`, `plugin/rules/AGENTS.md`, `SKILL.md` et validité des manifestes `plugin.json`/`module.json`.

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Spec documentaire dédiée en Vague 4 post-`SPEC-ARCH-02` (5 dépôts)** | Zéro risque de régression fonctionnelle, zéro collision dépôt/vague avec W1–W3 (`module.json`, `CHANGELOG.md`), documente l'état final `SPI-1` (`health`/`live-meta`) | Demande une coordination synchrone sur la parité `specs/_TEMPLATE.md` / `tasks/_TEMPLATE.md` entre `workshop` et `architect` | **Retenue** |
| **B — Mise à jour limitée à `gravity-workshop` uniquement** | Coût minimal (1 dépôt) | Laisse les contradictions `safety-and-hooks.md`, `module-contract.md` et `plugin.json` dans les 4 produits | Rejetée |
| **C — Fusionner corrections docs et refacto code dans une seule spec** | Une seule vague globale | Mélange livrables purement éditoriaux et changements comportements/SPI dans les mêmes tâches | Rejetée |

---

## 4. Architecture retenue

- **Séparation stricte Documentation (`SPEC-DOC-02`, Vague 4) vs Code/SPI (`SPEC-ARCH-02`, Vagues 1–3) :** la Vague 4 s'exécute après `SPEC-ARCH-02` pour refléter `--view health` / `--view live-meta` et éviter toute collision intra-vague sur `plugin/config/module.json` et `CHANGELOG.md` (`Porte 2`) ; elle ne touche aucun fichier `.py` ni contrat exécutable (`0` fichier Python, uniquement `.md` + mises à jour éditoriales `projects.json`, `plugin.json`, `module.json` `role`).
- **Convention de branche cible :** basculer uniformément la branche de production/suivi post-M6 sur `dev` dans les documents actifs et gabarits, tout en conservant l'historique figé dans `ROADMAP.md` et `docs/conception/`.
- **Parité templates :** conserver le contrôle strict de `spec-template.md`, `task-template.md`, `audit-code-template.md` et `project-card-template.md` entre [`2026-11-27-w4-workshop-docs-consistency.md`](../../tasks/archive/2026-11-27-w4-workshop-docs-consistency.md) (`TASK-DOC-02a`) et [`2026-11-27-w4-architect-docs-and-templates.md`](../../tasks/archive/2026-11-27-w4-architect-docs-and-templates.md) (`TASK-DOC-02c`).

---

## 5. Impacts & Invariants vérifiés

- Contrôle effectué contre les fiches projet dans [`tracking/projects/_TEMPLATE.md`](../../tracking/projects/_TEMPLATE.md), [`tracking/antigravity/IMPACT.md`](../../tracking/antigravity/IMPACT.md) et [`docs/conception/00-INDEX.md`](../../docs/conception/00-INDEX.md).
- Budgets UTF-8 surveillés (`AGENTS.md <= 2 500` o, `ECOSYSTEM.md <= 6 000` o, `tracking/projects/*.md <= 3 500` o, Warm `<= 4 000` o).
- Aucune modification du code runtime ni des garde-fous `PreToolUse` (`hooks.json`).

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-DOC-02a` | `4` | `gravity-workshop` | [`2026-11-27-w4-workshop-docs-consistency.md`](../../tasks/archive/2026-11-27-w4-workshop-docs-consistency.md) | Corrections `storage-and-signals`, `known-tech-debt`, `symbol-map`, `module-registry-and-ui`, `INDEX`, `tracking/projects/*`, `repo-standard`, bascule `dev` & `projects.json` |
| `TASK-DOC-02b` | `4` | `gravity` | [`2026-11-27-w4-gravity-docs-refresh.md`](../../tasks/archive/2026-11-27-w4-gravity-docs-refresh.md) | Mise à jour `docs/{architecture,module-contract,roadmap,README,repo-standard}.md`, `AGENTS.md`, `plugin/rules/AGENTS.md`, `plugin.json`, `SKILL.md` + `CHANGELOG.md` |
| `TASK-DOC-02c` | `4` | `gravity-architect` | [`2026-11-27-w4-architect-docs-and-templates.md`](../../tasks/archive/2026-11-27-w4-architect-docs-and-templates.md) | Retrait reliquats `handoff`, découplage `spec-template.md`/`task-template.md` (`dev`) + parité atelier + `CHANGELOG.md` |
| `TASK-DOC-02d` | `4` | `gravity-workflow` | [`2026-11-27-w4-workflow-docs-alignment.md`](../../tasks/archive/2026-11-27-w4-workflow-docs-alignment.md) | Réécriture `docs/safety-and-hooks.md` (16 sous-modules `policy/`, hooks centralisés), `modes-and-routing.md`, `architecture.md` + `CHANGELOG.md` |
| `TASK-DOC-02e` | `4` | `gravity-metrics` | [`2026-11-27-w4-metrics-docs-and-manifests.md`](../../tasks/archive/2026-11-27-w4-metrics-docs-and-manifests.md) | Alignement `AGENTS.md` (`dev`), `plugin.json`, `module.json` (`evo`), `README`/`SKILL.md` (`--purge-state`/`--if-exists`/`--force`), `CHANGELOG.md` |
