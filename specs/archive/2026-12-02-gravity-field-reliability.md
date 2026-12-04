# Fiabilité terrain Gravity — Dashboard .md, cycle Metrics, CLI & anti-skip specs

- **Spec ID :** `SPEC-UX-10`
- **Date :** 2026-12-02
- **Statut :** `done`
- **Critères d'acceptation :** `AC-1`, `AC-2`, `AC-3`, `AC-4`, `AC-5`, `AC-6`
- **Projets impactés :** `gravity` | `gravity-metrics` | `gravity-architect` | `gravity-workflow`
- **Tasks :** [`TASK-UX-26`](../tasks/2026-12-02-w1-metrics-reopen-and-cli-json.md) · [`TASK-UX-27`](../tasks/2026-12-02-w1-architect-cli-sync-and-hook.md) · [`TASK-UX-28`](../tasks/2026-12-02-w1-workflow-reviewer-adversarial-p1.md) · [`TASK-UX-29`](../tasks/2026-12-02-w2-architect-worktrees-spi.md) · [`TASK-UX-30`](../tasks/2026-12-02-w2-metrics-continuous-activity-mode.md) · [`TASK-UX-31`](../tasks/2026-12-02-w2-gravity-mcp-md-and-live-backend.md) · [`TASK-UX-32`](../tasks/2026-12-02-w3-gravity-ui-reliability-and-continuous.md)

---

## 1. Problème & Critères de succès

L'observation complète de la session réelle [70d058e2-517a-4026-b117-b53fc6dca44e](conversation://70d058e2-517a-4026-b117-b53fc6dca44e) (`8 h 08`, `3 000` steps, `5` compactions automatiques à `~530k` tokens, `211 M` tokens en cache read, `18` sous-agents) a mis en évidence `6` frictions terrain récurrentes sur l'écosystème Gravity :

1. **Bouton « Ouvrir fiche » / `.md` bloqué en vue globale (`L1800–L1817`) :** dans le Dashboard unifié, `openMarkdownFile()` appelle `com.google.antigravity/toggle-aux-pane`, qui retourne systématiquement `isError: true` en vue globale (sidebar sans side pane) avec le toast opaque *« Ouverture fichier refusée par l'hôte »*.
2. **Archivage prématuré & cycle de vie rigide de `gravity-metrics` (`L1741–L1799`) :** `sync_tracking.py` exécute `_maybe_close_gravity_metrics()` (`cli.py archive`) silencieusement à chaque `--ack-editorial` dès que le WIP des dépôts suivis est propre — même en plein milieu d'une session active. L'utilisateur voulant resynchroniser sans les phases forcées s'est heurté à *« session déjà archivée »* (`L1783`), imposant un contournement `remove` + `start --step 0`.
3. **Incohérences CLI entre scripts et règles (`6` échecs en session) :**
   - `gravity-architect/plugin/scripts/validate.py` refuse `--workspace` (`L44`, `L863`, `L1854`).
   - `waves.py` réside dans `core/waves.py` mais `SKILL.md` annonce `.../scripts/` puis cite `core/waves.py` (`L252`, `L856`).
   - `gravity-metrics/plugin/scripts/cli.py` n'accepte `--json` qu'après la sous-commande alors que `rules/AGENTS.md` documente `cli.py --json <cmd>` (`L1742`).
   - `init_workspace.py --add "Moonscape"` enregistre `path: "Moonscape"` inexistant dans le CWD au lieu de détecter le dépôt frère `../Moonscape` (`L24–L35`).
4. **Dérive *skip-specs* après compaction / `/goal` (`L2579`, `L2735`) & modèle de phases rigide en session continue :** même après un appel explicite `/gravity-architect "..."`, l'agent a enchaîné en worktree sans rédiger ni `SPEC-*` ni `TASK-*` ; à l'inverse, sur une conversation continue multi-heures (`/goal` + Diaulos), le verrou monotone des 4 phases séquentielles (`live_phases.py` / `milestone_analyzer.py`) ne reflète pas le travail réel en continu.
5. **Contexte `> 250k` & worktrees invisibles (`L401`, `5` compactions à `~530k`) :** aucune alerte proactive dans le Dashboard Live quand le contexte racine dépasse `250k` tokens, et aucune visibilité des worktrees Git actifs dans l'onglet `Projets`.
6. **Biais « happy-path » dans les tests (`L1984–L2030`) :** l'agent `reviewer` vérifie l'écart aux specs, mais ne contrôle pas explicitement si les tests injectent l'état final au lieu de traverser la chaîne réelle ni si la validation précède les effets de bord.

