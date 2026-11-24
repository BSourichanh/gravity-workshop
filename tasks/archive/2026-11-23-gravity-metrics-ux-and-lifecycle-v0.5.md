# `gravity-metrics` : refonte UI/UX sobre & capture v0.5

- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev` *(aucun commit sur `main`, aucun `git push` ni tag)*
- **Spec source :** `specs/archive/2026-11-23-gravity-metrics-ux-and-lifecycle-v0.5.md` *(atelier `gravity-studio`)*
- **Date / Statut :** `2026-11-23` — `done` *(livré sur `dev` commit `6c93e9b`)*

---

## Contexte & Objectif
`gravity-metrics` (`v0.4.3`) souffre de défauts critiques d'UX, de précision et de performance : `Audits Agents` indexe `_TEMPLATE.md` (`Audit #XX`) et `README.md` (`Index`, épinglé en tête et prioritaire dans `audit_links_by_session`), 100 % des verdicts restent vides, les sessions `--full` (`window_start=None`) réapparaissent dans `À archiver` et créent des doublons de coût (`+$57`), `list_pending_sessions()` consomme `~1,77 s` par poll avant `since_signature`, `markdown_view.py` boucle à l'infini sur `&gt;`, le comparateur A vs B s'efface au poll suivant, `/gravity-metrics` nu archive accidentellement à l'ouverture, et l'UI mélange 4 onglets redondants sous un thème sombre cyan surchargé.

L'objectif pour **`gravity-metrics v0.5.0`** est de corriger tous les bugs P0, déployer le **cycle hybride + 4 jalons automatiques + archivage auto sur `/gravity-architect archive`** (M1–M2), et livrer une **UI/UX sobre en 3 espaces** servant de design system de référence pour `gravity v0.2.0` (M3–M4).

---

## Décisions figées

### 1. Correctifs P0 moteur, audits & performance
- **`plugin/metrics/audits_reader.py` :**
  - Exclure `_TEMPLATE.md` et tout fichier préfixé `_`.
  - Retirer `README.md` (`is_index: true`) de la liste `audits`, du compteur et de `audit_links_by_session` ; l'exposer via un champ dédié `index_audit` pour le bouton **`Index & Matrice`**.
  - Corriger les 3 bugs verdicts : matcher `Verdict(?:\s+global)?` (avec `**` avant ou après `:`), extraire le jeton canonique (`PASS`, `PARTIAL`, `FAIL`, `UNTESTED`, `WARN`, `BLOQUANT`, `OK`, `KO`) avant `—`/`-`/`|`, et ajouter `"PARTIAL"`/`"WARN"`/`"OK"`/`"KO"` à `_classify_verdict_tone()`.
- **`plugin/metrics/{collector.py,history.py,store.py}` & `plugin/mcp/server.py` :**
  - Déduplication `--full` : considérer comme déjà archivée toute conversation ayant un enregistrement `--full` (`window_start is None`), empêchant à la fois sa réapparition dans `pending` et la création de doublon dans `history.jsonl` (hors `--force`).
  - Corriger `resolve_gravity_window(current_prompt_is_metrics=False)` après une capture antérieure pour que la nouvelle activité post-capture apparaisse dans `À archiver`.
  - Lire le profil Workflow dans `$GRAVITY_HOME/workflow/workspaces/<hash>/profile.json` > `.agents/gravity-workflow/profile.json` > repli `.agents/gravity/profile.json`.
  - Cache incrémental `(mtime_ns, size)` dans `collector.py` (`transcript*.jsonl` et `discover_workflow_children()`) + pré-check de signatures séparées (`hist_sig`, `pending_sig`, `audits_sig`) dans `server.py` : poll inchangé `< 5 ms`.
- **`plugin/hooks/pre_invocation_metrics.py` :** `/gravity-metrics pending` passe `view="pending"` (au lieu de `"history"`), support `--project`.

