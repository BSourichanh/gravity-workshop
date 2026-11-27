# Gouvernance PM conventionnelle, base Git propre (`refonte/socle`) & budgets Hot/Warm

- **Spec ID :** `SPEC-GOV-01`
- **Date :** 2026-11-26
- **Statut :** `validated`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`
- **Projets impactés :** `gravity-workshop` | `gravity` | `gravity-architect` | `gravity-workflow` | `gravity-metrics`
- **Tasks :** [`2026-11-26-w1-gravity-workshop-pm-governance.md`](../tasks/archive/2026-11-26-w1-gravity-workshop-pm-governance.md), [`2026-11-26-w1-ecosystem-refonte-socle-git-base.md`](../tasks/archive/2026-11-26-w1-ecosystem-refonte-socle-git-base.md)

---

## 1. Problème & Critères de succès
- **Problème (`R2`, `R3`):** À l'issue de M1 (`e36789a`), le dossier `gravity-workshop` présentait des dépassements de budget Hot (`ECOSYSTEM.md` à `6 701` o sur `main`/`refonte/conception`, `8 288` o en WIP), `4` specs et `9` tâches `ready` orphelines pré-refonte, l'absence de `docs/INDEX.md` + `9` fiches Warm réintégrées, et aucune branche dédiée `refonte/socle` avec `.gitattributes` LF sur les 5 dépôts.
- **Exigences & contrats couverts :** `R2`, `R3`, `AC-1..AC-4`, `#28`, `C10`, `F3`, `DEC-ARCH-01`.
- **Résultat mesurable :**
  1. Tous les fichiers Hot respectent leurs plafonds UTF-8 (`AGENTS.md <= 2 500` B, `ECOSYSTEM.md <= 6 000` B, `tracking/projects/*.md <= 3 500` B, `IMPACT.md <= 6 000` B).
  2. Les fiches Warm `docs/**/*.md` (hors `docs/conception/`) restent `<= 4 000` B UTF-8 sans BOM, LF, sans chemin absolu machine.
  3. `projects.json` v6 formalise `refonte_branch: "refonte/socle"`, `shared_ssot`, `hot_budgets` et `sync_shared.py --check`.
  4. Les 5 dépôts disposent d'une branche propre `refonte/socle` (issue de `main` pour les 4 dépôts de code et de `refonte/conception` pour `gravity-workshop`) avec `.gitattributes` (`* text=auto eol=lf`), tout en laissant les branches `archive/pre-refonte-*` intangibles.
  5. Le registre complet `SPEC-*` (`12` specs `validated`), `TASK-*` (`M2–M6`), `tracking/TRACEABILITY.md` et `docs/workflows/anti-drift-gates.md` est en place.

## 2. Capacités existantes vérifiées
- Référentiel normatif M1 : [`docs/conception/00-INDEX.md`](../docs/conception/00-INDEX.md), [`01-cahier-des-charges.md`](../docs/conception/01-cahier-des-charges.md) (`#28`, `C10`), [`04-arbitrage-architecture-depots.md`](../docs/conception/04-arbitrage-architecture-depots.md) (`DEC-ARCH-01`), [`05-gouvernance-pm-et-plan-execution.md`](../docs/conception/05-gouvernance-pm-et-plan-execution.md) (§ 1–4).
- Branches d'archives immuables créées en M1 Part A (`archive/pre-refonte-dev`, `archive/pre-refonte-wip`, `archive/pre-refonte-main`).

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Assainissement ciblé `gravity-workshop` + `refonte/socle` sur 5 dépôts (`DEC-ARCH-01`)** | Préserve `main` et `archive/pre-refonte-*`, garantit budgets Hot/Warm et traçabilité 1:1 | Nécessite réconciliation explicite des 9 tâches pré-refonte | **Retenue** |
| B — Travailler directement sur `main` ou `dev` | Zéro branche supplémentaire | Viole `R3` et `Porte 6` (release humaine) | Rejetée |

## 4. Architecture retenue
1. **Couche Hot / Warm / Cold (`C10`) :** `AGENTS.md` verrouille la règle mono-workspace (`Porte 3`) et la posture RO stricte sur `../gravity*` ; `docs/INDEX.md` indexe les fiches Warm (`<= 4 000` B) ; `specs/archive/` et `tasks/archive/` conservent l'historique `superseded`/`done`.
2. **Base Git propre (`R3`) :** `refonte/socle` + `.gitattributes` (`* text=auto eol=lf`) sur les 5 dépôts ; zéro modification des refs `archive/pre-refonte-*` ni des fichiers `tracking/snapshots/` / `archives/`.
3. **Traçabilité & Anti-Dérive (`R2`) :** `tracking/TRACEABILITY.md` relie 1:1 `R1–R4`, `AC-1..6`, `#1–#30`, `EC-1..6`, `C1–12`, `SPI-1..4` et modules cibles aux `12` `SPEC-*` et `TASK-*` ; `docs/workflows/anti-drift-gates.md` synthétise `Porte 1..6`.

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/_TEMPLATE.md`](../tracking/projects/_TEMPLATE.md) et [`docs/conception/00-INDEX.md`](../docs/conception/00-INDEX.md).
- Aucun fichier `.py`, `archives/`, `tracking/snapshots/` ni aucune ref `archive/pre-refonte-*` altéré dans `gravity-workshop`.

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-WS-01` | `1` *(done)* | `gravity-workshop` | [`2026-11-26-w1-gravity-workshop-pm-governance.md`](../tasks/archive/2026-11-26-w1-gravity-workshop-pm-governance.md) | Budgets Hot/Warm, `projects.json` v6, réconciliation pré-refonte, corrections doc M1 (`45a5ee3`) |
| `TASK-WS-02` | `1` *(done)* | `5 dépôts` | [`2026-11-26-w1-ecosystem-refonte-socle-git-base.md`](../tasks/archive/2026-11-26-w1-ecosystem-refonte-socle-git-base.md) | Ouverture `refonte/socle` + `.gitattributes` LF sur 5 dépôts (`4d5a18b`), intégrité `archive/pre-refonte-*` |
