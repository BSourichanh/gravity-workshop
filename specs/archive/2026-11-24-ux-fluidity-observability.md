# Fluidité UX Architect↔Bridge, PreToolUse & Metrics

- **Date :** 2026-11-24
- **Statut :** `done` *(archivé — livré sur `dev` : `gravity-bridge` `b7d878b`, `gravity-architect` `40fec71`, `gravity-workflow` `e715ce3`, `gravity-metrics` `549ca0c`, installés localement)*
- **Projets impactés :** `gravity-bridge` | `gravity-architect` | `gravity-workflow` | `gravity-metrics`
- **Handoffs :** [`2026-11-24-gravity-bridge-ux-mcp.md`](../../handoffs/archive/2026-11-24-gravity-bridge-ux-mcp.md) · [`2026-11-24-gravity-architect-ux-hygiene.md`](../../handoffs/archive/2026-11-24-gravity-architect-ux-hygiene.md) · [`2026-11-24-gravity-workflow-pretool-redir.md`](../../handoffs/archive/2026-11-24-gravity-workflow-pretool-redir.md) · [`2026-11-24-gravity-metrics-observability.md`](../../handoffs/archive/2026-11-24-gravity-metrics-observability.md)

---

## 1. Problème & Critères de succès
L'audit du parcours réel d'une session atelier bout-en-bout (`23` tours, `143` appels LLM sur les 20 premiers tours) a mis en évidence 4 frictions structurelles :
1. **Mur rigide `Architect ↔ Bridge` & surcoût d'envoi :** `3` refus secs lors des demandes d'envoi de handoffs (commande copier-coller de `243` car.), double confirmation redondante (`oui` × 2), second tour forcé après `link_workspace` faute d'attente bornée côté MCP (`+80s`), et recopie verbatim de `20 Ko` de handoffs dans `send_message` (`~10k` output tokens, `41s`).
2. **Taxe tokens `Orchestrator (Neon)` & hygiène callbacks :** `58.1 %` du coût racine en cache froid/quasi-froid (`14` appels), lecture directe de ~20 fichiers complets dans la session racine, double génération dans `exit_plan_mode`, `exit_plan_mode` déclenché après `--check` déjà `NO_EDITORIAL_CHANGES`, `--ack-editorial` scellé sur du WIP non commité, consultation `read_thread` tronquée au lieu de `manage_thread(get_job)`, et commande `install.py --strict` cassée au lieu d'`ecosystem_install.py --update`.
3. **Faux positif `PreToolUse` (`gravity-workflow`) :** toute commande lecture seule (`grep`, `ls`, `cat`) redirigeant `stderr` via `2>/dev/null` sur `hooks/` est bloquée par `_segment_targets_harness()` car `_has_unquoted_redirection()` inspecte tous les jetons du segment au lieu des seules cibles de redirection.
4. **Angles morts `gravity-metrics` :** `gemini-pro-orchestrator-neon` et `gemini-flash-worker-agy` tombent en `_fallback` (`4×` sous-estimés par rapport à `gemini-4-neon*`), `render_inspect_text()` masque `is_fallback` / `unmatched_models`, `7/10` erreurs (`INVALID` + shell `exit != 0`) sont ignorées, et les `58.1 %` de cache froid restent invisibles.

**Critères de succès :**
1. Demander d'envoyer des handoffs depuis l'atelier déclenche une passerelle guidée en **1 seul `ask_question` récapitulatif** (zéro appel MCP proactif, zéro double confirmation).
2. `send_message` accepte `body_file` (`<= 32 Ko UTF-8`, anti-traversal) et `link_workspace` / `send_message` acceptent `wait_online_seconds` (`0..30`, fail-fast si toujours `offline`).
3. `gravity-architect/SKILL.md` (`<= 6 000 o`) et `gravity-bridge/SKILL.md` (`<= 3 500 o`) intègrent les règles d'hygiène tokens/Plan Mode/callbacks sans dépasser les budgets, via `references/`.
4. `grep ... hooks/ 2>/dev/null` passe en `ALLOW` tandis que toute redirection d'écriture vers `hooks/` ou `.agents/rules/` reste en `DENY`.
5. `gravity-metrics` résout les modèles Neon/Flash Worker, affiche `[fallback]` dans `cli.py inspect`, ventile `ERROR` / `INVALID` / `shell!=0`, et expose `cold_cache_waste`.

