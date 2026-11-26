# Task — `gravity-metrics` : Retrait Bridge dans `mcp/`, UI, `store.py` & docs

- **Vague :** `2`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-24-w1-metrics-fixes-and-retire-live-bridge`
- **Profil workflow :** `quick`
- **Spec source :** `specs/2026-11-24-native-production-optimization-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Contexte & Objectif
Achever le retrait de toute dépendance live à `gravity-bridge` dans le serveur MCP, l'interface UI `app_js.py`, `store.py`, `__init__.py`, `bridge_links.py`, les tests et la documentation de `gravity-metrics`, tout en préservant l'affichage RO des rapports archivés historiques (`#01–#04`).

## Décisions figées
- Décision 7 : Supprimer définitivement `PendingBridgeJobsError`, les paramètres `bridge_db_path` et la modale UI `confirmForceArchiveCid`, tout en conservant le rendu RO du badge historique `bridge:N` sur les sessions archivées `#01–#04`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `plugin/mcp/server.py`, `plugin/mcp/ui/app_js.py`, `plugin/metrics/__init__.py`, `plugin/metrics/store.py`, `plugin/metrics/bridge_links.py`, tests MCP/rétrocompatibilité `#01–#04` et docs/`CHANGELOG.md`.
- **Exclu :** aucun `git commit`, `git push`, `tag`.

## Ancres exactes
- `plugin/mcp/server.py::_load_state_snapshot (~L352-L449)` — retirer `PendingBridgeJobsError`, `resolve_bridge_db_path` et `bridge_db` de `_compute_pending_source_sig (~L177-L200)`, `_state_cache_key (~L219-L226)` et `_handle_metrics_archive_session (~L935-L977)` ; garder la lecture RO des sessions archivées historiques (`#01–#04`).
- `plugin/mcp/ui/app_js.py::render (~L1045-L1220)` — retirer la modale `confirmForceArchiveCid` et l'alerte live `has_pending_bridge_jobs`, tout en conservant le badge RO historique `bridge:N` sur les rapports archivés `#01–#04`.
- `plugin/metrics/__init__.py::__all__ (~L1-L181)` — retirer `PendingBridgeJobsError` et les exports live `bridge_links` inutilisés.
- `plugin/metrics/store.py::PendingBridgeJobsError (~L34-L48)` — supprimer définitivement `PendingBridgeJobsError` et les paramètres `bridge_db_path` inutilisés.
- `plugin/metrics/bridge_links.py::discover_bridge_links (~L421-L508)` — retirer toute requête SQLite live `bridge.db` (`ACTIVE_BRIDGE_JOB_STATUSES`, `_query_bridge_db_for_threads`) ou supprimer le module s'il n'est plus importé.
- `tests/test_mcp_server.py` — adapter les tests serveur MCP sans `PendingBridgeJobsError` ni `bridge_db`.
- `tests/test_bridge_v030.py` — reconvertir en test de rétrocompatibilité lecture seule des anciens rapports archivés (`#01–#04`).
- `README.md` — mettre à jour la doc sans mention Bridge active.
- `plugin/README.md` — mettre à jour la doc plugin sans mention Bridge active.
- `plugin/skills/gravity-metrics/SKILL.md` — aligner les consignes archivage sans `PendingBridgeJobsError` (`<= 6 000` octets).
- `CHANGELOG.md` — ajouter les changements sous `[Unreleased]`.

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF `\n`, zéro `.html`/fichier workspace, `SKILL.md <= 6 000 o`.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `mcp/server.py`, `app_js.py` et `store.py` ne contiennent plus de logique live `bridge.db` / `PendingBridgeJobsError`.
- [ ] Les anciens rapports archivés (`#01–#04`) restent lisibles en lecture seule dans l'UI et les tests.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`), sortie exacte des 3 commandes et entrée `CHANGELOG.md` proposée.
