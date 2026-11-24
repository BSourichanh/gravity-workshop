# Handoff — `gravity-metrics` : Session Gravity unifiée, arbre Bridge & archivage (`v0.3.0`)

- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Spec source :** [`specs/archive/2026-11-22-gravity-session-lifecycle-and-bridge-tree.md`](../../specs/archive/2026-11-22-gravity-session-lifecycle-and-bridge-tree.md) *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-22` — `done` *(livré sur `dev` commit `93c937d`)*

---

## Contexte & Objectif
Lors du premier audit E2E de l'écosystème (`f80dab92`), une conversation racine `gravity-studio` a orchestré 3 chantiers inter-workspaces via Gravity Bridge (`648e5b78` `gravity-architect`, `1ed41fce` `gravity-workflow`, `6210a81f` `gravity-bridge`). Parce que `discover_agent_tree()` (`plugin/metrics/collector.py`) ne suit que `.system_generated/subagents/*.json`, `gravity-metrics v0.2.0` voyait `f80dab92` comme `1 agent / $10.1272` et ignorait les 3 conversations enfants Bridge (`$3.8161`), obligeant à créer 4 entrées séparées dans `METRICS.md`.

De plus, l'invocation `/gravity-metrics /grill-me <long prompt>` a déclenché une capture accidentelle enregistrant `346` caractères en `label` et un `detail_slug` de `337` caractères (dépassant `MAX_PATH` Windows sous `reports/`).

L'objectif de ce lot `v0.3.0` est de :
1. Faire d'une **conversation racine Gravity + ses sous-agents natifs + ses enfants Gravity Bridge (et leurs propres sous-agents en `depth 2+`)** **une seule Session Gravity unifiée** (pour `f80dab92` : `1` session, `6` agents, `depth 2`, `276` calls LLM, `457` outils, `91.71%` cache, `$13.9433`).
2. Formaliser le cycle de vie « début (`/gravity*`) → clôture/analyse explicite (`/gravity-metrics`) → archivage immuable (`~/.gemini/gravity/metrics/`) », avec une file `pending` des sessions non archivées.
3. Corriger durablement le hook `PreInvocation` (passthrough sur commandes combinées/textes longs, sous-commandes `archive`/`pending`, `slugify_label <= 64`).

---

## Décisions figées
1. **Arbre unifié Gravity Bridge (`bridge_links.py` + `collector.py`) :**
   - Résolution `bridge.db` en **lecture seule stricte** (`sqlite3.connect("file:...?mode=ro", uri=True)`) : `--bridge-db` > `$GRAVITY_BRIDGE_HOME/bridge.db` > `$GRAVITY_HOME/bridge/bridge.db` > `~/.gemini/gravity/bridge/bridge.db` (tolérant si absent ou schéma `v0.1.0` sans `caller_conversation_id`).
   - **Double source :** requête `bridge.db` sur `caller_conversation_id` (`v0.2.0+`) **+** fallback par parsing des appels MCP `gravity-bridge_bridge` (`send_message` / `dispatch_thread`) dans le transcript parent (`v0.1.0`), enrichis via `bridge.db` sans doublon de `thread_id`.
   - Enfiler chaque enfant Bridge dans le BFS `discover_agent_tree()` (`source="bridge"`, `type_name=f"bridge_{msg_type}"`, `role=f"bridge:{to_workspace}"`, `spawn_step_index` du dispatch parent) pour descendre récursivement dans `.system_generated/subagents/` (`depth 2+`).
   - Ajouter `"bridge_handoff": "build"`, `"bridge_question": "discovery"`, `"bridge_info": "orchestration"`, `"bridge": "orchestration"` dans `TYPE_TO_CATEGORY` (`pricing.py`), `"bridge"` dans `features_used` et dans la hiérarchie `execution_mode` (`teamwork > swarm > workflow > bridge > subagents > single`).
   - **Agrégat `by_workspace` (`collector.py` + `history.py`) :** associer chaque nœud à son workspace (`project` ou `"root"` si vide pour la racine et ses sous-agents natifs directs ; `bridge_workspace` hérité pour chaque enfant Bridge et tout son sous-arbre `depth 2+`). Exposer `by_workspace` dans le rapport JSON (`_aggregate_bucket(subset)` + `cost_share_pct`) et `workspace_share_pct` (`{workspace: pct}`) dans `history.jsonl` (rétrocompatible `2.0.0`).
2. **4 points d'entrée d'une Session Gravity (`collector.py`) :**
   - Étendre `_GRAVITY_CMD_RE`, `_GRAVITY_LEADING_AXES_RE` et `_extract_slash_commands()` aux 4 commandes : `/gravity`, `/gravity-workflow`, `/gravity-architect`, `/gravity-bridge` (hors `/gravity-metrics`).
3. **Exclusion des conversations enfants Bridge (`is_bridge_child_conversation`) :**
   - Toute conversation dont le premier `USER_INPUT` débute par `[GRAVITY-BRIDGE |` **ou** qui figure en `target_conversation_id` dans `bridge.db` est exclue de `list_pending_sessions()` et de `list_gravity_conversations()` par défaut (visible uniquement avec `--all`).
4. **Archivage immuable & blocage sur job Bridge actif (`history.py`, `store.py`, `cli.py`) :**
   - Schéma `SCHEMA_VERSION = "2.1.0"` rétrocompatible `2.0.0` (les anciens enregistrements sans `status` sont interprétés comme `"archived"`). Nouveaux champs : `status="archived"`, `archived_at`, `bridge_children_count`, `bridge_workspaces`.
   - **Blocage job Bridge actif :** si un enfant Bridge a un job en statut `queued`, `claimed` ou `dispatched` et que `force=False` → refuser l'archivage immuable (exception dédiée / message explicite mentionnant `--force`).
   - **Immuabilité :** si `(conversation_id, window_start_step)` est déjà `status == "archived"` dans `history.jsonl` et `force=False` → ne pas écraser ; retourner la session déjà archivée avec `already_archived=True`. Une activité postérieure après la borne `/gravity-metrics` ouvre une nouvelle fenêtre sans modifier la précédente.
   - `--force` permet explicitement de re-archiver/écraser ou de passer outre un job Bridge actif.
5. **Hook `PreInvocation` strict, `archive`/`pending` & `slugify_label <= 64` :**
   - `slugify_label(label, fallback="session", max_len=64)` borne tout slug à `<= 64` caractères (troncature + `-{sha256[:8]}` si dépassement).
   - Dans `pre_invocation_metrics.py` :
     - Si le texte après `/gravity-metrics` commence par un autre `/command` (ex. `/gravity-metrics /grill-me ...`) **ou** contient un texte libre long (`> 60` car. ou `> 6` mots sans `-l`/`--label` et hors sous-commandes `archive`/`pending`), appeler `emit_passthrough()` sans capture.
     - `/gravity-metrics [label] [-n "..."] [--full] [--force]` → analyse & archive la session courante.
     - `/gravity-metrics archive <uuid_ou_prefixe> [label] [-n "..."] [--full] [--force]` → analyse & archive *a posteriori* une session existante.
     - `/gravity-metrics pending` → affiche les sessions Gravity racines non encore archivées (zéro écriture) et ouvre le widget.
6. **CLI & MCP App :**
   - `cli.py` : ajouter `--force` et `--bridge-db` à `add`, et ajouter les sous-commandes `archive` et `pending`.
   - `mcp/server.py` & `mcp/widget_html.py` : exposer `pending_sessions` dans `metrics_get_state` et un outil app-only `metrics_archive_session` respectant les mêmes garde-fous `store.py`.

---

## Périmètre
- **Inclus :**
  - `plugin/metrics/bridge_links.py` *(nouveau)* et `plugin/metrics/{__init__.py,collector.py,pricing.py,history.py,store.py,markdown_report.py,formatters.py}`
  - `plugin/hooks/pre_invocation_metrics.py`
  - `plugin/scripts/cli.py`
  - `plugin/mcp/{server.py,widget_html.py}`
  - `plugin/skills/gravity-metrics/SKILL.md`, `plugin/rules/AGENTS.md` (`<= 2 048` octets)
  - `plugin/plugin.json` (`0.3.0`), `README.md`, `plugin/README.md`, `CHANGELOG.md`
  - `tests/{test_metrics.py,test_hook.py,test_mcp_server.py}` (et nouveau `tests/test_bridge_tree.py` si pertinent)
- **Exclu :**
  - Aucune écriture dans `bridge.db` ni dans `~/.gemini/antigravity/brain/`.
  - Aucune modification dans `gravity-bridge`, `gravity-workflow`, `gravity-architect`, `gravity` ou `gravity-studio`.
  - Aucune commande `/metrics` séparée ; aucun fichier `.html` statique généré ; aucun merge `main`, tag ou `git push`.

---

## Fichiers probables
- `plugin/metrics/bridge_links.py` — *résolution `bridge.db` RO, requêtes v0.2.0+, fallback transcript MCP v0.1.0, détection enfant Bridge & jobs actifs*
- `plugin/metrics/collector.py` — *4 points d'entrée Gravity, BFS unifié natifs + Bridge, `slugify_label <= 64`, `list_pending_sessions()`, phases Bridge*
- `plugin/metrics/pricing.py` — *catégories `bridge_*`, `SCHEMA_VERSION = "2.1.0"`*
- `plugin/metrics/history.py` & `plugin/metrics/store.py` — *champs d'archivage, immuabilité, blocage job actif, `--force`, rétrocompatibilité `2.0.0`*
- `plugin/metrics/markdown_report.py` & `plugin/metrics/formatters.py` — *affichage arbre Bridge, statut archivé et table `pending`*
- `plugin/hooks/pre_invocation_metrics.py` — *passthrough strict, `archive <uuid>`, `pending`, `--force`, messages de blocage/immuabilité*
- `plugin/scripts/cli.py` — *sous-commandes `archive` / `pending`, options `--force` / `--bridge-db`*
- `plugin/mcp/server.py` & `plugin/mcp/widget_html.py` — *`pending_sessions` et outil app-only `metrics_archive_session`*
- `plugin/plugin.json`, `plugin/skills/gravity-metrics/SKILL.md`, `plugin/rules/AGENTS.md`, `README.md`, `plugin/README.md`, `CHANGELOG.md`
- `tests/` — *couverture complète en `TemporaryDirectory` isolé*

---

## Invariants à respecter (`../gravity-metrics/AGENTS.md`)
- Branche **`dev`** obligatoire (jamais directement sur `main`).
- Git & versioning réservés au chef d'orchestre uniquement (aucun sous-agent/`swarm` ne doit committer, pousser ou taguer ; **ne jamais `git push`, fusionner `main` ni poser de tag release**).
- **100 % bibliothèque standard Python 3.10+** dans `plugin/`, `install.py` et `tests/` (UTF-8 sans BOM, fins de ligne LF).
- **Stockage 100 % centralisé :** `$GRAVITY_METRICS_HOME` > `$GRAVITY_HOME/metrics` > `~/.gemini/gravity/metrics/` ; **zéro fichier** dans les workspaces cibles et zéro `.html` statique sur disque.
- **Portabilité :** préserver `"python3"` dans `plugin/hooks.json` et `plugin/mcp_config.json` ; aucune commande `/metrics` séparée ; `cli.py` strictement non-interactif (jamais de `add`/`archive` sans UUID ni `--latest`).
- **Hygiène d'exécution (recommandation Audit #01) :** sérialiser les appels `edit_file` sur un même fichier, ne pas poller `manage_task(status)` en boucle, et renseigner `file_refs` dans `reply_thread`.

---

## Critères d'acceptation & Vérifications obligatoires
- [ ] **Arbre Bridge unifié (v0.1.0 & v0.2.0+) :** un transcript parent ayant dispatché via Gravity Bridge agrège les enfants Bridge + leurs sous-agents natifs (`depth 2+`), même si `bridge.db` est en schéma `v0.1.0` (fallback MCP) ou `v0.2.0` (`caller_conversation_id`), et même si `bridge.db` est absent (dégradation gracieuse sans erreur).
- [ ] **Répartition `by_workspace` / `workspace_share_pct` :** un test unitaire sur arbre racine + enfant Bridge + sous-agent `depth 2` vérifie que `by_workspace` regroupe correctement les nœuds par dossier/workspace hérité et que la somme des `cost_share_pct` vaut `100.0 %` (rétrocompatible avec la lecture de `history.jsonl` `2.0.0`).
- [ ] **4 points d'entrée Gravity :** `/gravity`, `/gravity-workflow`, `/gravity-architect`, `/gravity-bridge` ouvrent/ancrent tous une Session Gravity et alimentent `features_used` (y compris `"bridge"`).
- [ ] **Exclusion enfants Bridge :** une conversation démarrant par `[GRAVITY-BRIDGE |` ou présente en `target_conversation_id` dans `bridge.db` est exclue de `pending` et de `list_gravity_conversations(include_all=False)`.
- [ ] **Archivage immuable & blocage job actif :** archivage bloqué si job Bridge enfant `queued`/`claimed`/`dispatched` (sauf `--force`) ; ré-archivage d'une fenêtre déjà archivée bloqué sans écrasement (sauf `--force`), tout en permettant une nouvelle fenêtre si la conversation reprend plus tard.
- [ ] **Hook `PreInvocation` strict :** `/gravity-metrics /grill-me ...` et textes longs (> 60 car. ou > 6 mots sans `-l`) produisent un `passthrough` sans capture ; `archive <uuid>` et `pending` fonctionnent depuis le hook et la CLI ; `slugify_label` est strictement `<= 64` caractères.
- [ ] **Rétrocompatibilité & sécurité :** lecture transparente des entrées `history.jsonl` en schéma `2.0.0` ; zéro écriture dans `bridge.db` ou `brain/` ; `plugin/rules/AGENTS.md` <= 2 048 octets ; docs synchronisées (`0.3.0`).
- [ ] **Vérifications passées avec 0 erreur sur `dev` :**
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

---

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Transmission possible via `/gravity-bridge` :** uniquement après **feu vert humain unique** avant tout `dispatch=true`.
- **Consigne de clôture pour l'agent cible (`gravity-metrics`) :** exécuter sur la branche `dev` (aucun merge `main`, tag ni `git push`), committer sur `dev`, puis clôturer via `reply_thread(thread_id=..., from_workspace="gravity-metrics", body=..., file_refs=[...], conversation_id=..., close=True, dispatch=False)` (aucun sous-dispatch autorisé en `depth=1`) en fournissant :
  1. La liste exacte des fichiers modifiés/créés (`file_refs`),
  2. Le hash du commit sur `dev`,
  3. Le résultat exact des 3 vérifications obligatoires,
  4. L'entrée `CHANGELOG.md` `0.3.0` rédigée.