---

## 2. Capacités existantes vérifiées
- **`gravity-bridge` :** `plugin/core/security.py` dispose déjà de `validate_wait_seconds()` (`[0, 30]`) et `store.wait_for_job_dispatch()` pour le polling borné SQLite ; la validation `file_refs` anti-traversal et le caviardage `body` sont déjà centralisés dans `security.py`.
- **`gravity` :** `scripts/ecosystem_install.py --update --modules <...> --strict` existe déjà et gère l'ordre topologique + `--force`.
- **Progressive disclosure :** `gravity-bridge/plugin/skills/gravity-bridge/references/examples.md` montre le modèle validé sans alourdir `SKILL.md` (`3 441 / 3 500 o` actuels ; `gravity-architect/SKILL.md` est à `5 970 / 6 000 o`).
- **`gravity-metrics` :** `collector.py` collecte déjà `unmatched_models` et `is_fallback`, et `markdown_report.py` les expose déjà dans les rapports `.md` (seul `render_inspect_text()` les omet).

---

## 3. Options & Arbitrage
| Sujet | Option retenue | Alternatives rejetées |
|---|---|---|
| **Passerelle `Architect ↔ Bridge`** | `ask_question` unique récapitulatif valant activation Bridge + feu vert `approved=true, dispatch=true` (0 appel MCP proactif) + mention « rédigé, non déployé » | Appel `list_workspaces` proactif sans accord ; ou refus strict avec commande manuelle |
| **Contrats MCP `gravity-bridge`** | `body_file` (relatif, anti-traversal, `<= 32 Ko`) + `wait_online_seconds` (`0..30`, défaut `0`) fail-fast au timeout | Repli automatique silencieux en dépôt passif après timeout ; ou aucun nouveau paramètre |
| **Budgets `SKILL.md`** | Conserver `<= 6 000 o` (`architect`) et `<= 3 500 o` (`bridge`) : compacter l'essentiel dans `SKILL.md` et déporter détails/exemples dans `references/` | Relever les plafonds dans `validate.py` ; ou omettre des règles |
| **Tarifs & erreurs `gravity-metrics`** | Mapper `gemini-pro-orchestrator-neon*` (`3.0/0.15/15.0`) et `gemini-flash-worker-agy*` (`0.75/0.075/3.75`) avec note d'alias + `[fallback]` dans `cli.py inspect` + `INVALID`/`shell!=0`/`cold_cache_waste` | Laisser les modèles Neon/Flash en `_fallback` ; ou limiter aux seuls champs existants |

---

## 4. Architecture retenue
1. **Lot `gravity-bridge` (`ux-mcp`) :**
   - `body_file` sur `send_message` (`server.py`, `security.py`) : chemin relatif à `from_workspace`, anti-traversal (`..`, chemin absolu, symlink sortant), UTF-8 strict ; combinable avec `body` (`body.strip() + "\n\n" + file_content`) ; erreur si les deux sont vides ; plafond `<= 32 Ko UTF-8` + caviardage sur le contenu final.
   - `wait_online_seconds` (`0..30`, défaut `0`) sur `link_workspace` et `send_message` (`security.py`, `store.py`, `sidecar_manager.py`, `server.py`) : polling SQLite (`reconcile=True`, pas `~0.5s`) via `wait_for_sidecar_online()` ; `send_message(dispatch=true)` conserve le fail-fast si toujours `offline` au timeout (en proposant `dispatch=false`).
   - Skill & règles : `SKILL.md <= 3 500 o` + `references/examples.md` + `rules/AGENTS.md <= 600 o` (`<= 5` lignes) : passerelle 1 clic sans double confirmation, `body_file` + `wait_online_seconds=15` au 1er lien, `manage_thread(get_job)` sur callback.
