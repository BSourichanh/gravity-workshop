# Spécification d'Architecture — Gravity Bridge (`v0.1.0`)

> **Statut :** Spécification révisée (post `/grill-me` UX — architecture Sidecars Antigravity App + `agentapi`)  
> **Cible :** Plugin Antigravity compagnon (`BSourichanh/gravity-bridge`, ex. `../gravity-bridge`)  
> **Contrainte cœur :** **100 % bibliothèque standard Python 3**, zéro dépendance tierce, zéro CLI `agy`, zéro hook permanent, zéro fichier déposé dans les workspaces cibles.

---

## 1. Résumé exécutif

**Gravity Bridge** (`gravity-bridge` / `/gravity-bridge`) est un plugin Antigravity autonome conçu pour supprimer les transferts manuels de fichiers `.md` entre workspaces locaux tout en respectant strictement l'isolation par dossier de chaque dépôt.

Dans l'écosystème actuel :
- La réflexion, l'architecture multi-projets et le cadrage ont lieu dans l'atelier (`gravity-architect`).
- Chaque projet cible (`gravity`, `gravity-metrics`, etc.) dispose d'un périmètre propre (ses `AGENTS.md`, règles, hooks et tests) et de son propre projet dans **Antigravity App**.

**Ce que permet `gravity-bridge` :**
1. **Depuis un Projet A dans Antigravity App :** après **une validation humaine unique** (ou groupée si plusieurs projets sont ciblés), l'agent enregistre un fil typé (`question`, `handoff`, `info`) dans une boîte aux lettres SQLite centralisée et pousse un job pris en charge par le micro-sidecar du Projet B.
2. **Création et reprise natives dans le Projet B :** via l'exécutable officiel `agentapi` fourni aux Sidecars (`agentapi new-conversation` / `agentapi send-message`), une **vraie conversation native** apparaît directement dans la barre latérale du Projet B dans Antigravity App, avec son `projectId`, ses permissions, ses règles et son `AGENTS.md`.
3. **Boucle de retour structurée :** la conversation cible répond dans le même fil via l'outil MCP `reply_thread` (en transmettant son `conversation_id`), ce qui clôture le job `dispatched` en `completed` ; l'utilisateur peut suivre en direct la conversation dans le Projet B et consulter le résumé dans le Projet A via `/gravity-bridge`.

> [!IMPORTANT]
> **Pivot UX validé (retrait total du moteur CLI `agy`) :** La première ébauche `v0.1.0` lançait des sessions CLI headless `agy` isolées dans `~/.gemini/antigravity-cli/`, invisibles dans les Projets d'Antigravity App et bloquées sur les commandes en mode headless. Antigravity App fournit officiellement les **Sidecars** et l'outil **`agentapi`** (`agentapi new-conversation` / `agentapi send-message`), chaque sidecar étant rattaché à un `projectId` dans `~/.gemini/config/config.json`. `gravity-bridge` s'appuie donc exclusivement sur un micro-sidecar léger par projet cible et `agentapi`, sans jamais lancer de CLI `agy` ni lire/écrire les bases internes privées d'Antigravity (`~/.gemini/antigravity/`).

---

## 2. Décisions d'architecture verrouillées

| Axe | Décision retenue | Justification |
| :--- | :--- | :--- |
| **Périmètre** | Communication inter-projets locaux (atelier ↔ projets ou projet ↔ projet) | Chaque dépôt garde 1 dossier = 1 périmètre ; zéro pollution entre dépôts |
| **Moteur de dispatch** | Sidecars Antigravity App (`agentapi new-conversation` / `agentapi send-message`) + SQLite WAL (**zéro CLI `agy`**) | Crée et poursuit de vraies conversations visibles dans la barre latérale du bon projet de l'App |
| **Liaison des projets** | 1 micro-sidecar léger + 1 projet sidecar dédié `<nom> (Bridge)` par dépôt cible | Antigravity App masque de `Projects` tout projet marqué `"sidecar"` dès qu'il a `0` conversation ; `/gravity-bridge link` et `install.py --link` créent donc un projet sidecar dédié `<nom> (Bridge)` (miroir `projectResources`/`settings`/`permissionGrants` du projet utilisateur détecté), activent `config.json` (`"enabled": true`, `"schemaVersion": 1`) et retirent `"sidecar"` de tout projet utilisateur pollué afin qu'il reste visible en permanence même vide |
| **Boucle de retour** | Retour structuré via MCP `reply_thread` dans `bridge.db` | L'agent cible écrit son rapport dans SQLite ; l'utilisateur suit le travail en direct dans le Projet B et lit la synthèse dans le Projet A via `/gravity-bridge` |
| **Suivi multi-tours** | **1 fil = 1 conversation App** (`send-message` par défaut, repli propre sur `new-conversation` si absente) | `reply_thread(..., dispatch=true)` réutilise le `target_conversation_id` dans le Projet B |
| **Disponibilité & Fail-fast** | Heartbeat sidecar périodique dans `bridge.db` + **refus immédiat** si sidecar absent/arrêté | Zéro attente silencieuse si le projet cible n'est pas lié/démarré ; proposition de dépôt passif (`dispatch=false`) et aide `/gravity-bridge link` |
| **Validation humaine** | Feu vert humain unique conservé avant tout `dispatch=true` (validation groupée si multi-cibles) | Empêche toute création non voulue de conversation distante et renforce l'anti-boucle |
| **Modèle de messages** | Fils typés légers (`question`, `handoff`, `info`, `reply`), statuts `open` / `done`, `file_refs` informatifs | Suffisant pour cadrage, questions et délégation de lots sans usine à tickets |
| **Packaging** | Dépôt Git & plugin compagnon autonome (`BSourichanh/gravity-bridge`) | **Zéro hook permanent** (0 ms hors usage) ; 100 % stdlib Python 3 ; installable sur tout projet |
| **Interface v0.1.0** | 100 % conversationnelle Markdown (≤ 12 lignes) ; panneau MCP App (`aux_pane` / `global`) différé en **`v0.2.0`** | Livrer et fiabiliser d'abord Sidecars + `agentapi` + `/gravity-bridge link` |

