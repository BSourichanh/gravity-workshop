# Écosystème Gravity (`DEC-ARCH-01` · `main`)

<!-- AUTO:START:ecosystem-meta -->
- **Espace de conception :** atelier courant *(lecture seule stricte sur les dépôts suivis)*
- **Dernier snapshot :** [`tracking/snapshots/ecosystem_snapshot.md`](tracking/snapshots/ecosystem_snapshot.md) *(2026-12-04)*
- **CLI locale `agy` :** `1.5.23` · **Plugins installés :** `gdrive@0.0.12`, `gravity@0.4.0`, `gravity-architect@0.6.0`, `gravity-metrics@0.6.0`, `gravity-ui@0.1.0`, `gravity-workflow@0.5.0`
- **Charte :** [`AGENTS.md`](AGENTS.md)
<!-- AUTO:END:ecosystem-meta -->

## 1. État des projets suivis (`DEC-ARCH-01` Option C2)

<!-- AUTO:START:ecosystem-projects -->
| Projet | Release (`main`) | Branche `dev` | Installé local | WIP | Fiche |
|---|---|---|---|---|---|
| **Gravity Core** (`../gravity`) | `v0.4.0` (`72ed2b6`) | `0.4.0` (+40 vs `main`, +40 post-tag) | `0.4.0` *(aligné)* | **Propre** | [`gravity.md`](tracking/projects/gravity.md) |
| **Gravity Architect** (`../gravity-architect`) | `v0.6.0` (`67dd3b5`) | `0.6.0` (+11 vs `main`, +11 post-tag) | `0.6.0` *(aligné)* | **Propre** | [`gravity-architect.md`](tracking/projects/gravity-architect.md) |
| **Gravity Workflow** (`../gravity-workflow`) | `v0.5.0` (`9d847de`) | `0.5.0` (+12 vs `main`, +12 post-tag) | `0.5.0` *(aligné)* | **Propre** | [`gravity-workflow.md`](tracking/projects/gravity-workflow.md) |
| **Gravity Metrics** (`../gravity-metrics`) | `v0.6.0` (`1811006`) | `0.6.0` (+21 vs `main`, +21 post-tag) | `0.6.0` *(aligné)* | **Propre** | [`gravity-metrics.md`](tracking/projects/gravity-metrics.md) |
| **Gravity UI** (`../gravity-ui`) | `n/a` (`ab72dc4`) | `0.1.0` (+5 vs `main`) | `0.1.0` *(aligné)* | **Propre** | [`gravity-ui.md`](tracking/projects/gravity-ui.md) |
<!-- AUTO:END:ecosystem-projects -->

## 2. Veille Antigravity

<!-- AUTO:START:ecosystem-antigravity -->
| Surface | Dernière release | Versions archivées | Détails |
|---|---|---|---|
| **Antigravity App** | `v2.38.0` | `v2.38.0`, `v2.37.0`, `v2.36.0`, `v2.35.2`, `v2.35.1` | [`tracking/antigravity/releases/app.md`](tracking/antigravity/releases/app.md) |
| **Antigravity CLI** | `v1.5.16` | `v1.5.16`, `v1.5.15`, `v1.5.14`, `v1.5.13`, `v1.5.12` | [`tracking/antigravity/releases/cli.md`](tracking/antigravity/releases/cli.md) |
| **IDE Extensions** | `v1.14.0` | `v1.14.0`, `v1.13.0`, `v1.12.0`, `v1.11.0`, `v1.10.0` | [`tracking/antigravity/releases/ide-extensions.md`](tracking/antigravity/releases/ide-extensions.md) |
| **Antigravity SDK** | `v0.1.24` | `v0.1.24`, `v0.1.23`, `v0.1.22`, `v0.1.21`, `v0.1.18` | [`tracking/antigravity/releases/sdk.md`](tracking/antigravity/releases/sdk.md) |
| **Antigravity IDE** | `v2.9.0` | `v2.9.0`, `v2.8.0`, `v2.7.0`, `v2.6.0`, `v2.5.5` | [`tracking/antigravity/releases/ide.md`](tracking/antigravity/releases/ide.md) |
<!-- AUTO:END:ecosystem-antigravity -->

