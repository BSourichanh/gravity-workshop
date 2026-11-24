# Session Gravity unifiée, arbre Gravity Bridge & cycle d'archivage (`gravity-metrics v0.3.0`)

- **Date :** 2026-11-22
- **Statut :** `done`
- **Projets impactés :** `gravity-metrics` *(lecture seule sur `bridge.db` de `gravity-bridge`, sans aucune modification de `gravity-bridge`)*
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5+`
- **Handoffs :** [`2026-11-22-gravity-metrics-unified-session-v0.3.0.md`](../../handoffs/archive/2026-11-22-gravity-metrics-unified-session-v0.3.0.md)

---

## 1. Problème & Critères de succès

### Constats issus de l'Audit #01
1. **Fragmentation artificielle des sessions multi-workspaces :** durant le cycle `f80dab92` (`17:41Z → 19:19Z`), la conversation racine a délégué 3 lots vers d'autres workspaces via Gravity Bridge (`648e5b78` `gravity-architect`, `1ed41fce` `gravity-workflow`, `6210a81f` `gravity-bridge`). Or `discover_agent_tree()` (`plugin/metrics/collector.py` L640–705) ne parcourt que `.system_generated/subagents/*.json` : `gravity-metrics v0.2.0` voyait `f80dab92` comme `1 agent / $10.1272`, en ignorant les 5 autres agents (`$3.8161`) — ce qui a forcé à créer 4 lignes séparées dans `METRICS.md` au lieu d'une seule **Session Gravity**.
2. **Périmètre d'entrée et fin de session incomplets :** `_GRAVITY_CMD_RE` ne reconnaît que `/gravity` et `/gravity-workflow`, ignorant `/gravity-architect` et `/gravity-bridge` comme déclencheurs d'une Session Gravity. Il n'existe ni statut explicite d'archivage immuable, ni file des sessions terminées non encore archivées (`pending`), ni garde-fou lorsqu'un job Bridge tourne encore.
3. **Bug `PreInvocation` `AUD-01-06` :** invoquer `/gravity-metrics /grill-me <prompt 346 car.>` a déclenché une capture accidentelle prenant tout le prompt comme `label` et produisant un `detail_slug` de `337` caractères (chemin `reports/<slug>.md` > `MAX_PATH` Windows `260`).

### Critères de succès mesurables
1. Archiver `f80dab92` (`--full` ou fenêtre `/gravity`) produit **1 seule session unifiée** : `6` agents, `max_depth = 2`, `276` appels LLM, `457` appels outils, `91.71%` cache, `$13.9433` — avec les 3 nœuds Bridge (`bridge:gravity-architect`, `bridge:gravity-workflow`, `bridge:gravity-bridge`) et les 2 sous-agents de `648e5b78` (`planner` `INTERRUPTED` + `research` `OK`) en `depth 2`.
2. Les conversations enfants ouvertes par Gravity Bridge (`[GRAVITY-BRIDGE | ... | depth=1]` ou présentes comme `target_conversation_id` dans `bridge.db`) n'apparaissent jamais comme sessions racines autonomes dans la file `pending` ni dans `list_gravity_conversations()` par défaut.
3. Toute tentative d'archivage alors qu'un job Bridge enfant est encore actif (`queued`, `claimed`, `dispatched`), ou sur une fenêtre déjà `archived`, est bloquée (*fail-closed*) sauf `--force`.
4. `/gravity-metrics /grill-me ...` (ou tout prompt libre long sans `-l`/`--label`) exécute `emit_passthrough()` vers le LLM sans capture accidentelle, et `slugify_label()` garantit une longueur `<= 64` caractères.

---

## 2. Capacités natives Antigravity vérifiées
- **Sous-agents natifs (`.system_generated/subagents/*.json`) :** Antigravity trace nativement `invoke_subagent`, `swarm` et `run_workflow` dans le même workspace. En revanche, Gravity Bridge ouvre des conversations racines indépendantes dans d'autres workspaces via `agentapi new-conversation` : aucun lien parent/enfant natif n'existe dans `brain/<uuid>/`.
- **Fermeture de session :** Antigravity n'offre pas de hook sur fermeture d'onglet ou fin d'inactivité. La clôture explicite par `/gravity-metrics` (à chaud en fin de conversation ou *a posteriori* sur UUID) couplée à une file `pending` respecte KISS/YAGNI sans daemon supplémentaire.

---

## 3. Options & Arbitrage

| Sujet | Option retenue | Alternatives rejetées | Verdict |
|---|---|---|---|
| **Représentation d'une session** | **1 conversation racine = 1 Session Gravity unifiée** (natifs + enfants Bridge + sous-agents Bridge en `depth 2+`) | 4 sessions séparées reliées par `session_group_id` ; ou objet « Campagne » manuel | **Retenue** |
| **Début de session** | Toute commande d'entrée Gravity : `/gravity`, `/gravity-workflow`, `/gravity-architect`, `/gravity-bridge` | `/gravity` seul ; ou conversation entière sans ancre | **Retenue** |
| **Fin & déclenchement** | Clôture explicite via `/gravity-metrics` (à chaud ou *a posteriori* via `archive <uuid>`) + liste `pending` | Commande `/gravity end` séparée ; ou daemon d'archivage auto en arrière-plan | **Retenue** |
| **Portée de l'archivage** | Snapshot immuable 100 % dans `~/.gemini/gravity/metrics/` (`status="archived"` + `reports/`), `audits/` réservé aux audits qualitatifs | Génération auto dans `gravity-studio/audits/` ; ou écrasement libre | **Retenue** |
| **Liaison Bridge & jobs actifs** | Lecture seule `bridge.db` + fallback transcript MCP (`v0.1.0`) ; blocage si job actif (sauf `--force`) ; exclusion des enfants `depth=1` de `pending` | `bridge.db` `v0.2.0+` seul (casserait `f80dab92`) ; ou archivage autorisé malgré job actif | **Retenue** |
| **Hook `PreInvocation`** | Strict : archive sur commande dédiée ; **passthrough** si suivi d'un autre `/cmd` ou long texte libre ; sous-commandes `archive`/`pending` ; `slug <= 64` | Tronquer uniquement le slug en gardant la capture de prompts mixtes ; ou verbe `close` obligatoire | **Retenue** |

---

## 4. Architecture retenue (`gravity-metrics v0.3.0`, schéma `2.1.0`)

### 4.1 Points d'entrée & détection de mode (`collector.py`)
- Étendre `_GRAVITY_CMD_RE`, `_GRAVITY_LEADING_AXES_RE` et `_extract_slash_commands()` aux 4 entrées Gravity :
  `gravity`, `gravity-workflow`, `gravity-architect`, `gravity-bridge` *(à l'exclusion de `gravity-metrics`)*.
- Ajouter `"bridge"` aux capacités `features_used` dès qu'au moins un nœud enfant `source == "bridge"` est présent dans l'arbre.
- Hiérarchie `execution_mode` dans `_detect_execution_mode()` :
  `teamwork > swarm > workflow > bridge > subagents > single`.

### 4.2 Rattachement Gravity Bridge (`plugin/metrics/bridge_links.py` + `collector.py` + `pricing.py`)
- **Résolution `bridge.db` (100 % lecture seule) :**
  - Ordre : paramètre explicite `--bridge-db` → `$GRAVITY_BRIDGE_HOME/bridge.db` → `$GRAVITY_HOME/bridge/bridge.db` → `~/.gemini/gravity/bridge/bridge.db`.
  - Ouverture via `sqlite3.connect(f"file:{path}?mode=ro", uri=True)` (tolérant si le fichier n'existe pas ou si le schéma est `v0.1.0` sans `caller_conversation_id`).
- **Collecte des liens enfants depuis un nœud `cid` :**
  1. **Source primaire (`bridge.db v0.2.0+`) :** `threads` / `jobs` où `caller_conversation_id == cid` (avec `target_conversation_id`, `to_workspace`, `msg_type`, `subject`, `job_status`).
  2. **Fallback transcript MCP (`bridge.db v0.1.0` comme `f80dab92`) :** scanner le transcript de `cid` pour repérer les `call_mcp_tool` vers `gravity-bridge_bridge` (`send_message`, `dispatch_thread`) : extraire depuis leurs réponses JSON ou arguments (`thread_id`, `target_conversation_id`, `to_workspace`, `msg_type`) et enrichir avec `bridge.db` (`threads` / `jobs`) sans doublonner les `thread_id` déjà trouvés en source primaire.
  3. **Détection des jobs en attente :** compter tout job lié dont `status IN ('queued', 'claimed', 'dispatched')` dans `bridge_pending_jobs`.
- **Intégration dans `discover_agent_tree()` (BFS unifié anti-cycles) :**
  - Enfiler chaque enfant Bridge résolu ayant un `target_conversation_id` non nul avec :
    - `source="bridge"`, `depth = depth + 1`
    - `type_name = f"bridge_{msg_type}"` (`bridge_handoff`, `bridge_question`, `bridge_info`)
    - `role = f"bridge:{to_workspace}"`
    - `bridge_workspace = to_workspace`, `bridge_thread_id = thread_id`, `bridge_msg_type = msg_type`, `bridge_job_status = job_status`
    - `spawn_step_index` = `step_index` du dispatch dans le parent (permettant le filtrage temporel/step par `_is_direct_child_in_window()`).
  - Le BFS descend ensuite naturellement dans `.system_generated/subagents/` de chaque enfant Bridge (`depth 2+`), rattachant ainsi `becd0e0e` et `7ddb16a0` sous `648e5b78` pour `f80dab92`.
- **Classification, Phases & Dossiers/Workspaces (`pricing.py`, `collector.py`, `history.py`) :**
  - Ajouter dans `TYPE_TO_CATEGORY` : `"bridge_handoff": "build"`, `"bridge_question": "discovery"`, `"bridge_info": "orchestration"`, `"bridge": "orchestration"`.
  - Dans `by_phase`, chaque enfant direct rattaché à la racine (y compris `bridge:<workspace>`) forme une phase agrégeant son sous-arbre complet.
  - **Agrégat `by_workspace` (`collect_run_metrics`) :** associer chaque nœud d'agent à son dossier/workspace — `project` (ou `"root"` si vide) pour la racine et ses sous-agents natifs directs ; `bridge_workspace` hérité pour chaque nœud enfant Bridge et tout son sous-arbre (`depth 2+`). Produire `by_workspace` dans le rapport JSON (`{workspace: _aggregate_bucket(subset) + cost_share_pct}`) ainsi que `workspace_share_pct` (dict compact `{workspace: pct}`) dans `history.jsonl` pour alimenter directement les vues `%` par dossier/projet en `v0.4.0`.
- **Exclusion des enfants Bridge (`is_bridge_child_conversation`) :**
  - Une conversation `cid` est enfant Bridge si son premier `USER_INPUT` commence par `[GRAVITY-BRIDGE |` **ou** si `cid` apparaît comme `target_conversation_id` dans `bridge.db`.
  - Exclue de `list_pending_sessions()` et de `list_gravity_conversations()` par défaut (visible uniquement avec `--all`).

### 4.3 Archivage immuable & file `pending` (`history.py`, `store.py`, `cli.py`)
- **Schéma `history.jsonl` (`SCHEMA_VERSION = "2.1.0"`, rétrocompatible `2.0.0`) :**
  - Nouveaux champs : `status` (`"archived"` par défaut à la lecture des anciens enregistrements `2.0.0`), `archived_at`, `bridge_children_count`, `bridge_workspaces`.
  - `to_session_record()` émet `"status": "archived"` et `"archived_at": added_at`.
- **Garde-fous à l'archivage (`record_session_metrics` / CLI / hook) :**
  1. **Job Bridge actif :** si `metrics["bridge_pending_jobs"]` est non vide et `force=False` → lever une erreur dédiée (`PendingBridgeJobsError`) listant les `thread_id` / `target_workspace` / `status` actifs et indiquant `--force`.
  2. **Immuabilité de la fenêtre archivée :** si `history.jsonl` contient déjà un enregistrement `status == "archived"` pour `(conversation_id, window_start_step)` et `force=False` → **ne pas écraser** l'entrée ni les rapports existants ; renvoyer l'enregistrement archivé existant avec un indicateur `already_archived=True`. *(Si l'utilisateur poursuit la conversation après la borne `/gravity-metrics`, `resolve_gravity_window()` ouvre une nouvelle fenêtre avec un `window_start_step` différent, sans modifier l'archive précédente.)*
  3. **`--force` :** autorise explicitement la ré-analyse et le remplacement d'une session déjà archivée (utile pour re-archiver `f80dab92` avec l'arbre `v0.3.0`) ou l'archivage malgré un job Bridge en cours.
- **File des sessions à archiver (`list_pending_sessions`) :**
  - Scanne `brain_dir` sur les conversations racines Gravity (`is_gravity`, hors `is_bridge_child_conversation`).
  - Détermine la fenêtre active restante (`resolve_gravity_window(current_prompt_is_metrics=False)`).
  - Exclut les conversations sans activité LLM non archivée (si `(cid, start_step)` est déjà archivé ou `window_empty` ou `0` appel LLM après la dernière archive).
  - Retourne `conversation_id`, `title`, `updated_at`, `start_step_index`, `bridge_pending_count`, `llm_calls_preview`.

### 4.4 Hook `PreInvocation` strict, sous-commandes & `slugify_label` borné
- **Plafond `slugify_label(label, fallback="session", max_len=64)` (`collector.py`) :**
  - Si `len(slug) > max_len` (`64`), produire `f"{slug[:max_len - 9].rstrip('.-_')}-{sha256(label.encode('utf-8')).hexdigest()[:8]}"` (longueur garantie `<= 64`, zéro collision, zéro dépassement `MAX_PATH` Windows).
- **Routage strict dans `pre_invocation_metrics.py` :**
  1. **Passthrough immédiat (`emit_passthrough()`)** si `rest` :
     - débute par un autre slash command (`re.match(r"^/[a-z0-9_:-]+(?:\s|$)", rest, re.IGNORECASE)` — ex. `/gravity-metrics /grill-me ...`), **ou**
     - ne contient ni drapeau reconnu (`-l`/`--label`/`-n`/`--note`/`--profile`/`--full`/`--force`), ni sous-commande (`archive`/`pending`), et comporte un texte libre long (`len(rest) > 60` ou `len(tokens) > 6`).
  2. **Sous-commande `pending` (`/gravity-metrics pending`) :**
     - Zéro écriture dans `history.jsonl` ; liste les sessions Gravity non encore archivées en Markdown et ouvre le widget MCP App (`open_metrics_dashboard` en `view="history"`).
  3. **Sous-commande `archive` (`/gravity-metrics archive <uuid_ou_prefixe> [label] [-n "..."] [--full] [--force]`) :**
     - Résout l'UUID unique dans `brain_dir` (refus clair si inconnu ou ambigu), collecte l'arbre unifié (natifs + Bridge), applique les garde-fous (job actif / déjà archivée sauf `--force`), archive et ouvre le widget sur `target=saved_rec["label"], view="detail"`.
  4. **Clôture/archivage de la session courante (`/gravity-metrics [label_court] [-n "..."] [--full] [--force]`) :**
     - Comportement par défaut : analyse et archive la session courante. Si la fenêtre courante est déjà archivée (zéro nouvelle activité LLM), affiche le rappel de l'archive existante sans doublon et ouvre le widget dessus. Si un job Bridge enfant est actif et `--force` absent, affiche un blocage explicite sans archiver ni écrire dans `history.jsonl`.
- **CLI `plugin/scripts/cli.py` :**
  - Conserver `add` (ajouter `--force`, `--bridge-db`), `list`, `inspect`, `remove`, et exposer explicitement les sous-commandes `archive` (alias ergonomique de `add` orienté archivage) et `pending` (file JSON/texte des sessions à archiver).

### 4.5 Vues Markdown & MCP App (`markdown_report.py`, `formatters.py`, `mcp/server.py`, `mcp/widget_html.py`)
- `METRICS.md` et rapports détaillés : afficher les badges de features (`bridge` inclus), la hiérarchie parent/enfant incluant le workspace et `thread_id` des nœuds Bridge, et le statut d'archivage.
- `metrics_get_state` dans `mcp/server.py` : inclure `pending_sessions` dans le payload.
- Ajouter un outil `app`-only `metrics_archive_session` (`target`, `label`, `note`, `full`, `force`) respectant exactement les mêmes garde-fous `store.py` (blocage job Bridge actif et immuabilité sauf `force=True`) pour archiver une session `pending` directement depuis le tableau de bord interactif.

---

## 5. Impacts & Invariants vérifiés
- **Conformité [`templates/repo-standard.md`](../templates/repo-standard.md) & `../gravity-metrics/AGENTS.md` :**
  - 100 % bibliothèque standard Python 3.10+ (`sqlite3`, `hashlib`, `json`, `pathlib`, `re`, `shlex`), UTF-8 sans BOM, LF.
  - Stockage 100 % centralisé sous `~/.gemini/gravity/metrics/` (`$GRAVITY_METRICS_HOME` > `$GRAVITY_HOME/metrics`) ; **aucune écriture** dans le workspace cible, `bridge.db` (strictement `mode=ro`), ni `brain/`.
  - Aucune commande `/metrics` séparée ; `"python3"` préservé dans `plugin/hooks.json` et `plugin/mcp_config.json`.
  - Compatibilité `IMPACT.md` : MCP App `aux_pane`/`global` maintenu, tarifs Gemini 4 (`pricing_catalog.json`) préservés.
- **Documentation à synchroniser dans le même lot :** `README.md`, `plugin/README.md`, `CHANGELOG.md` (`## [0.3.0] - 2026-11-22`), `plugin/skills/gravity-metrics/SKILL.md`, `plugin/rules/AGENTS.md` (`<= 2 048` octets).

---

## 6. Découpage en handoffs
1. [`2026-11-22-gravity-metrics-unified-session-v0.3.0.md`](../handoffs/2026-11-22-gravity-metrics-unified-session-v0.3.0.md) — *Implémentation complète `gravity-metrics v0.3.0` sur la branche `dev`.*
