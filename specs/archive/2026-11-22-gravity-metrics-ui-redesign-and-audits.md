# Refonte UI/UX Gravity Metrics, répartition % par projet/dossier & lecteur d'audits (`v0.4.0`)

- **Date :** 2026-11-22
- **Statut :** `done`
- **Projets impactés :** `gravity-metrics` *(lecture seule optionnelle sur `bridge.db` et dossiers `audits/` découverts ; dépendance séquentielle sur le Lot A `v0.3.0`)*
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5+` *(MCP Apps SEP-1865 `aux_pane` + `global`)*
- **Handoffs :** [`2026-11-22-gravity-metrics-ui-redesign-v0.4.0.md`](../../handoffs/archive/2026-11-22-gravity-metrics-ui-redesign-v0.4.0.md)

---

## 1. Problème & Critères de succès

### Limites de l'interface actuelle (`v0.2.0`)
1. **Navigation rigide entre rapports :** passer d'un rapport à un autre impose de quitter le détail (`← Historique`), de retrouver une ligne et de re-cliquer, puis de scroller à travers 6 panneaux empilés.
2. **Absence de vue % par dossier / projet :** aucun graphique ni tableau ne montre immédiatement quelle part du coût total consomme chaque projet (`gravity-studio`, `gravity-architect`, `gravity-workflow`, `gravity-bridge`) ni, au sein d'une Session Gravity unifiée (`v0.3.0`), la répartition `%` par dossier/workspace traversé.
3. **Aucun accès direct aux audits :** les rapports qualitatifs (`audits/*.md`) et la matrice cumulée des tests (`audits/README.md`) restent inaccessibles depuis le widget, particulièrement en vue pleine page `global` où `com.google.antigravity/toggle-aux-pane` n'est pas disponible.
4. **Monolithe difficile à maintenir :** `plugin/mcp/widget_html.py` concentre `1 561` lignes HTML/CSS/JS dans une seule chaîne Python, freinant l'évolution vers l'UI unifiée `gravity` Core.

### Critères de succès mesurables
1. **App Shell à 4 onglets ergonomiques :** `Vue d'ensemble`, `Rapports`, `À archiver` (`Pending`), `Audits`, responsive entre panneau latéral étroit (`aux_pane`, `< 960 px`) et pleine page (`global`, `>= 960 px`), avec synchronisation thème clair/sombre Antigravity (`onhostcontextchanged`).
2. **Navigation fluide entre rapports :** vue *Master-Detail* en `global` (`>= 960 px`), barre fixe `← Précédent | Sélecteur rapide ▾ | Suivant →` + raccourcis clavier `Alt+←` / `Alt+→` en `aux_pane`, détail structuré en 4 sous-onglets (`Synthèse & Dossiers (%)`, `Agents & Arbre Bridge`, `Modèles & Outils`, `Diagnostic & Qualité`), et comparateur côte à côte **`A vs B`** avec deltas colorés.
3. **Répartition % par dossier / projet à 2 niveaux :**
   - Niveau global (`Vue d'ensemble`) : barres et tableau `%` par projet/dossier, cliquables pour filtrer instantanément.
   - Niveau session (`Rapports → Synthèse & Dossiers (%)`) : consommation `by_workspace` (racine + chaque workspace Bridge `v0.3.0`) en `%` et `\$`.
4. **Accès direct et sécurisé aux audits (`Audits`) :** découverte générique lecture seule (sans chemin codé en dur), matrice `README.md` épinglée, lecteur Markdown sécurisé anti-XSS intégré (y compris en vue `global`), badges `PASS`/`PARTIAL`/`FAIL`/`UNTESTED`, et liens croisés bidirectionnels **Audit ↔ Rapports**.
5. **Architecture propre :** modularisation sous `plugin/mcp/ui/`, 100 % stdlib Python 3.10+, zéro `.html` statique sur disque, zéro ressource externe (CSP strict `default-src 'none'`), rétrocompatibilité complète des appels existants (`view="history"` / `"detail"`).

---

## 2. Capacités natives Antigravity vérifiées
- **MCP Apps SEP-1865 (`App v2.34.0+`) :**
  - Les variables CSS hôtes (`--color-background-*`, `--color-text-*`, `--color-border-*`, `--font-sans`) et les changements de thème arrivent via `ui/notifications/host-context-changed`.
  - Les capacités hôtes (`hostCapabilities`) varient selon la surface : `message`, `updateModelContext` et `com.google.antigravity/toggle-aux-pane` peuvent être absents en vue pleine page `global`. L'UI doit conditionner ces boutons sur `hostCaps` et fournir un lecteur Markdown intégré pour ne jamais dépendre de `toggle-aux-pane`.
  - Le résultat initial `CallToolResult` stocké dans le transcript étant borné (`MAX_TRAJECTORY_BYTES = 450_000`), la liste et le contenu des audits comme les détails de sessions doivent être chargés à la demande via des outils `visibility: ["app"]`.

---

## 3. Options & Arbitrage

| Sujet | Option retenue | Alternatives rejetées | Verdict |
|---|---|---|---|
| **Séquencement** | **2 lots séparés** : Lot A `v0.3.0` (moteur + `by_workspace`) puis Lot B `v0.4.0` (UI/UX + `audits_reader`) | Tout fusionner dans un seul lot `v0.3.0` massif | **Retenue** |
| **Consultation des audits** | **Lecteur Markdown intégré** via outils `app`-only + bouton `toggle-aux-pane` si disponible en `aux_pane` | Déléguer uniquement à `toggle-aux-pane` (cassé en vue `global`) | **Retenue** |
| **Découverte des audits** | Générique lecture seule (`$GRAVITY_AUDITS_DIR` > `<workspace>/audits/` > `audits/` des workspaces de `bridge.db` RO) | Chemin codé en dur vers `gravity-studio` | **Retenue** |
| **Packaging front-end** | **Package Python stdlib `plugin/mcp/ui/`** assemblé en mémoire par `widget_html.py` | Monolithe de 2 500+ lignes ; ou build npm/Vite (rompt l'invariant 100 % stdlib) | **Retenue** |

---

## 4. Architecture retenue (`gravity-metrics v0.4.0`)

### 4.1 Découpage modulaire UI (`plugin/mcp/ui/`)
Remplacer le monolithe `plugin/mcp/widget_html.py` par un package Python 100 % stdlib assemblé en mémoire via `render_mcp_widget_html()` :
- `plugin/mcp/ui/__init__.py` — export de l'assembleur HTML/CSS/JS.
- `plugin/mcp/ui/styles.py` — design system CSS (tokens Antigravity, grille responsive `aux_pane` / `global`, *Master-Detail*, barre de navigation rapide, onglets, badges `PASS`/`PARTIAL`/`FAIL`/`UNTESTED`, lecteur Markdown, mode comparaison).
- `plugin/mcp/ui/charts.py` — composants SVG autonomes JS : barres proportionnelles `%` par projet/dossier, barres empilées catégories, courbe d'évolution, barres intra-session `by_workspace` et ventilation tokens.
- `plugin/mcp/ui/markdown_view.py` — parseur/rendu Markdown → HTML sécurisé côté client (échappement HTML strict avant formatage, titres, tableaux, listes, callouts `[!NOTE]`/`[!TIP]`/`[!WARNING]`/`[!CAUTION]`, blocs code, coloration des statuts, détection des UUIDs/labels cliquables vers les rapports ; interdiction stricte des schémas URI dangereux comme `javascript:`).
- `plugin/mcp/ui/app_js.py` — gestion d'état (4 onglets, filtres, tri, comparateur `A vs B`, navigation `Alt+←`/`Alt+→`, pont JSON-RPC SEP-1865 avec `hostCaps` et polling non intrusif).
- `plugin/mcp/widget_html.py` — façade légère conservant `render_mcp_widget_html()` (et import relatif `from .ui import ...` compatible avec `ALLOWED_LOCAL_MODULES` dans `plugin/scripts/validate.py`).

### 4.2 Découverte & lecture sécurisée des audits (`plugin/metrics/audits_reader.py`)
Module 100 % lecture seule et stdlib :
1. **Résolution ordonnée et dédupliquée des racines `audits/` :**
   - `$GRAVITY_AUDITS_DIR` (si défini et existant),
   - `<cwd_ou_workspace_actif>/audits/` (si existant),
   - dossiers `<canonical_path>/audits/` des workspaces enregistrés dans `$GRAVITY_BRIDGE_HOME/bridge.db` / `$GRAVITY_HOME/bridge/bridge.db` / `~/.gemini/gravity/bridge/bridge.db` (ouverts via `sqlite3` `mode=ro`).
2. **Sécurité anti *path traversal* :**
   - Chaque audit est identifié par un `audit_id` déterministe (`<source_slug>:<relative_posix_path>` ou hash court validé) ; aucune acceptation de chemin arbitraire hors des racines résolues (`target.resolve().is_relative_to(root.resolve())`).
   - Lecture bornée aux fichiers `.md` (avec `README.md` marqué `is_index=True` et `_TEMPLATE.md` exclu de la liste active ou marqué `is_template=True`), plafond `262 144` octets (`256 Ko`, indicateur `truncated=True` si dépassé).
3. **Extraction légère de métadonnées & liens croisés :**
   - Titre (`# ...`), date (`YYYY-MM-DD`), verdict détecté (`PASS`/`PARTIAL`/`FAIL`), et ensemble des UUIDs complets (`[0-9a-f]{8}-...`) ou préfixes 8-car. connus dans `history.jsonl` pour construire la table `audit_links_by_session` (liens bidirectionnels Audit ↔ Rapports).

### 4.3 Nouveaux outils & contrats MCP (`plugin/mcp/server.py`)
- **`open_metrics_dashboard` :**
  - Étendre l'enum `view` (optionnel) pour accepter `["overview", "reports", "pending", "audits", "history", "detail"]` (rétrocompatibilité : `"history"` → `"overview"` ou `"reports"`, `"detail"` → `"reports"` avec `target` sélectionné).
  - Conserver une taille payload `<= MAX_TRAJECTORY_BYTES` (`450_000` octets).
- **`metrics_get_state` (`visibility: ["app"]`) :**
  - Enrichir avec `by_project` (agrégat coûts/tokens/sessions/cache `%` et part `%` du coût global, plus fusion des `workspace_share_pct` le cas échéant), `pending_sessions` (`v0.3.0`), `audits_count`, et `audit_links_by_session`.
- **`metrics_list_audits` (`visibility: ["app"]`) :**
  - Retourne `sources` et `audits` (`audit_id`, `title`, `filename`, `source_name`, `updated_at`, `verdict`, `is_index`, `file_uri`, `linked_sessions`).
- **`metrics_read_audit` (`visibility: ["app"]`) :**
  - Paramètre `audit_id` (requis) → retourne `{audit_id, title, filename, source_name, file_uri, verdict, content_md, linked_sessions, truncated}`.

### 4.4 Expérience utilisateur par onglet
1. **`Vue d'ensemble` :** KPIs globaux + bloc **Répartition par Projet / Dossier (%)** (barres + tableau cliquable pour filtrer sur un projet) + graphiques Coût/Temps & Catégories + Top modèles.
2. **`Rapports` :**
   - Desktop/Global (`>= 960 px`) : panneau gauche (recherche, filtres projet/modèle/alertes, tri, cases à cocher `Comparer A vs B`) + panneau droit détail avec sous-onglets `Synthèse & Dossiers (%)`, `Agents & Arbre Bridge`, `Modèles & Outils`, `Diagnostic & Qualité` + badge vers l'audit lié.
   - Étroit/`aux_pane` (`< 960 px`) : liste compacte ; en vue détail, barre fixe `← Précédent | Sélecteur rapide ▾ | Suivant →` + `Alt+←`/`Alt+→`.
3. **`À archiver` :** liste `pending_sessions` + badge statut (`Prêt` / `Job Bridge actif`) + action 1 clic `metrics_archive_session`.
4. **`Audits` :** index/matrice `README.md` épinglé en tête + liste des audits + lecteur Markdown intégré avec puces cliquables ouvrant directement les sessions citées dans `Rapports` + bouton optionnel `Ouvrir .md` (`toggle-aux-pane`) lorsque `aux_pane` est actif.

---

## 5. Impacts & Invariants vérifiés
- **Conformité [`templates/repo-standard.md`](../templates/repo-standard.md) & `../gravity-metrics/AGENTS.md` :**
  - 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF ; zéro `.html` statique sur disque ; zéro CDN ; stockage centralisé `~/.gemini/gravity/metrics/` sans écriture dans les workspaces cibles ni dans `bridge.db`.
  - `"python3"` conservé dans `hooks.json` et `mcp_config.json` ; aucune commande `/metrics` séparée.
  - `plugin/scripts/validate.py` : utiliser des imports relatifs (`from .ui import ...`) dans `plugin/mcp/widget_html.py` ou ajuster `ALLOWED_LOCAL_MODULES` si un sous-module est importé directement, afin de passer `--strict` à 0 erreur et 0 avertissement.
- **Compatibilité `IMPACT.md` :** préparation directe à la convergence UI unifiée `gravity` Core (`v0.2.0`) grâce au découpage `plugin/mcp/ui/`.
- **Documentation à synchroniser dans le même lot :** `README.md`, `plugin/README.md`, `CHANGELOG.md` (`## [0.4.0] - 2026-11-22`).

---

## 6. Découpage en handoffs
1. [`2026-11-22-gravity-metrics-ui-redesign-v0.4.0.md`](../handoffs/2026-11-22-gravity-metrics-ui-redesign-v0.4.0.md) — *Implémentation complète de la refonte UI/UX `v0.4.0` sur la branche `dev` (après livraison du Lot A `v0.3.0`).*
