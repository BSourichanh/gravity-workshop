# Veille Google Antigravity — Impacts sur l'écosystème Gravity

<!-- AUTO:START:antigravity-meta -->
- **Dernière synchro :** `2026-11-27`
- **Source officielle :** `https://antigravity.google/docs/changelog.md`

| Surface | Dernière version officielle | Versions suivies | Écart local |
|---|---|---|---|
| **Antigravity App** | `v2.35.2` | `v2.35.2`, `v2.35.1`, `v2.35.0`, `v2.34.0`, `v2.33.0` | — |
| **Antigravity CLI** | `v1.5.16` | `v1.5.16`, `v1.5.15`, `v1.5.14`, `v1.5.13`, `v1.5.12` | `1.5.17` local *(en avance)* |
| **IDE Extensions** | `v1.13.0` | `v1.13.0`, `v1.12.0`, `v1.11.0`, `v1.10.0`, `v1.9.0` | — |
| **Antigravity SDK** | `v0.1.24` | `v0.1.24`, `v0.1.23`, `v0.1.22`, `v0.1.21`, `v0.1.18` | — |
| **Antigravity IDE** | `v2.8.0` | `v2.8.0`, `v2.7.0`, `v2.6.0`, `v2.5.5`, `v2.5.2` | — |
<!-- AUTO:END:antigravity-meta -->

---

## 1. Compatibilité CLI `agy` & validation
- **Cible `agy v1.5.16` (aligné localement) :** exploite `-r`/`--resume`, la découverte `~/.agents/skills` (priorité `~/.gemini`), `agy plugin validate`, la tolérance BOM UTF-8 (`v1.5.9`/`v1.5.11`) et `run_workflow` CLI (`v1.5.9`), tout en conservant `validate.py --strict` comme filet principal.

## 2. Impacts clés pour Gravity

### A. MCP Apps natives & panneaux UI (`App v2.33.0..v2.35.1`)
- Support officiel des **MCP Apps** (`global` + `aux_pane`, outils `visibility: ["app"]` à `0` token LLM, zéro `config.json`), validant `gravity-metrics` et la convergence unifiée dans `gravity` Core (en remplacement du sidecar `gravity-workflow/live-widget`).
- **`App v2.35.1` :** ouverture automatique des liens de panneaux plugin dans le panneau latéral depuis les réponses live (`open_gravity_dashboard`, `ui-plugin-navigation`) et reprise auto des conversations actives après redémarrage/MAJ App (réduit les fausses interruptions `gravity-metrics`).

### B. Modèles Gemini 4, Orchestrator, Contexte & Observabilité (`App v2.34.0..v2.35.0`, `CLI v1.5.8..v1.5.16`, `SDK v0.1.24`)
- **Gemini 4 Neon**, **Orchestrator (Neon)**, **Gemini 4 Carbon** (`ThinkingLevel.EXTRA_HIGH` → `xhigh`) et plugin officiel `gemini-api v2.8.0` ; streaming thinking live, contrôles modèle Orchestrator (`CLI v1.5.14`), seuils d'auto-compaction & Remote Control (`CLI v1.5.15`).
- **`CLI v1.5.16` :** checklist d'étapes live (`update_steps`, `N/M steps`), minuteurs séparés `Thinking` vs outil (`Thought for` comptant uniquement le temps de réflexion) et rafraîchissement périodique du quota sur tours `>1 min` (`/usage`, `/quota`, `statusLine`).
- `LEVEL_PRESETS` (`gravity-workflow`) et `pricing_catalog.json` (`gravity-metrics`, incluant `orchestrator-neon*` et `flash-agy*` sur `archive/pre-refonte-dev`, portage M5) couvrent ces variantes ; `gemini-4-carbon*` reste à suivre.

### C. API Conversations, Workflows, `/swarm` & Sandbox (`App v2.32.0..v2.35.0`, `CLI v1.5.6..v1.5.16`)
- **`App v2.35.0` :** Conversation Management API & skill `conversations` (historique illimité), recherche `Cmd/Ctrl+F` dans artefacts HTML, pagination rapide du Swarm board et regroupement des appels `subagent`/`Worked for` ; `run_workflow` Python embarqué, `/btw` lecture seule et blocage sandbox (`~/.config`, `AppData\Roaming`, `~/.git-credentials`).
- **`CLI v1.5.16` :** notifications de réveil `/swarm` attribuées à `"system"` (évite l'annulation prématurée de timers ciblés et la perte de consignes coordinateur à la compaction) et correctif `agy acp` (fin du blocage 60 s sur prompts/permissions subagents).
- **Vigilance RO (`Auto mode` `v1.5.16`) :** autorise les écritures hors workspace sans prompt dans un dépôt VCS (Git/Jujutsu/Mercurial) ou en ajout pur (réécritures hors VCS, `.git`, `hooks.json` et règles `ask`/`deny` restent protégés) → les garde-fous RO de l'atelier (`AGENTS.md`, worktrees isolés) restent indispensables pour protéger `../gravity*`.

### D. Fiabilité Plugins, Sidecars & SSH (`App v2.33.0..v2.35.1`, `CLI v1.5.9..v1.5.16`)
- Correctifs BOM UTF-8 (conserver des JSON sans BOM par défense), ouverture `SKILL.md` depuis les pilules skill et arrêt propre des processus d'arrière-plan avant MAJ Windows (`App v2.34.0`).
- **`App v2.35.1` & `CLI v1.5.16` :** uploads diagnostics compressés/bornés (`App v2.35.1`), `pluginControls.pluginsDisabled` préservant les plugins intégrés, Keychain macOS réutilisé sur SSH et découverte `~/.agents/skills` avec priorité `~/.gemini`.
