# Refonte UI/UX sobre et cycle capture Metrics v0.5

- **Date :** 2026-11-23
- **Statut :** `done` *(livré sur `dev` : `gravity-metrics@6c93e9b`)*
- **Projets impactés :** `gravity-metrics`
- **Compatibilité Antigravity :** App `v2.34.0+` / CLI `agy v1.5.14`
- **Handoffs :** [`2026-11-23-gravity-metrics-ux-and-lifecycle-v0.5.md`](../../handoffs/archive/2026-11-23-gravity-metrics-ux-and-lifecycle-v0.5.md) (`done`)

---

## 1. Problème & Critères de succès

### Problème constaté sur `gravity-metrics v0.4.3`
L'audit direct du code et des données réelles met en évidence des défauts majeurs d'UX, de précision et de performance :
1. **Onglet `Audits Agents` pollué et sans verdicts :** `_TEMPLATE.md` (`Audit #XX`) est indexé par `rglob("*")` ; `README.md` (`Index`) est épinglé en carte verte, compté dans le badge et placé en position `0` dans `audit_links_by_session` (cliquer `Audit` depuis une session ouvre toujours `README.md`) ; 100 % des verdicts restent vides (`Verdict global :` non matché, troncature brute à 40 car., `"PARTIAL"` absent de `_classify_verdict_tone()`).
2. **Doublons et double-comptage de coût (`+$57`) dans `À archiver` :** les sessions archivées en `--full` (`window_start=None`) réapparaissent dans `pending`, et cliquer `Archiver` dans l'UI passe `full=False` (`w_start=0`), échoue dans `find_archived_session(cid, w_start)` et crée un doublon sans projet (`project=""`).
3. **Coût CPU continu (`~1,77 s` par poll / ~42 % d'un cœur) :** `list_pending_sessions()` re-parse jusqu'à 5 fois les transcripts (~35 Mo) *avant* de tester `since_signature`.
4. **Bugs UI/UX critiques :** boucle infinie sur `&gt;` dans `markdown_view.py` ; `hydrateFromStatePayload()` efface `state.detailCache` et reconstruit `root.innerHTML` toutes les 4 s (fait disparaître le comparateur A vs B, perd scroll et focus) ; `/gravity-metrics pending` ouvre `history` au lieu de `pending` ; double sélecteur `Projet` bloqué sur `activeProject` ; filtres fantômes `modelFilter`/`alertsOnly` invisibles sur `Rapports` ; toggle `2026 / 2027` inutile sur Gemini 4 et incohérent sur cache/ventilation ; ordre chronologique basé sur l'insertion au lieu de `started_at` ; `data-theme="dark"` forcé cassant le thème clair.
5. **Cycle Début / Fin de capture ambigu :** `/gravity-metrics` nu couple consultation UI et archivage immuable ; aucun marqueur explicite `start`/`stop`, aucun suivi des phases `Architect → Bridge → Push → Archive`, et `project` souvent vide (`(sans projet)`).

### Critères de succès mesurables
1. **Zéro bug P0 :** `0` doublon `--full`, `0` faux positif `_TEMPLATE.md`/`README.md` dans la liste/compteur/liens session d'`Audits Agents`, verdicts canoniques extraits et colorés, zéro boucle infinie Markdown, `< 5 ms` sur un poll `since_signature` inchangé.
2. **Cycle hybride clair + 4 jalons automatiques (M1–M2) :** `/gravity-metrics` nu ouvre l'UI en **lecture seule** ; `/gravity-metrics start [label]` / `stop [label]` fonctionnent à `0` token LLM ; jalons automatiques tracés (`Conception → Production → Vérification & Push → Clôture`) ; **archivage automatique immédiat sur `/gravity-architect archive <slug>`** (protégé si job Bridge actif) ; hook léger `SessionStart` enregistrant `(conversation_id → cwd/project)`.
3. **UI sobre 3 espaces (M3–M4) :** `Synthèse` | `Sessions` (`Archivées` / `À archiver` / `Comparer`) | `Audits Agents` (avec bouton dédié **`Index & Matrice`**), thème adaptatif clair/sombre/Nord natif, rendu JS incrémental sans perte d'état.
4. **Design system réutilisable :** sert de référence directe pour `gravity v0.2.0` (`2026-11-23-gravity-dashboard-mcp-app.md`).

---

## 2. Capacités existantes vérifiées (`gravity-metrics v0.4.3`)

- **MCP App native stdio (`plugin/mcp/server.py`) :** déjà dotée des `entrypoints` (`aux_pane` + `global`), de l'URI `ui://gravity-metrics/dashboard.html`, d'outils `visibility: ["app"]` (`0` token LLM) et du transport `since_signature`.
- **Moteur (`plugin/metrics/`) :** `history.py`, `collector.py`, `bridge_links.py` (lecture `bridge.db` RO + `from_workspace`), `audits_reader.py` (scoping strict `audits/agents/`), `pricing.py`, `store.py`.
- **Invariants de capture (`collector.py` L320) :** lit encore `.agents/gravity/profile.json` au lieu de `.agents/gravity-workflow/profile.json` et ne lit pas encore `$GRAVITY_HOME/workflow/workspaces/<hash>/profile.json`.

---

## 3. Options & Arbitrage (décisions M1–M4)

| Axe | Décision retenue | Alternatives écartées |
|---|---|---|
| **M1. Cycle Début / Fin** | **Modèle C hybride + 4 jalons auto :** `/gravity-metrics` nu 100 % lecture seule ; capture passive par défaut + `/gravity-metrics start [label]` et `stop [label]` optionnels (`0` token) + tiroir UI `Archiver…` & `Ignorer` réversible + hook léger `SessionStart`. | Coupler ouverture UI et archivage ; exiger `start`/`stop` manuels sans capture passive ; 0 suivi d'étapes. |
| **M2. Fin de cycle Architect** | **Archivage automatique immédiat sur `/gravity-architect archive <slug>`** (label dérivé du slug, garde-fou `PendingBridgeJobsError` maintenu, métadonnées éditables ensuite dans l'UI). | Passage manuel en statut « Prête à archiver » uniquement. |
| **M3. `README.md` Audits** | **Hors liste, hors compteur et hors `audit_links_by_session`**, accessible via un bouton dédié **`Index & Matrice`** dans la barre haute d'`Audits Agents` (`_TEMPLATE.md` et `_*` strictement exclus). | Laisser `README.md` épinglé dans la liste ; le masquer totalement. |
| **M4. Séquencement UI** | **Livrer `gravity-metrics v0.5.0` complète maintenant** (P0 + cycle + nouvelle UI sobre 3 espaces) et réutiliser son design system dans `gravity v0.2.0`. | Hotfix moteur `v0.4.4` seul en attendant `gravity v0.2.0`. |

---

## 4. Architecture retenue

### 4.1 Correctifs P0 moteur, déduplication & performance
1. **`plugin/metrics/audits_reader.py` :**
   - Exclure `_TEMPLATE.md` et tout fichier dont le nom commence par `_` (hors `.gitkeep` déjà filtré).
   - Retirer `README.md` (`is_index: true`) de la liste `audits`, du compteur et de `audit_links_by_session` ; l'exposer dans un champ séparé `index_audit` pour le bouton **`Index & Matrice`**.
   - Corriger l'extraction des verdicts : matcher `Verdict(?:\s+global)?` (tolérant `**` avant ou après `:`), extraire le **jeton canonique** (`PASS`, `PARTIAL`, `FAIL`, `UNTESTED`, `WARN`, `BLOQUANT`, `OK`, `KO`) avant `—`/`-`/`|`, et ajouter `"PARTIAL"` (et `"WARN"`/`"OK"`/`"KO"`) dans `_classify_verdict_tone()`.
2. **`plugin/metrics/collector.py`, `history.py`, `store.py`, `mcp/server.py` :**
   - Déduplication `--full` : si une session existe déjà archivée avec `window_start is None` (ou inversement si la nouvelle capture est `--full`), considérer la conversation comme couverte (pas de doublon dans `pending`, ni dans `history.jsonl` hors `--force`).
   - Résolution `project` fiable : priorité (1) `--project` explicite / formulaire UI, (2) `$GRAVITY_HOME/metrics/session_meta.json` (`SessionStart` hook), (3) `bridge.db` RO (`from_workspace` + matching `canonical_path` sur chemins d'outils du transcript).
   - Corriger `resolve_gravity_window(current_prompt_is_metrics=False)` après une capture antérieure pour que toute nouvelle activité post-capture apparaisse dans `À archiver`.
   - Mettre à jour la lecture de profil Workflow : `$GRAVITY_HOME/workflow/workspaces/<hash>/profile.json` > `.agents/gravity-workflow/profile.json` > repli historique `.agents/gravity/profile.json`.
   - **Performance `< 5 ms` sur poll inchangé :** cache incrémental `(mtime_ns, size)` dans `collector.py` sur `transcript*.jsonl` et `discover_workflow_children()`, plus **signatures séparées** (`hist_sig`, `pending_sig`, `audits_sig`) dans `server.py` pour court-circuiter avant tout parsing lourd lorsque les fichiers sources n'ont pas bougé.
3. **`plugin/hooks/pre_invocation_metrics.py` :** `/gravity-metrics pending` passe `view="pending"` (au lieu de `"history"`) ; support de `--project`.

### 4.2 Cycle hybride, 4 jalons automatiques & nouveaux contrats `$GRAVITY_HOME/metrics/`

Tous les états vivent exclusivement sous `$GRAVITY_HOME/metrics/` (zéro fichier écrit dans les workspaces cibles, schéma JSON v1 lisible par `gravity v0.2.0`) :
- **`session_meta.json`** *(écrit par le nouveau hook léger `plugin/hooks/session_start_metrics.py`, déclaré dans `plugin/hooks.json` avec `"command": "python3"`)* : map `{conversation_id: {cwd, project, started_at, updated_at}}` bornée/nettoyée.
- **`active_captures.json`** : créé/mis à jour par `/gravity-metrics start [label]` (`0` token LLM via `PreInvocation`) : `{conversation_id: {start_step, label, project, started_at}}`. `/gravity-metrics stop [label]` (alias `finish`) scelle la fenêtre `[start_step .. courant]` (ou défaut) et retire l'entrée active.
- **`ignored.json`** : `{conversation_id: {ignored_at, reason}}` géré via outils app-only `metrics_ignore_session` / `metrics_unignore_session` (réversible via filtre *Masquées*).
- **4 jalons automatiques (0 token LLM) :** déduits depuis les appels `gravity-architect`, `gravity-bridge` (`bridge.db` RO + callback), `run_workflow` et `git push` dans le transcript :
  1. `Conception` (`gravity-architect` jusqu'au dispatch Bridge),
  2. `Production` (enfants Bridge + `run_workflow`),
  3. `Vérification & Push` (retour callback + vérifs/`git push`),
  4. `Clôture / Archivé` (repli 2 jalons `Production → Clôture` en mono-dépôt sans Bridge).
  Chaque session expose sa phase courante + une ventilation tokens/coût par phase.
- **Archivage automatique sur `/gravity-architect archive <slug>` :** détecté par `pre_invocation_metrics.py` ou `Stop` / collecteur (zéro import inter-plugins) : déclenche `archive_conversation()` avec label dérivé du slug et `project` résolu, tout en respectant `PendingBridgeJobsError` si un job Bridge est encore ouvert.
- **Édition post-archivage :** outil app-only `metrics_update_session_meta(target, label?, project?, note?)` permettant de corriger label/projet/note d'une session archivée sans perdre son immuabilité financière.

### 4.3 Design System sobre & Architecture UI en 3 espaces (`plugin/mcp/ui/`)

```text
[ Synthèse ]   [ Sessions (N) · • P ]   |   [ Audits Agents (M) ]
                  └─ Archivées | À archiver | Comparer
```

1. **Esthétique & thème :**
   - Retirer `data-theme="dark"` codé en dur de `widget_html.py` ; hériter en priorité de `hostContext.styles.variables` (sombre, clair, Nord) avec repli graphite/zinc neutre (`#111317`/`#181b20`/`#22262e` et `#fafafa`/`#ffffff`/`#f3f4f6`), `--gm-warning-bg` lié à `var(--color-background-warning)`.
   - Titres en texte primaire (`--gm-fg`, `font-weight: 600`), **un seul accent discret** (onglet actif, CTA primaire, focus), couleurs sémantiques strictement réservées aux verdicts et alertes, chiffres en `tabular-nums`, max 1–2 indicateurs par ligne (fin des boîtes `<code>` répétées).
2. **Header 1 ligne contextuel :**
   - **1 seul `<select>` Projet** visible uniquement sur `Synthèse` et `Sessions` (suppression du bouton redondant bloqué sur `activeProject`).
   - **Toggle `2026 / 2027`** affiché uniquement si une session de la portée présente un écart `cost_usd != cost_2027_usd`, et appliqué uniformément à tous les KPIs, économies de cache, ventilations et badges d'audits.
3. **Les 3 espaces :**
   - **`Synthèse` :** 4 KPIs utiles (Coût cumulé + moyenne, Cache moyen + `$` économisés, Sessions & Agents + appels LLM, Santé / alertes), répartition par projet affichée uniquement si `>= 2` projets, barres HTML/CSS lisibles à toutes largeurs (adaptées à `aux_pane`), courbe triée par `started_at`, 5 dernières sessions + lien discret vers `À archiver` s'il y a du réel en attente.
   - **`Sessions` :**
     - `Archivées` : *Master-Detail* (`>= 920 px` : sidebar 280 px avec recherche + filtres modèle/alertes/tri locaux sans `<select>` dupliqué ; `< 920 px` : barre `← | Sélecteur | →`). Détail en 3 sous-onglets (`Synthèse` sans doublon barres+tableau `by_workspace`, `Agents & Bridge` avec barre de jalons, `Diagnostic`). Édition rapide `label`/`project`/`note`.
     - `À archiver` : séparation `En cours` (badge phase active) vs `Terminée`, titre propre (premier vrai prompt hors slash), projet pré-rempli, tiroir inline **`Archiver…`** (Label, Projet, Note, `Fenêtre Gravity` vs `Conversation complète`) et **`Ignorer`** (+ vue *Masquées*).
     - `Comparer` : onglet dédié de premier niveau dans `Sessions`, portée cohérente, préservé lors des polls.
   - **`Audits Agents` :** séparé visuellement par un diviseur, bouton **`Index & Matrice`** ouvrant `README.md`, liste filtrée (hors `_TEMPLATE.md` / `README.md`), filtre verdicts fonctionnel, colonne `max-width: 74ch`, `markdown_view.py` corrigé (`&gt;` sans boucle infinie, `h1..h6`, callouts `[!NOTE]`/`[!WARNING]`/`[!TIP]`/`[!CAUTION]`, listes imbriquées, liens vs références statiques).
4. **Rendu JS incrémental (`app_js.py`) :** ne plus vider `state.detailCache` ni écraser `root.innerHTML` quand seul `pending_sig` ou `audits_sig` change ; préserver scroll, focus et formulaires ; auto-fermeture des toasts non-erreur après 4 s.

---

## 5. Impacts & Invariants vérifiés

Contrôle effectué contre [`tracking/projects/gravity-metrics.md`](../../tracking/projects/gravity-metrics.md) :
- **Plugin (`plugin/`) :** manifeste `plugin.json` strictement à 9 champs sans BOM ; `plugin/hooks.json` conserve `"command": "python3"` ; `plugin/scripts/validate.py` et `install.py` vérifient aussi `session_start_metrics.py` et adaptent `"python3"` sur copie installée Windows.
- **Zéro pollution workspace :** tout stockage (`active_captures.json`, `ignored.json`, `session_meta.json`, `history.jsonl`, `reports/`) reste sous `$GRAVITY_METRICS_HOME` > `$GRAVITY_HOME/metrics/` ; `audits_reader.py` reste strictement limité à `audits/agents/`.
- **Tests (`tests/`) à actualiser :** `test_hook.py`, `test_audits_reader.py`, `test_mcp_server.py`, `test_workflow_and_pending_v042.py`, plus nouveaux tests `TemporaryDirectory` couvrant cycle `start`/`stop`/`archive`, jalons auto, déduplication `--full`, `SessionStart`, `ignored.json`, perfs cache, `validate.py --strict` et non-boucle `&gt;`.

---

## 6. Découpage en handoffs
1. [`2026-11-23-gravity-metrics-ux-and-lifecycle-v0.5.md`](../../handoffs/archive/2026-11-23-gravity-metrics-ux-and-lifecycle-v0.5.md) (`done`) — Lot unique structuré (moteur P0 + cycle hybride jalons + UI sobre 3 espaces + tests & docs).