### 2. Cycle hybride, 4 jalons auto, `SessionStart` & archivage sur `/gravity-architect archive` (M1–M2)
- **`/gravity-metrics` nu en lecture seule :** ouvre le dashboard sans jamais archiver ni muter l'historique.
- **Capture passive + commandes optionnelles 0-token :**
  - `/gravity-metrics start [label]` enregistre `{start_step, label, project, started_at}` dans `$GRAVITY_HOME/metrics/active_captures.json`.
  - `/gravity-metrics stop [label]` (alias `finish`) scelle la fenêtre `[start_step .. courant]` (ou fenêtre par défaut), retire l'entrée active et ouvre la vue détail.
- **4 jalons automatiques (0 token) :** déduits depuis transcript + `bridge.db` RO : `Conception` (`gravity-architect`) → `Production` (Bridge/`run_workflow`) → `Vérification & Push` (retour callback + vérifs/`git push`) → `Clôture / Archivé` (repli 2 jalons `Production → Clôture` en mono-dépôt), avec barre de progression et ventilation coûts/tokens par phase.
- **Archivage automatique immédiat sur `/gravity-architect archive <slug>` :** archiver la session avec label dérivé du slug et `project` résolu, tout en conservant le garde-fou `PendingBridgeJobsError` si un job Bridge reste ouvert.
- **Hook léger `SessionStart` (`plugin/hooks/session_start_metrics.py`) :** déclaré dans `plugin/hooks.json` (`"command": "python3"`), écrit `(conversation_id → cwd, project, started_at)` dans `$GRAVITY_HOME/metrics/session_meta.json`, complété par `bridge.db` RO (`from_workspace`) et matching `canonical_path`.
- **Actions UI :** tiroir inline **`Archiver…`** (Label, Projet pré-rempli éditable, Note, `Fenêtre Gravity` vs `Conversation complète`), **`Ignorer`** / restaurer (`$GRAVITY_HOME/metrics/ignored.json`, outils app-only `metrics_ignore_session`/`metrics_unignore_session`), et édition post-archivage (`metrics_update_session_meta`).

### 3. UI/UX sobre 3 espaces (`plugin/mcp/{server.py,widget_html.py}` & `plugin/mcp/ui/`)
- **Thème & style :** retirer `data-theme="dark"` forcé de `widget_html.py` ; hériter en priorité des variables hôtes (`hostContext.styles.variables`, clair/sombre/Nord) avec repli graphite/zinc neutre, `--gm-warning-bg` lié à `var(--color-background-warning)`, titres en `--gm-fg`, un seul accent discret, `tabular-nums`, suppression de la soupe de pilules/`<code>`.
- **Header 1 ligne contextuel :** 1 seul `<select>` Projet fonctionnel (sur `Synthèse`/`Sessions`), toggle `2026 / 2027` affiché uniquement si une session a `cost_usd != cost_2027_usd` et appliqué partout uniformément.
- **3 espaces :**
  1. `Synthèse` : 4 KPIs utiles (sans « Meilleur coût »), répartition projet si `>= 2` projets, barres HTML/CSS lisibles en `aux_pane`, courbe triée par `started_at`, 5 dernières sessions.
  2. `Sessions` : `Archivées` (*Master-Detail* sans `<select>` dupliqué en desktop, 3 sous-onglets sans doublon barres+tableau `by_workspace`), `À archiver` (`En cours` vs `Terminée`, jalons, tiroir `Archiver…`/`Ignorer` + filtre *Masquées*), `Comparer` (niveau `Sessions`, préservé au polling).
  3. `Audits Agents` : séparé par un diviseur, bouton **`Index & Matrice`** (`README.md`), liste filtrée hors `_TEMPLATE.md`/`README.md`, filtre verdicts, lecture `74ch`, `markdown_view.py` corrigé (boucle `&gt;`, `h1..h6`, callouts `[!NOTE]`/`[!WARNING]`/`[!TIP]`/`[!CAUTION]`, listes imbriquées, distinction liens).
- **Rendu JS incrémental (`app_js.py`) :** ne vider `detailCache` que si `hist_sig` change ; éviter `root.innerHTML` destructif lors d'un poll `pending`/`audits` ; auto-fermeture toasts non-erreur 4 s ; zéro filtre fantôme inter-onglets.

---

