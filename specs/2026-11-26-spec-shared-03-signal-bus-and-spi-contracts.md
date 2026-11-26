# Bus de signaux `signal_v1` & contrats `SPI-1..SPI-3`

- **Spec ID :** `SPEC-SHARED-03`
- **Date :** 2026-11-26
- **Statut :** `validated`
- **Critères d'acceptation :** `AC-4`, `AC-5`
- **Projets impactés :** `gravity` | `gravity-architect` | `gravity-workflow` | `gravity-metrics`
- **Tasks :** [`2026-11-26-w5-gravity-shared-signal-bus-and-spi.md`](../tasks/archive/2026-11-26-w5-gravity-shared-signal-bus-and-spi.md)

---

## 1. Problème & Critères de succès
- **Problème (`C2`, `SPI-1..SPI-3`):** Le champ `signals` dans `config/module.json` est purement déclaratif, `gravity-workflow/observability/metrics_signals.py` lit directement le fichier interne `history.jsonl` de `gravity-metrics`, et aucun schéma formel n'encadre `dashboard` (`SPI-1`) ni `capture_policy` (`SPI-2`) dans `validator_core.py`.
- **Exigences & contrats couverts :** `R4`, `AC-4`, `AC-5`, `C1`, `C2`, `SPI-1`, `SPI-2`, `SPI-3`, `SPI-4`.
- **Résultat mesurable :**
  1. `shared/gravity_shared/signal_bus.py` (`< 350` L) lit et écrit l'enveloppe versionnée `signal_v1` dans `$GRAVITY_HOME/signals/<topic>/<slug>.json` via `atomic_io` + `file_lock` + `path_safety` (rejet traversal & symlinks).
  2. `validator_core.py::validate_module_contract` formalise et valide les blocs optionnels `dashboard` (`SPI-1`), `capture_policy` (`SPI-2`) et `signals` (`SPI-3`) dans `module.json`.
  3. Exécution initiale et vérification de `scripts/sync_shared.py --apply` / `--check` sur `gravity/plugin/_shared/` + tests `tests/test_shared_signal_bus.py` à 100 %.

## 2. Capacités existantes vérifiées
- Contrats SPI définis dans [`docs/conception/01-cahier-des-charges.md`](../docs/conception/01-cahier-des-charges.md) (§ 4.2) et [`03-architecture-et-diagrammes.md`](../docs/conception/03-architecture-et-diagrammes.md).
- `gravity/plugin/core/registry.py::validate_module_contract (~L64-L113 [main])` et `gravity/shared/gravity_shared/validator_core.py` (`TASK-SHARED-04`).

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Bus fichiers atomiques `$GRAVITY_HOME/signals/<topic>/<slug>.json` (`signal_v1`) + schémas SPI dans `validator_core`** | 100 % stdlib, sans daemon ni socket, inspectable et atomique sous Linux/Windows | Nécessite validation stricte des slugs et nettoyage traversal | **Retenue** |
| B — Base SQLite ou IPC réseau dédiée | Plus complexe | Risques verrous WAL multi-processus, sur-ingénierie | Rejetée |

## 4. Architecture retenue
- **Enveloppe `signal_v1` :**
  `{"schema_version": 1, "topic": "session-metrics", "producer": "metrics", "emitted_at": "<ISO-UTC>", "sample_count": N, "window_size": W, "payload": {"avg_cache_hit_pct": ..., "avg_error_rate_pct": ..., "avg_cold_waste_usd": ...}}`.
- **Validation `SPI-1..3` dans `validator_core.py` :** vérifie types/clés de `dashboard` (`provider_script`, `views[]`, `actions[]`), `capture_policy` (`commands[]`, `exclude_subcommands[]`, `consultative_bypass`, `label_prefix`) et `signals` (`produces[]`, `consumes[]` en kebab-case).

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity.md`](../tracking/projects/gravity.md) et [`docs/conception/00-INDEX.md`](../docs/conception/00-INDEX.md).
- Dépend des vagues `W2`, `W3`, `W4` (`TASK-SHARED-02..04`) pour clôturer M3 avant l'ouverture parallèle de M4 et M5.

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-SHARED-05` | `5` *(done)* | `gravity` | [`2026-11-26-w5-gravity-shared-signal-bus-and-spi.md`](../tasks/archive/2026-11-26-w5-gravity-shared-signal-bus-and-spi.md) | Créer `signal_bus.py` (`signal_v1`), formaliser `SPI-1..3` dans `validator_core.py` + tests |
