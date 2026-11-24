# `gravity-bridge` : callback retour sécurisé (`v0.2.0`)

- **Dépôt cible :** `gravity-bridge` (`../gravity-bridge`)
- **Branche attendue :** `dev` *(préparer `0.2.0` sur `dev` ; aucun merge `main`, tag ni `git push`)*
- **Spec source :** `specs/2026-11-22-bridge-caller-callback.md` *(atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-22` — `done` *(livré sur `dev` commit `4cab83d`)*

---

## Contexte & Objectif
Aujourd'hui, `gravity-bridge` (`v0.1.0`) fonctionne uniquement en *pull* pour le retour d'un `handoff` ou d'une `question` : lorsque l'agent cible (`depth=1`) clôt un fil avec `reply_thread(..., close=True, dispatch=False)`, la réponse reste en base SQLite jusqu'à ce que l'utilisateur ou la conversation appelante interroge manuellement `/gravity-bridge read <thread_id>`. L'agent cible ne peut pas réveiller l'appelant lui-même à cause de l'interdiction anti-boucle (`depth=1`).

L'objectif pour **`gravity-bridge v0.2.0`** est d'ajouter un **callback retour one-shot piloté par le serveur MCP** vers `caller_conversation_id`, pré-approuvé au départ par l'humain et exécuté par le sidecar du workspace appelant à la clôture du fil — sans jamais relâcher l'anti-boucle `depth=1`.

---

## Décisions figées

### 1. Schéma SQLite WAL & migration idempotente (`plugin/core/store.py`)
- **`threads` :** ajouter 3 colonnes (DDL + `_migrate_schema` idempotent via `ALTER TABLE` si absentes) :
  - `caller_conversation_id TEXT`
  - `notify_caller INTEGER NOT NULL DEFAULT 0 CHECK (notify_caller IN (0, 1))`
  - `callback_dispatched_at TEXT`
- **`jobs` :** ajouter 1 colonne (DDL + `_migrate_schema` idempotent) :
  - `direction TEXT NOT NULL DEFAULT 'outbound' CHECK (direction IN ('outbound', 'callback'))`
- Index `idx_jobs_one_pending_per_thread` conservé : un seul job `queued`/`claimed` actif par fil à la fois.

### 2. Intention au départ (`send_message` & `dispatch_thread` dans `plugin/mcp/server.py` / `store.py`)
- Ajouter le paramètre optionnel `notify_caller` (`boolean`, optionnel) à `send_message` et `dispatch_thread`.
- **Résolution *Auto si prêt* :**
  - Si `notify_caller` est omis (`None`) : résolu automatiquement à `True` lorsque `caller_conversation_id` est non nul **et** que le sidecar de `from_workspace` (ou du workspace appelant sur `dispatch_thread`) a `sidecar_status == "online"` ; sinon résolu à `False`.
  - Si `notify_caller=False` explicite : désactivé (`0`).
  - Si `notify_caller=True` explicite alors que le sidecar appelant est `offline` ou `unlinked` : enregistrer `notify_caller=1` sans bloquer l'envoi, et inclure un avertissement informatif non bloquant dans la réponse (proposant `/gravity-bridge link <from_slug>` / activation).
- Stocker `caller_conversation_id` et `notify_caller` sur le fil (et dans `dispatch_thread` si fournis, en préservant l'existant si déjà définis et non écrasés).
- Le feu vert humain unique (`approved=True` sur `dispatch=True`) couvre l'envoi initial (`outbound`) **et** le callback retour unique (`callback`).

### 3. Déclenchement serveur one-shot dans `reply_thread` (`plugin/mcp/server.py` & `store.py`)
- L'agent cible (`depth=1`) continue d'appeler `reply_thread(..., close=True, dispatch=False)` (aucun changement de permission côté cible ; l'anti-boucle `depth=1` reste 100 % fail-closed).
- Dans une transaction **`BEGIN IMMEDIATE`** lors d'un `reply_thread`:
  - Déclencher le callback **uniquement** si toutes ces conditions sont réunies :
    1. `close is True`
    2. l'expéditeur du reply (`sender["slug"]`) est `thread["to_workspace"]`
    3. `thread["notify_caller"] == 1` et `thread["approved"] == 1`
    4. `thread["caller_conversation_id"]` est présent et `!= thread["target_conversation_id"]`
    5. `thread["callback_dispatched_at"] IS NULL` (unicité *one-shot* anti-rejeu)
    6. aucun job `queued` ou `claimed` n'existe encore sur `thread_id` (y compris après clôture atomique des jobs `outbound` `dispatched` précédents dans le même `add_reply`/flux)
  - Vérifier alors le statut sidecar de `thread["from_workspace"]` :
    - Si `online` : renseigner `callback_dispatched_at = now_iso` atomiquement et insérer un unique job (`target_workspace = thread["from_workspace"]`, `direction = "callback"`, `action = "send_message"`, `target_conversation_id = thread["caller_conversation_id"]`, `message_id = replied["message_id"]`, `status = "queued"`). Retourner `callback_status: "queued"` (ou `"dispatched"` après `wait_seconds`) + `callback_job`.
    - Si `offline` ou `unlinked` : **ne jamais lever d'erreur** (`add_reply` et `close=True` réussissent normalement) et retourner `callback_status: "skipped_sidecar_offline"` ou `"skipped_sidecar_unlinked"`.

### 4. Relais Sidecar (`plugin/scripts/sidecar_relay.py` & `plugin/core/store.py`) — 4 invariants critiques
1. **Répertoire de travail (`cwd`) :** pour tout job, résoudre `cwd` depuis le workspace propriétaire du job (`job["target_workspace"]` → table `workspaces.canonical_path`, soit `from_workspace` pour un `callback` et `to_workspace` pour un `outbound`), **jamais** aveuglément depuis `thread["target_canonical_path"]`.
2. **Conversation cible (`target_conv`) :** pour `direction == "callback"`, résoudre strictement `target_conv = job["target_conversation_id"] or thread.get("caller_conversation_id")`, **jamais** `thread["target_conversation_id"]`.
3. **Zéro repli `new-conversation` sur callback :** pour `direction == "callback"`, exécuter strictement `agentapi send-message` sur `caller_conversation_id` ; si `returncode != 0`, passer le job à `status="failed"` sans jamais déclencher de repli `new_conversation`. Préfixer le prompt callback avec `[GRAVITY-BRIDGE | CALLBACK | thread=<id> | from=<to_workspace> | status=done | depth=1]` (incluant la consigne de ne pas re-dispatcher automatiquement et de lire le fil si besoin).
4. **Finalisation sans pollution anti-boucle (`CRITIQUE`) :** lorsqu'un job `direction == "callback"` réussit (`returncode == 0`), appeler directement `store.complete_job(job_id, status="completed", exit_code=0, target_conversation_id=target_conv)` **sans jamais appeler `mark_job_dispatched` ni mettre à jour `threads.target_conversation_id`**.
   - *Pourquoi :* `store.list_target_conversation_ids()` lit `threads.target_conversation_id` (et les jobs actifs) pour identifier les conversations ouvertes *par* Bridge (`depth=1`). Si `caller_conversation_id` était écrit dans `threads.target_conversation_id`, l'appelant d'origine serait ensuite bloqué par l'anti-boucle `assert_dispatch_allowed()` ! De même, ne compter dans `list_target_conversation_ids()` que les conversations `outbound` (ou `threads.target_conversation_id`).

---

## Périmètre
- **Inclus :**
  - `plugin/core/store.py` (migration schéma + `notify_caller` / `caller_conversation_id` / `callback_dispatched_at` / `direction` + job callback atomique + `list_target_conversation_ids()` sûr + résolution `canonical_path` du job).
  - `plugin/mcp/server.py` (paramètre `notify_caller` sur `send_message`/`dispatch_thread`, déclenchement + réponse `callback_status`/`callback_job` dans `_handle_reply_thread`).
  - `plugin/scripts/sidecar_relay.py` (support `direction == "callback"`, prompt callback dédié, `cwd` par `job["target_workspace"]`, pas de repli `new-conversation`, `complete_job` direct sans `mark_job_dispatched`).
  - `plugin/skills/gravity-bridge/SKILL.md` & `plugin/rules/AGENTS.md` (< 2048 o, documenter `notify_caller` auto-si-prêt et le comportement callback).
  - `plugin/plugin.json` (`"version": "0.2.0"`, 9 champs officiels, UTF-8 sans BOM), `README.md`, `plugin/README.md`, `CHANGELOG.md` (`## [0.2.0] - 2026-11-22`).
  - Tests unitaires isolés dans `tests/test_store.py`, `tests/test_mcp_server.py`, `tests/test_sidecar_relay.py`.
- **Exclu :**
  - Callback sur réponses intermédiaires (`close=False`).
  - Relâchement de l'anti-boucle `depth=1` côté conversation cible.
  - UI MCP App dédiée (lot séparé) ; merge `main`, tag ou `git push`.

## Fichiers probables
- `plugin/core/store.py`
- `plugin/mcp/server.py`
- `plugin/scripts/sidecar_relay.py`
- `plugin/skills/gravity-bridge/SKILL.md`
- `plugin/rules/AGENTS.md`
- `plugin/plugin.json`
- `README.md`, `plugin/README.md`, `CHANGELOG.md`
- `tests/test_store.py`, `tests/test_mcp_server.py`, `tests/test_sidecar_relay.py`

---

## Invariants à respecter (`../gravity-bridge/AGENTS.md`)
- Branche **`dev`** obligatoire ; *Conventional Commits* ; Git & versioning gérés par le chef d'orchestre uniquement (jamais par sous-agents/`swarm`).
- **100 % bibliothèque standard Python 3.10+** dans `plugin/`, `install.py` et `tests/` ; UTF-8 sans BOM, LF ; KISS, YAGNI, DRY, SOLID, CUPID.
- **Zéro hook permanent** (aucun `hooks.json`) ; stockage centralisé exclusivement sous `$GRAVITY_BRIDGE_HOME` > `$GRAVITY_HOME/bridge` > `~/.gemini/gravity/bridge/`.
- Conserver `"command": "python3"` dans `plugin/mcp_config.json` côté dépôt.
- Isolation stricte des tests (`TemporaryDirectory`, variables temporaires, zéro accès à `~/.gemini/`).

## Critères d'acceptation & Vérifications obligatoires
- [ ] Migration SQLite WAL idempotente testée sur base `v0.1.0` existante (`threads` et `jobs` migrés sans perte de données).
- [ ] `notify_caller` résolu automatiquement à `True` uniquement si `caller_conversation_id` fourni + sidecar appelant `online`, désactivable via `notify_caller=False`, et avertissement non bloquant si `notify_caller=True` forcé avec sidecar appelant `offline`/`unlinked`.
- [ ] `reply_thread(..., close=True, dispatch=False)` déclenche un unique job `direction="callback"` vers `caller_conversation_id` si prêt, reste *one-shot* (`callback_dispatched_at` empêche tout second callback), et dégrade gracieusement (`skipped_sidecar_offline` / `skipped_sidecar_unlinked`) sinon.
- [ ] `sidecar_relay.py` exécute le callback dans le `cwd` du workspace appelant sans repli `new-conversation`, marque `completed` sans écraser `threads.target_conversation_id`, et `list_target_conversation_ids()` **n'inclut pas** `caller_conversation_id` (l'appelant peut continuer à dispatcher ultérieurement, tandis que la cible `depth=1` reste bloquée).
- [ ] Toutes les vérifications passent avec `0` erreur après la dernière édition :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

---

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Transmission possible via `/gravity-bridge` :** après **feu vert humain unique** avant tout `dispatch=true`.
- **Retour attendu pour `gravity-studio` :** fournir via `reply_thread` la liste des fichiers modifiés, le hash commit sur `dev`, la sortie exacte des 3 vérifications obligatoires et l'entrée `CHANGELOG.md` (`0.2.0`).
