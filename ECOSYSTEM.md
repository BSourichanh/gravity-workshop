# Écosystème Gravity

<!-- AUTO:START:ecosystem-meta -->
- **Espace de conception :** atelier courant *(lecture seule stricte sur les dépôts suivis)*
- **Dernier snapshot :** [`tracking/snapshots/ecosystem_snapshot.md`](tracking/snapshots/ecosystem_snapshot.md) *(2026-11-26)*
- **CLI locale `agy` :** `1.5.17` · **Plugins installés :** `gdrive@0.0.11`, `gravity@0.3.0`, `gravity-architect@0.5.1`, `gravity-metrics@0.5.1`, `gravity-workflow@0.4.0`
- **Charte :** [`AGENTS.md`](AGENTS.md) · **Archives :** [`archives/README.md`](archives/README.md)
<!-- AUTO:END:ecosystem-meta -->

## 1. État des projets suivis

<!-- AUTO:START:ecosystem-projects -->
| Projet | Release (`main`) | Branche `dev` | Installé local | WIP | Fiche |
|---|---|---|---|---|---|
| **Gravity Core** (`../gravity`) | `v0.3.0` (`b7995a4`) | `0.3.0` (+22 vs `main`, +22 post-tag) | `0.3.0` *(aligné)* | **Propre** | [`gravity.md`](tracking/projects/gravity.md) |
| **Gravity Architect** (`../gravity-architect`) | `v0.5.1` (`d1dc3c9`) | `0.5.1` (+14 vs `main`, +14 post-tag) | `0.5.1` *(aligné)* | **Propre** | [`gravity-architect.md`](tracking/projects/gravity-architect.md) |
| **Gravity Workflow** (`../gravity-workflow`) | `v0.4.0` (`658d8b9`) | `0.4.0` (+13 vs `main`, +13 post-tag) | `0.4.0` *(aligné)* | **Propre** | [`gravity-workflow.md`](tracking/projects/gravity-workflow.md) |
| **Gravity Metrics** (`../gravity-metrics`) | `v0.5.1` (`773f4c6`) | `0.5.1` (+16 vs `main`, +16 post-tag) | `0.5.1` *(aligné)* | **Propre** | [`gravity-metrics.md`](tracking/projects/gravity-metrics.md) |
<!-- AUTO:END:ecosystem-projects -->

## 2. Veille Antigravity

<!-- AUTO:START:ecosystem-antigravity -->
| Surface | Dernière release | Versions archivées | Détails |
|---|---|---|---|
| **Antigravity App** | `v2.35.2` | `v2.35.2`, `v2.35.1`, `v2.35.0`, `v2.34.0`, `v2.33.0` | [`tracking/antigravity/releases/app.md`](tracking/antigravity/releases/app.md) |
| **Antigravity CLI** | `v1.5.16` | `v1.5.16`, `v1.5.15`, `v1.5.14`, `v1.5.13`, `v1.5.12` | [`tracking/antigravity/releases/cli.md`](tracking/antigravity/releases/cli.md) |
| **IDE Extensions** | `v1.13.0` | `v1.13.0`, `v1.12.0`, `v1.11.0`, `v1.10.0`, `v1.9.0` | [`tracking/antigravity/releases/ide-extensions.md`](tracking/antigravity/releases/ide-extensions.md) |
| **Antigravity SDK** | `v0.1.24` | `v0.1.24`, `v0.1.23`, `v0.1.22`, `v0.1.21`, `v0.1.18` | [`tracking/antigravity/releases/sdk.md`](tracking/antigravity/releases/sdk.md) |
| **Antigravity IDE** | `v2.8.0` | `v2.8.0`, `v2.7.0`, `v2.6.0`, `v2.5.5`, `v2.5.2` | [`tracking/antigravity/releases/ide.md`](tracking/antigravity/releases/ide.md) |
<!-- AUTO:END:ecosystem-antigravity -->

Impact : [`IMPACT.md`](tracking/antigravity/IMPACT.md) · Audits : [`agents`](audits/agents/README.md) · [`code`](audits/code/README.md).

## 3. Spécifications & Tasks

