# Réconciliation pré-refonte (`TASK-WS-01` / Porte 4 `AUD-05-09`)

Ce fichier documente l'archivage (`superseded`) des spécifications et tâches pré-refonte issues de `main` (`c8ece1b`), `refonte/conception` (`e36789a`) et `archive/pre-refonte-wip` (`83a8a7e`), afin de garantir **zéro tâche `ready` orpheline** avant le découpage M2–M6 (`refonte/socle`).

## 1. Spécifications pré-refonte archivées (`specs/archive/`)

| Ancienne spec | Statut | Absorption cible (M1–M6) |
|---|---|---|
| [`2026-11-23-backlog-idees-v0.3.md`](2026-11-23-backlog-idees-v0.3.md) | `superseded` | Assainie (`gravity-bridge`, `handoffs/`, `/gravity backup` retirés) ; items retenus absorbés dans `SPEC-MET-01`, `SPEC-WF-01`, `SPEC-CORE-02`, `SPEC-GOV-03`. |
| [`2026-11-25-live-workflow-tasks-waves-tracking.md`](2026-11-25-live-workflow-tasks-waves-tracking.md) | `superseded` | Absorbée dans `SPEC-CORE-01` (`TASK-CORE-01b`, `TASK-CORE-02`), `SPEC-ARCH-01` (`TASK-ARCH-03a`) et `SPEC-WF-01` (`TASK-WF-03`). |
| [`2026-11-25-swarm-default-orchestration-v1.md`](2026-11-25-swarm-default-orchestration-v1.md) | `superseded` | Vagues 3–4 livrées sur `archive/pre-refonte-dev` ; reliquat docs `gravity` absorbé dans `SPEC-CORE-02` (`TASK-CORE-04`). |
| [`2026-11-26-rename-gravity-workshop-v1.md`](2026-11-26-rename-gravity-workshop-v1.md) | `superseded` | Absorbée dans `SPEC-WS-01` (`TASK-WS-01`), `SPEC-CORE-01`/`02` (`TASK-CORE-01b`, `TASK-CORE-04`), `SPEC-MET-01` (`TASK-MET-03a`), `SPEC-WF-01` (`TASK-WF-04c`). |
| `archive/pre-refonte-wip:specs/2026-11-26-workshop-semantic-docs-v1.md` | `superseded` | Réintégration sélective Warm `docs/` réalisée dans `TASK-WS-01` (M2). |
| `archive/pre-refonte-wip:specs/2026-11-26-product-docs-en-dry-ai-v1.md` | `superseded` | Répartition par dépôt absorbée dans `TASK-ARCH-02`, `TASK-CORE-04`, `TASK-MET-03a`, `TASK-WF-04c`. |

## 2. Réconciliation des 9 tâches `ready` orphelines (`Porte 4` / `AUD-05-09`)

| # | Ancienne task (`ready` pré-refonte) | Origine | Statut | Task M4/M5 absorbante | Spec cible |
|---|---|---|---|---|---|
| 1 | [`2026-11-25-w1-gravity-architect-wave-names.md`](../../tasks/archive/2026-11-25-w1-gravity-architect-wave-names.md) | `refonte/conception` | `superseded` | `TASK-ARCH-03` (`TASK-ARCH-03a`, M4) | `SPEC-ARCH-01` |
| 2 | [`2026-11-25-w1-gravity-live-progress-backend.md`](../../tasks/archive/2026-11-25-w1-gravity-live-progress-backend.md) | `refonte/conception` | `superseded` | `TASK-CORE-01` (`TASK-CORE-01b`, M4) | `SPEC-CORE-01` |
| 3 | [`2026-11-25-w1-gravity-workflow-live-progress.md`](../../tasks/archive/2026-11-25-w1-gravity-workflow-live-progress.md) | `refonte/conception` | `superseded` | `TASK-WF-03` (M5) | `SPEC-WF-01` |
| 4 | [`2026-11-25-w2-gravity-ui-live-progress.md`](../../tasks/archive/2026-11-25-w2-gravity-ui-live-progress.md) | `refonte/conception` | `superseded` | `TASK-CORE-02` (M4) | `SPEC-CORE-01` |
| 5 | [`2026-11-25-w1-gravity-core-docs-swarm-default.md`](../../tasks/archive/2026-11-25-w1-gravity-core-docs-swarm-default.md) | `refonte/conception` *(déjà archivée dans WIP)* | `superseded` | `TASK-CORE-04` (M4) | `SPEC-CORE-02` |
| 6 | `archive/pre-refonte-wip:tasks/2026-11-26-w3-gravity-architect-docs-en-dry-ai.md` | `archive/pre-refonte-wip` (`83a8a7e`) | `superseded` | `TASK-ARCH-02` (M4) | `SPEC-ARCH-01` |
| 7 | `archive/pre-refonte-wip:tasks/2026-11-26-w3-gravity-docs-en-dry-ai.md` | `archive/pre-refonte-wip` (`83a8a7e`) | `superseded` | `TASK-CORE-04` (M4) | `SPEC-CORE-02` |
| 8 | `archive/pre-refonte-wip:tasks/2026-11-26-w3-gravity-metrics-docs-en-dry-ai.md` | `archive/pre-refonte-wip` (`83a8a7e`) | `superseded` | `TASK-MET-03` (`TASK-MET-03a`, M5) | `SPEC-MET-01` |
| 9 | `archive/pre-refonte-wip:tasks/2026-11-26-w3-gravity-workflow-docs-en-dry-ai.md` | `archive/pre-refonte-wip` (`83a8a7e`) | `superseded` | `TASK-WF-04` (`TASK-WF-04c`, M5) | `SPEC-WF-01` |
| 10 | `archive/pre-refonte-wip:tasks/2026-11-26-w4-gravity-workflow-skills-refs-en-dry.md` | `archive/pre-refonte-wip` (`83a8a7e`) | `superseded` | `TASK-WF-04` (`TASK-WF-04c`, M5) | `SPEC-WF-01` |
