# Refonte UI/UX v2 du Dashboard Gravity, Auto-Record & Filtrage Workspace/Dépôt

- **Spec ID :** `SPEC-UX-12`
- **Date :** 2026-12-04
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`
- **Projets impactés :** `gravity` | `gravity-metrics`
- **Tasks :** [`2026-12-04-w1-metrics-autorecord-and-workspace-filter.md`](../../tasks/archive/2026-12-04-w1-metrics-autorecord-and-workspace-filter.md) · [`2026-12-04-w1-gravity-active-spans-and-mcp-filter.md`](../../tasks/archive/2026-12-04-w1-gravity-active-spans-and-mcp-filter.md) · [`2026-12-04-w2-gravity-ui-design-system-and-session.md`](../../tasks/archive/2026-12-04-w2-gravity-ui-design-system-and-session.md) · [`2026-12-04-w3-gravity-ui-history-and-app-wiring.md`](../../tasks/archive/2026-12-04-w3-gravity-ui-history-and-app-wiring.md) · [`2026-12-04-w4-metrics-workspace-purge-and-record-ws.md`](../../tasks/archive/2026-12-04-w4-metrics-workspace-purge-and-record-ws.md) · [`2026-12-04-w4-gravity-workspace-purge-mcp-and-512k-test.md`](../../tasks/archive/2026-12-04-w4-gravity-workspace-purge-mcp-and-512k-test.md)

---

## 1. Problème & Critères de succès

Bien que `SPEC-UX-09` et `SPEC-UX-10` aient corrigé l'organisation générale du Dashboard MCP unifié (`../gravity/plugin/mcp/ui/*`), l'usage quotidien révèle encore 5 frictions structurelles validées lors du co-design interactif sur prototype HTML :

1. **Surcharge de badges hétérogènes & jargon interne :** multiplication de couleurs de pilules sans hiérarchie claire, exposition des badges `Atelier` / `Code` inutiles en façade, et affichage de prix estimés en USD alors que l'utilisateur fonctionne par abonnement (seule la consommation de **tokens / quota** fait sens).
2. **Capture manuelle redondante (`À enregistrer` / `Ignorées`) :** l'utilisateur s'attend à un enregistrement automatique complet des sessions Gravity sans devoir gérer une file `À enregistrer`, un bouton `Tout enregistrer`, ni un état `Ignorées`.
3. **Arbre d'agents & mini-Gantt incomplets :** décalage d'alignement visuel sur l'arbre d'agents (connecteurs et chevrons `▾`/`▸`), et barre de Gantt unique ne reflétant pas les intervalles actifs discontinus déjà mesurés par le backend (`active_intervals`).
4. **Filtrage `Historique` imprécis :** `get_metrics_view` ne filtre que sur `project` exact et ne propose pas la séparation ergonomique **Workspace** (en tête) → **Onglets** → **Dépôt** (`Tous les dépôts` par défaut) appliquée uniformément aux `Sessions`, à la `Synthèse` et aux `Audits`.
5. **Plafond HTML trop contraignant (`145/150 Ko`) :** la taille actuelle du bundle (`~144,8 Ko`) bloque l'ergonomie et la lisibilité du code JS/CSS ; le garde-fou bloquant doit laisser place à un seuil d'alerte large non bloquant (`512 Ko`).

### Critères d'acceptation mesurables

- **`AC-1` (Auto-enregistrement silencieux & suppression simple — `gravity-metrics`) :**
  - Sur hook `Stop` (`stop_auto_record.py`, fail-safe `exit 0`), lorsque `fullyIdle is True` et qu'aucune erreur payload n'est présente, toute session disposant d'une capture Gravity active (`active_captures.json`) et d'une activité réelle dans la fenêtre (`>= 1` appel d'outil **OU** `>= 2` tours LLM) est enregistrée/mise à jour automatiquement par **upsert silencieux** dans `history.jsonl`, aussi bien en mode **`cycle`** qu'en mode **`continuous`**, **sans fermer la capture active** tant que le cycle n'est pas clos explicitement.
  - Le critère ne requiert plus un marqueur de phase `Validation` pour effectuer l'upsert ; en mode `cycle`, l'enregistrement reste mis à jour au fil des pauses `Stop`.
  - L'action **`Supprimer`** (`remove`) supprime uniquement l'entrée ciblée (et les rapports demandés), **sans ajouter l'UUID en liste noire (`ignored.json`)** — si la conversation reprend, elle peut réapparaître normalement.
- **`AC-2` (Filtrage natif `Workspace` + `Dépôt` — `gravity-metrics` & `gravity` MCP) :**
  - `dashboard_provider.py::get_metrics_view` accepte les paramètres `workspace: str = ""` et `repo: str = ""` tout en conservant une rétrocompatibilité complète sur `project: str = ""`.
  - Lorsque `workspace` et/ou `repo` sont fournis (`repo` vide ou `"all"` = tous les dépôts du workspace), le filtrage s'applique de manière homogène à `records`, `kpis`, `efficiency`, `analytics`, `by_project`, `by_workspace`, `active_sessions` et `audits`.
  - Le payload retourné expose `workspaces` (liste triée), `default_workspace` et `repos_by_workspace` (`{workspace: [repo, ...]}`).
  - `gravity/plugin/mcp/server.py` et `tools_schema.py` propagent `workspace` et `repo` sur `gravity_get_metrics_state` tout en conservant inchangés les noms des 11 outils MCP (`EXPECTED_MCP_TOOLS`).
- **`AC-3` (Exposition multi-span `active_spans` & garde-fou HTML `512 Ko` — `gravity`) :**
  - Chaque agent de `live_provider.py` expose `active_spans: [[start_s, end_s], ...]` (borné à **24 segments fusionnés** maximum, exprimés en secondes relatives au début de session, via un helper dédié dans `live_phases.py` afin de maintenir `live_provider.py < 800 L`).
  - `gravity/plugin/scripts/validate.py` remplace les plafonds `MCP_HTML_WARN_BYTES = 145_000` / `MCP_HTML_MAX_BYTES = 150 * 1024` par un **avertissement non bloquant `MCP_HTML_WARN_BYTES = 512 * 1024`** (`512 Ko`), tout en conservant strictement les contrôles de non-vacuité, syntaxe JS, CSP/XSS (zéro `innerHTML`, `eval`, inline handlers ou URL externe). Les assertions de `tests/test_validate.py` et `tests/test_ui_live_and_charts.py` sont alignées en conséquence.
- **`AC-4` (Design System Linear/Vercel/Datadog & Vue `Session` — `gravity` UI) :**
  - Système de badges unifié `.g-chip` strictement limité à **4 états** (neutre par défaut + `ok` / `warn` / `error`) et **1 couleur d'accent interactive** (`--g-accent`), 100 % adossé aux tokens sémantiques hôte Antigravity, avec suppression des badges `Atelier` / `Code` en façade (seule la ventilation technique par dépôt est conservée).
  - Affichage centré sur la consommation de **tokens / quota** uniquement (zéro estimation ou prix USD dans les vues principales `Session`, `Historique`, `Synthèse`, `Slide-Over`).
  - Vue **`Session`** modernisée : topbar de session affichant explicitement le badge mode **`Cycle 4 phases`** ou **`Continu`**, stepper 4 phases vs vue continue duale, arbre d'agents aligné par connecteurs en `L` avec chevron `▾`/`▸` intégré dans la ligne (2 lignes propres par agent), mini-Gantt multi-span exploitant `active_spans` + piste `.g-gantt-lifespan`, et inspecteur sticky.
- **`AC-5` (Vue `Historique` à 3 étages sans `À enregistrer` ni `Ignorées` — `gravity` UI) :**
  - Suppression complète dans l'interface de **`À enregistrer`**, **`Enregistrer`**, **`Tout enregistrer`**, du filtre **`Ignorées`**, des actions **`Ignorer`/`Réactiver`** et de la portée de purge `ignored` (remplacée par **`Sessions de <workspace>`** + **`Historique complet`**).
  - Hiérarchie fixe en **3 étages** dans `Historique` :
    1. **`Workspace`** tout en haut (workspace courant par défaut, liste des workspaces uniquement — sans option « Tous les workspaces » ni liste de dépôts) + compteur `sessions · audits` + actions `METRICS.md` / `Maintenance ⋯` ;
    2. **Sous-onglets** juste en dessous : **`Sessions (N)`** · **`Synthèse`** · **`Audits (M)`** ;
    3. **Filtre `Dépôt`** en dessous des onglets sur les 3 sous-onglets (**`Tous les dépôts`** par défaut + dépôts du workspace actif), complété contextuellement par recherche `(/)`, tri, `Comparer A/B` et `Réinitialiser`.
  - Liste groupée style Linear/Vercel, sous-onglet `Synthèse` recalculé dynamiquement selon `Workspace + Dépôt` avec ventilation (`Par Modèle`, `Par Mode`, `Par Dépôt`) exprimée en tokens, et `Slide-Over` sticky avec pile de navigation `← Retour`.

---

## 2. Capacités existantes vérifiées

- **`gravity` (`live_provider.py`, `live_phases.py`, `plugin/mcp/*`, `validate.py`) :**
  - `live_provider.py` (`796 L`) calcule déjà `acc["active_intervals"]` par agent (`append_active_interval`, `merge_active_intervals`), ce qui permet de dériver `active_spans` sans nouveau parsing transcript ; son format actuel frôlant `800 L` impose d'héberger le helper dans `live_phases.py`.
  - `server.py`, `tools_schema.py` et `ui/{styles,app_js,live_views_js,metrics_views_js,charts_js,views_js}.py` couvrent déjà le transport SEP-1865 et la pile `slideOver` accessible sans changer la signature des outils MCP.
- **`gravity-metrics` (`stop_auto_record.py`, `dashboard_provider.py`, `metrics/*`) :**
  - `stop_auto_record.py` (`268 L`) dispose déjà des gardes `fullyIdle`, anti-erreur payload, `active_captures` et écriture atomique fail-safe via `archive_conversation(..., update_sealed=True)` ; le verrou restrictif `has_validation` peut être remplacé directement par le seuil d'activité réelle sans nouveau daemon ni hook `SessionStart`.
  - `dashboard_provider.py` (`631 L`) gère déjà le cache par signature, la collecte des audits et le budget payload (`450 Ko`).

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Refonte coordonnée 3 vagues (`W1` backends `gravity-metrics` + `gravity`, `W2` Design System + `Session`, `W3` `Historique` + `Projets`/`Système` + tests)** | Alignement complet UX/backend sur le prototype validé, auto-enregistrement réel, filtrage `Workspace` + `Dépôt` côté serveur cohérent sur KPIs/Synthèse/Audits, rétrocompatibilité `SPI-1` intacte, `<= 5` fichiers par task | Nécessite 1 vague socle sur `gravity-metrics` avant l'UI complète et mise à jour des tests UI/budget HTML | **Retenue** |
| **B — UI seule dans `gravity` avec filtrage client partiel sans toucher `gravity-metrics`** | Zéro modification dans `gravity-metrics` | Les onglets `À enregistrer`/`Ignorées` resteraient factices si `Stop` n'upsert pas dès le 1er travail ; KPIs/Synthèse globaux désalignés du filtre `Workspace + Dépôt` ; multi-span `active_spans` absent | Rejetée |
| **C — Réécriture vers un nouveau serveur MCP ou module UI séparé** | Isolation totale des anciens scripts | Viole `DEC-ARCH-01`, duplication d'infrastructure, hors périmètre `SPEC-UX-12` (`gravity-ui` reste au backlog `ROADMAP.md`) | Rejetée |

---

## 4. Architecture retenue

### 4.1 Auto-record & suppression (`gravity-metrics`)
- **`stop_auto_record.py` :**
  - Remplacer le prérequis `has_validation` par un critère d'activité minimale sur la fenêtre : `llm_calls >= 2` ou `tool_calls >= 1` (calculés à partir du transcript indexé/fenêtré déjà lu par `_window_error_or_validation_state`), sur toute capture active `active_captures.get(cid)` en mode `cycle` ou `continuous`.
  - Appeler `archive_conversation(..., update_sealed=True)` en mode **upsert silencieux** sans supprimer l'entrée dans `active_captures.json` (la session reste vivante jusqu'à clôture explicite). Conserver strictement le comportement fail-safe (`exit 0`, tolérance aux payloads partiels).
- **`remove` (`cli.py` / `metrics/history.py` / `metrics/lifecycle.py`) :**
  - Vérifier que la suppression d'une session enregistrée retire l'enregistrement (et rapports demandés) sans alimenter `ignored.json`.

### 4.2 Contrat `Workspace` + `Dépôt` (`dashboard_provider.py` & `gravity/plugin/mcp/`)
- Signature étendue de `get_metrics_view`:
  - Paramètres : `workspace: str = ""`, `repo: str = ""`, `project: str = ""`, `limit`, `q`, `since_signature`.
  - Résolution de portée :
    - Si `workspace` est fourni, filtrer sur `item.workspace == workspace` (avec repli sur le nom de répertoire workspace normalisé) ; si `workspace` est vide mais `project` est fourni, préserver le filtre `project` existant.
    - Si `repo` est fourni et `!= "all"`, filtrer sur `item.project == repo` ou `repo in item.touched` / dépôts associés.
  - Champs ajoutés au payload :
    - `workspaces: list[str]` (workspaces connus depuis `records` + `session_meta`),
    - `default_workspace: str`,
    - `repos_by_workspace: dict[str, list[str]]`.
  - Invalidation de signature cache (`sig`) incluant `workspace` et `repo`.
- `gravity/plugin/mcp/tools_schema.py` et `server.py` : ajouter les propriétés optionnelles `workspace` et `repo` au schéma et au handler de `gravity_get_metrics_state` (et les transmettre via argument CLI/appel provider `SPI-1` si supporté).

### 4.3 Multi-span Gantt & garde-fou HTML `512 Ko` (`gravity`)
- **`live_phases.py` + `live_provider.py` :**
  - Ajouter un helper `compact_active_spans(intervals, *, origin_s, max_spans=24)` dans `live_phases.py` convertissant les intervalles `[start_epoch, end_epoch]` en paires relatives `[round(start_s, 1), round(end_s, 1)]` triées et bornées à `24` segments (fusion des plus petits écarts si dépassement).
  - Exposer `active_spans` sur chaque objet agent dans `live_provider.py` (en restant `< 800 L`).
- **`validate.py` & tests :**
  - Définir `MCP_HTML_WARN_BYTES = 512 * 1024` (avertissement non bloquant uniquement si `html_bytes > MCP_HTML_WARN_BYTES`) et supprimer le blocage strict à `150 * 1024` (`153 600 B`) — la seule erreur bloquante de taille reste `not html_txt`.
  - Aligner `tests/test_validate.py` et `tests/test_ui_live_and_charts.py` sur le nouveau seuil non bloquant tout en renforçant les vérifications de syntaxe JS (`node --check` si présent), CSP/XSS (`0` `innerHTML`, `0` `eval`, `0` inline `on*=`) et présence des sélecteurs UX clés.

### 4.4 Interface Dashboard v2 (`gravity/plugin/mcp/ui/*`)
- **Tokens & composants (`styles.py`, `app_js.py`) :**
  - Harmonisation `.g-chip` 4 états (`neutral`, `ok`, `warn`, `error`) + 1 accent interactif `--g-accent` sur surface sémantique Antigravity, typographie `>= 12px`, `0` badge `Atelier`/`Code`, `0` prix USD dans les vues principales.
  - Conservation du shell unifié (`Session`, `Historique`, `Projets`, `Système`, bouton `Rafraîchir`), raccourci `/` sur recherche, slide-over sticky avec pile `← Retour`, et compatibilité stricte `aux_pane` (`< 760 px`) / `global`.
- **Vue `Session` (`live_views_js.py`, `charts_js.py`) :**
  - Topbar session avec badge `Cycle 4 phases` / `Continu`, stepper ou vue continue duale, arbre aligné par connecteurs en `L` + chevron `▾`/`▸` intégré dans la ligne (2 lignes max/agent), mini-Gantt multi-span basé sur `ag.active_spans` (avec repli compatible si absent) sur piste `.g-gantt-lifespan`, inspecteur sticky en panneau large ou slide-over en compact.
- **Vues `Historique`, `Projets`, `Système` (`metrics_views_js.py`, `views_js.py`) :**
  - Suppression totale de `À enregistrer`, `Ignorées`, `Ignorer`/`Réactiver`, et portée `ignored`.
  - Structuration `Historique` 3 étages (`Workspace` en tête sans option « Tous les workspaces » → onglets `Sessions | Synthèse | Audits` → filtre `Dépôt` avec `Tous les dépôts` par défaut sur les 3 vues) + recalcul dynamique + purge `Sessions du workspace` / `Historique complet`.

### 4.5 Plan de tests
- **`gravity-metrics` :** tests unitaires `stop_auto_record` (upsert dès `llm_calls >= 2` ou `tool_calls >= 1` en modes `cycle` et `continuous`, conservation de `active_captures`, zéro upsert si erreur ou vide), suppression sans `ignored.json`, filtrage `get_metrics_view(workspace=..., repo=...)` sur sessions/audits/KPIs et rétrocompatibilité `project`.
- **`gravity` :** tests unitaires `compact_active_spans` + `active_spans` dans `live_provider`, propagation MCP `workspace`/`repo`, `validate.py` (`<= 512 Ko` vert, `> 512 Ko` avertissement non bloquant, rejet XSS/vacuité), harnais Node.js `test_ui_live_and_charts.py` (absence de `À enregistrer`, `Ignorées`, `Atelier`/`Code`, prix `$` en vues principales ; présence 3 étages `Historique`, `.g-chip`, multi-span Gantt, `Cycle 4 phases`/`Continu`), puis `audit_ecosystem.py --verify-parallel --strict --check-installed` en Phase 4.

---

## 5. Impacts & Invariants vérifiés

- **Contrôle ROI & Existant :** réutilise l'architecture `SPI-1..4`, le transport SEP-1865 (`widget_html.py`) et les parseurs déjà en place (`active_intervals`, `stop_auto_record`, `dashboard_provider`). Zéro nouveau serveur MCP, zéro outil ajouté au contrat `EXPECTED_MCP_TOOLS`, `gravity-ui` conservé séparément au backlog (`ROADMAP.md`).
- **Compatibilité Antigravity ([`IMPACT.md`](../tracking/antigravity/IMPACT.md)) :** aucune dépendance aux IDs/variables internes fragiles ; 100 % tokens CSS sémantiques hôte et MCP SEP-1865 (`v2.36.0`).
- **Standard & Fiches Projets ([`repo-standard.md`](../templates/repo-standard.md), [`gravity.md`](../tracking/projects/gravity.md), [`gravity-metrics.md`](../tracking/projects/gravity-metrics.md)) :**
  - `gravity` & `gravity-metrics` impactés uniquement (`gravity-architect` et `gravity-workflow` inchangés).
  - 100 % stdlib Python 3.10+, `< 800 L` par fichier `.py` (ajout du helper Gantt dans `live_phases.py` pour garder `live_provider.py < 800 L`), UTF-8 sans BOM, LF, zéro `innerHTML`/`eval`/URL externe.
  - Contrôles cibles conservés : `validate.py --strict`, `agy plugin validate ./plugin`, `unittest discover -s tests`, `sync_shared.py --check`, `audit_ecosystem.py --verify-parallel --strict --check-installed`.

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-UX-33` | `1` | `gravity-metrics` | [`2026-12-04-w1-metrics-autorecord-and-workspace-filter.md`](../../tasks/archive/2026-12-04-w1-metrics-autorecord-and-workspace-filter.md) | Auto-record upsert sur `Stop` (`cycle` & `continuous`), suppression simple sans `ignored.json` et filtrage `get_metrics_view(workspace, repo)` + tests |
| `TASK-UX-34` | `1` | `gravity` | [`2026-12-04-w1-gravity-active-spans-and-mcp-filter.md`](../../tasks/archive/2026-12-04-w1-gravity-active-spans-and-mcp-filter.md) | `active_spans` (`live_phases.py`/`live_provider.py`) et propagation `workspace`/`repo` (`api.py`/`server.py`/`tools_schema.py`) + tests |
| `TASK-UX-35` | `2` | `gravity` | [`2026-12-04-w2-gravity-ui-design-system-and-session.md`](../../tasks/archive/2026-12-04-w2-gravity-ui-design-system-and-session.md) | Garde-fou HTML `512 Ko` non bloquant (`validate.py`, `widget_html.py`), Design System `.g-chip` sans `Atelier`/`Code` ni USD (`styles.py`), et refonte `Session` (`charts_js.py`, `live_views_js.py`) + tests |
| `TASK-UX-36` | `3` | `gravity` | [`2026-12-04-w3-gravity-ui-history-and-app-wiring.md`](../../tasks/archive/2026-12-04-w3-gravity-ui-history-and-app-wiring.md) | Refonte `Historique` 3 étages sans `À enregistrer`/`Ignorées` (`metrics_views_js.py`), wiring & pile `← Retour` (`app_js.py`), ajustements `Projets`/`Système` (`views_js.py`) + tests UI |
| `TASK-UX-37` | `4` | `gravity-metrics` | [`2026-12-04-w4-metrics-workspace-purge-and-record-ws.md`](../../tasks/archive/2026-12-04-w4-metrics-workspace-purge-and-record-ws.md) | Purge ciblée `scope="workspace"` (`purge.py`, `dashboard_provider.py`) et exposition `"workspace"` sur `records` + tests |
| `TASK-UX-38` | `4` | `gravity` | [`2026-12-04-w4-gravity-workspace-purge-mcp-and-512k-test.md`](../../tasks/archive/2026-12-04-w4-gravity-workspace-purge-mcp-and-512k-test.md) | Autorisation `scope="workspace"` sur `gravity_metrics_action` (`api.py`, `tools_schema.py`) et seuil `512 Ko` dans `test_mcp_server.py` |