2. **Lot `gravity-architect` (`ux-hygiene`) :**
   - Compacter `SKILL.md` (`<= 6 000 o`) et ajouter `skills/gravity-architect/references/workflows-and-hygiene.md` (progressive disclosure, vérifiée par `validate.py --strict` sans `PRIVATE_LEAK_RES`).
   - Règles clés dans `SKILL.md` : statut « rédigé, non déployé » + passerelle Bridge en 1 `ask_question` après `handoff` ; arrêt sans `exit_plan_mode` si `--check` retourne `NO_EDITORIAL_CHANGES` et `0` MAJ auto ; zéro recopie de document complet dans `exit_plan_mode(plan=...)` ; délégation exploration multi-fichiers ; suggestion `/compact` ou nouvelle conversation ; zéro `--ack-editorial` sur WIP non commité ; `manage_thread(get_job)` sur callback ; recommandation `ecosystem_install.py --update --modules <...> --strict` ; proposition `../` par défaut sur `/gravity-architect add` sans arg si `projects.json` utilise `../`.
3. **Lot `gravity-workflow` (`pretool-redir`) :**
   - Dans `_segment_targets_harness()` (`plugin/hooks/policy/git_and_fs.py`), séparer `cmd_writes_or_execs` (`head in HARNESS_WRITE_OR_EXEC_HEADS or _is_python_head(head) or is_sed_inplace`) et `has_redir` (`_has_unquoted_redirection(seg)`).
   - Quand `not cmd_writes_or_execs and has_redir`, n'inspecter que `_extract_redirection_targets(seg)` contre `is_harness_protected()` (sans tokens ni `PATH_TOKEN_RE` du segment).
4. **Lot `gravity-metrics` (`observability`) :**
   - `pricing_catalog.json` (`2026_nov_standard` + `2027_standard`) : alias estimés `gemini-pro-orchestrator-neon*` et `gemini-flash-worker-agy*`.
   - `collector.py` : compteurs `invalid_steps` (`INVALID`), `shell_nonzero_steps` (`Command exited with code <N>` avec `N != 0`), `total_anomalies`, et `efficiency_and_waste["cold_cache_waste"]` (`cache == 0 and in_t > 10_000` ou `in_t > 50_000 and cache / (in_t + cache) < 0.25`).
   - `markdown_report.py` : `render_inspect_text()` affiche ` [fallback]`, `unmatched_models`, `invalid`/`shell!=0` et `coldCache` ; `render_markdown_report()` inclut `cold_cache_waste` et la ventilation des anomalies.

---

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity-bridge.md`](../../tracking/projects/gravity-bridge.md), [`gravity-architect.md`](../../tracking/projects/gravity-architect.md), [`gravity-workflow.md`](../../tracking/projects/gravity-workflow.md) et [`gravity-metrics.md`](../../tracking/projects/gravity-metrics.md).
- Invariants conservés sur les 4 dépôts : `100 %` stdlib Python 3.10+, UTF-8 sans BOM, LF, zéro couplage runtime inter-plugins, zéro fichier workspace (`gravity-metrics`/`gravity-bridge`), zéro `hooks.json` (`gravity-bridge`), budgets stricts respectés, tests isolés `TemporaryDirectory`.

---

## 6. Découpage en handoffs & Séquencement
1. [`2026-11-24-gravity-bridge-ux-mcp.md`](../../handoffs/archive/2026-11-24-gravity-bridge-ux-mcp.md) — **Livré sur `dev` (`b7d878b`).**
2. [`2026-11-24-gravity-architect-ux-hygiene.md`](../../handoffs/archive/2026-11-24-gravity-architect-ux-hygiene.md) — **Livré sur `dev` (`40fec71`).**
3. [`2026-11-24-gravity-workflow-pretool-redir.md`](../../handoffs/archive/2026-11-24-gravity-workflow-pretool-redir.md) — **Livré sur `dev` (`e715ce3`).**
4. [`2026-11-24-gravity-metrics-observability.md`](../../handoffs/archive/2026-11-24-gravity-metrics-observability.md) — **Livré sur `dev` (`549ca0c`).**
