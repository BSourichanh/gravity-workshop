# Handoff — `gravity-metrics` : Refonte UI/UX MCP App & Audits (`v0.4.0`)

- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev` *(prérequis : Lot A `v0.3.0` déjà livré et committé sur `dev`)*
- **Spec source :** [`specs/archive/2026-11-22-gravity-metrics-ui-redesign-and-audits.md`](../../specs/archive/2026-11-22-gravity-metrics-ui-redesign-and-audits.md) *(Atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-22` — `done` *(livré sur `dev` commit `9874e80`)*

---

## Contexte & Objectif
Suite à la refonte moteur `v0.3.0` (Session Gravity unifiée avec arbre Gravity Bridge, `by_workspace`, file `pending` et archivage immuable), l'interface MCP App (`plugin/mcp/widget_html.py`, `1 561` lignes monolithiques) doit évoluer vers une ergonomie de niveau tableau de bord complet pour exploiter ces données :
1. **Navigation fluide entre rapports** (Master-Detail en pleine page `global`, barre `← Préc. | Sélecteur rapide | Suiv. →` + `Alt+←`/`Alt+→` en panneau latéral `aux_pane`, sous-onglets de détail et comparateur **`A vs B`**).
2. **Répartition % par projet / dossier** à la fois en vue globale (`by_project`) et à l'intérieur d'une session unifiée (`by_workspace`).
3. **Onglet dédié `Audits`** découvrant les dossiers `audits/` en lecture seule (avec lecteur Markdown sécurisé intégré anti-XSS, matrice `README.md` épinglée et liens croisés bidirectionnels Audit ↔ Rapports), utilisable aussi bien en `global` qu'en `aux_pane`.
4. **Modularisation UI** sous `plugin/mcp/ui/` (100 % stdlib, zéro `.html` statique sur disque, zéro dépendance externe).

---

## Décisions figées
1. **Séquencement :** ce lot `v0.4.0` s'appuie sur le socle `v0.3.0` (`by_workspace`, `workspace_share_pct`, `pending_sessions`, `metrics_archive_session`). Vérifier en début d'exécution que `v0.3.0` est bien présent sur `dev`.
2. **App Shell 4 onglets + rétrocompatibilité :**
   - Onglets principaux : `Vue d'ensemble` (`overview`), `Rapports` (`reports`), `À archiver` (`pending`), `Audits` (`audits`).
   - `open_metrics_dashboard.view` accepte `["overview", "reports", "pending", "audits", "history", "detail"]` (`"history"` et `"detail"` conservés pour rétrocompatibilité avec le hook `PreInvocation` et les tests existants).
   - Synchronisation thème clair/sombre Antigravity via `hostContext` + `ui/notifications/host-context-changed`, et masquage des boutons dépendant de `hostCaps.message`, `hostCaps.updateModelContext` ou `aux_pane` en vue `global`.
3. **Répartition `%` par projet/dossier :**
   - Niveau global (`Vue d'ensemble`) : agrégation `by_project` (coût `\$`, `%` du total, sessions, cache moyen, appels) cliquable pour filtrer/naviguer.
   - Niveau rapport (`Rapports → Synthèse & Dossiers (%)`) : exploitation de `by_workspace` (et repli propre sur `project` pour les archives `2.0.0`) avec barres proportionnelles `%` et `\$`.
4. **Lecteur d'audits sécurisé (`plugin/metrics/audits_reader.py`) :**
   - Découverte lecture seule générique (zéro chemin en dur) : `$GRAVITY_AUDITS_DIR` > `<workspace>/audits/` > `<canonical_path>/audits/` issus de `bridge.db` (SQLite `mode=ro`).
   - Contrôle strict anti *path traversal* (`target.resolve().is_relative_to(root.resolve())`), lecture `.md` uniquement, plafond `262 144` octets (`256 Ko` + `truncated`), extraction de métadonnées (`title`, `verdict`, `is_index`, `linked_sessions` par correspondance UUID/préfixe avec `history.jsonl`).
   - Outils MCP `visibility: ["app"]` : `metrics_list_audits` et `metrics_read_audit(audit_id)` (en plus des champs `by_project`, `audits_count`, `audit_links_by_session` dans `metrics_get_state`).
5. **Modularisation `plugin/mcp/ui/` & Règles `validate.py` :**
   - Découper l'UI en `plugin/mcp/ui/{__init__.py,styles.py,charts.py,markdown_view.py,app_js.py}` assemblés par `plugin/mcp/widget_html.py` (`render_mcp_widget_html()`).
   - Utiliser des imports relatifs (`from .ui import ...`) dans `plugin/mcp/widget_html.py` (et ajouter `"ui"` si besoin dans `ALLOWED_LOCAL_MODULES` ou importer uniquement via `from .ui`) pour passer `validate.py --strict` avec `0` erreur et `0` avertissement.
   - Zéro `.html` sur disque, zéro CDN, échappement HTML systématique avant rendu Markdown (anti-XSS strict).

---

## Périmètre
- **Inclus :**
  - `plugin/metrics/audits_reader.py` *(nouveau)* + export dans `plugin/metrics/__init__.py`
  - `plugin/mcp/ui/{__init__.py,styles.py,charts.py,markdown_view.py,app_js.py}` *(nouveau package)*
  - `plugin/mcp/widget_html.py` et `plugin/mcp/server.py`
  - `plugin/plugin.json` (`0.4.0`), `README.md`, `plugin/README.md`, `CHANGELOG.md`
  - `tests/{test_mcp_server.py,test_audits_reader.py}` (et extension `tests/test_metrics.py` si nécessaire)
