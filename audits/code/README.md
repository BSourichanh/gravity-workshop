# Audits Code & Architecture Gravity — Index

Ce dossier appartient à la **couche Cold** de [`gravity-workshop`](../../AGENTS.md). Il conserve les **audits techniques du code, de l'architecture et de la conformité des dépôts**, gérés par **`gravity-architect`** (`/gravity-architect audit`).

> **Séparation stricte :**
> - Ce dossier (`audits/code/`) concerne exclusivement le **code source, les contrats et l'architecture**. Il n'est **jamais** lu par `gravity-metrics`.
> - Les diagnostics comportementaux des sessions agents vivent dans [`../agents/README.md`](../agents/README.md) (`audits/agents/`).

- **Modèle réutilisable :** [`_TEMPLATE.md`](_TEMPLATE.md)

---

## Journal des audits Code & Architecture

| # | Date | Périmètre (Dépôt / Branches / Commits) | Constats (`P0` / `P1` / `P2`) | Verdict | Rapport |
|---|---|---|---|---|---|
| **01** | `2026-11-24` | Écosystème (`gravity`, `architect`, `bridge`, `metrics`, `workflow`, `gravity-studio`) — branches `dev` | `5` P0 / `3` P1 / `1` P2 | `FAIL` | [`2026-11-24-audit-code-ecosystem.md`](2026-11-24-audit-code-ecosystem.md) |
| **02** | `2026-11-27` | Écosystème (`gravity-workshop` `main`, `gravity`, `gravity-architect`, `gravity-workflow`, `gravity-metrics` — branches `dev`) | `0` P0 / `6` P1 / `8` P2 | `WARN` | [`2026-11-27-audit-code-ecosystem.md`](2026-11-27-audit-code-ecosystem.md) |
| **03** | `2026-11-30` | Écosystème (`gravity-workshop` `main`, `gravity` `4e3653a`, `gravity-architect` `44af068`, `gravity-workflow` `437b42e`, `gravity-metrics` `0e8cc2f` — branches `dev`) | `5` P0 / `11` P1 / `4` P2 | `FAIL` | [`2026-11-30-audit-code-ecosystem.md`](2026-11-30-audit-code-ecosystem.md) |
| **04** | `2026-12-04` | Écosystème (`gravity-workshop` `main`, `gravity` `f00af32`, `gravity-architect` `b4a42fb`, `gravity-workflow` `80f2d81`, `gravity-metrics` `ff5d326` — branches `dev`) | `2` P0 / `10` P1 / `8` P2 | `FAIL` | [`2026-12-04-audit-code-ecosystem.md`](2026-12-04-audit-code-ecosystem.md) |
