# Callback retour sécurisé `gravity-bridge`

- **Date :** 2026-11-22
- **Statut :** `done`
- **Projets impactés :** `gravity-bridge` (`v0.2.0`)
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5+`
- **Handoffs :** [`2026-11-22-gravity-bridge-caller-callback.md`](../../handoffs/archive/2026-11-22-gravity-bridge-caller-callback.md)

---

## 1. Problème & Critères de succès

### Problème constaté
Lors de l'exécution réelle du fil `thr-20261122-f0c3d0` (`gravity-studio` → `gravity-architect`), l'agent cible a tenté de pousser son retour directement dans la conversation appelante (`f80dab92-...`), mais s'est heurté à trois blocages structurels :
1. L'anti-boucle `depth=1` interdit tout sous-dispatch sortant depuis une conversation ouverte par Bridge (`reply_thread(..., dispatch=false)` uniquement).
2. Le workspace appelant (`gravity-studio`) n'avait pas de micro-sidecar lié (`sidecar_status: unlinked`).
3. Bridge fonctionne uniquement en mode *pull* pour le retour : la réponse reste en base SQLite jusqu'à ce que l'appelant lance `/gravity-bridge read <thread_id>`.

### Critères de succès
- Lorsqu'un appelant lance un `handoff` ou une `question` depuis une conversation Antigravity App avec notification retour activée, la clôture par le projet cible (`reply_thread(..., close=True, dispatch=False)`) peut réveiller automatiquement la conversation appelante (`caller_conversation_id`) **en un coup unique** (*one-shot*), sans jamais relâcher l'anti-boucle `depth=1`.
- Si le sidecar de `from_workspace` est `offline` ou `unlinked`, le `reply_thread` du projet cible réussit toujours en base sans échec (*dégradation gracieuse*).

---

## 2. Capacités natives Antigravity vérifiées
- `agentapi send-message` permet déjà de pousser un message dans une conversation existante via son `conversation_id`, exécuté par le micro-sidecar du workspace propriétaire (`sidecar_relay.py`).
- Aucune primitive native Antigravity ne relie une session Bridge distante (`depth=1`) à la `caller_conversation_id` d'origine sans passer par le relais côté appelant : l'orchestration côté serveur SQLite `gravity-bridge` est justifiée.

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A. Callback one-shot piloté côté serveur (`notify_caller=true`)** | Préserve 100 % l'anti-boucle `depth=1` côté agent cible ; pré-approuvé lors du feu vert initial ; dégradation gracieuse | Ajoute 3 colonnes SQLite + routage job `direction='callback'` | **Retenue** |
| **B. Autoriser la cible `depth=1` à faire `reply_thread(..., dispatch=true)`** | Semble plus direct | Brise la barrière anti-boucle (risque de ping-pong multi-agents non borné) | **Rejetée** |
| **C. Rester en *pull* pur (`/gravity-bridge read`)** | Aucun code à ajouter | Friction UX : oblige l'utilisateur à surveiller manuellement la fin du lot | **Rejetée** |

---

## 4. Architecture retenue

### A. Schéma SQLite WAL (migration idempotente dans `core/store.py`)
- **`threads` :** ajouter `caller_conversation_id TEXT`, `notify_caller INTEGER NOT NULL DEFAULT 0 CHECK (notify_caller IN (0, 1))`, `callback_dispatched_at TEXT`.
- **`jobs` :** ajouter `direction TEXT NOT NULL DEFAULT 'outbound' CHECK (direction IN ('outbound', 'callback'))`.

### B. Enregistrement de l'intention au départ (`send_message` / `dispatch_thread`)
- `send_message` et `dispatch_thread` acceptent `notify_caller: bool` optionnel (avec `caller_conversation_id` déjà fourni).
- **Résolution par défaut (*Auto si prêt*) :** si `notify_caller` est omis/`None`, il est résolu automatiquement à `true` lorsque `caller_conversation_id` est présent **et** que le sidecar de `from_workspace` est `online` (sinon `false`). Désactivable explicitement via `notify_caller=false`.
- Si `notify_caller=true` est forcé alors que le sidecar de `from_workspace` est `unlinked` ou `offline`, l'envoi ne bloque pas mais retourne un avertissement explicite (proposant `/gravity-bridge link <from_slug>`).
- Le feu vert humain unique initial autorise à la fois le dispatch sortant (`outbound`) **et** le callback retour unique (`callback`) vers `caller_conversation_id`.

### C. Déclenchement serveur one-shot dans `reply_thread`
- L'agent cible (`depth=1`) appelle toujours `reply_thread(..., close=True, dispatch=False)` — aucune permission de sous-dispatch ne lui est donnée.
- Côté serveur MCP (`_handle_reply_thread`), dans une transaction `BEGIN IMMEDIATE` :
  - Vérifie **toutes** les conditions : `close is True`, expéditeur == `thread["to_workspace"]`, `notify_caller == 1`, `approved == 1`, `caller_conversation_id` non nul et `!= target_conversation_id`, `callback_dispatched_at IS NULL`, et aucun job actif sur ce fil.
  - Si le sidecar de `from_workspace` est `online` : scelle `callback_dispatched_at` atomiquement et crée un **unique** job (`target_workspace = thread["from_workspace"]`, `direction = "callback"`, `action = "send_message"`, `target_conversation_id = caller_conversation_id`).
  - Sinon (`offline` ou `unlinked`) : ne lève aucune erreur et retourne `callback_status: "skipped_sidecar_offline" | "skipped_sidecar_unlinked"` (le retour reste lisible via `/gravity-bridge read`).

### D. Relais Sidecar (`scripts/sidecar_relay.py` & `core/store.py`) — 4 invariants critiques
- Pour `direction == "callback"`, exécuter strictement `agentapi send-message` sur `caller_conversation_id` avec un message préfixé `[GRAVITY-BRIDGE | CALLBACK | thread=<id> | depth=1]` rappelant de ne pas re-dispatcher :
  1. **Répertoire de travail (`cwd`) :** résoudre `cwd` depuis le workspace cible du job (`job["target_workspace"]`, soit `from_workspace`), jamais depuis `thread["target_canonical_path"]`.
  2. **Conversation cible (`target_conv`) :** résoudre strictement depuis `job["target_conversation_id"]` / `thread["caller_conversation_id"]`, jamais depuis `thread["target_conversation_id"]`.
  3. **Zéro repli `new-conversation` :** si `agentapi send-message` échoue, marquer le job `failed` proprement sans jamais créer de nouvelle conversation.
  4. **Finalisation sans pollution anti-boucle :** sur `returncode == 0` d'un job `callback`, appeler directement `store.complete_job(..., status="completed")` **sans jamais appeler `mark_job_dispatched` ni écraser `threads.target_conversation_id`** (sans quoi `caller_conversation_id` entrerait dans `list_target_conversation_ids()` et bloquerait la conversation appelante par l'anti-boucle).

### Décisions arbitrées
1. **Valeur par défaut (`notify_caller`) :** **Auto si prêt** — résolu à `true` dès que `caller_conversation_id` est fourni et que le sidecar appelant est `online` ; opt-out via `notify_caller=false`.
2. **Déclencheur :** **Uniquement à la clôture** (`reply_thread(..., close=True)` émis par `to_workspace`), scellé atomiquement (`callback_dispatched_at`), strictement 1 seul callback par fil.

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`templates/repo-standard.md`](../templates/repo-standard.md), [`tracking/projects/gravity-bridge.md`](../tracking/projects/gravity-bridge.md) et `../gravity-bridge/AGENTS.md` :
  - **100 % stdlib Python 3.10+** ; **zéro hook permanent** ; stockage centralisé `~/.gemini/gravity/bridge/` ; tests isolés (`TemporaryDirectory`) ; migration SQLite idempotente.
  - Conserve strictement l'anti-boucle `depth=1` côté conversation cible (le callback est émis par le serveur MCP et exécuté par le sidecar du workspace appelant, une seule fois).

---

## 6. Découpage en handoffs
1. [`2026-11-22-gravity-bridge-caller-callback.md`](../handoffs/2026-11-22-gravity-bridge-caller-callback.md) — *Schéma SQLite WAL (`caller_conversation_id`, `notify_caller`, `callback_dispatched_at`, `direction`), déclenchement serveur one-shot dans `reply_thread`, relais sidecar sécurisé, docs et tests (`v0.2.0` sur `dev`).*
