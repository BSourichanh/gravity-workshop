# Clôture automatique Gravity Metrics en fin de cycle & hygiène « À archiver »

- **Date :** 2026-11-24
- **Statut :** `done`
- **Projets impactés :** `gravity-metrics` | `gravity` | `gravity-architect` | `gravity-workflow`
- **Handoffs :** [`2026-11-24-gravity-metrics-closure-and-pending-filter.md`](../../handoffs/archive/2026-11-24-gravity-metrics-closure-and-pending-filter.md) · [`2026-11-24-gravity-dashboard-pending-filter.md`](../../handoffs/archive/2026-11-24-gravity-dashboard-pending-filter.md) · [`2026-11-24-gravity-architect-metrics-closure.md`](../../handoffs/archive/2026-11-24-gravity-architect-metrics-closure.md) · [`2026-11-24-gravity-workflow-metrics-closure.md`](../../handoffs/archive/2026-11-24-gravity-workflow-metrics-closure.md)

---

## 1. Problème & Critères de succès

### Problème constaté
L'inspection de l'environnement actif met en évidence trois causes structurelles qui saturent la file **« À archiver »** (`~30` entrées dans `/gravity dashboard`, `8` dans `cli.py pending` pour seulement `4` vraies sessions) tout en rendant l'auto-archivage inopérant au bon moment :

1. **Auto-archivage `PreInvocation` prématuré et aveugle (`gravity-metrics/plugin/hooks/pre_invocation_metrics.py`) :**
   - `_handle_architect_archive_passthrough()` s'exécute dès que le prompt commence par `/gravity-architect archive <slug>`, **avant** même que l'agent n'ait archivé `specs/`/`handoffs/`, lancé les vérifications finales, commité, réinstallé ou poussé (`git push`).
   - En pratique (`0/8` sessions pending), les clôtures se font en langage naturel ou à la suite du retour Bridge : ce déclencheur ne s'exécute jamais au bon moment.
2. **Bruit utilitaire dans `list_pending_sessions()` (`gravity-metrics/plugin/metrics/collector.py`) :**
   - Toute conversation contenant `/gravity`, `/gravity-workflow`, `/gravity-architect` ou `/gravity-bridge` entre dans `À archiver` dès `>= 1` appel LLM, même pour une simple ouverture `/gravity dashboard`, `/gravity doctor` ou `/gravity-architect status` sans production ni délégation.
   - `session_start_metrics.py` enregistre également des worktrees temporaires (`/.gemini/antigravity/worktrees/...`) dans `session_meta.json`.
3. **Explosion P0 dans le dashboard unifié (`gravity/plugin/dashboard/providers/metrics_provider.py`) :**
   - `_derive_pending_states_ro()` alimente `pending_sessions` depuis `set(session_meta.keys())`, qui contient **toutes** les sessions Antigravity ayant déclenché `SessionStart` — y compris les conversations enfants Bridge (`20+`), les worktrees de sous-agents et les consultations sans travail réel.

### Critères de succès mesurables
1. **Clôture en bout de chaîne (`gravity-architect` + `gravity-workflow`) :** l'agent racine exécute `cli.py archive <conversation_id>` uniquement en **toute dernière étape** après retour Bridge (`0` job actif), vérifications vertes, archivage atelier (`specs/`/`handoffs/` + `--ack-editorial`), commit/install et éventuel `git push`. Interdiction stricte aux sous-agents, workers `swarm` et enfants Bridge.
2. **Ré-archivage sûr post-clôture (`--update-sealed`) :** si un `git push` ou une release intervient un tour après une clôture `commit/install` dans la même conversation, `cli.py archive <cid> --update-sealed` met à jour l'archive existante sur la même fenêtre **tout en conservant `PendingBridgeJobsError` bloquant** (jamais `--force` automatique).
3. **File `À archiver` propre dans `gravity-metrics` et `gravity` :**
   - `list_pending_sessions()` masque par défaut les sessions sans travail effectif (`include_noise=False`, `cli.py pending --all` conservé).
   - `metrics_provider.py:_derive_pending_states_ro()` n'injecte plus `session_meta.keys()` dans `pending_sessions`, exclut les `target_conversation_id` de `bridge.db` (`?mode=ro`) ainsi que les worktrees, et ne remonte que les vraies sessions actives/racines en attente.

---

## 2. Capacités existantes vérifiées