### Critères d'acceptation mesurables
- **`AC-1` (Dashboard `.md` fallback en vue globale — `gravity`) :**
  - Dans `../gravity/plugin/mcp/ui/app_js.py::openMarkdownFile(uri)`, tenter `com.google.antigravity/toggle-aux-pane` en premier ; si `res?.isError` ou exception, appeler le nouvel outil MCP `app-only` `gravity_read_markdown_file` (`visibility: ["app"]` dans `tools_schema.py` + `server.py`).
  - `gravity_read_markdown_file` valide strictement le chemin via `_shared/path_safety.py` contre une **whitelist bornée** : fichiers enregistrés des ateliers (`projects.json`, `ECOSYSTEM.md`, `specs/`, `tasks/`, `tracking/`, `audits/`) et rapports `$GRAVITY_HOME/metrics/reports/`, refusant tout traversal, lien symbolique hors périmètre ou fichier `> 128 ko` (*fail-closed*).
  - Le contenu Markdown s'affiche proprement dans `state.slideOver` (0 `innerHTML`, construction DOM sûre) avec un bouton **« Copier le chemin »**. Budget HTML du Dashboard maintenu `<= 145 ko`.
- **`AC-2` (Cycle de vie `gravity-metrics` — `gravity-metrics`, `gravity-architect`, `gravity`) :**
  - `../gravity-architect/plugin/scripts/sync_tracking.py` : suppression de la clôture implicite `_maybe_close_gravity_metrics()` sur `--ack-editorial` ; la clôture automatique devient strictement opt-in via un flag explicite `--close-metrics`.
  - `../gravity-metrics/plugin/{metrics/store.py,metrics/lifecycle.py,scripts/cli.py,scripts/dashboard_provider.py}` : ajout de `cli.py reopen <target> [--json]` qui convertit une entrée `archived` en capture active dans `active_captures.json` (en préservant `from_step`, `label`, `project`, `full_conversation`, sans perte de données), exposé via l'action SPI `reopen` et le bouton UI **« Reprendre en direct »** dans le Dashboard (`gravity/plugin/mcp/ui/`).
  - **Mode dual `session_mode: "cycle" | "continuous"` (`gravity-metrics`, `gravity`) :**
    - `"cycle"` *(défaut pour les lots `/gravity-architect`)* : conserve le stepper séquentiel à 4 phases (`Conception -> Planification -> Production -> Validation`).
    - `"continuous"` *(détecté automatiquement sur `/goal`, échanges pairs Diaulos actifs, ou forcé via `--continuous` / `--no-phases` / `--full`)* : désactive le verrou monotone (`PHASE_INDEX[phase] < PHASE_INDEX[cur]`) dans `../gravity/plugin/dashboard/providers/live_phases.py` et le découpage mono-intervalle `first_*_step` dans `../gravity-metrics/plugin/metrics/milestone_analyzer.py`, au profit d'une **ventilation continue par activité step-by-step** (`Conception / Exploration`, `Planification`, `Production / Code`, `Validation / Tests & Audits` en % durée active, tokens et appels LLM selon les outils/fichiers/sous-agents réellement exécutés, sans ordre imposé).
    - Dans le Dashboard (`live_views_js.py`, `metrics_views_js.py`), affiche le stepper 4 phases en mode `"cycle"`, et bascule vers un badge **`Session continue`** + barres de répartition d'activité en mode `"continuous"`.