Impacts : [`IMPACT.md`](tracking/antigravity/IMPACT.md) · Audits : [`agents`](audits/agents/README.md) · [`code`](audits/code/README.md).

## 3. Spécifications & Tasks

<!-- AUTO:START:ecosystem-artifacts -->
- **Spécifications actives (`specs/`) :** aucune *(modèle : [`specs/_TEMPLATE.md`](specs/_TEMPLATE.md))*.
- **Spécifications archivées (`specs/archive/`) :** 86 *(ex. [`2026-12-04-waves-boilerplate-anchors-and-strict-export.md`](specs/archive/2026-12-04-waves-boilerplate-anchors-and-strict-export.md))*
- **Tasks en attente (`tasks/`) :** aucune *(modèle : [`tasks/_TEMPLATE.md`](tasks/_TEMPLATE.md))*.
- **Tasks archivées (`tasks/archive/`) :** 242 *(dernière : [`2026-12-04-w5-gravity-ui-cli-and-spi-provider.md`](tasks/archive/2026-12-04-w5-gravity-ui-cli-and-spi-provider.md))*
<!-- AUTO:END:ecosystem-artifacts -->

## 4. Hygiène & Feuille de route (`M4–M6`)

### Alertes
<!-- AUTO:START:ecosystem-hygiene -->
- `gravity` : `dev` a 40 commit(s) d'avance sur `main` (`v0.4.0`).
- `gravity` : 40 commit(s) non tagué(s) sur `dev` après `v0.4.0` (`[Unreleased]`).
- `gravity-architect` : `dev` a 11 commit(s) d'avance sur `main` (`v0.6.0`).
- `gravity-architect` : 11 commit(s) non tagué(s) sur `dev` après `v0.6.0` (`[Unreleased]`).
- `gravity-workflow` : `dev` a 12 commit(s) d'avance sur `main` (`v0.5.0`).
- `gravity-workflow` : 12 commit(s) non tagué(s) sur `dev` après `v0.5.0` (`[Unreleased]`).
- `gravity-metrics` : `dev` a 21 commit(s) d'avance sur `main` (`v0.6.0`).
- `gravity-metrics` : 21 commit(s) non tagué(s) sur `dev` après `v0.6.0` (`[Unreleased]`).
- `gravity-ui` : `dev` a 5 commit(s) d'avance sur `main` (`ab72dc4`).
<!-- AUTO:END:ecosystem-hygiene -->

### Pistes actives (`ROADMAP.md`)
- **`SPEC-UX-12` intégrée sur `dev` & réinstallée (`gravity@f00af32`, `gravity-metrics@ff5d326`, `4/4` `OK+INST`):** refonte UX v2 `.g-chip` 4 états, 0 `Atelier`/`Code`/USD/pending/ignored, auto-record `Stop` upsert, arbre L-connector + Gantt multi-span `active_spans`, `Historique` 3 étages (`Workspace` → Onglets → `Dépôt`), purge `workspace`, garde HTML `512 Ko` (`153 463 B`). Attente accord humain pour release `main`.
- **`SPEC-UX-10` & `SPEC-DIA-01` intégrées sur `dev` (`83ed05d`/`91ad4fb`/`7fbbda9`/`8c709a4`):** fallback `.md`, `reopen`, mode `cycle`/`continuous`, `>= 250k`, worktrees RO, `waves.py`, `preInvocation`, `reviewer` `P1`, observabilité Diaulos.
- **`SPEC-UX-09` & `SPEC-UX-08` sur `dev` (`4/4` `PASS`):** refonte UX Dashboard (`21b4ca2`/`b70ff20`), purge 4 portées (`211af1c`/`6e0ecbd`).
- **Releases `2026-11-27` (`main`) :** `gravity` `v0.4.0`, `gravity-workflow` `v0.5.0`, `gravity-architect` `v0.6.0`, `gravity-metrics` `v0.6.0`.
- **Backlog post-M6 ([`ROADMAP.md`](ROADMAP.md)) :** futur module `gravity-ui` (`generative_ui` + mode `Cibler UI` avec repères `[UX-PIN]`).