## Périmètre
- **Inclus :** `plugin/hooks/{hooks.json,pre_invocation_metrics.py,session_start_metrics.py}`, `plugin/metrics/{audits_reader.py,collector.py,history.py,store.py,markdown_report.py,formatters.py}`, `plugin/mcp/{server.py,widget_html.py}`, `plugin/mcp/ui/{styles.py,app_js.py,charts.py,markdown_view.py}`, `plugin/scripts/{cli.py,validate.py}`, `install.py`, `plugin/skills/gravity-metrics/SKILL.md`, `plugin/rules/AGENTS.md` (< 2 048 o), `plugin/plugin.json` (`0.5.0` préparé sur `dev` ou `## [Unreleased]`), `README.md`, `plugin/README.md`, `CHANGELOG.md`, `tests/`.
- **Exclu :** fichiers `.html` statiques sur disque ; import Python depuis `gravity-workflow`/`gravity-architect`/`gravity-bridge` ; modification de `gravity` Core (`v0.2.0` réutilisera le design system en Phase 4) ; merge `main`, tag ou `git push`.

## Fichiers probables
- `plugin/metrics/audits_reader.py`, `collector.py`, `history.py`, `store.py`
- `plugin/hooks/pre_invocation_metrics.py`, `session_start_metrics.py` *(nouveau)*, `plugin/hooks.json`
- `plugin/mcp/server.py`, `plugin/mcp/widget_html.py`, `plugin/mcp/ui/{styles.py,app_js.py,charts.py,markdown_view.py}`
- `plugin/scripts/validate.py`, `install.py`, `plugin/skills/gravity-metrics/SKILL.md`, `README.md`, `plugin/README.md`, `CHANGELOG.md`
- `tests/{test_hook.py,test_audits_reader.py,test_mcp_server.py,test_workflow_and_pending_v042.py,test_metrics.py,test_install.py}`

---

## Invariants à respecter (`../gravity-metrics/AGENTS.md`)
- Branche **`dev`** obligatoire ; *Conventional Commits* ; Git & versioning gérés par le chef d'orchestre uniquement (sous-agents/workers `swarm` ne committent/poussent/taguent jamais).
- **100 % bibliothèque standard Python 3.10+** dans `plugin/`, `install.py` et `tests/` ; **UTF-8 sans BOM** et **LF** stricts ; KISS, YAGNI, DRY, SOLID, CUPID.
- **Stockage 100 % centralisé** sous `$GRAVITY_METRICS_HOME` > `$GRAVITY_HOME/metrics/` : zéro fichier dans les workspaces cibles et **zéro fichier `.html` statique sur disque**.
- Conserver `"command": "python3"` dans `plugin/hooks.json` et `plugin/mcp_config.json` (adaptation Windows via `install.py` sur la copie installée) ; jamais de commande `/metrics` séparée ; préserver `--gravity-window`.
- Tests 100 % isolés dans `TemporaryDirectory` (zéro accès `~/.gemini/`).

## Critères d'acceptation & Vérifications obligatoires
- [ ] `Audits Agents` exclut `_TEMPLATE.md`/`_*`, place `README.md` derrière le bouton **`Index & Matrice`** (hors liste/compteur/liens session) et affiche tous les verdicts canoniques colorés.
- [ ] Déduplication `--full` sans doublon ni réapparition dans `pending` ; poll `since_signature` inchangé `< 5 ms` ; aucune boucle infinie `&gt;` dans `markdown_view.py`.
- [ ] `/gravity-metrics` nu en lecture seule ; cycle `start`/`stop`, 4 jalons auto, hook `SessionStart` (`session_meta.json`), archivage auto sur `/gravity-architect archive <slug>`, `ignored.json` et tiroir `Archiver…` testés.
- [ ] UI 3 espaces sobre (clair/sombre/Nord), header contextuel, comparateur A vs B préservé au polling.
- [ ] Commandes passées avec `0` erreur après la dernière édition :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

---

## Transmission & Retour attendu (`gravity` + `gravity-architect`)
- **Transmission possible via `/gravity-bridge` :** après **feu vert humain unique** avant tout `dispatch=true`.
- **Retour attendu pour `gravity-studio` :** fournir via `reply_thread` (ou à l'utilisateur) la liste des fichiers modifiés/créés, le hash commit sur `dev`, la sortie exacte des 3 vérifications obligatoires et l'entrée `CHANGELOG.md`.