- **`AC-3` (Uniformisation CLI & `add` dossier frère — `gravity-architect`, `gravity-metrics`) :**
  - `../gravity-architect/plugin/scripts/validate.py` accepte `--workspace <DIR>` (défaut `.`).
  - `../gravity-architect/plugin/SKILL.md` documente le chemin complet `<PLUGIN_DIR>/core/waves.py` ET un shim minimal `plugin/scripts/waves.py` délègue directement à `core/waves.py` (0 duplication de logique).
  - `../gravity-metrics/plugin/scripts/cli.py` accepte `--json` aussi bien **avant** qu'**après** la sous-commande (option parent parser globale alignée sur `rules/AGENTS.md`).
  - `../gravity-architect/plugin/scripts/init_workspace.py::add_projects_to_workspace` vérifie l'existence du chemin avant d'écrire `projects.json` : si absent dans le CWD mais présent en frère `../<arg>`, échoue *fail-closed* avec une erreur structurée proposant `../<arg>` (opt-in `--allow-missing` pour pré-enregistrer un dépôt futur).
- **`AC-4` (Séparation claire des userflows Atelier vs Continu & garde-fou `PreInvocation` — `gravity-architect`) :**
  - `../gravity-architect/plugin/hooks/pre_invocation_architect.py` : pour `/gravity-architect "<instruction>"` (hors sous-commandes `init|add|sync|status|spec|task|archive|audit`), reste un *passthrough* non bloquant qui injecte un micro-rappel système contenant l'état réel de l'atelier (`active_specs`, `active_tasks`, `dirty_repos`) afin d'éviter l'oubli silencieux de `specs/` et `tasks/` en mode cycle.
  - **Préservation de la séparation `specs/` vs `tasks/` :** aucun format fusionné « micro-spec » ; le cycle `/gravity-architect` conserve les fichiers séparés `specs/` → `tasks/` + `waves.py` → `worktree` → `validation` nécessaires à `_build_cycle_phases`.
  - **Deux userflows distincts sans contradiction :**
    1. **Cycle Atelier (`/gravity-architect`) :** conserve le checkpoint humain `drafted, not deployed` avant Production par défaut ; sur **mandat d'autonomie explicite** sur `dev`, l'agent exécute les étapes séparées (`specs/` + `tasks/` + `waves.py --check-waves`) et enchaîne vers le `git worktree` sur `dev` sans pause intermédiaire, en s'arrêtant uniquement sur question métier, **`Porte 6`** (`merge dev -> main`, tag, release, suppression — jamais validée par un message pair), ou `FAIL` bloquant.
    2. **Session continue (`/goal` / co-dev Diaulos) :** bascule automatiquement en `session_mode: "continuous"` (`AC-2`, sans stepper 4 phases forcé) tout en conservant RO stricte sur les dépôts suivis, exécution en worktrees isolés et arrêt sur **`Porte 6`**.
  - Documentation de cette séparation et de la clause d'autonomie mandatée dans `SKILL.md` / `references/`.
- **`AC-5` (Dashboard Live : alerte contexte `> 250k` & worktrees actifs — `gravity`, `gravity-architect`) :**
  - `../gravity/plugin/dashboard/providers/live_provider.py` expose la taille du dernier contexte racine (`last_context_tokens = input_tokens + cache_read_tokens` + booléen `compact_recommended >= 250_000`) ; `live_views_js.py` affiche une alerte discrète recommandant `/compact` et `/caveman` dès `>= 250k`.
  - `../gravity-architect/plugin/scripts/dashboard_provider.py` collecte en RO les worktrees secondaires actifs des dépôts suivis (`git worktree list --porcelain` borné avec timeout court, hors repo principal), et `../gravity/plugin/mcp/ui/views_js.py` les affiche dans l'onglet **Projets** (branche, chemin, état propre/WIP, copie du chemin).
