# Fiabilisation du démarrage Dashboard Live & visibilité des sous-agents

- **Spec ID :** `SPEC-UX-04`
- **Date :** 2026-12-01
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`
- **Projets impactés :** `gravity`
- **Tasks :**
  - [`2026-12-01-w1-gravity-live-sessions-and-full-toggle.md`](../../tasks/archive/2026-12-01-w1-gravity-live-sessions-and-full-toggle.md) (`TASK-UX-13`)
  - [`2026-12-01-w2-gravity-ui-bootstrap-and-subagent-toggle.md`](../../tasks/archive/2026-12-01-w2-gravity-ui-bootstrap-and-subagent-toggle.md) (`TASK-UX-14`)

---

## 1. Problème & Critères de succès

Au redémarrage d'Antigravity (`10:34` local) sur la session Gravity `ba97a7b3`, quatre défauts conjugués masquent les sous-agents et dégradent l'ouverture du cockpit Live :
1. **Bootstrap panneau sans `tool-result` (`app_js.py`) :** lorsque le panneau Gravity est restauré au démarrage de l'IDE sans message `ui/notifications/tool-result`, `fallbackTimer` (`450 ms`) appelle `loadOverview(false)` sans enchaîner `ensureActiveTabLoaded(false)`. L'onglet `Session` reste figé en attente du prochain tick `livePollTimer` (`2 s`).
2. **Disparition des runs archivés sur conversation réutilisée (`live_provider.py:564-568`) :** quand une conversation déjà archivée (`architect-integration-quote`, `4` agents sur `ba97a7b3`) redémarre avec une nouvelle capture (`start_step: 135`) ou après `/compact`, son `conversation_id` bascule dans `seen_live` et exclut l'entrée archivée de `archived_roots`.
3. **Sous-agents antérieurs silencieusement masqués par `start_step` (`live_provider.py` + `live_views_js.py`) :** en fenêtre `SPEC-UX-03`, une conversation réutilisée affiche `1` seul agent sans signaler que `N` sous-agents existent hors fenêtre (`spawnStepIndex < start_step`), ni proposer de bascule lecture seule vers la conversation complète.
4. **Sélection par défaut & fenêtre `6h` au démarrage (`live_provider.py:524-575`) :** quand `active_captures` est vide après auto-clôture, une session non-Gravity sans sous-agent (`session-7912ff43`) passe devant une session Gravity multi-agents récente, et une session Gravity non archivée de la veille (`27243bf5-d021`, `24` agents, ~`22h`) est écartée par `LIVE_RECENT_WINDOW_S = 6h`.

### Critères d'acceptation vérifiables (`AC-1`..`AC-5`)
- **`AC-1` (Bootstrap immédiat UI) :** quand `initBridge` déclenche `fallbackTimer`, la résolution de `loadOverview(false)` appelle immédiatement `ensureActiveTabLoaded(false)` si l'onglet actif n'est pas encore chargé, sans régression sur `retry-toast` ni sur les tests unitaires `loadOverview`.
- **`AC-2` (Accès aux runs archivés sur conversation réutilisée) :** toute entrée de `recent_archived` possédant un `detail_slug` distinct dont le `conversation_id` figure dans `seen_live` est conservée dans `archived_roots` en `archive_only=True` avec `session_key = detail_slug` ; sa sélection interroge `session-detail` sur `detail_slug` (avec repli `cid`) et projette ses agents archivés en lecture seule ; `<select id="g-live-session">` utilise `s.session_key || s.conversation_id`.
- **`AC-3` (Transparence fenêtre `start_step` & bascule complète) :** en mode fenêtré par défaut (`full_conversation=False`, invariant `SPEC-UX-03` `AC-1` préservé), `selected_session` expose `hidden_subagents_count` (`int >= 0`), `windowed` (`bool`) et `full_conversation` (`bool`). Passer `full_conversation=True` sur `gravity_get_live_session` / `api.get_live_session_state` (inclus dans la signature) neutralise le filtrage `window_start_step`/`window_started_at` pour révéler tous les sous-agents. L'UI affiche un bandeau/bouton compact (`+N sous-agent(s) hors fenêtre` → `Tout afficher` / `Fenêtre courante`), réinitialisé à `false` lors d'un changement ou reset de session.
- **`AC-4` (Découverte `48h` & priorisation Gravity au démarrage) :** les sessions multi-agents non archivées (`subagents/*.json` ou `swarm/members.json` non vide) restent éligibles jusqu'à `LIVE_GRAVITY_RECENT_WINDOW_S = 48 * 3600`, sans élargir la fenêtre `6h` des sessions simples (préservant `test_freshness_filtering_archived_via_signal_bus_and_fallback`). Dans `recent_roots` (`< 6h`), les sessions portant des signaux Gravity (`has_multi_agent` ou présentes dans `session_meta`) précèdent les sessions nues non suivies, suivies des sessions multi-agents non archivées (`6h`–`48h`).
- **`AC-5` (Budgets & non-régression) :** extraction du module pur `plugin/dashboard/providers/live_sessions.py` (`<= 260 L`) ramenant `live_provider.py` à `<= 650 L` (tout fichier Python `< 800 L`), bundle HTML `render_dashboard_html()` strictement `<= 135 000 B`, 100 % stdlib Python 3.10+, UTF-8 sans BOM / LF, `validate.py --strict`, `unittest` et `audit_ecosystem.py --verify-parallel --strict` 100 % PASS.

---

## 2. Capacités existantes vérifiées

- **`SPI-1` & `project_session_detail_to_live` :** `live-meta` expose déjà `recorded_by_cid` et `recent_archived` (`detail_slug`, `agents`, `archived_at`), et `live_progress.py` sait projeter un rapport `session-detail` complet en session Live `archive_only=True` (`0` écriture requise dans `gravity-metrics`).
- **Fenêtrage `SPEC-UX-03` & helpers HTML :** `live_provider.py` + `live_progress.py` gèrent déjà `window_start_step`/`window_started_at`, et `widget_html.py` définit déjà `_ed`/`_es`/`_eb`/`_a` utilisables pour préserver la marge sous `135 000 B` (actuellement `134 880 B`).
- **Contrôles pré-spec :** aligné avec [`gravity.md`](../tracking/projects/gravity.md), [`IMPACT.md`](../tracking/antigravity/IMPACT.md), [`repo-standard.md`](../templates/repo-standard.md) et [`storage-and-signals.md`](../docs/contracts/storage-and-signals.md).

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Complet `gravity` seul en 2 vagues (`live_sessions.py` + UI)** | Corrige bootstrap, archives en collision, transparence `start_step` + bascule et tri `48h` sans toucher aux 3 autres dépôts ni `gravity_shared/` | Vigilance sur le budget HTML (`120 B` de marge initiale avant compaction CSS/JS) | **Retenue** |
| **B — Modifier `gravity-metrics` `live-meta` pour exposer `pending_sessions`** | Liste pending directe | Sur-ingénierie (YAGNI) : `brain/` porte déjà `subagents/`/`swarm/` et `live-meta` fournit déjà `session_meta` et `recent_archived` | Rejetée |
| **C — Désactiver le fenêtrage `start_step` de `SPEC-UX-03`** | Révèle tous les sous-agents par défaut | Régression directe sur `AC-1` de `SPEC-UX-03` (mélange d'anciennes vagues dans le run actif) | Rejetée |

---

## 4. Architecture retenue

### 4.1 Frontière Domaine / Adapteurs Backend (`TASK-UX-13` — Vague 1)
- **Domaine pur (`plugin/dashboard/providers/live_sessions.py`, `<= 260 L`) :**
  - Constante `LIVE_GRAVITY_RECENT_WINDOW_S = 48 * 3600`.
  - `discover_brain_sessions(...)` : conserve `LIVE_RECENT_WINDOW_S = 6h` pour les sessions simples, étend à `48h` pour les sessions multi-agents non archivées (`subagents/*.json` ou `swarm/members.json` non vide), trie `recent_roots` selon `(bucket_priorité, -mtime_ns, cid)` (Gravity `< 6h` avant sessions nues `< 6h`, puis multi-agents `6h–48h`), et conserve les entrées `recent_archived` en collision avec `seen_live` lorsque `detail_slug` est renseigné (`archive_only=True`, `session_key=detail_slug`).
  - `count_hidden_window_children(...)` : compte les sous-agents/workers directs filtrés par `window_start_step`/`window_started_at` sans modifier le filtrage par défaut.
- **Adapteurs (`live_provider.py`, `api.py`, `server.py`, `tools_schema.py`) :**
  - `live_provider.py` (`<= 650 L`) délègue la découverte à `live_sessions.discover_brain_sessions`, accepte `full_conversation: bool = False` (inclus dans `sig_parts`), résout `session-detail` via `session_key` quand `session_key != cid` (avec repli `cid` pour la compatibilité des stubs existants), et expose `session_key`, `hidden_subagents_count`, `windowed` et `full_conversation`.
  - `api.py`, `server.py` et `tools_schema.py` propagent le booléen optionnel `full_conversation` (défaut `False`).

### 4.2 Bootstrap & Bascule UI (`TASK-UX-14` — Vague 2)
- **`plugin/mcp/ui/app_js.py` :** `fallbackTimer` garantit `loadOverview(false).then(...)` -> `ensureActiveTabLoaded(false)` si l'onglet actif n'est pas encore hydraté ; ajout de `state.liveUi.fullConversation` transmis dans `loadLiveSession`, basculé via `toggle-live-full` et remis à `false` sur changement ou reset de session.
- **`plugin/mcp/ui/live_views_js.py` :** `_fillLiveSelect` identifie chaque option par `s.session_key || s.conversation_id` ; `renderLiveView` affiche le bandeau/bouton compact (`+N sous-agent(s) hors fenêtre` / `Tout afficher` / `Fenêtre courante`).

---

## 5. Impacts & Invariants vérifiés

- Contrôle effectué contre [`gravity.md`](../tracking/projects/gravity.md), [`storage-and-signals.md`](../docs/contracts/storage-and-signals.md) et [`repo-standard.md`](../templates/repo-standard.md).
- **Invariants préservés :** 100 % stdlib Python 3.10+, lecture seule stricte sur `brain/` et `$GRAVITY_HOME`, UTF-8 sans BOM / LF, `live_sessions.py <= 260 L`, `live_provider.py <= 650 L`, tout `.py < 800 L`, `render_dashboard_html() <= 135 000 B`, payload MCP `<= 450 Ko`, `SPEC-UX-03` `AC-1` intact par défaut.

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-UX-13` | `1` | `gravity` | [`2026-12-01-w1-gravity-live-sessions-and-full-toggle.md`](../../tasks/archive/2026-12-01-w1-gravity-live-sessions-and-full-toggle.md) | Extraction `live_sessions.py`, collision `detail_slug`, `hidden_subagents_count`, `full_conversation` & tri `48h` |
| `TASK-UX-14` | `2` | `gravity` | [`2026-12-01-w2-gravity-ui-bootstrap-and-subagent-toggle.md`](../../tasks/archive/2026-12-01-w2-gravity-ui-bootstrap-and-subagent-toggle.md) | Bootstrap immédiat `fallbackTimer`, sélection `session_key` & bascule UI complète (`<= 135 000 B`) |
