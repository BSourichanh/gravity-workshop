# Task — `gravity-metrics` : Fraîcheur R5, bouton « Mettre à jour », UI `Enregistrer` & docs

- **Vague :** `3`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-25-w2-gravity-metrics-cli-and-reports-wording`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-25-metrics-lifecycle-record-and-phases.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Finaliser R5 côté serveur MCP et UI du widget (`gravity-metrics`) :
- Invalider le cache `pending` quand `subagents/*.json` ou `tasks/task-*.log` évoluent.
- Détecter en mémoire si une session déjà enregistrée possède de nouveaux appels LLM / steps post-clôture et exposer un bouton **« Mettre à jour »** disponible sur toute session enregistrée (fiche détail) avec mise à jour sans doublon.
- Basculer toute l'interface et la documentation du plugin sur **Enregistrer** (« Enregistrées » / « À enregistrer », « Enregistrer » / « Mettre à jour ») dans le respect strict des budgets `validate.py --strict`.

## Décisions figées
- Conserver `metrics_archive_session` actif dans `_TOOL_DISPATCH` et ajouter l'alias `metrics_record_session` vers le même handler, avec support `update_sealed` / `update` (boolean).
- Détection de fraîcheur 100 % en mémoire (`_compute_recorded_freshness`) via fast-path `stat()` vs `archived_at`/`ended_at`, puis `_get_transcript_index` RAM ; aucune mutation de `history.jsonl` lors des lectures/polls.
- Budget strict `plugin/rules/AGENTS.md <= 600` octets UTF-8 (LF sans BOM) ; `SKILL.md <= 6 000` octets ; 3 `suggestedPrompts <= 100` chars ; zéro `window.confirm`, `http://`, `https://` dans `mcp/ui/*`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `plugin/mcp/server.py`, `plugin/mcp/ui/app_js.py`, `plugin/mcp/ui/charts.py`, `plugin/plugin.json` + docs (`plugin/rules/AGENTS.md`, `plugin/skills/gravity-metrics/SKILL.md`, `plugin/README.md`, `README.md`, `CHANGELOG.md`) + tests `unittest`.
- **Exclu :** fichiers vagues 1–2, autres dépôts (`gravity`, `gravity-architect`, `gravity-workflow`).

## Ancres exactes
- `plugin/mcp/server.py::_compute_hist_source_sig (~L165-L172)` & `_compute_pending_source_sig (~L175-L196)` — *inclure `subagents/*.json` et `tasks/task-*.log` dans les signatures pour invalider le cache polling dès évolution.*
- `plugin/mcp/server.py::_load_state_snapshot (~L345-L440)` — *ajouter helper `_compute_recorded_freshness` et enrichir en mémoire chaque copie de `records` avec `has_new_activity` et `new_llm_calls_delta`.*
- `plugin/mcp/server.py::_tool_definitions (~L460-L717)` — *ajouter `update_sealed`/`update` sur `metrics_archive_session`, décrire « Enregistrer / mettre à jour », ajouter définition/alias `metrics_record_session` si exposé.*
- `plugin/mcp/server.py::_handle_metrics_get_session (~L897-L922)` — *exposer `freshness: {has_new_activity, new_llm_calls_delta}` pour la fiche détail.*
- `plugin/mcp/server.py::_handle_metrics_archive_session (~L925-L964)` & `_TOOL_DISPATCH (~L1095-L1106)` — *propager `update_sealed = bool(args.get("update_sealed") or args.get("update"))`, wording « enregistrée » / « mise à jour », enregistrer alias `metrics_record_session`.*
- `plugin/mcp/ui/app_js.py::state (~L16-L80)` — *ajouter `updatingTarget` pour l'état d'attente du bouton « Mettre à jour ».*
- `plugin/mcp/ui/app_js.py::updateBadgesInPlace (~L296-L321)`, `submitArchiveDrawer (~L694-L730)`, `unignorePendingSession (~L748-L761)` — *wording « Enregistrées / À enregistrer / Enregistrement refusé » + ajouter `updateRecordedSession()` appelant `metrics_archive_session` avec `update_sealed: true` et rafraîchissant `detailCache`.*
- `plugin/mcp/ui/app_js.py::renderShellHeader (~L957-L1028)`, `renderOverviewTab (~L1058-L1137)`, `renderPendingSubtab (~L1139-L1242)`, `renderCompareSubtab (~L1244-L1347)` — *remplacer « Archivées / À archiver / Archiver » par « Enregistrées / À enregistrer / Enregistrer ».*
- `plugin/mcp/ui/app_js.py::renderReportDetailContent (~L1349-L1611)`, `renderArchivedSubtab (~L1613-L1681)`, `renderSessionsTab (~L1683-L1699)` — *onglets « Enregistrées » / « À enregistrer », pill `enregistrée`, indicateur discret `has_new_activity` (`+N appels` / `MAJ`), bouton « Mettre à jour » sur toute session enregistrée + handler clic (`~L1988-L2040`).*
- `plugin/mcp/ui/charts.py::renderProjectShareBars (~L126-L153)` & `renderWorkspaceSharePanel (~L155-L217)` — *« Aucun projet enregistré. » et « enregistrement 2.0.0 — repli projet ».*
- `plugin/plugin.json (~L1-L20)` — *mettre à jour `suggestedPrompts[1]` (« en attente d'enregistrement », `<= 100` chars).*
- `plugin/rules/AGENTS.md`, `plugin/skills/gravity-metrics/SKILL.md`, `plugin/README.md`, `README.md`, `CHANGELOG.md` — *documenter `record` (alias `archive`), `--update` (alias `--update-sealed`), bouton « Mettre à jour » et section `[Unreleased]` (`AGENTS.md <= 600` o).*
- `tests/test_mcp_server.py`, `tests/test_validate.py`, `tests/test_wave2_analytics_and_validate.py` — *couvrir cache `subagents`/`tasks`, `has_new_activity`, `update_sealed` MCP, absence d'URLs/confirm dans l'UI et budgets stricts.*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3, UTF-8 sans BOM, LF strict.
- `plugin/rules/AGENTS.md <= 600` octets ; zéro `window.confirm` / `http://` / `https://` dans le widget HTML/JS.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `metrics_archive_session(..., update_sealed=True)` et `metrics_record_session` mettent à jour sans doublon et actualisent immédiatement le détail.
- [ ] Le widget affiche `Enregistrées` / `À enregistrer`, le bouton « Mettre à jour » et l'indicateur discret si `has_new_activity` est vrai.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fichiers modifiés, résumé des tests ajoutés/passés, résultat exact des 3 vérifications et taille exacte en octets de `plugin/rules/AGENTS.md`.
