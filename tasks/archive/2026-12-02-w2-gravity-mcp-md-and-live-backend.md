# Task — `gravity` : Outil MCP `.md` RO, mode continu backend & contexte `>= 250k`

- **Task ID :** `TASK-UX-31`
- **Spec ID :** `SPEC-UX-10`
- **Spec source :** `specs/2026-12-02-gravity-field-reliability.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-5`
- **Date / Statut :** `2026-12-02` — `done`
- **Vague :** `2`
- **Nom de vague :** `Backends Dual Mode, .md RO & Worktrees`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-02-w1-gravity-diaulos-shared-reader`, `2026-12-02-w1-metrics-reopen-and-cli-json`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Fournir les API backend dans `gravity` Core pour : (1) lire de façon sécurisée et bornée les fichiers `.md` d'atelier/rapports depuis la vue globale MCP App (`gravity_read_markdown_file`), (2) supporter le mode dual `session_mode: "cycle" | "continuous"` dans `live_phases.py` / `live_provider.py`, et (3) exposer `last_context_tokens` et `compact_recommended (>= 250_000)`.

## Décisions figées
- `gravity_read_markdown_file` a `visibility: ["app"]` (`0` token LLM), valide l'extension `.md`, résout et confine strictement via `_shared/path_safety.py` contre une whitelist explicite (ateliers enregistrés `projects.json`/`ECOSYSTEM.md`/`specs/`/`tasks/`/`tracking/`/`audits/` et `$GRAVITY_HOME/metrics/reports/`), rejette traversal/symlinks hors périmètre (*fail-closed*) et borne la lecture à `<= 128 ko` UTF-8.
- Dans `live_phases.py`, ajouter la ventilation continue par activité (`session_mode="continuous"`) en désactivant le verrou monotone `PHASE_INDEX[phase] < PHASE_INDEX[cur]`.
- Dans `live_provider.py`, exposer `last_context_tokens` (dernier appel LLM racine : `input_tokens + cache_read_tokens`), `compact_recommended: bool (last_context_tokens >= 250_000)`, et `session_mode` (`"cycle" | "continuous"`). Garder `live_provider.py < 800 L`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/mcp/tools_schema.py` *(code)*
  - `plugin/mcp/server.py` *(code)*
  - `plugin/dashboard/providers/live_phases.py` *(code)*
  - `plugin/dashboard/providers/live_provider.py` *(code)*
  - `tests/test_mcp_md_reader_and_live_continuous.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/mcp/ui/*` *(couvert par `TASK-UX-32` en Vague 3)*, `shared/gravity_shared/*`.

## Ancres exactes
- `plugin/mcp/tools_schema.py::build_tool_definitions (~L8-L298)` — *déclarer l'outil app-only `gravity_read_markdown_file` (`visibility: ["app"]`)*
- `plugin/mcp/server.py::_handle_read_audit (~L449)` & dispatch table — *ajouter `_handle_read_markdown_file` whitelisté + borné `<= 128 ko`*
- `plugin/dashboard/providers/live_phases.py::_record_phase_signal (~L142-L155)` & `update_root_phase_acc (~L197)` — *mode continu sans verrou monotone*
- `plugin/dashboard/providers/live_provider.py::context_tokens (~L147, ~L206-L209, ~L293-L305)` — *exposer `last_context_tokens`, `compact_recommended`, `session_mode`*
- `tests/test_mcp_md_reader_and_live_continuous.py` — *tests whitelist/traversal `.md`, cap `128 ko`, ventilation continue sans verrou monotone, seuil `250_000`*
- `CHANGELOG.md` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF, tous fichiers `< 800 L`, `sync_shared --check` vert.
- Ne pas exécuter `git commit`/`git push` depuis le worktree.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `gravity_read_markdown_file` lit les `.md` autorisés (`<= 128 ko`) et rejette strictement tout traversal/symlink/chemin hors whitelist.
- [ ] `live_phases.py` & `live_provider.py` ventilent correctement les activités en mode `"continuous"` sans casser le mode `"cycle"`, et exposent `last_context_tokens` + `compact_recommended`.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, nombre de lignes de `live_provider.py` (`< 800`), résumé des tests ajoutés/passés, résultat exact des validations et confirmation de l'entrée `CHANGELOG.md`.