- **Exclu :**
  - Aucune écriture dans `audits/`, `bridge.db` ou `brain/`.
  - Aucune modification dans `gravity`, `gravity-architect`, `gravity-bridge`, `gravity-workflow` ou `gravity-studio`.
  - Aucun fichier `.html` statique sur disque, aucun package npm/externe, aucune commande `/metrics`, aucun merge `main`/tag/`git push`.

---

## Fichiers probables
- `plugin/metrics/audits_reader.py` — *découverte générique `audits/`, protection traversal, extraction verdicts & `linked_sessions`*
- `plugin/metrics/__init__.py` — *exports publics `audits_reader`*
- `plugin/mcp/server.py` — *`by_project`, `audits_count`, `audit_links_by_session`, `metrics_list_audits`, `metrics_read_audit`, `view` étendu*
- `plugin/mcp/ui/{__init__.py,styles.py,charts.py,markdown_view.py,app_js.py}` — *UI modulaire 4 onglets, Master-Detail, comparateur A/B, graphiques `%`, lecteur Markdown anti-XSS*
- `plugin/mcp/widget_html.py` — *assembleur léger `render_mcp_widget_html()`*
- `plugin/plugin.json`, `README.md`, `plugin/README.md`, `CHANGELOG.md` — *bump `0.4.0` et doc synchronisée*
- `tests/` — *tests unitaires isolés `TemporaryDirectory`*

---

## Invariants à respecter (`../gravity-metrics/AGENTS.md`)
- Branche **`dev`** obligatoire (jamais directement sur `main`).
- Git & versioning réservés au chef d'orchestre uniquement ; **ne jamais `git push`, fusionner `main` ni poser de tag release**.
- **100 % bibliothèque standard Python 3.10+** dans `plugin/`, `install.py` et `tests/` (UTF-8 sans BOM, LF).
- **Stockage 100 % centralisé :** `$GRAVITY_METRICS_HOME` > `$GRAVITY_HOME/metrics` > `~/.gemini/gravity/metrics/` ; **zéro fichier** dans les workspaces cibles et **zéro `.html` statique sur disque**.
- **Portabilité :** préserver `"python3"` dans `plugin/hooks.json` et `plugin/mcp_config.json` ; aucune commande `/metrics` séparée ; `plugin/rules/AGENTS.md` <= 2 048 octets.
- **Hygiène d'exécution :** sérialiser les `edit_file` sur un même fichier, ne pas poller `manage_task(status)`, renseigner `file_refs` dans `reply_thread`.

---

## Critères d'acceptation & Vérifications obligatoires
- [ ] **Ergonomie 4 onglets & navigation :** `Vue d'ensemble`, `Rapports` (Master-Detail desktop + `← Préc. | Sélecteur | Suiv. →` + `Alt+←`/`Alt+→` en `aux_pane` + 4 sous-onglets + comparateur `A vs B`), `À archiver` et `Audits` fonctionnels en thèmes `dark` et `light`, avec respect strict de `hostCaps` (`global` vs `aux_pane`).
- [ ] **Répartition % par projet/dossier :** `by_project` affiché en `%` et `\$` sur `Vue d'ensemble` (filtrage au clic) et `by_workspace` affiché sur `Rapports → Synthèse & Dossiers (%)` (avec fallback propre sur archives `2.0.0`).
- [ ] **Lecteur d'audits sécurisé & liens croisés :** `audits_reader.py` découvre `$GRAVITY_AUDITS_DIR` / workspace / `bridge.db` RO, rejette tout *path traversal*, borne à 256 Ko, colore `PASS`/`PARTIAL`/`FAIL`/`UNTESTED`, résout `linked_sessions`, et le parseur Markdown neutralise toute injection HTML/XSS (`<script>`, `javascript:`).
- [ ] **Rétrocompatibilité MCP :** `open_metrics_dashboard` accepte toujours `view="history"` et `view="detail"`, reste sous `MAX_TRAJECTORY_BYTES`, et les outils `metrics_list_audits` / `metrics_read_audit` ont `visibility: ["app"]`.
- [ ] **Modularité & conformité plugin :** `plugin/mcp/ui/` 100 % stdlib sans `.html` statique ; docs synchronisées (`0.4.0`).
- [ ] **Vérifications passées avec 0 erreur sur `dev` :**
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

---

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Transmission possible via `/gravity-bridge` :** uniquement après **feu vert humain unique** avant tout `dispatch=true` (après livraison du Lot A `v0.3.0`).
- **Consigne de clôture pour l'agent cible (`gravity-metrics`) :** exécuter sur la branche `dev` (aucun merge `main`, tag ni `git push`), committer sur `dev`, puis clôturer via `reply_thread(thread_id=..., from_workspace="gravity-metrics", body=..., file_refs=[...], conversation_id=..., close=True, dispatch=False)` en fournissant les `file_refs`, le hash commit sur `dev`, le résultat exact des 3 vérifications et l'entrée `CHANGELOG.md` `0.4.0`.
