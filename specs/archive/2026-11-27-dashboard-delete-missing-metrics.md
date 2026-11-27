# Suppression complète & idempotente des métriques (et orphelins) dans le Dashboard

- **Spec ID :** `SPEC-MET-06`
- **Date :** 2026-11-27
- **Statut :** `validated`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`, `AC-6`
- **Projets impactés :** `gravity-metrics` | `gravity`
- **Tasks :** [`2026-11-27-w1-metrics-remove-lifecycle-cleanup.md`](../tasks/2026-11-27-w1-metrics-remove-lifecycle-cleanup.md) · [`2026-11-27-w1-gravity-dashboard-remove-ui-and-ctx.md`](../tasks/2026-11-27-w1-gravity-dashboard-remove-ui-and-ctx.md) · [`2026-11-27-w2-metrics-dashboard-provider-pending-remove.md`](../tasks/2026-11-27-w2-metrics-dashboard-provider-pending-remove.md)

---

## 1. Problème & Critères de succès

L'utilisateur ne peut pas supprimer des métriques inexistantes, orphelines ou déjà partiellement effacées depuis l'onglet Historique du Dashboard Gravity (`gravity` + `gravity-metrics`). L'investigation sur le code et le store réel (`~/.gemini/gravity/metrics/`) a identifié **5 causes liées** :

1. **Pollution de `pending_sessions` :** `dashboard_provider.py::_derive_pending_states_ro` fusionne `active_captures | ignored | session_meta | active_hist - archived` sans vérifier la présence de `brain/<cid>` ni filtrer les sous-agents ou sessions non-Gravity (142 entrées affichées contre 1 réelle via `cli.py pending`).
2. **Absence d'action `Supprimer` sur cartes `À enregistrer` / `Ignorées` :** `_renderPendingCard` ne propose pas `Supprimer`, et `store.py::apply_remove` échoue en `KeyError` / `ValueError("Historique vide.")` si la cible est absente de `history.jsonl`.
3. **Résurrection immédiate après suppression :** `apply_remove` ne purge pas `session_meta.json`, `active_captures.json` ni `ignored.json` ; supprimer une session archivée dont `brain/<cid>` n'existe plus la fait immédiatement réapparaître en fantôme dans `À enregistrer`.
4. **Incompatibilité `detail_slug` vs `label` :** L'UI envoie `target = detail_slug`, mais `history.py::resolve_session_index` ne vérifie que `label` et `conversation_id` (bloquant `remove` et `update-meta` dès que le label contient des espaces ou majuscules).
5. **UI figée sur erreur & bouton `Ignorer` piégeux :** `dispatchMetricsCliAction` ne rafraîchit pas `state.metrics` lors d'un état obsolète, et `_populateSessionSlideOver` expose `Ignorer` sur une session déjà archivée.

### Critères d'acceptation
- **`AC-1` :** `resolve_session_index` résout `detail_slug` (exact puis insensible à la casse) en plus de `label` et `conversation_id` (corrige `remove` et `update-meta`).
- **`AC-2` :** `lifecycle.py` expose `remove_session_meta` et `purge_lifecycle_state` (verrouillés atomiquement via `state_file_lock`) ; `apply_remove` purge l'état lifecycle (`active_captures`, `ignored`, `session_meta`) lorsqu'aucune autre fenêtre de `history.jsonl` ne référence le même `conversation_id`, et supporte `purge_state` + `if_exists` (et `--purge-state` / `--if-exists` en CLI, strict par défaut).
- **`AC-3` :** `dashboard_provider.py::run_action("remove")` appelle `apply_remove(..., purge_reports=..., purge_state=True, if_exists=True, conversation_id=...)` pour une suppression complète et idempotente sans résurrection.
- **`AC-4` :** `_derive_pending_states_ro` s'appuie sur `list_pending_sessions(..., include_ignored=True)` quand `brain_dir` existe (reçu depuis `gravity` via `ctx["brain_dir"]`), exclut `session_meta.json` brut de `pending_sessions`, et ne remonte en orphelins (`brain_exists: false`, `orphan: true`) que les entrées `active_captures.json` et `ignored.json` sans `brain/<cid>`.
- **`AC-5` :** L'UI (`_renderPendingCard`, `_populateSessionSlideOver`, `dispatchMetricsCliAction`) affiche le badge `Transcript absent` + désactive `Enregistrer` si `brain_exists === false || orphan === true`, ajoute `Supprimer` avec `renderInlineConfirm` sur les cartes orphelines/ignorées/`active_capture`, retire `Ignorer` des sessions archivées dans le slide-over, et ferme/rafraîchit l'UI après suppression (y compris en cas d'état obsolète).
- **`AC-6` :** Couverture unitaire complète sur `gravity` et `gravity-metrics`, validation stricte (`validate.py --strict`, `agy plugin validate ./plugin --strict`, `sync_shared.py --check`), zéro `innerHTML`, budget UI `< 150 KiB`.

## 2. Capacités existantes vérifiées
- `milestone_analyzer.py::list_pending_sessions` filtre déjà correctement `brain_dir`, les sous-agents enfants, les sessions non-Gravity et les fenêtres déjà archivées.
- `store.py::purge_session_details` supprime proprement `reports/<slug>.{json,md,html}` quand les fichiers existent.
- `dashboard/api.py::run_metrics_cli_action` et `mcp/server.py` transmettent déjà `brain_dir` pour les actions (`_handle_metrics_action`), mais pas encore pour `get_metrics_state`.

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Filtrer pending sur `list_pending_sessions` + orphelins `active_captures`/`ignored` + `remove` complet idempotent côté dashboard (CLI strict + flags)** | Supprime la pollution (142 -> ~1+orphelins), autorise la purge manuelle des orphelins, empêche toute résurrection, préserve la compatibilité CLI | Touche 2 dépôts (`gravity-metrics` + `gravity`) en 2 vagues | **Retenue** |
| B — Masquer silencieusement tous les orphelins sans bouton UI | Zéro changement UI sur cartes pending | Laisse des entrées mortes dans `active_captures.json`/`ignored.json` sans visibilité utilisateur | Rejetée |
| C — Rendre `cli.py remove` idempotent par défaut | Plus simple | Casserait les attentes des scripts/tests CLI existants attendant une erreur sur cible inexistante | Rejetée |

## 4. Architecture retenue
- **Contrat de données (`dashboard_provider.py` -> UI `gravity`) :**
  - Chaque item de `pending_sessions` et `ignored_sessions` expose `brain_exists: bool` et `orphan: bool`.
  - La réponse de `run_action("remove")` expose `ok: True`, `already_absent: bool`, `cleaned_sources: dict[str, bool]`, `remaining: int`, `message: str`.
  - `get_metrics_state` (`gravity`) transmet `brain_dir` dans `ctx` vers le provider SPI-1 ; `get_metrics_view` inclut `_stat_token(brain_dir)` dans le calcul de signature `since_signature`.
- **Cas limites & sécurité :**
  - **Multi-fenêtres :** Si deux enregistrements dans `history.jsonl` partagent le même `conversation_id` (`window_start_step` distincts), supprimer l'un ne purge pas `session_meta`/`active_captures`/`ignored` tant qu'une autre fenêtre reste dans `history.jsonl`.
  - **Préfixes ambigus :** Un préfixe d'UUID ambigu dans `resolve_session_index` continue de lever `ValueError` (jamais de suppression accidentelle de plusieurs sessions).
  - **Confinement & validation cible :** `_SAFE_SLUG_RE` et `_path_safety.is_within_root` protègent `purge_session_details` ; côté `gravity`, `run_metrics_cli_action` replie sur `conversation_id`/`slug` si `target` ne passe pas `_SAFE_TARGET_RE` (ex. label avec espaces).

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity-metrics.md`](../tracking/projects/gravity-metrics.md) et [`tracking/projects/gravity.md`](../tracking/projects/gravity.md).
- Branche cible validée : `main` (HEAD post-refonte actuel sur `gravity` et `gravity-metrics`).
- Invariants respectés : 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, zéro `innerHTML`, bundle UI `< 150 KiB`, `_shared` intact.

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-MET-06a` | `1` | `gravity-metrics` | [`2026-11-27-w1-metrics-remove-lifecycle-cleanup.md`](../tasks/2026-11-27-w1-metrics-remove-lifecycle-cleanup.md) | Résolution `detail_slug`, purge lifecycle atomique, `apply_remove` étendu & flags CLI |
| `TASK-GRV-06b` | `1` | `gravity` | [`2026-11-27-w1-gravity-dashboard-remove-ui-and-ctx.md`](../tasks/2026-11-27-w1-gravity-dashboard-remove-ui-and-ctx.md) | Propagation `brain_dir`, badge `Transcript absent`, bouton `Supprimer` pending/ignored & refresh UI |
| `TASK-MET-06c` | `2` | `gravity-metrics` | [`2026-11-27-w2-metrics-dashboard-provider-pending-remove.md`](../tasks/2026-11-27-w2-metrics-dashboard-provider-pending-remove.md) | Alignement `_derive_pending_states_ro` sur `list_pending_sessions` + `remove` idempotent SPI-1 |