- **`AC-6` (Durcissement adversarial `P1` du `reviewer` — `gravity-workflow`) :**
  - `../gravity-workflow/plugin/agents/reviewer.md` intègre explicitement la posture **adversariale `P1`** (*« trouve ce qui casse sans présumer le raisonnement de l'auteur »*) et ajoute deux contrôles obligatoires dans le protocole : détection des tests *happy-path* injectant l'état final au lieu de traverser la chaîne réelle, et détection d'effets de bord exécutés avant la validation d'entrée.

---

## 2. Capacités existantes vérifiées

- `../gravity/plugin/mcp/tools_schema.py` & `server.py` supportent déjà les outils `visibility: ["app"]` à `0` token LLM et le composant `state.slideOver` dans `app_js.py`.
- `../gravity/shared/gravity_shared/path_safety.py` fournit déjà les primitives de confinement de chemins (`SPI-4`), réutilisables sans duplication.
- `../gravity-metrics/plugin/metrics/{store,lifecycle}.py` gèrent déjà le basculement entre `active_captures.json` et `history.jsonl`.
- `../gravity-architect/plugin/hooks/pre_invocation_architect.py` intercepte déjà `/gravity-architect` via `hook_runtime.py` (`SPI-1` / `SPI-4`), aujourd'hui limité au cas nu (`/gravity-architect` sans arguments).

---

## 3. Options & Arbitrage

| Sujet | Option A (retenue) | Option B (rejetée) | Verdict |
|---|---|---|---|
| **Lecture `.md` en vue globale** | Fallback auto : tenter `toggle-aux-pane`, puis `gravity_read_markdown_file` (`app-only` whitelisté) dans `slideOver` + copier chemin | Remplacer partout par `slideOver` ou simple toast sans contenu | **Option A retenue** |
| **Clôture & phases `gravity-metrics`** | Supprimer l'auto-archive sur `--ack-editorial` (`--close-metrics` opt-in), ajouter `reopen` + mode dual `cycle` / `continuous` (ventilation d'activité step-by-step sans verrou monotone) | Délai d'inactivité ou multi-cycles heuristiques fragiles | **Option A retenue** |
| **Userflow & anti-skip specs** | Rappel d'état `PreInvocation` + séparation stricte `specs/` vs `tasks/` conservée en Cycle Atelier, et bascule auto vers `continuous` en `/goal`/Diaulos | Fused micro-spec (casserait `_build_cycle_phases`) ou blocage dur sans mode continu | **Option A retenue** |
| **Périmètre P2 inclus** | Alerte `> 250k` (`/compact` + `/caveman`) + worktrees dans `Projets` + `reviewer` adversarial `P1` | Reporter en backlog | **Option A retenue** |

---

## 4. Architecture retenue

