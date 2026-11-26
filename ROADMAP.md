# Roadmap — Écosystème Gravity

## Acquis récents (vagues livrées sur `dev`)

- **Atelier `gravity-workshop` (ex-`gravity-studio`) :** séparation complète de la conception et du suivi Hot/Cold hors des 4 dépôts produits (`gravity`, `gravity-architect`, `gravity-workflow`, `gravity-metrics`).
- **Retrait de `gravity-bridge` :** archivé dans [`archives/gravity-bridge.md`](archives/gravity-bridge.md) au profit de l'exécution 100 % native Antigravity.
- **Orchestration Swarm optimisée par défaut :** `swarm` + `swarm_wave.py` en worktrees isolés (`execution_engine="swarm"`), avec `run_workflow` (`wave_runner.py`) conservé en opt-in explicite et pour `/gravity-workflow evals`.
- **Cockpit & distribution unifiés :** MCP App `open_gravity_dashboard` (`gravity`) et `/gravity update` (`updater.py`, `sources.json`, `--pull`, `--check-updates`).

---

## Prochains lots actifs

1. **Alignement `gravity-studio` -> `gravity-workshop` dans les dépôts suivis :**
   - Mettre à jour la documentation, la résolution/classification atelier (avec rétrocompatibilité `*-studio`) et les evals `[manual]` dans `gravity`, `gravity-metrics` et `gravity-workflow` ([`specs/2026-11-26-rename-gravity-workshop-v1.md`](specs/2026-11-26-rename-gravity-workshop-v1.md)).
2. **Finalisation documentation `gravity` Core (Swarm par défaut) :**
   - Exécuter la task en attente [`tasks/2026-11-25-w1-gravity-core-docs-swarm-default.md`](tasks/2026-11-25-w1-gravity-core-docs-swarm-default.md).
3. **Consolidation & Releases `dev -> main` (sur accord humain) :**
   - Vérification complète via `audit_ecosystem.py --verify-parallel --strict` puis fusion `dev -> main` et tags SemVer annotés sur validation humaine explicite.

---

## Backlog moyen terme

- **Découpage SRP des monolithes critiques :** `metrics/collector.py`, `workflow/python_ast.py`, `workflow/patch_apply.py`.
- **Audit pré-release multi-repos (`gravity/scripts/release_check.py`) :** contrôle lecture seule des branches, tags, manifestes et suites de tests avant release.
- **Observabilité & CI standardisée :** comparateur A/B `gravity-metrics`, garde-fous `/learn` + `evals`, matrice GitHub Actions Linux + Windows.
