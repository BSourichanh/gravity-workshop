# Onboarding workspace vide & libellés d'accès Dashboard

- **Date :** 2026-11-24
- **Statut :** `done`
- **Projets impactés :** `gravity-architect` | `gravity` | `gravity-metrics` | `gravity-workflow`
- **Handoffs :** [`2026-11-24-gravity-architect-empty-workspace-ux.md`](../../handoffs/archive/2026-11-24-gravity-architect-empty-workspace-ux.md) · [`2026-11-24-gravity-dashboard-ui-labels.md`](../../handoffs/archive/2026-11-24-gravity-dashboard-ui-labels.md) · [`2026-11-24-gravity-metrics-dashboard-ui-labels.md`](../../handoffs/archive/2026-11-24-gravity-metrics-dashboard-ui-labels.md) · [`2026-11-24-gravity-workflow-dashboard-ui-labels.md`](../../handoffs/archive/2026-11-24-gravity-workflow-dashboard-ui-labels.md)

---

## 1. Problème & Critères de succès

1. **Parcours `/gravity-architect` sur workspace vide non intuitif :**
   - `/gravity-architect` sans sous-commande exécute directement `sync_tracking.py --print-delta`, ce qui échoue (`exit 1`) si `./projects.json` est absent — ou bascule silencieusement vers `<architect_home>/projects.json` s'il existe.
   - `/gravity-architect init` sur un dossier vierge (`candidates: []`) impose deux `ask_question` successifs sans proposer d'emblée l'option *greenfield* (« atelier vide `0` projet »), expose trop tôt `public_mode`/`--watch-url`, enchaîne une double passe `--ack-editorial` superflue sur `0` projet, nomme toujours l'atelier `"Mon Atelier Projets"` au lieu de dériver le nom du dossier, et génère un `ECOSYSTEM.md` conseillant d'éditer `projects.json` à la main.
   - **Critère de succès 1 :** sur workspace vide (`./projects.json` absent), `/gravity-architect`, `/gravity-architect init` ou toute commande d'atelier bascule de manière guidée en **1 seul `ask_question`**, initialise en **1 commande** (`--run-sync --offline` à `0` projet), dérive un nom lisible depuis le dossier courant, et affiche les commandes actionnables (`/gravity-architect add` · `spec`).
2. **Libellés UI Dashboard erronés dans les docs et CLI (`12` occurrences) :**
   - `gravity` (`8`), `gravity-metrics` (`3`) et `gravity-workflow` (`1`) référencent encore le menu inexistant **`Plugins -> Gravity`** / **`Plugins > Gravity Metrics`** / **`Plugins → Gravity`**, alors que les panneaux MCP App d'Antigravity s'ouvrent depuis la **barre latérale gauche** ou le **menu `+` du panneau latéral droit**.
   - **Critère de succès 2 :** `0` occurrence restante de `Plugins\s*[-→>]` dans les 5 dépôts ; docs, CLI et rapports alignés sur les emplacements réels.

---

## 2. Capacités existantes vérifiées

- `gravity-architect/plugin/scripts/init_workspace.py` dispose déjà de `--discover --json`, `--run-sync --offline`, du garde-fou dépôt produit, de `humanize_id()` dans `core/io_utils.py`, et de la préservation idempotente de `workspace_name` dans `<architect_home>/ateliers.json`.
- `gravity-architect/plugin/skills/gravity-architect/references/workflows-and-hygiene.md` (progressive disclosure, `0` taxe tokens au chargement initial) permet d'héberger le guide détaillé sans gonfler `SKILL.md` (`5 911 / 6 000 o`).
- Les serveurs MCP `open_gravity_dashboard` et `open_metrics_dashboard` fonctionnent déjà : le blocage utilisateur venait uniquement de l'intitulé documentaire.

---

## 3. Options & Arbitrage

| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — KISS (routage compact `SKILL.md` + §5 `references/` + helper `_derive_default_workspace_name` + correction des `12` libellés UI)** | Conserve `SKILL.md <= 6 000 o` et `rules/AGENTS.md` intact (`505/513 o`), 0 nouveau fichier Python, 100 % rétrocompatible tests existants | Compacter ~150 o dans `SKILL.md` pour loger les renvois | **Retenue** |
| B — Relever le plafond `6 000 o` de `SKILL.md` et tout écrire dedans | Pas de compactage `SKILL.md` | Alourdit le contexte chargé à chaque `/gravity-architect`, affaiblit le budget D4 | Rejetée |
| C — Modifier uniquement les docs sans toucher `init_workspace.py` ni `templates/ECOSYSTEM.md` | Moins de diffs Python | Conserve le nom générique `"Mon Atelier Projets"` et la piste obsolète `projects.json` | Rejetée |

---

## 4. Architecture retenue

