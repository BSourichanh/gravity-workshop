# Task — `gravity` : Backend Live Efficacité Token, Autocompact & Fixes P0

- **Task ID :** `TASK-UX-11-W2A`
- **Spec ID :** `SPEC-UX-11`
- **Spec source :** `specs/2026-12-03-token-efficiency-autocompact-and-dashboard-fixes.md`
- **Acceptance Criteria Covered :** `AC-1`, `AC-2`, `AC-3`
- **Date / Statut :** `2026-12-03` — `done`
- **Vague :** `2`
- **Nom de vague :** `Intégration Backend & Correctifs P0`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-12-03-w1-gravity-token-efficiency-ssot`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Brancher `_shared.token_efficiency` dans le provider Live de `gravity` et corriger les `4` bugs P0 du backend Live : perte de 75 % des `bridge.py send` dans `_extract_bridge_send_targets`, `workspace_kind` classé `code` au lieu d'`atelier`, doublons de `conversation_id` dans `sessions_list`, et statuts séquentiels `done` trompeurs en `session_mode == "continuous"`.

## Décisions figées
- Décision 1 : Réutiliser uniquement `_shared.token_efficiency` (ne pas dupliquer la logique dans `live_provider.py`, garder `live_provider.py < 800 L`).
- Décision 2 : Dé-envelopper les chaînes JSON doublement quotées (`"^\"...\"$"`) dans `_extract_bridge_send_targets` et compléter `shlex` par une regex ciblée lorsque les heredocs (`MSG=$(cat <<'EOF'...)`) font échouer `shlex`.
- Décision 3 : Dédupliquer strictement `sessions_list` par `conversation_id` en priorité à la session active/capturée (les tranches archivées restent dans Historique/Métriques).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `plugin/dashboard/providers/live_provider.py` *(code)*
  - `plugin/dashboard/providers/live_phases.py` *(code)*
  - `tests/test_live_phases.py` *(test, non-code)*
  - `tests/test_live_diaulos_merge.py` *(test, non-code)*
  - `tests/test_mcp_md_reader_and_live_continuous.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5` — 0 édition directe en Phase 4)*
- **Exclu :** `plugin/mcp/ui/*` (réservé à la Vague 3 `TASK-UX-11-W3B`), `shared/gravity_shared/*`, autres dépôts `../gravity-*`.

## Ancres exactes
- `plugin/dashboard/providers/live_provider.py::_new_transcript_acc (~L146-L158)` — *initialiser `eff_acc = new_efficiency_acc()`*
- `plugin/dashboard/providers/live_provider.py::_apply_transcript_obj (~L179-L224)` — *appeler `update_efficiency_acc(acc["eff_acc"], obj)` à chaque step*
- `plugin/dashboard/providers/live_provider.py::_resolve_agent_workspace (~L269-L290)` — *distinguer `selected_session.workspace_kind` calculé depuis `root_ws`/`meta_cwd` de `ag.workspace_kind`*
- `plugin/dashboard/providers/live_provider.py::get_live_session_state (~L546-L757)` — *dédupliquer `sessions_list` par `conversation_id`, exposer `auto_compact_count`, `manual_compact_count`, `compaction_count` et `efficiency` sur `summary` et `selected_session`, et déclencher `compact_recommended` si `last_context_tokens >= 250_000` ou `auto_compact_count >= 1`*
- `plugin/dashboard/providers/live_phases.py::build_continuous_phases (~L344-L390)` — *en `session_mode == "continuous"`, utiliser statut neutre `"active"` / `"idle"` sur les activités cumulées (aucun `"done"` séquentiel inversé)*
- `plugin/dashboard/providers/live_phases.py::_extract_bridge_send_targets (~L449-L475)` — *dé-quotage JSON `"\"...\""` + fallback regex heredoc/send*
- `tests/test_live_phases.py (~L440-L630)` — *tests non-régression heredocs / double-quoting `bridge.py send` et `build_continuous_phases` sans `"done"`*
- `tests/test_live_diaulos_merge.py` — *tests intégration `auto_compact_count`/`efficiency` dans `live_provider` + dédup `sessions_list` + `workspace_kind` atelier*
- `tests/test_mcp_md_reader_and_live_continuous.py (~L240-L320)` — *validation statuts `continuous` neutres*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity`), 100 % stdlib Python 3.10+, `live_provider.py < 800 L`, `live_phases.py < 800 L`, UTF-8 sans BOM, LF.
- Préserver `MAX_PAYLOAD_BYTES` et la rétrocompatibilité des champs Live existants.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `auto_compact_count`, `manual_compact_count`, `compaction_count` et `efficiency` exposés dans `get_live_session_state` (`AC-1`, `AC-2`).
- [ ] `_extract_bridge_send_targets` extrait 100 % des `bridge.py send` quotés JSON ou avec heredoc ; `workspace_kind == "atelier"` sur `*-workshop` ; `sessions_list` dédupliquée ; statuts `continuous` sans `"done"` séquentiel (`AC-3`).
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree (zéro édition directe racine en Phase 4).
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés, comptages de lignes (`live_provider.py`, `live_phases.py`), résumé des tests ajoutés/passés et résultat exact des vérifications.
