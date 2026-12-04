# Veille Google Antigravity — Impacts sur l'écosystème Gravity

<!-- AUTO:START:antigravity-meta -->
- **Dernière synchro :** `2026-12-04`
- **Source officielle :** `https://antigravity.google/docs/changelog.md`

| Surface | Dernière version officielle | Versions suivies | Écart local |
|---|---|---|---|
| **Antigravity App** | `v2.38.0` | `v2.38.0`, `v2.37.0`, `v2.36.0`, `v2.35.2`, `v2.35.1` | — |
| **Antigravity CLI** | `v1.5.16` | `v1.5.16`, `v1.5.15`, `v1.5.14`, `v1.5.13`, `v1.5.12` | `1.5.23` local *(en avance)* |
| **IDE Extensions** | `v1.14.0` | `v1.14.0`, `v1.13.0`, `v1.12.0`, `v1.11.0`, `v1.10.0` | — |
| **Antigravity SDK** | `v0.1.24` | `v0.1.24`, `v0.1.23`, `v0.1.22`, `v0.1.21`, `v0.1.18` | — |
| **Antigravity IDE** | `v2.9.0` | `v2.9.0`, `v2.8.0`, `v2.7.0`, `v2.6.0`, `v2.5.5` | — |
<!-- AUTO:END:antigravity-meta -->

---

## 1. Compatibilité CLI `agy` & validation
- **CLI locale `agy` (`1.5.23`) vs veille `v1.5.16` :** exploite `-r`/`--resume`, la découverte `~/.agents/skills` (priorité `~/.gemini`), `agy plugin validate`, la tolérance BOM UTF-8 (`v1.5.9`/`v1.5.11`) et `run_workflow` CLI (`v1.5.9`), tout en conservant `validate.py --strict` comme filet principal.

## 2. Impacts clés pour Gravity

### A. MCP Apps natives & panneaux UI (`App v2.33.0..v2.38.0`, `IDE Ext v1.14.0`, `IDE v2.9.0`)
- Support officiel des **MCP Apps** (`global` + `aux_pane`, outils `visibility: ["app"]` à `0` token LLM, zéro `config.json`), validant `gravity-metrics` et la convergence unifiée dans `gravity` Core.
- **`App v2.38.0` :** correctif des raccourcis *Edit/View* (Copy/Paste/Select All/Reload) qui ne ciblent plus par erreur une MCP App intégrée à la place de la fenêtre principale ; prévisualisations de thèmes plugin en overlay non destructif ; indicateur natif **contexte & quota** dans la boîte de message ; masquage nom/e-mail pour partage d'écran ; **automations continues** (`Same conversation each run` — gérées dans `gravity-metrics` par le fenêtrage `active_captures`/`start_step`).
- **`App v2.35.1`–`v2.37.0` :** ouverture auto des panneaux plugin (`open_gravity_dashboard`), reprise après redémarrage, **OAuth offline access**, alerte quota **`<= 20 %`**, découverte `~/.agents/skills` (priorité `~/.gemini`), **Customizations Installed** (16 plugins + *See more*) et rendu LaTeX dans les réponses `subagent`.
- **`IDE Ext v1.14.0` & `IDE v2.9.0` :** regroupement visuel des subagents consécutifs, option `Ctrl+Enter`/`Cmd+Enter`, correctifs layout en barre latérale étroite (`aux_pane`), ouverture directe de `SKILL.md` au clic sur pilule et commande *Download Logs for Support*.

### B. Modèles Gemini 4, Orchestrator, Contexte & Observabilité (`App v2.34.0..v2.37.0`, `CLI v1.5.8..v1.5.16`, `SDK v0.1.24`)
- **Gemini 4 Neon**, **Orchestrator (Neon)**, **Gemini 4 Carbon** (`ThinkingLevel.EXTRA_HIGH` → `xhigh`) et plugin officiel `gemini-api v2.8.0` ; streaming thinking live, contrôles Orchestrator (`CLI v1.5.14`), seuils d'auto-compaction & Remote Control (`CLI v1.5.15`).
- **`CLI v1.5.16` :** checklist live (`update_steps`, `N/M steps`), minuteurs séparés `Thinking` vs outil (`Thought for`) et rafraîchissement quota sur tours `>1 min`. `LEVEL_PRESETS` (`gravity-workflow`) et `pricing_catalog.json` (`gravity-metrics`) couvrent ces variantes ; `gemini-4-carbon*` reste à suivre.

### C. API Conversations, Workflows, Hooks & Sandbox (`App v2.32.0..v2.38.0`, `CLI v1.5.6..v1.5.16`)
- **`App v2.38.0` (Hooks/Sandbox/Règles) :** correctif des plugins `Agent Plugins 1.1.0` qui perdaient leurs serveurs MCP ou contournaient les confirmations de pre-tool hooks ; support des chemins relatifs (`.env`, `.git/`) dans les règles sandbox ; non-réinjection des règles exclues en sous-dossier ; fichiers joints volumineux insérés comme mention de chemin disque.
- **`App v2.35.0` & `CLI v1.5.16` :** Conversation Management API (`conversations`), recherche `Cmd/Ctrl+F` dans artefacts HTML (utile pour prototypes `gravity-ui`), `run_workflow`, `/btw` RO, notifications `/swarm` attribuées à `"system"` et correctif `agy acp`.
- **Vigilance RO (`Auto mode` `v1.5.16`) :** autorise les écritures hors workspace sans prompt dans un dépôt VCS (réécritures hors VCS, `.git`, `hooks.json` et règles `ask`/`deny` protégés) → les garde-fous RO de l'atelier (`AGENTS.md`, worktrees isolés) restent indispensables pour protéger `../gravity*`.

### D. Fiabilité Plugins, Sidecars & Windows/WSL (`App v2.33.0..v2.38.0`, `CLI v1.5.9..v1.5.16`)
- Signature complète des fichiers d'application Windows et routage WSL via proxy/stack réseau app (`App v2.38.0`) ; correctifs BOM UTF-8 (conserver des JSON sans BOM par défense), uploads diagnostics compressés (`App v2.35.1`) et distinction visuelle `Reconnect`/`Disconnect` sur comptes expirés.