- **`gravity-metrics` :**
  - `plugin/scripts/cli.py archive <uuid_ou_prefixe>` et `store.py:archive_conversation()` gèrent déjà la collecte complète (arbre natif + Bridge), `PendingBridgeJobsError`, l'harmonisation du nom de projet et l'effacement de `active_captures.json` / `ignored.json`.
  - `_get_transcript_index()` dans `plugin/metrics/collector.py` collecte déjà `tool_names` sur chaque `PLANNER_RESPONSE`.
- **`gravity` Core :**
  - `plugin/dashboard/providers/__init__.py` fournit déjà `open_sqlite_ro()`, `stat_token()`, `read_json_ro()` et `short_digest()` ; `bridge_provider.py` lit déjà `bridge.db` en `?mode=ro`.
- **Budgets `SKILL.md` & `rules/AGENTS.md` (vérifiés sur les dépôts installés) :**
  - `gravity-architect/plugin/skills/gravity-architect/SKILL.md` : `5 789 / 6 000 o` (`211 o` disponibles) ; `references/workflows-and-hygiene.md` disponible pour les détails.
  - `gravity-workflow/plugin/skills/gravity-workflow/SKILL.md` : `5 852 / 6 000 o` (`148 o` disponibles) ; `references/08-session-learning.md` disponible pour la procédure détaillée.
  - `gravity-metrics/plugin/rules/AGENTS.md` : `518 / 600 o` (`82 o` disponibles).

---

## 3. Options & Arbitrage (`/grill-me`)

