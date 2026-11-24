# Veille Google Antigravity — Impacts sur l'écosystème Gravity

<!-- AUTO:START:antigravity-meta -->
- **Dernière synchro :** `2026-11-24`
- **Source officielle :** `https://antigravity.google/docs/changelog.md`

| Surface | Dernière version officielle | Versions suivies | Écart local |
|---|---|---|---|
| **Antigravity App** | `v2.35.0` | `v2.35.0`, `v2.34.0`, `v2.33.0`, `v2.32.2`, `v2.32.1` | — |
| **Antigravity CLI** | `v1.5.15` | `v1.5.15`, `v1.5.14`, `v1.5.13`, `v1.5.12`, `v1.5.11` | **`1.5.14` local** *(écart)* |
| **IDE Extensions** | `v1.13.0` | `v1.13.0`, `v1.12.0`, `v1.11.0`, `v1.10.0`, `v1.9.0` | — |
| **Antigravity SDK** | `v0.1.24` | `v0.1.24`, `v0.1.23`, `v0.1.22`, `v0.1.21`, `v0.1.18` | — |
| **Antigravity IDE** | `v2.8.0` | `v2.8.0`, `v2.7.0`, `v2.6.0`, `v2.5.5`, `v2.5.2` | — |
<!-- AUTO:END:antigravity-meta -->

---

## 1. Compatibilité CLI `agy` & validation
- **Cible `agy v1.5+` :** exploite `agy plugin validate`, la tolérance BOM UTF-8 (`v1.5.9`/`v1.5.11`) et `run_workflow` CLI (`v1.5.9`), tout en conservant nos scripts autonomes `validate.py --strict` comme filet principal.

## 2. Impacts clés pour Gravity

### A. MCP Apps natives (`App v2.34.0`, `v2.33.0`)
- Support officiel des **MCP Apps** (`global` + `aux_pane`, outils `visibility: ["app"]` à `0` token LLM, zéro `config.json`). Valide l'architecture `gravity-metrics` `v0.4.3` (`transition-mcp`) et la convergence unifiée dans `gravity` Core (`v0.2.0`, 2 lots OCP) en remplacement du sidecar `gravity-workflow/live-widget` (`4789`).

### B. Modèles Gemini 4, Orchestrator & Contexte (`App v2.34.0..v2.35.0`, `CLI v1.5.8..v1.5.15`, `SDK v0.1.24`)
- **Gemini 4 Neon**, **Orchestrator (Neon)**, **Gemini 4 Carbon** (`ThinkingLevel.EXTRA_HIGH` → `xhigh`) et plugin officiel `gemini-api v2.8.0` ; streaming thinking live, contrôles modèle Orchestrator (`CLI v1.5.14`), seuils d'auto-compaction & Remote Control (`CLI v1.5.15`, `1.5.14` local en retrait).
- `LEVEL_PRESETS` (`gravity-workflow`) et `pricing_catalog.json` (`gravity-metrics`, incluant `orchestrator-neon*` et `flash-agy*` sur `dev`) couvrent ces variantes ; `gemini-4-carbon*` reste à suivre.

### C. API Conversations, Workflows, `/swarm` & Sandbox (`App v2.32.0..v2.35.0`, `CLI v1.5.6..v1.5.14`)
- **App `v2.35.0` :** Conversation Management API & skill `conversations` (historique illimité), recherche `Cmd/Ctrl+F` dans artefacts HTML, pagination rapide du Swarm board et regroupement des appels `subagent`/`Worked for`.
- `run_workflow` avec Python embarqué CLI, `/btw` lecture seule et blocage sandbox sur `~/.config`, `AppData\Roaming` et `~/.git-credentials`.

### D. Fiabilité Plugins, Sidecars & SSH (`App v2.33.0..v2.34.0`, `CLI v1.5.9..v1.5.11`)
- Correctifs BOM UTF-8, ouverture directe de `SKILL.md` depuis les pilules skill et arrêt propre des processus d'arrière-plan avant mise à jour Windows (`App v2.34.0`, pertinent pour `gravity-bridge`). Conserver des JSON sans BOM par défense.