<!-- AUTO:START:ecosystem-artifacts -->
- **Spécifications actives (`specs/`) :**
  - [`2026-11-23-backlog-idees-v0.3.md`](specs/2026-11-23-backlog-idees-v0.3.md) (`backlog`, cible : `gravity | gravity-workflow | gravity-metrics | gravity-bridge | gravity-architect`) — *Backlog d'idées futures — Écosystème Gravity (`v0.3+` / `v0.5+`)*
  - [`2026-11-25-live-workflow-tasks-waves-tracking.md`](specs/2026-11-25-live-workflow-tasks-waves-tracking.md) (`validated`, cible : `gravity | gravity-workflow | gravity-architect`) — *Suivi natif des tâches, vagues nommées et progression Live*
  - [`2026-11-25-swarm-default-orchestration-v1.md`](specs/2026-11-25-swarm-default-orchestration-v1.md) (`validated`, cible : `gravity-workflow | gravity-architect | gravity`) — *Bascule Swarm Optimisé par Défaut & Opt-in `run_workflow` (v1)*
  - [`2026-11-26-rename-gravity-workshop-v1.md`](specs/2026-11-26-rename-gravity-workshop-v1.md) (`draft`, cible : `gravity | gravity-metrics | gravity-workflow`) — *Alignement renommage `gravity-studio` -> `gravity-workshop` (v1)*
- **Spécifications archivées (`specs/archive/`) :** 43 *(ex. [`2026-11-26-gravity-dashboard-ui-redesign-v2.md`](specs/archive/2026-11-26-gravity-dashboard-ui-redesign-v2.md))*
- **Tasks en attente (`tasks/`) :**
  - [`2026-11-25-w1-gravity-architect-wave-names.md`](tasks/2026-11-25-w1-gravity-architect-wave-names.md) (`ready`, cible : `gravity-architect`) — *Task — `gravity-architect` : Support optionnel `Nom de vague` (`wave_name`)*
  - [`2026-11-25-w1-gravity-core-docs-swarm-default.md`](tasks/2026-11-25-w1-gravity-core-docs-swarm-default.md) (`ready`, cible : `gravity`) — *Task — `gravity` : Alignement documentaire Swarm optimisé par défaut*
  - [`2026-11-25-w1-gravity-live-progress-backend.md`](tasks/2026-11-25-w1-gravity-live-progress-backend.md) (`ready`, cible : `gravity`) — *Task — `gravity` : Backend agrégation progression Live (`live_progress.py` & providers)*
  - [`2026-11-25-w1-gravity-workflow-live-progress.md`](tasks/2026-11-25-w1-gravity-workflow-live-progress.md) (`ready`, cible : `gravity-workflow`) — *Task — `gravity-workflow` : Vraie progression `live_state.json` (atelier, vagues et tâches)*
  - [`2026-11-25-w2-gravity-ui-live-progress.md`](tasks/2026-11-25-w2-gravity-ui-live-progress.md) (`ready`, cible : `gravity`) — *Task — `gravity` : UI Cockpit `En direct` structurée (vagues nommées & tâches)*
- **Tasks archivées (`tasks/archive/`) :** 103 *(dernière : [`2026-11-26-w3-gravity-dashboard-ui-projects-and-history.md`](tasks/archive/2026-11-26-w3-gravity-dashboard-ui-projects-and-history.md))*
<!-- AUTO:END:ecosystem-artifacts -->

## 4. Hygiène & Pistes

### Alertes
<!-- AUTO:START:ecosystem-hygiene -->
- `gravity` : `dev` a 22 commit(s) d'avance sur `main` (`v0.3.0`).
- `gravity` : 22 commit(s) non tagué(s) sur `dev` après `v0.3.0` (`[Unreleased]`).
- `gravity-architect` : `dev` a 14 commit(s) d'avance sur `main` (`v0.5.1`).
- `gravity-architect` : 14 commit(s) non tagué(s) sur `dev` après `v0.5.1` (`[Unreleased]`).
- `gravity-workflow` : `dev` a 13 commit(s) d'avance sur `main` (`v0.4.0`).
- `gravity-workflow` : 13 commit(s) non tagué(s) sur `dev` après `v0.4.0` (`[Unreleased]`).
- `gravity-metrics` : `dev` a 16 commit(s) d'avance sur `main` (`v0.5.1`).
- `gravity-metrics` : 16 commit(s) non tagué(s) sur `dev` après `v0.5.1` (`[Unreleased]`).
- `ECOSYSTEM.md` : 6701 o > budget 6000 o.
<!-- AUTO:END:ecosystem-hygiene -->

### Pistes
- **En cours :** [`rename-gravity-workshop-v1`](specs/2026-11-26-rename-gravity-workshop-v1.md) ; [`live-workflow-tasks-waves`](specs/2026-11-25-live-workflow-tasks-waves-tracking.md) ; doc `gravity` Swarm défaut.
- **Backlog :** SRP (`collector.py`, `python_ast.py`, `patch_apply.py`), `release_check.py`, releases `main`.
