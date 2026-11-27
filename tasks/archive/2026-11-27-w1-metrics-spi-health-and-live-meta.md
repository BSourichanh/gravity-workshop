# Task — `gravity-metrics` : Vues SPI-1 `health` + `live-meta` et nettoyage `collector.py`

- **Task ID :** `TASK-ARCH-02b`
- **Spec ID :** `SPEC-ARCH-02`
- **Spec source :** `specs/2026-11-27-ddd-boundaries-and-p1-hardening.md`
- **Acceptance Criteria Covered :** `AC-5`
- **Date / Statut :** `2026-11-27` — done *(commit `dev` : `dad97fd`)*
- **Vague :** `1`
- **Nom de vague :** `Fournisseurs SPI-1 & durcissements P1 compagnons`
- **Dépôt cible :** `gravity-metrics` (../gravity-metrics)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Exposer les vues `SPI-1` `--view health` et `--view live-meta` depuis `gravity-metrics/plugin/scripts/dashboard_provider.py` afin de supprimer toute lecture directe de `$GRAVITY_HOME/metrics/` (`history.jsonl`, `METRICS.md`, `active_captures.json`, `session_meta.json`) côté `gravity` Core (`doctor.py` et `live_provider.py`), et nettoyer les deux blocs `except ImportError:` morts dans `plugin/metrics/collector.py`.

## Décisions figées
- Décision 1 : `dashboard_provider.py::get_health_view` s'exécute en RO strict, vérifie l'absence de symlink/jonction sur `(m_home, data/, history.jsonl, METRICS.md)`, la présence de `history.jsonl` et `METRICS.md` (`WARN` `"history.jsonl/METRICS.md absent(s)"`), puis valide strictement chaque ligne UTF-8 non vide de `history.jsonl` (`dict` JSON attendu ; `WARN` `"history.jsonl invalide"` si erreur), sinon `OK` `f"{sessions} session(s)"` ; sortie `{"ok": True, "status": status, "summary": summary, "warnings": warnings}`.
- Décision 2 : `dashboard_provider.py::get_live_meta_view` vérifie `is_symlink_or_junction` sur `m_home`, `active_captures.json` et `session_meta.json`, lit les maps `captures` et `sessions` en filtrant les worktrees via le filtre de `load_session_meta` / `workspace_resolver` sans jamais écrire sur disque, calcule `signature = _short_digest([str(m_home), _stat_token(cap_path), _stat_token(meta_path)])` (compatibilité exacte `live_provider.py`), et retourne `{"ok": True, "active_captures": ..., "session_meta": ..., "signature": sig}` (support optionnel du fast-path `since_signature`). Rester strictement `< 800` L.
- Décision 3 : Déclarer `"health"` et `"live-meta"` dans `plugin/config/module.json` (`dashboard.views` sans toucher `role` L5 qui relève de `TASK-DOC-02e`).
- Décision 4 : Dans `plugin/metrics/collector.py`, remplacer les 2 blocs `try/except ImportError:` (`~L70-L122` et `~L125-L211`) par des imports directs depuis `.technical_signals` et `.workspace_resolver`, et supprimer les imports/alias devenus orphelins (`math` L6, `re` L8, `_shared_discover_known_repos` L17, `_shared_normalize_worktree_path` L18).

## Périmètre (`<= 5` fichiers code/JSON hors tests/docs)
- **Inclus :**
  - `plugin/scripts/dashboard_provider.py` *(code, 1/3)*
  - `plugin/config/module.json` *(JSON manifeste, 2/3)*
  - `plugin/metrics/collector.py` *(code, 3/3)*
  - `tests/test_dashboard_provider.py`, `tests/test_technical_and_workspace.py` *(tests, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code)*
- **Exclu :** `plugin/config/module.json::role`, `plugin/plugin.json`, `AGENTS.md`, `README.md`, `SKILL.md` (traités en Vague 4 par `TASK-DOC-02e`), `_shared/`.

## Ancres exactes
- `plugin/scripts/dashboard_provider.py::main (~L560-L604)` — *ajouter `get_health_view` et `get_live_meta_view` RO, puis dispatcher `--view health` et `--view live-meta` dans `main`*
- `plugin/config/module.json (~L22-L29)` — *ajouter `"health"` et `"live-meta"` dans `dashboard.views`*
- `plugin/metrics/collector.py::collect_run_metrics (~L6-L19, ~L70-L211)` — *supprimer les 2 blocs `except ImportError:` morts et imports/alias orphelins (`math`, `re`, `_shared_discover_known_repos`, `_shared_normalize_worktree_path`)*
- `tests/test_dashboard_provider.py (~L59-L400)` — *couvrir `--view health` (OK, absent, JSONL corrompu, symlink) et `--view live-meta` (captures, session_meta filtré worktrees, signature, symlink)*
- `tests/test_technical_and_workspace.py (~L85-L308)` — *confirmer non-régression de `collector.py` sans fallback mort*
- `CHANGELOG.md (~L8-L60)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, confinement RO `_path_safety.is_symlink_or_junction`, `dashboard_provider.py < 800` L, `_shared/` intact.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `dashboard_provider.py --view health --json` reproduit la sémantique stricte de santé `metrics` sans écriture disque.
- [ ] `dashboard_provider.py --view live-meta --json` retourne `active_captures`, `session_meta` (worktrees filtrés) et `signature` compatible `live_provider.py`.
- [ ] `module.json` déclare `"health"` et `"live-meta"` dans `dashboard.views`.
- [ ] `collector.py` importe directement `.technical_signals` et `.workspace_resolver` sans bloc `except ImportError:` mort.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 ../gravity/scripts/sync_shared.py --check --repos gravity-metrics && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des vérifications et confirmation de l'entrée `CHANGELOG.md`.