| Axe | Décision retenue | Alternatives écartées |
|---|---|---|
| **Déclencheur de fin de capture** | **Exécution par l'agent** de `cli.py archive <conversation_id>` en ultime étape de clôture ; retrait de l'auto-archivage prématuré en `PreInvocation`. | Hook `Stop` (impossible d'afficher le bilan dans la réponse finale, complexité d'état) ; commande manuelle uniquement (`/gravity-metrics stop`). |
| **Périmètre workflows** | **`gravity-architect`** (clôture lot atelier) **+** **`gravity-workflow`** (clôture session racine mono-dépôt ; interdit aux sous-agents/`swarm`/enfants Bridge). | `gravity-architect` seul ; attente obligatoire d'un `git push` même lors d'un arrêt au commit/install local. |
| **Bruit dans `À archiver`** | **Filtrage intelligent** dans `list_pending_sessions()` (`0` Bridge, `0` workflow/subagent, `0` édition/écriture, `0` capture `start` → masqué par défaut ; `--all` conservé) **+** correctif P0 `metrics_provider.py` (`?mode=ro` sur `bridge.db`, fin de l'injection `session_meta.keys()`). | Filtrage sur le seul premier mot-clé du prompt ; conservation de tout `session_meta` dans le dashboard. |
| **Immuabilité & `push` ultérieur** | Immuabilité par défaut conservée ; ajout de **`--update-sealed`** (met à jour une archive de la même fenêtre si `0` job Bridge actif, jamais `--force` automatique) ; label dérivé du slug/lot ou projet+sujet. | `--force` automatique (risque de contourner `PendingBridgeJobsError`) ; interdiction totale de mise à jour après `commit`. |
| **Livrables & sessions actuelles** | Spec + **4 handoffs** (`gravity-metrics`, `gravity`, `gravity-architect`, `gravity-workflow`), sans archiver les 4 sessions en attente du jour. | Reporter `gravity` Core à un lot ultérieur ; archiver manuellement les sessions pendant le cadrage. |

---

## 4. Architecture retenue

### 4.1 Lot `gravity-metrics` (`closure-and-pending-filter`)
1. **Suppression de l'auto-archivage prématuré (`plugin/hooks/pre_invocation_metrics.py`) :**
   - Retirer `_ARCHITECT_ARCHIVE_CMD_RE` et `_handle_architect_archive_passthrough()` ainsi que son appel dans `main()` (`PreInvocation` redevient strictement réservé à `/gravity-metrics`).
   - Conserver `parse_architect_archive_prompt()` / `is_architect_archive` dans `collector.py` uniquement pour le jalon passif `Clôture / Archivé` (`_compute_pending_milestones`), sans mutation automatique en `PreInvocation`.
2. **Option `--update-sealed` (`plugin/metrics/store.py`, `plugin/scripts/cli.py`) :**
   - Ajouter `update_sealed: bool = False` à `record_session_metrics()` et `archive_conversation()`.
   - Lorsque `existing is not None` et `(force or update_sealed)` : autoriser l'upsert sur la même fenêtre `(conversation_id, window_start_step)` tout en conservant **strictement intact** `if pending_jobs and not force: raise PendingBridgeJobsError(pending_jobs)`.
   - Exposer `--update-sealed` sur `cli.py archive` et `cli.py add`.
3. **Filtrage anti-bruit (`plugin/metrics/collector.py`, `plugin/scripts/cli.py`, `plugin/hooks/session_start_metrics.py`) :**
   - Dans `_get_transcript_index()`, calculer `has_work_activity: bool` sur la fenêtre (présence d'au moins un outil parmi `write_file`, `write_to_file`, `edit_file`, `replace_file_content`, `multi_replace_file_content`, `run_workflow`, `invoke_subagent`, `swarm`).
   - Dans `list_pending_sessions(..., include_noise: bool = False)`, masquer par défaut toute session dont `active_links == [] and not bridge_children and not pending_jobs and not wf_children and cap_entry is None and not has_work_activity`.
   - Ajouter `--all` sur `cli.py pending` pour afficher aussi ces sessions utilitaires (`include_noise=True`).
   - Dans `session_start_metrics.py`, ignorer l'enregistrement dans `session_meta.json` lorsque `ws_root` pointe sous `/.gemini/antigravity/worktrees/` (ou `\worktrees\`).
4. **Docs, règles & tests :**
   - Mettre à jour `plugin/rules/AGENTS.md` (strictement `<= 600 o`), `plugin/skills/gravity-metrics/SKILL.md`, `README.md`, `plugin/README.md`, `CHANGELOG.md` (`## [Unreleased]`).
   - Ajouter des tests `unittest` isolés (`TemporaryDirectory`) couvrant : absence d'archivage `PreInvocation` sur `/gravity-architect archive`, `--update-sealed` (succès si `0` job Bridge actif, blocage `PendingBridgeJobsError` si job actif), filtrage anti-bruit + `--all`, et skip worktree dans `session_start_metrics.py`.

### 4.2 Lot `gravity` Core (`dashboard-pending-filter`)
1. **Correction P0 dans `plugin/dashboard/providers/metrics_provider.py` :**
   - Ajouter une helper `_load_bridge_roles_ro(bridge_db_path, warnings)` réutilisant `open_sqlite_ro()` (`?mode=ro`, `0` écriture, tolérante si `bridge.db` absent ou schéma `v0.1.0` sans `caller_conversation_id`) qui extrait `(caller_ids, target_ids)` depuis `threads` et `jobs` (en ignorant `direction='callback'` / `action='send_message'` pour `target_ids`, aligné sur `gravity-metrics`).
   - Dans `_derive_pending_states_ro()`, remplacer `set(session_meta.keys())` par :
     `candidate_cids = (set(active_captures.keys()) | set(ignored_map.keys()) | set(active_history_by_cid.keys()) | (bridge_callers - bridge_targets)) - archived_cids - bridge_targets`.
   - Exclure aussi les entrées issues uniquement de `session_meta` dont `cwd` contient `/worktrees/` ou `\worktrees\` (sauf capture explicite), tout en gardant `session_meta` pour enrichir `project`/`cwd`/`started_at` et `_discover_audit_roots_ro()`.
   - Ajouter `stat_token(bridge_db_path)` dans `short_digest(...)` de `get_metrics_state()` pour invalider le cache sur fin de job Bridge.
2. **Tests & `CHANGELOG.md` :**
   - Ajouter des tests `unittest` isolés (`TemporaryDirectory`) avec un `bridge.db` SQLite factice et un `session_meta.json` contenant enfants Bridge, worktrees et sessions consultatives, vérifiant qu'aucun faux positif n'apparaît dans `pending_sessions`.

### 4.3 Lot `gravity-architect` (`architect-metrics-closure`)
1. **Procédure de clôture finale (`plugin/skills/gravity-architect/references/workflows-and-hygiene.md` §3) :**
   - Formaliser la séquence exacte :
     1. Vérifier que les retours Bridge sont clos (`0` job actif) et les vérifications vertes.
     2. Archiver les lots livrés dans `specs/archive/` et `handoffs/archive/` et exécuter `sync_tracking.py --offline --ack-editorial --print-delta`.
     3. Sur feu vert humain, exécuter commit `dev` / merge `main` / tag / `ecosystem_install.py --update` / éventuel `git push`.
     4. **En toute dernière étape**, si `cli.py` de `gravity-metrics` existe sous `~/.gemini/config/plugins/gravity-metrics/scripts/cli.py` (détection non bloquante, 0 erreur si non installé), archiver la session racine courante :
        `python3 ~/.gemini/config/plugins/gravity-metrics/scripts/cli.py archive <conversation_id> -l "<slug>" --workspace .`
        *(ou avec `--update-sealed` uniquement si la session vient de recevoir un `git push` ou une release après un premier archivage `commit/install` ; jamais `--force` ; no-op silencieux si `cli.py` absent ou `PendingBridgeJobsError`).*
2. **Pointeur `SKILL.md` & docs :**
   - Ajouter une mention ultra-concise dans `plugin/skills/gravity-architect/SKILL.md` en restant strictement `<= 6 000 o`, vérifier `plugin/rules/AGENTS.md <= 600 o`, mettre à jour `README.md`, `plugin/README.md`, `CHANGELOG.md`.

### 4.4 Lot `gravity-workflow` (`workflow-metrics-closure`)
1. **Procédure session racine mono-dépôt (`plugin/skills/gravity-workflow/references/08-session-learning.md`) :**
   - Ajouter une section dédiée à la clôture finale `gravity-metrics` après vérifications vertes et `git commit` / éventuel `git push` (détection silencieuse de `~/.gemini/config/plugins/gravity-metrics/scripts/cli.py`, exécution avec `<conversation_id>`, `-l "<projet>-<slug>"`, `--workspace .`, `--update-sealed` uniquement sur `push` ultérieur, jamais `--force`).
   - **Garde-fou strict :** interdiction absolue aux sous-agents (`planner`, `builder`, `reviewer`), workers `swarm` et conversations enfants Bridge (`[GRAVITY-BRIDGE | ...]` ou `depth >= 1`) d'archiver — seule la session racine mono-dépôt clôt sa propre capture.
2. **Pointeur `SKILL.md` & docs :**
   - Ajouter 1 pointeur concis dans `plugin/skills/gravity-workflow/SKILL.md` en restant strictement `<= 6 000 o`, synchroniser `docs/observability.md` et `CHANGELOG.md`.

---

## 5. Impacts & Invariants vérifiés

Contrôle effectué contre [`tracking/projects/`](../tracking/projects/) :
- **`gravity-metrics` :** 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, jamais `/metrics`, 0 fichier workspace, 0 `.html` disque, `rules/AGENTS.md <= 600 o`, `SKILL.md <= 6 000 o`.
- **`gravity` :** 100 % stdlib Python 3.10+, `?mode=ro` strict sur `bridge.db`, zéro import Python de `gravity-metrics` ni scan `brain/`, zéro fichier workspace.
- **`gravity-architect` :** `SKILL.md <= 6 000 o`, `rules/AGENTS.md <= 600 o`, 0 fuite de chemin/projet tiers dans `plugin/`, 0 dépendance dure sur `gravity-metrics` (no-op si absent).
- **`gravity-workflow` :** `SKILL.md <= 6 000 o`, `0` `Module XX`, 0 dépendance dure sur `gravity-metrics`, interdiction formelle d'archivage pour sous-agents, `swarm` et enfants Bridge.
- **Git :** tous les développements sur `dev` uniquement, zéro `git commit`/`push`/`tag` par les agents cibles.

---

## 6. Découpage en handoffs

1. [`2026-11-24-gravity-metrics-closure-and-pending-filter.md`](../handoffs/2026-11-24-gravity-metrics-closure-and-pending-filter.md) — Retrait `PreInvocation` prématuré, `--update-sealed`, filtre anti-bruit `pending` + skip worktrees.
2. [`2026-11-24-gravity-dashboard-pending-filter.md`](../handoffs/2026-11-24-gravity-dashboard-pending-filter.md) — Filtre `metrics_provider.py` (`bridge.db` RO, fin de `session_meta.keys()` dans `pending_sessions`).
3. [`2026-11-24-gravity-architect-metrics-closure.md`](../handoffs/2026-11-24-gravity-architect-metrics-closure.md) — Séquence finale de clôture Architect → `cli.py archive` en toute fin de lot.
4. [`2026-11-24-gravity-workflow-metrics-closure.md`](../handoffs/2026-11-24-gravity-workflow-metrics-closure.md) — Clôture `cli.py archive` en session racine mono-dépôt + interdiction sous-agents/Bridge/`swarm`.