---

## 3. Architecture & Flux d'exécution

```mermaid
flowchart LR
    WS_A["Projet A (Antigravity App)"] -->|"/gravity-bridge"| MCP["Serveur MCP stdio (mcp/server.py)"]
    MCP <-->|"SQLite WAL + busy_timeout"| DB[("~/.gemini/gravity-bridge/bridge.db")]
    RELAY["Micro-Sidecar Projet B (scripts/sidecar_relay.py)"] <-->|"Heartbeat + claim jobs"| DB
    RELAY -->|"agentapi new-conversation / send-message"| APP_B["Conversation native App (Projet B)"]
    APP_B -->|"MCP reply_thread + conversation_id"| MCP
    WS_B["Projet B (Antigravity App)"] -->|"/gravity-bridge read / take"| MCP
```

### Scénarios nominaux

1. **Dispatch initial avec création de conversation native (Projet A → Projet B) :**
   - Dans le Projet A, l'utilisateur donne son feu vert unique pour le(s) message(s) proposé(s).
   - L'agent appelle `send_message(..., to_workspace="gravity-metrics", msg_type="handoff", approved=True, dispatch=True)`.
   - Le serveur MCP vérifie que le micro-sidecar de `gravity-metrics` a un heartbeat frais (`sidecar_status == "online"`). Sinon, il refuse le dispatch immédiatement avec une erreur explicite (proposant `dispatch=False` ou `/gravity-bridge link`).
   - Le serveur MCP enregistre le fil + message #1 + un job `queued` (`action="new_conversation"`).
   - Le micro-sidecar `gravity-bridge-gravity-metrics` (exécuté par Antigravity App avec le `projectId` de `gravity-metrics`) verrouille atomiquement le job (`claimed`), exécute `agentapi new-conversation`, capture le `target_conversation_id` si disponible, puis passe le job à `dispatched`.
   - La nouvelle conversation s'ouvre dans la barre latérale du Projet B dans Antigravity App. L'agent du Projet B exécute la demande et répond via `reply_thread(thread_id, from_workspace="gravity-metrics", body=..., conversation_id=...)`, ce qui passe le job à `completed`.
2. **Suivi multi-tours sur la même conversation (`1 fil = 1 conversation App`) :**
   - Depuis le Projet A, l'utilisateur relance via `/gravity-bridge reply <thread_id> --dispatch` (après confirmation unique).
   - `reply_thread(..., dispatch=True)` vérifie que le sidecar cible est `online` et crée un job `queued` (`action="send_message"` si `target_conversation_id` est connu, sinon `"new_conversation"`).
   - Le micro-sidecar du Projet B appelle `agentapi send-message <target_conversation_id> ...`. En cas d'échec dû à une conversation absente ou obsolète, il bascule proprement sur `agentapi new-conversation` et met à jour `target_conversation_id`.
3. **Mode boîte aux lettres passive (sans sidecar actif ou sans dispatch) :**
   - L'envoi se fait avec `dispatch=False` (`approved=True` ou `False`).
   - L'utilisateur ouvre le Projet B dans Antigravity App, tape `/gravity-bridge`, lit le fil via `/gravity-bridge read <thread_id>` (ou l'exécute via `/gravity-bridge take <thread_id>`) et répond via `reply_thread(..., close=True)`.

---

## 4. Stockage centralisé SQLite (`~/.gemini/gravity-bridge/bridge.db`)

### 4.1 Résolution du répertoire et pragmas

- Variable d'environnement prioritaire : `GRAVITY_BRIDGE_HOME` (utile pour les tests isolés), sinon `Path.home() / ".gemini" / "gravity-bridge"`.
- Création automatique du dossier parent au premier accès (`mkdir(parents=True, exist_ok=True)`).
- Connexions ouvertes avec `sqlite3.connect(..., timeout=5.0, isolation_level=None)` et transactions explicites `BEGIN IMMEDIATE` / `COMMIT` / `ROLLBACK` pour garantir l'atomicité entre le serveur MCP et les micro-sidecars concurrents.
- Pragmas appliqués à **chaque** ouverture de connexion :

```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA busy_timeout = 5000;
PRAGMA foreign_keys = ON;
```

### 4.2 Schéma DDL complet

