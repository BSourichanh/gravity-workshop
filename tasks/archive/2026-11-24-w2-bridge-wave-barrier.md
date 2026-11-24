# Task — `gravity-bridge` : Barrière de vague `batch_id`, verrou dépôt & `validate.py`

- **Vague :** `2`
- **Dépôt cible :** `gravity-bridge` (`../gravity-bridge`)
- **Branche attendue :** `dev`
- **Dépendances :** `["2026-11-24-w1-bridge-workflow-autonomy"]`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-24-gravity-userflow-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Objectif (Caveman dense)
1. Isoler logique barrière de vague (`batch_id`, `callback_mode: "per_thread" | "on_batch_complete"`) dans module SRP `plugin/core/batches.py` (`1` seul réveil consolidé par vague terminée, *fail-fast* immédiat si `close=False`/échec).
2. Verrou `1` job `outbound` (`msg_type="handoff"`) actif (`claimed|dispatched`) par `target_workspace` (jamais bloquer `callback`), avec garde-fou anti-deadlock TTL stale `dispatched` + annulation propre `manage_thread`.
3. Aligner `build_callback_prompt()` (autoriser suite Vague W+1 pré-approuvée sur `depth == 0`, garder `depth >= 1` verrouillé) et durcir `validate.py` (`INT-01/03/06`).

## Ancres exactes (`<= 5` fichiers code hors tests/docs)
1. `plugin/core/batches.py` *(NOUVEAU — SRP, évite gonflement `store.py`)* :
   - Fonctions pures/SQL légères : validation `batch_id` & `callback_mode` (`"per_thread"` défaut rétrocompatible | `"on_batch_complete"`), `evaluate_batch_callback(conn, batch_id, latest_thread_id, latest_close)`, construction payload résumé consolidé de vague, contrôle verrou `has_active_outbound_job(conn, target_workspace)` + détection `dispatched` stale (TTL configurable, défaut raisonnable ex. `1800s`).
2. `plugin/core/store.py` *(branchements minimaux vers `batches.py`, éviter bloat)* :
   - `_migrate_schema (~L402-502)` & `SCHEMA_SQL` — colonnes additives `threads.batch_id TEXT` et `threads.callback_mode TEXT NOT NULL DEFAULT 'per_thread'`.
   - `create_thread (~L895-997)` — enregistrer `batch_id` et `callback_mode`.
   - `add_reply (~L1270-1456)` — déléguer à `evaluate_batch_callback()` : si `callback_mode == "on_batch_complete"`, n'émettre callback que lorsque tous fils du `batch_id` sont `done`, **ou immédiatement** (*fail-fast*) si `close=False` / échec.
   - `claim_next_job (~L1623-1663)` — si `direction='outbound'` et `msg_type='handoff'`, ignorer si `target_workspace` a déjà un job `outbound` `claimed|dispatched` ; **ne jamais bloquer `direction='callback'`**.
   - `reconcile_orphan_jobs (~L1882-1944)` — ajouter détection/remise en erreur ou libération contrôlée des jobs `dispatched` dépassant le TTL stale anti-deadlock + action `cancel_job` / libération dans `manage_thread`.
3. `plugin/mcp/server.py` :
   - `_tool_definitions (~L92-465)`, `_handle_send_message (~L506-560)`, `_handle_manage_thread (~L764-795)` — exposer `batch_id` & `callback_mode` dans `send_message`, et gestion stale/cancel dans `manage_thread`.
4. `plugin/scripts/sidecar_relay.py :: build_callback_prompt (~L233-274)` :
   - Si callback de vague (`batch_id` présent) et `depth == 0` : indiquer résultat consolidé ; si toutes vérifs vertes et plan pré-approuvé comporte Vague W+1, autoriser poursuite sur Vague W+1 sans redemander confirmation ; si `fail-fast` (`close=False`/échec), ordonner arrêt immédiat. Conserver verrou strict `0` sous-dispatch si `depth >= 1`.
5. `plugin/scripts/validate.py :: validate_plugin (~L616-654)` :
   - `INT-01/03/06` : enum `ui.mode` officiel, BOM/LF exhaustif sur tous `.py/.md/.json`, `suggestedPrompts` (`3`, `<= 100 c`, `/cmd — résumé`) en erreur bloquante.

## Décisions & Invariants (intacts)
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- **100 % stdlib Python 3.10+**, UTF-8 sans BOM, LF, **0 `hooks.json`**, **0 écriture workspace**, `"python3"` dans `mcp_config.json`, tests isolés `TemporaryDirectory`.
- Budgets durs : `plugin/skills/gravity-bridge/SKILL.md <= 3 500 o` (compacter si besoin vers `references/`), `plugin/rules/AGENTS.md <= 420 o`, `AGENTS.md <= 2 500 o`.
- `CHANGELOG.md` (`[Unreleased]`) et tests complets (`batch_id` consolidé + fail-fast, verrou outbound vs callback non bloqué, TTL stale `dispatched`, `validate.py`).

## Critères d'acceptation & Vérifications (intacts)
- [ ] `batch_id` + `callback_mode="on_batch_complete"` émettent 1 seul callback consolidé en fin de vague et 1 callback fail-fast si `close=False`
- [ ] Verrou `outbound` empêche 2 jobs actifs simultanés sur un même `target_workspace` sans jamais bloquer `callback`, avec TTL stale `dispatched` anti-deadlock
- [ ] `validate.py --strict` vérifie `ui.mode`, BOM/LF complet, `suggestedPrompts` ; `SKILL.md <= 3 500 o`
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python3 -m unittest discover -s tests -p "test_*.py" -v
  ```

## Contrat retour autonome (`caveman ultra` + mini-suivi)
- Exécuter sous `/gravity-workflow standard` en `caveman ultra` (0 `ask_question` ; si bloqué : `reply_thread(..., close=False, dispatch=False)` + motif).
- Mini-suivi 1 ligne/jalon : `[START]`, `[PLAN]`, `[BUILD]`, `[REVIEW]`, `[APPLY_DEV]`, `[DONE]` ou `[BLOCKED] <cause>`.
- Si `review_pipeline.py` (`workspace="branch"`) `PASS` : appliquer `last_verified.patch` sur `dev`, re-vérifier `dev` et nettoyer worktree (best-effort) avant `reply_thread(..., close=True, dispatch=False)`.
- Retour structuré : `status`, `files`, résultats exacts 3 commandes, taille octets `SKILL.md`, entrée `CHANGELOG.md`, `file_refs` relatifs (`1..20`, 0 sous-dispatch `depth >= 1`).