### 4.1 `gravity-architect` — Onboarding workspace vide
1. **Dérivation du nom par défaut (`plugin/scripts/init_workspace.py`) :**
   - Ajouter `_derive_default_workspace_name(ws_root: Path) -> str` : si `ws_root.name.strip()` est vide ou générique (`{".", "/", "tmp", "temp", "workspace", "projects", "repos", "github"}`, insensible à la casse), retourner `DEFAULT_WORKSPACE_NAME` (`"Mon Atelier Projets"`) ; sinon `_humanize_id(ws_root.name)` (repli `DEFAULT_WORKSPACE_NAME` si chaîne vide).
   - Dans `init_workspace(...)`, utiliser `_derive_default_workspace_name(ws_root)` uniquement quand `name` n'est pas fourni explicitement (`not explicit_name`), en conservant la préservation idempotente (`registry_name = "" if ("projects.json" in skipped and not explicit_name) else resolved_name`).
2. **Routage & progressive disclosure (`SKILL.md <= 6 000 o` + `references/workflows-and-hygiene.md`) :**
   - **Détection workspace vierge (`SKILL.md` §4 / §1) :** si `./projects.json` est absent (et aucun sous-dossier atelier unique dans `.`), ne pas exécuter `sync_tracking.py` en aveugle ; basculer sur le flux `init` guidé (§5 de `references/workflows-and-hygiene.md`).
   - **Flux en 1 `ask_question` (`workflows-and-hygiene.md` §5) :** lorsque `--discover --json` dans `.` retourne `candidates: []`, demander en **1 seule question** : *(a) initialiser ici en atelier vide (`0` projet)*, *(b) scanner `../` pour suivre des dépôts frères*, ou *(c) indiquer des chemins directs*.
   - **Synchro simple à `0` projet :** exécuter `init_workspace.py --workspace . --run-sync --offline` en 1 commande (sans passe `--ack-editorial` superflue). Garder `public_mode` et `--watch-url` en options avancées.
   - **Autres commandes (`status`, `spec`, `handoff`, `add`) sans `projects.json` :** proposer d'initialiser l'atelier d'abord avant d'enchaîner.
3. **Prochain pas actionnable (`plugin/templates/ECOSYSTEM.md`) :**
   - Sous `### Pistes actives`, remplacer l'invitation manuelle à éditer `projects.json` par : `/gravity-architect add <chemin>` (suivre un dépôt) ou `/gravity-architect spec <slug>` (démarrer une conception).

### 4.2 `gravity`, `gravity-metrics` & `gravity-workflow` — Libellés d'accès Dashboard
- Remplacer les `12` occurrences de `Plugins -> / → / > Gravity[ Metrics]` par les vrais emplacements Antigravity :
  - **FR :** **barre latérale gauche (`Gravity` / `Gravity Metrics`)** ou **menu `+` du panneau latéral droit**.
  - **EN (`install.py`, `gravity-metrics/README.md`) :** **left sidebar (`Gravity` / `Gravity Metrics`)** or **`+` menu in the right side pane**.

---

## 5. Impacts & Invariants vérifiés

- Contrôle effectué contre [`tracking/projects/gravity-architect.md`](../../tracking/projects/gravity-architect.md), [`tracking/projects/gravity.md`](../../tracking/projects/gravity.md), [`tracking/projects/gravity-metrics.md`](../../tracking/projects/gravity-metrics.md) et [`tracking/projects/gravity-workflow.md`](../../tracking/projects/gravity-workflow.md).
- Budgets préservés : `gravity-architect/plugin/skills/gravity-architect/SKILL.md <= 6 000 o`, `rules/AGENTS.md <= 513 o` (intact), `init_workspace.py <= 450 L` ; `gravity/SKILL.md <= 6 000 o`, `docs/*.md <= 15 360 o` ; `plugin.json` inchangé sur les 4 dépôts.
- Portabilité préservée : 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, zéro `PRIVATE_LEAK_RES`.

---

## 6. Découpage en handoffs

1. [`2026-11-24-gravity-architect-empty-workspace-ux.md`](../../handoffs/archive/2026-11-24-gravity-architect-empty-workspace-ux.md) — *Nom dérivé, routage workspace vide, §5 `workflows-and-hygiene.md`, template `ECOSYSTEM.md`, tests & docs.*
2. [`2026-11-24-gravity-dashboard-ui-labels.md`](../../handoffs/archive/2026-11-24-gravity-dashboard-ui-labels.md) — *Correction des 8 libellés d'accès Dashboard (`install.py`, `SKILL.md`, `README`, `docs/`).*
3. [`2026-11-24-gravity-metrics-dashboard-ui-labels.md`](../../handoffs/archive/2026-11-24-gravity-metrics-dashboard-ui-labels.md) — *Correction des 3 libellés d'accès Dashboard (`install.py`, `markdown_report.py`, `README.md`).*
4. [`2026-11-24-gravity-workflow-dashboard-ui-labels.md`](../../handoffs/archive/2026-11-24-gravity-workflow-dashboard-ui-labels.md) — *Correction du libellé d'accès Dashboard dans `docs/observability.md`.*