```sql
CREATE TABLE IF NOT EXISTS workspaces (
    slug                 TEXT PRIMARY KEY,
    canonical_path       TEXT UNIQUE NOT NULL,
    display_name         TEXT NOT NULL,
    sidecar_id           TEXT,
    sidecar_pid          INTEGER,
    sidecar_last_seen_at TEXT,
    project_id           TEXT,
    created_at           TEXT NOT NULL,
    last_seen_at         TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS threads (
    id                     TEXT PRIMARY KEY,
    from_workspace         TEXT NOT NULL REFERENCES workspaces(slug),
    to_workspace           TEXT NOT NULL REFERENCES workspaces(slug),
    msg_type               TEXT NOT NULL CHECK (msg_type IN ('question', 'handoff', 'info')),
    subject                TEXT NOT NULL,
    status                 TEXT NOT NULL CHECK (status IN ('open', 'done')) DEFAULT 'open',
    approved               INTEGER NOT NULL DEFAULT 0 CHECK (approved IN (0, 1)),
    target_conversation_id TEXT,
    created_at             TEXT NOT NULL,
    updated_at             TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS messages (
    id               INTEGER PRIMARY KEY AUTOINCREMENT,
    thread_id        TEXT NOT NULL REFERENCES threads(id) ON DELETE CASCADE,
    sender_workspace TEXT NOT NULL REFERENCES workspaces(slug),
    msg_type         TEXT NOT NULL CHECK (msg_type IN ('question', 'handoff', 'info', 'reply')),
    body             TEXT NOT NULL,
    file_refs_json   TEXT NOT NULL DEFAULT '[]',
    is_read          INTEGER NOT NULL DEFAULT 0 CHECK (is_read IN (0, 1)),
    created_at       TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS jobs (
    id                     TEXT PRIMARY KEY,
    thread_id              TEXT NOT NULL REFERENCES threads(id) ON DELETE CASCADE,
    message_id             INTEGER NOT NULL REFERENCES messages(id) ON DELETE CASCADE,
    target_workspace       TEXT NOT NULL REFERENCES workspaces(slug),
    action                 TEXT NOT NULL CHECK (action IN ('new_conversation', 'send_message')),
    model                  TEXT,
    sidecar_id             TEXT,
    target_conversation_id TEXT,
    status                 TEXT NOT NULL CHECK (
                               status IN ('queued', 'claimed', 'dispatched', 'completed', 'failed', 'cancelled')
                           ),
    exit_code              INTEGER,
    error_summary          TEXT,
    claimed_at             TEXT,
    dispatched_at          TEXT,
    finished_at            TEXT,
    created_at             TEXT NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_threads_to_status     ON threads(to_workspace, status, updated_at DESC);
CREATE INDEX IF NOT EXISTS idx_threads_from_status   ON threads(from_workspace, status, updated_at DESC);
CREATE INDEX IF NOT EXISTS idx_messages_thread       ON messages(thread_id, id ASC);
CREATE INDEX IF NOT EXISTS idx_jobs_target_status    ON jobs(target_workspace, status, created_at ASC);
CREATE INDEX IF NOT EXISTS idx_jobs_thread_status    ON jobs(thread_id, status, created_at DESC);
CREATE UNIQUE INDEX IF NOT EXISTS idx_jobs_one_pending_per_thread
    ON jobs(thread_id) WHERE status IN ('queued', 'claimed');
```

### 4.3 Règles de cohérence, migration et réconciliation

