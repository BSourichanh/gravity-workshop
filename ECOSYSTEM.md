# Écosystème Gravity (`DEC-ARCH-01` · `main`)

<!-- AUTO:START:ecosystem-meta -->
- **Espace de conception :** atelier courant *(lecture seule stricte sur les dépôts suivis)*
- **Dernier snapshot :** [`tracking/snapshots/ecosystem_snapshot.md`](tracking/snapshots/ecosystem_snapshot.md) *(2026-11-27)*
- **CLI locale `agy` :** `1.5.17` · **Plugins installés :** `gdrive@0.0.11`, `gravity@0.3.0`, `gravity-architect@0.5.1`, `gravity-metrics@0.5.1`, `gravity-workflow@0.4.0`
- **Charte :** [`AGENTS.md`](AGENTS.md)
<!-- AUTO:END:ecosystem-meta -->

## 1. État des projets suivis (`DEC-ARCH-01` Option C2)

<!-- AUTO:START:ecosystem-projects -->
| Projet | Release (`main`) | Branche `dev` | Installé local | WIP | Fiche |
|---|---|---|---|---|---|
| **Gravity Core** (`../gravity`) | `v0.3.0` (`d7ce83c`) | `0.3.0` (+22 vs `main`, +22 post-tag) | `0.3.0` *(aligné)* | **Propre** | [`gravity.md`](tracking/projects/gravity.md) |
| **Gravity Architect** (`../gravity-architect`) | `v0.5.1` (`903857c`) | `0.5.1` (+14 vs `main`, +14 post-tag) | `0.5.1` *(aligné)* | **Propre** | [`gravity-architect.md`](tracking/projects/gravity-architect.md) |
| **Gravity Workflow** (`../gravity-workflow`) | `v0.4.0` (`39eb9be`) | `0.4.0` (+13 vs `main`, +13 post-tag) | `0.4.0` *(aligné)* | **Propre** | [`gravity-workflow.md`](tracking/projects/gravity-workflow.md) |
| **Gravity Metrics** (`../gravity-metrics`) | `v0.5.1` (`917085b`) | `0.5.1` (+16 vs `main`, +16 post-tag) | `0.5.1` *(aligné)* | **Propre** | [`gravity-metrics.md`](tracking/projects/gravity-metrics.md) |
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

Impacts : [`IMPACT.md`](tracking/antigravity/IMPACT.md) · Audits : [`agents`](audits/agents/README.md) · [`code`](audits/code/README.md).

## 3. Spécifications & Tasks

<!-- AUTO:START:ecosystem-artifacts -->
- **Spécifications actives (`specs/`) :** aucune *(modèle : [`specs/_TEMPLATE.md`](specs/_TEMPLATE.md))*.
- **Spécifications archivées (`specs/archive/`) :** 59 *(ex. [`2026-11-26-spec-ws-01-workshop-post-m4-alignment.md`](specs/archive/2026-11-26-spec-ws-01-workshop-post-m4-alignment.md))*
- **Tasks en attente (`tasks/`) :** aucune *(modèle : [`tasks/_TEMPLATE.md`](tasks/_TEMPLATE.md))*.
- **Tasks archivées (`tasks/archive/`) :** 145 *(dernière : [`2026-11-26-w9-workflow-worktrees-swarm-and-runner.md`](tasks/archive/2026-11-26-w9-workflow-worktrees-swarm-and-runner.md))*
<!-- AUTO:END:ecosystem-artifacts -->

## 4. Hygiène & Feuille de route (`M4–M6`)

### Alertes
<!-- AUTO:START:ecosystem-hygiene -->
- `gravity` : `dev` a 22 commit(s) d'avance sur `main` (`v0.3.0`).
- `gravity` : `main` a 19 commit(s) absent(s) de `dev`.
- `gravity` : 22 commit(s) non tagué(s) sur `dev` après `v0.3.0` (`[Unreleased]`).
- `gravity-architect` : `dev` a 14 commit(s) d'avance sur `main` (`v0.5.1`).
- `gravity-architect` : `main` a 7 commit(s) absent(s) de `dev`.
- `gravity-architect` : 14 commit(s) non tagué(s) sur `dev` après `v0.5.1` (`[Unreleased]`).
- `gravity-workflow` : `dev` a 13 commit(s) d'avance sur `main` (`v0.4.0`).
- `gravity-workflow` : `main` a 16 commit(s) absent(s) de `dev`.
- `gravity-workflow` : 13 commit(s) non tagué(s) sur `dev` après `v0.4.0` (`[Unreleased]`).
- `gravity-metrics` : `dev` a 16 commit(s) d'avance sur `main` (`v0.5.1`).
- `gravity-metrics` : `main` a 10 commit(s) absent(s) de `dev`.
- `gravity-metrics` : 16 commit(s) non tagué(s) sur `dev` après `v0.5.1` (`[Unreleased]`).
<!-- AUTO:END:ecosystem-hygiene -->

### Pistes actives (`ROADMAP.md`)
- **M1–M6 DONE (`main` post-refonte `VICTORY CONFIRMED`):** conception, gouvernance PM, `gravity_shared` (`SPI-4`), `SPI-1..3`, `SessionStart` `"enabled": false`, découpage `< 800` L, `530/530` unitaires, `444/444` E2E (`_e2e_suite/`), `audit_ecosystem --strict` `PASS`, fusion `--ff-only` dans `main` & réinstall locale (`4/4` `OK+INST`).