1. **Frontière de sécurité `.md` (`AC-1`) :** `gravity_read_markdown_file` accepte `uri` (`file://...`) ou chemin résolu, le normalise via `path_safety`, vérifie l'extension `.md` et l'appartenance stricte à un répertoire autorisé (atelier déclaré ou `$GRAVITY_HOME/metrics/reports/`), borne la lecture à `128 ko` UTF-8 avec troncature signalée, et retourne `content`, `title`, `path` au client MCP App sans jamais exposer le résultat au modèle (`visibility: ["app"]`).
2. **Cycle & Mode dual `gravity-metrics` (`AC-2`) :** `reopen_capture()` dans `metrics/lifecycle.py` / `store.py` vérifie l'absence de capture active concurrente sur le même `conversation_id`, retire ou marque rouverte l'entrée d'archive atomiquement via `_shared/atomic_io.py` + `file_lock.py`, et recrée l'entrée dans `active_captures.json`. `session_mode` (`"cycle"` ou `"continuous"`) est persisté avec défaut rétrocompatible `"cycle"` (ou auto-résolu à `"continuous"` en présence de `/goal` ou d'échanges Diaulos actifs sans cycle `/gravity-architect` complet). En mode `"continuous"`, `live_phases.py` et `milestone_analyzer.py` ventilent chaque step par activité (`conception`, `planification`, `production`, `validation`) sans verrou monotone ni frontière unique `first_*_step`.
3. **Contrats CLI & Hook (`AC-3`, `AC-4`) :** `cli.py` utilise un `parent_parser` avec `--json` partagé entre racine et sous-commandes (`--json` accepté avant ou après). `pre_invocation_architect.py` inspecte `specs/` et `tasks/` en `O(1)` (`< 50 ms`, 0 écriture) uniquement quand `/gravity-architect` reçoit des arguments ne commençant pas par une sous-commande connue ; la séparation `specs/` vs `tasks/` reste intacte pour préserver `_build_cycle_phases`, tandis que le mode autonome sur `dev` lève uniquement la pause `drafted, not deployed` sans jamais lever `Porte 6`.
4. **Plan de tests :**
   - Tests unitaires Python `unittest` sur `gravity` (whitelist/rejet traversal `gravity_read_markdown_file`, ventilation continue sans verrou monotone dans `live_phases.py`, `last_context_tokens >= 250_000`, taille HTML `<= 145 ko`), `gravity-metrics` (`reopen`, `--json` avant/après, mode `continuous` + `milestone_analyzer`), `gravity-architect` (`validate.py --workspace`, `scripts/waves.py` shim, `--add` frère `../`, `sync_tracking` sans `--close-metrics`, `pre_invocation_architect` sur instruction libre, listing RO worktrees), `gravity-workflow` (présence règles adversariales `P1` et validation plugin).
   - Vérification finale écosystème : `sync_shared.py --check`, `validate.py --strict`, `agy plugin validate`, `audit_ecosystem.py --verify-parallel --strict`.

---

## 5. Impacts & Invariants vérifiés

- Contrôle effectué contre [`gravity.md`](../tracking/projects/gravity.md), [`gravity-metrics.md`](../tracking/projects/gravity-metrics.md), [`gravity-architect.md`](../tracking/projects/gravity-architect.md) et [`gravity-workflow.md`](../tracking/projects/gravity-workflow.md) :
  - **Socle `DEC-ARCH-01` :** 100 % stdlib Python 3.10+, écritures atomiques via `_shared/`, 0 dépendance externe, 0 fichier créé dans un workspace cible par `gravity` / `gravity-metrics`.
  - **Dashboard (`gravity`) :** 0 `innerHTML`, taille HTML compilée strictement `<= 145 ko`, budget trajectoire `<= 1 MiB`.
  - **RO stricte :** les dépôts `../gravity*` ne sont modifiés qu'en `git worktree` isolés sur `dev` lors de la phase Production.

---

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-UX-26` | `1` | `gravity-metrics` | [`2026-12-02-w1-metrics-reopen-and-cli-json.md`](../tasks/2026-12-02-w1-metrics-reopen-and-cli-json.md) | `reopen`, mode dual `session_mode: cycle \| continuous`, `--json` global `cli.py` |
| `TASK-UX-27` | `1` | `gravity-architect` | [`2026-12-02-w1-architect-cli-sync-and-hook.md`](../tasks/2026-12-02-w1-architect-cli-sync-and-hook.md) | `--close-metrics` opt-in, `validate.py --workspace`, shim `scripts/waves.py`, `--add` frère, garde-fou `PreInvocation` + doc userflows |
| `TASK-UX-28` | `1` | `gravity-workflow` | [`2026-12-02-w1-workflow-reviewer-adversarial-p1.md`](../tasks/2026-12-02-w1-workflow-reviewer-adversarial-p1.md) | Durcissement `reviewer.md` (posture adversariale `P1` + anti-happy-path + validation avant effets de bord) |
| `TASK-UX-29` | `2` | `gravity-architect` | [`2026-12-02-w2-architect-worktrees-spi.md`](../tasks/2026-12-02-w2-architect-worktrees-spi.md) | Collecte RO et SPI des worktrees secondaires actifs |
| `TASK-UX-30` | `2` | `gravity-metrics` | [`2026-12-02-w2-metrics-continuous-activity-mode.md`](../tasks/2026-12-02-w2-metrics-continuous-activity-mode.md) | Ventilation continue par activité step-by-step sans verrou monotone (`milestone_analyzer.py`) |
| `TASK-UX-31` | `2` | `gravity` | [`2026-12-02-w2-gravity-mcp-md-and-live-backend.md`](../tasks/2026-12-02-w2-gravity-mcp-md-and-live-backend.md) | `gravity_read_markdown_file` whitelisté, mode continu `live_phases.py`, `compact_recommended >= 250k` |
| `TASK-UX-32` | `3` | `gravity` | [`2026-12-02-w3-gravity-ui-reliability-and-continuous.md`](../tasks/2026-12-02-w3-gravity-ui-reliability-and-continuous.md) | UI `.md` slide-over, `Reprendre en direct`, vue `Session continue`, alerte `>= 250k`, section worktrees dans `Projets` |