- **Identifiants :** `thread_id` au format lisible et triable `thr-<YYYYMMDD>-<hex6>` ; `job_id` au format `job-<YYYYMMDD>-<hex6>`. Horodatages ISO 8601 UTC (`YYYY-MM-DDTHH:MM:SSZ`).
- **Normalisation des chemins :** sous Windows, `canonical_path` résout le chemin réel sur disque (`Path.resolve(strict=True)`), supprime un éventuel préfixe `\\?\`, force la lettre de lecteur en majuscule (`D:\...`) et déduplique sans tenir compte de la casse.
- **Migration idempotente :** si une base `v0.1.0` antérieure existe avec l'ancien schéma CLI, `store.py` migre proprement les tables (ajout des colonnes `workspaces` / recréation de `jobs` si nécessaire).
- **Lecture non destructive :** `list_inbox` ne modifie jamais `is_read`.
- **Marquage de lecture ciblé :** `read_thread` passe `is_read = 1` uniquement pour les messages du fil où `sender_workspace != reader_workspace` (si `mark_read=True` et `reader_workspace` fourni).
- **Statut sidecar (`sidecar_status`) :**
  - `online` : `sidecar_id` renseigné et `sidecar_last_seen_at` datant de `<= SIDECAR_STALE_SECONDS` (`20` s) et `sidecar_pid` vivant si connu.
  - `offline` : dossier sidecar présent ou `sidecar_id` enregistré, mais heartbeat absent/expiré (`> 20` s) ou processus terminé.
  - `unlinked` : aucun micro-sidecar généré pour ce workspace.
- **Réconciliation des jobs :** lors de `list_workspaces`, `list_inbox`, `read_thread`, `create_job` ou `manage_thread(action="get_job")` :
  - Tout job en `queued` ou `claimed` dépassant `CLAIM_GRACE_SECONDS = 30` s (ou dont le `sidecar_pid` associé est mort en état `claimed`) est basculé en `failed` avec `error_summary = "Sidecar indisponible ou relais interrompu avant dispatch agentapi"`.
  - Dès qu'un appel `reply_thread` émis par `to_workspace` est enregistré sur le fil, tout job actif en statut `dispatched` sur ce fil passe automatiquement à `completed` (`finished_at = now`).

---

## 5. Contrat des outils MCP (`mcp/server.py`)

Le serveur implémente JSON-RPC 2.0 sur `stdin`/`stdout` (protocole MCP `2025-06-18`), déclaré dans `mcp_config.json` sous la clé serveur `"bridge"` (exposée en `gravity-bridge_bridge` par Antigravity) avec `"command": "python3"` et `"args": ["-B", "${PLUGIN_ROOT}/mcp/server.py"]`.

| Outil | Paramètres clés | Comportement & Retour |
| :--- | :--- | :--- |
| **`register_workspace`** | `path` *(req)*, `slug?`, `display_name?`, `project_id?` | Normalise `Path(path).expanduser().resolve(strict=True)`, valide/dérive le slug `[a-z0-9][a-z0-9_-]{0,48}` (collision → `<parent>-<nom>`, puis `-2`, `-3`...). Met à jour `last_seen_at` (et `project_id` si fourni). Retourne `{slug, canonical_path, display_name, project_id, sidecar_status, created}`. |
| **`link_workspace`** | `workspace` *(req)*, `uninstall=false`, `project_id?`, `source_project_id?`, `configure_config?` | Génère (ou supprime si `uninstall=true`) le micro-sidecar `~/.gemini/config/sidecars/gravity-bridge-<slug>/sidecar.json` pointant vers `${PLUGIN_ROOT}/scripts/sidecar_relay.py`. Sauf `configure_config=false`, crée ou met à jour un projet sidecar dédié `<nom> (Bridge)` dans `~/.gemini/config/projects/*.json` (miroir `projectResources`/`settings`/`permissionGrants` du projet utilisateur détecté ou désigné par `source_project_id`, sinon dossier local direct), active `config.json` (`"enabled": true`, `"schemaVersion": 1`) et répare tout projet utilisateur précédemment marqué `"sidecar"` (refus fail-fast si `project_id` explicite pointe vers un projet utilisateur). |
| **`list_workspaces`** | *(aucun)* | Liste les workspaces enregistrés triés par `slug`, avec `open_inbox_count`, `unread_count`, `active_jobs_count`, `sidecar_status` (`online`\|`offline`\|`unlinked`), `sidecar_id`, `sidecar_last_seen_at` et `project_id`. |
| **`send_message`** | `from_workspace` *(req)*, `to_workspace` *(req)*, `msg_type` *(`question`\|`handoff`\|`info`)*, `subject` *(req)*, `body` *(req)*, `file_refs?`, `approved=false`, `dispatch=false`, `model?`, `caller_conversation_id?`, `wait_seconds=0` | Résout `from_workspace` et `to_workspace`. Applique plafonds, validation `file_refs`, filtre secrets et gardes anti-boucle (`caller_conversation_id`, `GRAVITY_BRIDGE_DEPTH`). Si `dispatch=true` : vérifie `approved=true` (pour tout dispatch, et a fortiori `handoff`), vérifie `sidecar_status == "online"` (sinon **refus fail-fast** sans créer de job bloqué, en suggérant `dispatch=false` ou `/gravity-bridge link`), crée le fil + message #1 + job `queued` (`action="new_conversation"` avec `model` optionnel). Attente bornée optionnelle (`0..30` s) pour confirmer le passage en `dispatched`/`completed`. |
| **`list_inbox`** | `workspace` *(req)*, `direction="inbox"` *(`inbox`\|`outbox`\|`all`)*, `status="open"` *(`open`\|`done`\|`all`)*, `unread_only=false`, `limit=20` | Résumé compact trié par `updated_at DESC` : `thread_id`, `from_workspace`, `to_workspace`, `msg_type`, `subject`, `status`, `approved`, `unread_count`, `target_conversation_id`, `latest_job_status`, `updated_at`. |
| **`read_thread`** | `thread_id` *(req)*, `reader_workspace?`, `mark_read=true` | Retourne métadonnées du fil, messages ordonnés chronologiquement, `file_refs`, `target_conversation_id`, `target_project_id` et `target_sidecar_status` du projet cible, ainsi que le dernier job. |
| **`reply_thread`** | `thread_id` *(req)*, `from_workspace` *(req)*, `body` *(req)*, `file_refs?`, `conversation_id?`, `close=false`, `dispatch=false`, `approved?`, `model?`, `caller_conversation_id?`, `wait_seconds=0` | Valide les garde-fous, ajoute un message `reply`, marque les messages adverses lus pour l'émetteur, rouvre le fil si nécessaire sauf si `close=true`. Si `conversation_id` est fourni par `to_workspace`, enregistre `threads.target_conversation_id`. Si `from_workspace == to_workspace`, passe automatiquement le dernier job `dispatched` à `completed`. Si `dispatch=true` (sens `from_workspace -> to_workspace` du fil), vérifie `approved=true`, anti-boucle + `sidecar_status == "online"` et crée un job `queued` (`action="send_message"` si `target_conversation_id` existe, sinon `"new_conversation"`). |
| **`dispatch_thread`** | `thread_id` *(req)*, `approved?`, `model?`, `caller_conversation_id?`, `wait_seconds=0` | Lance ou relance explicitement la conversation du fil cible via son micro-sidecar (`approved=true` requis, `sidecar_status == "online"` requis, refus si job `queued`/`claimed` déjà présent). |
| **`manage_thread`** | `action` *(`close`\|`reopen`\|`get_job`\|`cancel_job`\|`prune_done`)*, `thread_id?`, `job_id?`, `older_than_days=30` | Clôture/rouvre un fil, consulte les jobs (après réconciliation), annule un job (`queued`/`claimed` avant dispatch ou marque `cancelled` si déjà `dispatched`), ou purge les fils `done` antérieurs à `older_than_days` et leurs logs. |

> [!NOTE]
> **Résolution de `from_workspace` / `workspace` :** En fenêtre multi-racines, l'agent déduit le workspace actif depuis `Active Workspaces` et le passe explicitement par slug ou chemin absolu. Le serveur MCP ne devine jamais silencieusement un workspace ambigu via son propre `cwd`.

---

## 6. Contrat du relais Sidecar (`scripts/sidecar_relay.py`) & `agentapi`

### 6.1 Configuration générée par micro-sidecar

Chaque projet cible lié dispose de son propre répertoire dans `~/.gemini/config/sidecars/gravity-bridge-<slug>/` contenant uniquement `sidecar.json` :

```json
{
  "display_name": "Gravity Bridge · <slug>",
  "description": "Relais Gravity Bridge vers le projet Antigravity App <slug> via agentapi.",
  "command": "python",
  "args": [
    "-B",
    "<ABS_PATH_TO_PLUGIN>/scripts/sidecar_relay.py",
    "--workspace",
    "<slug>"
  ],
  "restart_policy": "always",
  "env": {
    "GRAVITY_BRIDGE_HOME": "<OPTIONAL_HOME_IF_CUSTOM>"
  }
}
```

- `link_workspace` / `install.py --link` découvre le projet utilisateur correspondant dans `~/.gemini/config/projects/*.json` (en priorisant le projet mono-dossier exact), crée/met à jour un **projet sidecar dédié `<nom> (Bridge)`** portant les mêmes `projectResources`, `settings` et `permissionGrants` (avec repli sur le dossier canonique si aucun projet n'existe encore), active le sidecar dans `~/.gemini/config/config.json` avec `"schemaVersion": 1` puis répare tout projet utilisateur précédemment pollué par `"sidecar"` (ordre anti-race strict). Le projet utilisateur n'est ainsi jamais masqué de la barre latérale lorsqu'il est vide, et `<nom> (Bridge)` n'apparaît que le temps qu'une conversation Bridge y est ouverte.
- À son démarrage, Antigravity App place `agentapi` dans le `PATH` du sidecar et renseigne les variables `ANTIGRAVITY_*` (dont `ANTIGRAVITY_EXECUTABLE_DATA_DIR`, `ANTIGRAVITY_PROJECT_ID`, `ANTIGRAVITY_AGENTAPI_EXE`) dans son environnement — ce qui permet la capture automatique de `workspaces.project_id` dès le premier heartbeat.

### 6.2 Cycle de vie et traitement des jobs (`scripts/sidecar_relay.py`)

1. **Enregistrement & Heartbeat :** au démarrage puis toutes les `HEARTBEAT_INTERVAL_SECONDS = 5` s, `sidecar_relay.py` met à jour `workspaces.sidecar_id`, `workspaces.sidecar_pid`, `workspaces.sidecar_last_seen_at` et `workspaces.project_id` (issu de `ANTIGRAVITY_PROJECT_ID` ou `config.json`) dans `bridge.db`.
2. **Surveillance de la file :** toutes les `POLL_INTERVAL_SECONDS = 1.5` s, le relais recherche le plus ancien job `queued` où `target_workspace == <slug>`, puis le verrouille atomiquement via `BEGIN IMMEDIATE` en passant son statut à `claimed` (`claimed_at = now`).
3. **Résolution de la commande `agentapi` (sans `shell=True`) :**
   - Sous Windows, `shutil.which("agentapi")` résout un wrapper `.BAT` (`language_server.exe agentapi %*`) dont `cmd.exe` tronque les arguments multi-lignes : `resolve_agentapi_command()` inspecte donc le wrapper `.BAT` (ou utilise `ANTIGRAVITY_AGENTAPI_EXE`) afin d'invoquer directement l'exécutable natif (`[<exe>, "agentapi", ...]`) sans passer par `cmd.exe`.
   - Premier tour (`action == "new_conversation"` ou `target_conversation_id` absent) :
     `[*base_cmd, "new-conversation", f"--title={title}", *( [f"--model={model}"] if model else [] ), "--", prompt_text]` → retourne un JSON sur `stdout` contenant `response.newConversation.conversationId` (doublé dans `events/`).
   - Relance (`action == "send_message"` avec `target_conversation_id`) :
     `[*base_cmd, "send-message", f"--title={title}", "--", target_conversation_id, prompt_text]` (**impératif :** `--` **avant** `target_conversation_id`, jamais entre `target_conversation_id` et `prompt_text`).
     Si `send-message` échoue avec une erreur indiquant une conversation introuvable/supprimée, repli automatique et journalisé sur `new-conversation`.
4. **Capture du `target_conversation_id` et logs :**
   - Analyse de `stdout` et du dossier `events/` du sidecar (`Path(data_dir).parent / "events"`) pour extraire l'UUID de la conversation créée (complétée ensuite par le paramètre `conversation_id` passé par l'agent cible lors de `reply_thread`).
   - Écriture d'un log borné (`MAX_LOG_BYTES = 262_144` octets) dans `~/.gemini/gravity-bridge/logs/<job_id>.log` après caviardage déterministe des secrets (`redact_secrets`).
5. **Transition du job :**
   - Si `agentapi` retourne `0` : mise à jour de `threads.target_conversation_id` (si capturé) et passage du job à `dispatched` (`dispatched_at = now`, `exit_code = 0`). Le job passe à `completed` dès que la conversation cible appelle `reply_thread`.
   - Si `agentapi` retourne non-zéro ou expire (`AGENTAPI_TIMEOUT_SECONDS = 30`) : passage du job à `failed` avec `exit_code` et `error_summary` caviardé.

### 6.3 Gabarit du prompt autonome injecté dans le Projet B

Le relais construit un prompt structuré en UTF-8 garantissant l'autonomie de la conversation créée dans le Projet B, le respect du périmètre local et le retour dans SQLite :

1. **En-tête :** `[GRAVITY-BRIDGE | thread=<thread_id> | type=<msg_type> | from=<from_workspace> | to=<to_workspace> | depth=1]`
2. **Métadonnées :** `Objet`, `Statut approbation`, liste des `file_refs` relatifs au dépôt courant.
3. **Consigne de posture :**
   - Si `msg_type in ("question", "info")` : **mode lecture seule strict** — ne modifier aucun fichier, ne lancer ni commit ni push, répondre uniquement par l'analyse demandée.
   - Si `msg_type == "handoff"` : exécuter le lot dans le périmètre et sous les règles (`AGENTS.md`, branche `dev`, validations obligatoires) du dépôt courant.
4. **Corps du message :** texte intégral du message déclencheur.
5. **Contrat de retour obligatoire :**
   - Ne jamais déclencher un sous-dispatch `gravity-bridge` (`dispatch=true` interdit, `depth=1`).
   - Clôturer systématiquement le tour en appelant l'outil MCP `reply_thread` (`gravity-bridge_bridge`) avec :
     - `thread_id="<thread_id>"`
     - `from_workspace="<to_workspace>"`
     - `conversation_id="<ton Conversation ID si connu>"`
     - `close=False` (ou `True` si le lot `handoff` est entièrement terminé et validé)
     - `dispatch=False`
     - `body` concis structuré : `1. Synthèse / Décision`, `2. Fichiers modifiés (si applicable)`, `3. Résultat exact des vérifications / tests`, `4. Points bloquants ou questions (si applicable)`.

---

## 7. Sécurité, Isolation & Coexistence Écosystème

### 7.1 Garde-fous techniques (`core/security.py`)

- **Isolation stricte des fichiers :** `store.py` et `mcp/server.py` n'ouvrent ni ne modifient aucun fichier dans les dépôts suivis (seule exception : `register_workspace` vérifie `Path.is_dir()` pour normaliser le chemin canonique). Les `file_refs` sont validés comme chemins relatifs/informatifs (rejet des chemins absolus, `~`, lecteurs Windows, segments `..`, caractères de contrôle).
- **Anti-boucle fail-closed (adapté à Antigravity App) :**
  1. Injection du marqueur `[GRAVITY-BRIDGE | ... | depth=1]` dans tout prompt envoyé via `agentapi`.
  2. Le skill `/gravity-bridge` interdit strictement à toute conversation ouverte via Gravity Bridge (`depth >= 1`) d'appeler `send_message(..., dispatch=true)`, `reply_thread(..., dispatch=true)` ou `dispatch_thread`.
  3. Côté serveur MCP (`core/security.py`), si `GRAVITY_BRIDGE_DEPTH` est défini (`>= 1` ou invalide) **ou** si `caller_conversation_id` correspond à un `threads.target_conversation_id` existant dans `bridge.db`, tout `dispatch=true` / `dispatch_thread` est **immédiatement refusé** (le dépôt passif `reply_thread(..., dispatch=false)` reste autorisé).
  4. Le **feu vert humain unique** avant tout `dispatch=true` empêche par construction toute boucle autonome entre Projets.
- **Filtrage heuristique des secrets (`assert_no_secrets` en entrée / `redact_secrets` en sortie) :** balayage déterministe sur `subject`, `body`, `file_refs`, `error_summary` et logs :
  - Clés AWS (`(?<![A-Za-z0-9_-])AKIA[0-9A-Z]{16}(?![A-Za-z0-9])`)
  - Clés Google (`(?<![A-Za-z0-9_-])AIza[0-9A-Za-z_-]{35}`)
  - Jetons GitHub (`(?<![A-Za-z0-9_-])(?:gh[pousr]_[A-Za-z0-9_]{30,}|github_pat_[A-Za-z0-9_]{40,})`)
  - Clés API génériques `sk-...` (`(?<![A-Za-z0-9_-])sk-[A-Za-z0-9_-]{20,}`)
  - Blocs PEM (`-----BEGIN [A-Z0-9 ]*PRIVATE KEY-----`)
  - En-têtes d'autorisation (`(?i)Authorization\s*:\s*Bearer\s+[A-Za-z0-9._-]{20,}`)
  - **En entrée (`send_message`, `reply_thread`) :** **refus d'écriture** en base avec mention uniquement de la règle déclenchée.
  - **En sortie relais (`error_summary`, `.log`) :** **caviardage déterministe** (`[REDACTED:<rule_name>]`).
- **Plafonds stricts :**
  - `MAX_BODY_BYTES = 32_768` (32 Ko UTF-8)
  - `MAX_SUBJECT_CHARS = 160`
  - `MAX_FILE_REFS = 20` (`MAX_FILE_REF_CHARS = 240`)
  - `MAX_WAIT_SECONDS = 30`
  - `MAX_LOG_BYTES = 262_144` (256 Ko)
  - `SIDECAR_STALE_SECONDS = 20`
  - `CLAIM_GRACE_SECONDS = 30`
  - `AGENTAPI_TIMEOUT_SECONDS = 30`

### 7.2 Validation humaine & coexistence écosystème

- **Feu vert unique :** la règle du skill `/gravity-bridge` impose à l'agent émetteur d'obtenir la confirmation explicite de l'utilisateur avant d'appeler `send_message(..., dispatch=True)`, `reply_thread(..., dispatch=True)` ou `dispatch_thread(...)` (une validation groupée suffit lorsque plusieurs projets cibles sont interrogés ensemble).
- **Avec `gravity` :** les conversations créées dans un projet équipé du plugin `gravity` s'exécutent nativement dans l'App avec ses hooks `PreToolUse` fail-closed, `safety_policy.py` et règles de projet.
- **Avec `gravity-architect` :** l'atelier conçoit specs/handoffs en lecture seule sur les dépôts suivis, puis `gravity-bridge` crée les conversations d'exécution directement dans les projets cibles de l'App.
- **Avec `gravity-metrics` :** les deux plugins restent strictement découplés (bases et dossiers séparés sous `~/.gemini/`).

---

## 8. Ergonomie & Grammaire du Skill `/gravity-bridge`

Le skill `skills/gravity-bridge/SKILL.md` orchestre les 9 outils MCP avec des réponses Markdown synthétiques (≤ 12 lignes par défaut) :

| Commande | Comportement |
| :--- | :--- |
| `/gravity-bridge` *(défaut)* | Enregistre le workspace actif si absent, puis affiche le résumé compact de la boîte de réception (`unread`, `open`), l'état des sidecars et les jobs actifs/récents. |
| `/gravity-bridge workspaces` | Liste les workspaces enregistrés, leur `sidecar_status` (`online`/`offline`/`unlinked`) et `project_id`, ou enregistre un nouveau chemin. |
| `/gravity-bridge link <slug> [chemin]` | Enregistre le workspace si besoin puis appelle `link_workspace` pour générer `~/.gemini/config/sidecars/gravity-bridge-<slug>/sidecar.json`, créer/mettre à jour son projet sidecar dédié `<nom> (Bridge)` dans `~/.gemini/config/projects/*.json` (miroir du projet utilisateur), activer `config.json` (`schemaVersion: 1`) et réparer tout projet utilisateur pollué. |
| `/gravity-bridge send <cible> [question\|handoff\|info] <objet>` | Compose un brief autonome avec `file_refs`, demande confirmation unique si `dispatch`, puis appelle `send_message` (refus fail-fast si sidecar cible non `online`, avec option `dispatch=false`). |
| `/gravity-bridge read <thread_id>` | Lit le fil complet (`read_thread`), affiche messages, `target_conversation_id`, `sidecar_status` et statut du dernier job. |
| `/gravity-bridge take <thread_id>` | *(Depuis un projet cible dans l'App)* Lit un fil ; si `handoff` et `approved=True`, exécute le lot puis clôture via `reply_thread(..., close=True)`. |
| `/gravity-bridge reply <thread_id>` | Ajoute une réponse (`reply_thread`), avec options conversationnelles `--close` ou `--dispatch` (relance `send-message` sur la même conversation App après feu vert unique). |
| `/gravity-bridge status [job_id]` | Consulte l'avancement des jobs sidecar (`queued`/`claimed`/`dispatched`/`completed`/`failed`) ou annule un job (`cancel_job`). |
| `/gravity-bridge done <thread_id>` / `prune` | Clôture un fil (`close`) ou purge manuellement les vieux fils `done` (`prune_done`). |

La règle globale `rules/AGENTS.md` reste minimale (≤ 5 lignes) et ne s'active fonctionnellement qu'à l'invocation de `/gravity-bridge` (aucun hook permanent, zéro surcoût de tokens hors usage).

---

## 9. Arborescence cible du dépôt `gravity-bridge`

```text
gravity-bridge/
├── AGENTS.md                           # Règles développeur du dépôt (dev obligatoire, 100 % stdlib)
├── CHANGELOG.md                        # Keep a Changelog + SemVer synchronisé avec plugin.json
├── LICENSE                             # MIT License
├── README.md                           # Documentation complète du plugin, liaison sidecars et installation
├── install.py                          # Installeur/désinstalleur cross-platform (--link, --unlink, --project-id)
├── gravity-bridge-plugin/              # Bundle plugin autonome installable via agy ou install.py
│   ├── plugin.json                     # Manifeste officiel (9 champs, version 0.1.0)
│   ├── README.md                       # Guide utilisateur du plugin
│   ├── mcp_config.json                 # Serveur MCP stdio ("python3", "-B", "${PLUGIN_ROOT}/mcp/server.py")
│   ├── assets/
│   │   └── logo.svg                    # Logo carré 1:1
│   ├── rules/
│   │   └── AGENTS.md                   # Règle légère de routage /gravity-bridge
│   ├── skills/
│   │   └── gravity-bridge/
│   │       └── SKILL.md                # Grammaire /gravity-bridge (incl. link) et protocole feu vert unique
│   ├── core/
│   │   ├── __init__.py
│   │   ├── store.py                    # Couche SQLite WAL, heartbeats sidecars, migration, réconciliation
│   │   ├── security.py                 # Normalisation slugs/chemins, plafonds, filtre secrets, anti-boucle
│   │   └── sidecar_manager.py          # Découverte projects/*.json, génération/suppression sidecars et config.json (schemaVersion=1)
│   ├── mcp/
│   │   └── server.py                   # Serveur MCP stdio JSON-RPC 2.0 exposant les 9 outils
│   └── scripts/
│       ├── sidecar_relay.py            # Relais sidecar : heartbeat + claim SQLite + agentapi new-conversation/send-message
│       └── validate.py                 # Validateur strict (--strict, --plugin-root, --fix-python-cmd)
└── tests/
    ├── test_store.py                   # CRUD SQLite, heartbeats, migration, réconciliation jobs
    ├── test_security.py                # Détection secrets, plafonds, normalisation, anti-boucle depth/conversation_id
    ├── test_sidecar_relay.py           # Mock agentapi, new-conversation vs send-message + repli, heartbeat, logs
    ├── test_sidecar_manager.py         # Génération/suppression sidecar.json, option config.json, résolution Python
    ├── test_mcp_server.py              # Round-trip JSON-RPC 2.0 stdio sur les 9 outils (dont fail-fast offline)
    ├── test_install.py                 # Installation, --link/--unlink, adaptation Windows python3, désinstallation
    └── test_validate.py                # Validation stricte du plugin et détection d'anomalies
```

### Conventions du dépôt & vérifications obligatoires

- **Branches & Git :** branche `dev` obligatoire pour tout développement ; fusion vers `main` + tag annoté `vX.Y.Z` uniquement aux releases ; *Conventional Commits* ; SemVer synchronisé dans `gravity-bridge-plugin/plugin.json` et `CHANGELOG.md`.
- **Portabilité :** conserver `"python3"` dans `gravity-bridge-plugin/mcp_config.json` côté dépôt ; `install.py` et `validate.py --fix-python-cmd` adaptent vers `python` / `py -3` uniquement sur la copie installée dans `~/.gemini/config/plugins/gravity-bridge/`. Les fichiers générés dans `~/.gemini/config/sidecars/gravity-bridge-<slug>/sidecar.json` utilisent directement la commande Python fonctionnelle détectée sur la machine hôte (`python` sous Windows hors alias Store, sinon `python3`).
- **Suite de validation obligatoire :**
  ```powershell
  python gravity-bridge-plugin/scripts/validate.py --strict
  agy plugin validate ./gravity-bridge-plugin
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

---

## 10. Feuille de route de refonte (`v0.1.0`) & Hors-périmètre

### Phase 0 — Micro-test empirique `agentapi` (validé le 2026-11-22)

La micro-sonde temporaire (`gravity-bridge-probe`, supprimée après test) liée au projet `gravity-bridge` a validé le contrat réel d'`agentapi` :
1. **Création (`new-conversation`) :** `agentapi new-conversation [--model=<flash_lite|flash|pro|model_id>] [--title=<title>] -- <prompt>` (`rc=0`, ~217 ms) crée une vraie conversation dans le projet lié (`conversationId` observé : `51832851-9d83-41d4-857d-3c2c2f07f016`) et retourne un JSON propre sur `stdout` (`response.newConversation.conversationId`), doublé dans `events/`.
2. **Reprise (`send-message`) :** `agentapi send-message [--title=<title>] -- <recipient_id> <content>` (`rc=0`, ~225 ms) envoie le tour suivant sur la même conversation ; `--` doit impérativement précéder `<recipient_id>` (sinon il est concaténé au début de `<content>`).
3. **Variables Sidecar & Windows :** `ANTIGRAVITY_PROJECT_ID` et `ANTIGRAVITY_AGENTAPI_EXE` sont exposés dans l'environnement du sidecar ; `agentapi.BAT` appelle `"language_server.exe" agentapi %*` (d'où la résolution directe de l'exécutable natif par `sidecar_relay.py` pour préserver les prompts multi-lignes UTF-8).

### Lots de refonte sur `dev` (`v0.1.0`)

1. **Lot 1 — Socle SQLite, Migration & Sécurité (`core/store.py`, `core/security.py`, `tests/test_store.py`, `tests/test_security.py`)**
   - Extension `workspaces` (heartbeat sidecar, `project_id`), nouveau schéma `jobs` (`action`, `queued`/`claimed`/`dispatched`/`completed`/`failed`/`cancelled`), migration idempotente depuis `bridge.db` CLI, anti-boucle (`caller_conversation_id` + `depth=1`).
2. **Lot 2 — Gestionnaire & Relais Sidecar `agentapi` (`core/sidecar_manager.py`, `scripts/sidecar_relay.py`, `tests/test_sidecar_manager.py`, `tests/test_sidecar_relay.py`)**
   - Retrait de `core/dispatcher.py` et `scripts/worker.py`.
   - Implémentation de la génération/suppression des micro-sidecars, heartbeat périodique, verrouillage atomique des jobs, appel sans shell d'`agentapi` selon le contrat validé en Phase 0, capture `conversation_id` et logs caviardés.
3. **Lot 3 — Serveur MCP & Skill (`mcp/server.py`, `skills/gravity-bridge/SKILL.md`, `rules/AGENTS.md`, `tests/test_mcp_server.py`)**
   - Ajout de `link_workspace`, fail-fast sidecar `offline`/`unlinked` sur `dispatch=true`, transition automatique `dispatched -> completed` sur `reply_thread`, mise à jour du skill (`/gravity-bridge link`, suppression de toute référence CLI `agy`).
4. **Lot 4 — Packaging, Installeur, Validateur & Docs (`install.py`, `scripts/validate.py`, `README.md`, `gravity-bridge-plugin/README.md`, `CHANGELOG.md`, `AGENTS.md`, tests associés)**
   - Ajout des options `--link`, `--unlink`, `--project-id` dans `install.py`, adaptation du validateur au nouvel inventaire de modules, mise à jour documentaire complète et exécution de la suite de validation obligatoire avant réinstallation locale et release.

### Hors-périmètre explicite de la `v0.1.0`

- Panneau visuel **MCP App** (`aux_pane` / `global`) — piste prévue pour **`v0.2.0`** afin de visualiser l'état des sidecars, les fils et les messages sans quitter la conversation.
- Script CLI humain séparé (`scripts/cli.py`).
- Hooks permanents (`SessionStart`, `PreInvocation`, `PostInvocation`, `Stop`).
- Lecture ou écriture directe des bases internes privées d'Antigravity App (`~/.gemini/antigravity/`).
