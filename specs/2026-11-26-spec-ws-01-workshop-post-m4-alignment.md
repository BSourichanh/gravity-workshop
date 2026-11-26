# Alignement documentaire & `projects.json` post-M4 (`gravity-workshop`)

- **Spec ID :** `SPEC-WS-01`
- **Date :** 2026-11-26
- **Statut :** `validated`
- **Critères d'acceptation :** `AC-1`, `AC-2`
- **Projets impactés :** `gravity-workshop`
- **Tasks :** [`2026-11-26-w15-workshop-post-m4-alignment.md`](../tasks/archive/2026-11-26-w15-workshop-post-m4-alignment.md)

---

## 1. Problème & Critères de succès
- **Problème (`#28`, `C10`, carryover M1):** Une fois M4 (`gravity` + `gravity-architect`) achevé sur `refonte/socle`, les artefacts `gravity-workshop` (`projects.json` v6, `ECOSYSTEM.md`, `ROADMAP.md`, `tracking/projects/*.md`, fiches Warm `docs/*.md`, `tracking/TRACEABILITY.md`) doivent être resynchronisés sur l'état réel post-M4 (`SPI-1..4`, `gravity_shared` actif, blocs `AUTO`, zéro lien mort, zéro dépassement Hot/Warm, zéro référence active `gravity-studio`/`gravity-bridge` hors Cold).
- **Exigences & contrats couverts :** `R2`, `AC-1`, `AC-2`, `#28`, `C10`, `F3`.
- **Résultat mesurable :**
  1. `sync_tracking.py --workspace . --offline --ack-editorial` et `atelier_status.py --workspace . --json` passent avec `0` erreur et `0` alerte budget/template (`_TEMPLATE_DRIFT_PAIRS`).
  2. Tous les budgets Hot (`AGENTS.md <= 2 500` B, `ECOSYSTEM.md <= 6 000` B, `tracking/projects/*.md <= 3 500` B, `IMPACT.md <= 6 000` B) et Warm (`docs/**/*.md <= 4 000` B hors `conception/`) sont respectés.
  3. Zéro référence active `gravity-studio`/`gravity-bridge` hors archives Cold (`specs/archive/`, `tasks/archive/`, `audits/`), zéro chemin absolu machine, 100 % liens relatifs valides.

## 2. Capacités existantes vérifiées
- État M2 établi par `TASK-WS-01` (`45a5ee3`) : `projects.json` v6, `ECOSYSTEM.md` (`3 877` B), `AGENTS.md` (`2 399` B), `tracking/projects/*.md` (`<= 3 367` B), `docs/INDEX.md` + `10` fiches Warm (`<= 3 891` B).
- Conception M1 : [`05-gouvernance-pm-et-plan-execution.md`](../docs/conception/05-gouvernance-pm-et-plan-execution.md) (§ 1, § 4.2 `TASK-WS-03`) et [`sub_orch_m1/handoff.md`](../docs/conception/00-INDEX.md).

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Lot dédié `TASK-WS-03` (`W15`) après `TASK-CORE-05` & `TASK-ARCH-03b`** | Consolide la vérité terrain post-M4 avec `sync_tracking.py` durci avant M6 | Aucun risque sur le code produit | **Retenue** |
| B — Ne pas resynchroniser après M4 | Laisse les blocs `AUTO` et fiches Warm figés à M2 | Risque d'échec `atelier_status.py` / `Porte 3` | Rejetée |

## 4. Architecture retenue
- Exécution de `sync_tracking.py --workspace . --offline --no-apply-docs --ack-editorial` (post-`TASK-ARCH-03a`), alignement de `tracking/projects/_TEMPLATE.md` (liens directs `CHANGELOG.md`), mise à jour `docs/conception/` + `hooks-and-safety.md` (directive `2026-11-26T12:08:26Z` `SessionStart` `"enabled": false`), formulation `plugin/.shared_manifest.json`, `anti-drift-gates.md` (`W1..W17`), archivage des tasks M3 (`5`) + M4 (`14`) vers `tasks/archive/`, validation des `files:` Warm dans `docs/**/*.md`, mise à jour `ROADMAP.md` / `tracking/TRACEABILITY.md` et vérification de conformité Hot/Warm.

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/_TEMPLATE.md`](../tracking/projects/_TEMPLATE.md) et [`docs/conception/00-INDEX.md`](../docs/conception/00-INDEX.md).
- Posture RO stricte sur `../gravity*` et préservation intégrale de `tracking/snapshots/`, `archives/`, `specs/archive/`, `tasks/archive/`.

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-WS-03` | `15` *(done)* | `gravity-workshop` | [`2026-11-26-w15-workshop-post-m4-alignment.md`](../tasks/archive/2026-11-26-w15-workshop-post-m4-alignment.md) | Aligner `projects.json`, `ECOSYSTEM.md`, `ROADMAP.md`, `tracking/projects/*.md` et fiches Warm `docs/` sur l'état post-M4 |
