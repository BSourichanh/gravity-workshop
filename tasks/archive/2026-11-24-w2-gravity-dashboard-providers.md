# Task — `gravity` : Retrait Bridge dans `dashboard/providers/` (`4` onglets natifs)

- **Vague :** `2`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-24-w1-gravity-core-retire-bridge-scripts`
- **Profil workflow :** `quick`
- **Spec source :** `specs/2026-11-24-native-production-optimization-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Contexte & Objectif
Retirer le provider et les lectures `bridge.db` live de `plugin/dashboard/` pour passer le cockpit unifié à `4` onglets dédiés (`overview`, `workflow`, `metrics`, `architect` + modules OCP), tout en préservant l'affichage RO des compteurs archivés historiques (`#01–#04`) dans `history.jsonl` et en laissant `bridge_provider.py` sur disque jusqu'à la Vague 3 (`mcp/server.py`).

## Décisions figées
- Décision 7 : Zéro ouverture de `bridge.db` en lecture live côté `architect_provider.py` et `metrics_provider.py`, mais préservation RO de `bridge_children_count` / `bridge_sessions` issus des anciens enregistrements `history.jsonl`.
- Cohérence inter-vagues : conserver `bridge_provider.py` présent jusqu'en W3 afin que `tests/test_mcp_server.py` reste 100 % vert en fin de W2.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `plugin/dashboard/providers/__init__.py`, `plugin/dashboard/__init__.py`, `plugin/dashboard/api.py`, `plugin/dashboard/providers/architect_provider.py`, `plugin/dashboard/providers/metrics_provider.py` et leurs tests.
- **Exclu :** `plugin/mcp/server.py`, `plugin/mcp/ui/*.py`, suppression de `bridge_provider.py` et docs (Vague 3), aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `plugin/dashboard/providers/__init__.py::build_dashboard_tabs (~L68-L144)` — retirer `"bridge"` de `DEDICATED_PROVIDERS (~L12)`, `resolve_provider_kind (~L61-L65)` et `build_dashboard_tabs` (`4` onglets dédiés + modules OCP).
- `plugin/dashboard/__init__.py::__all__ (~L1-L27)` — retirer l'export `get_bridge_state` (`L9`, `L21`) tout en gardant `bridge_provider.py` jusqu'en W3.
- `plugin/dashboard/api.py::build_initial_summary (~L16-L135)` — retirer `get_bridge_state`, `bridge_home` et la section `bridge` de `build_initial_summary`.
- `plugin/dashboard/providers/architect_provider.py::_discover_from_bridge_ro (~L173-L222)` — retirer `_discover_from_bridge_ro` et `bridge_home` de `_resolve_atelier_root (~L225-L290)` et `get_architect_state (~L654-L839)` (conserver `ateliers.json` + `ws_hint`).
- `plugin/dashboard/providers/metrics_provider.py::_derive_pending_states_ro (~L331-L415)` — retirer `_resolve_bridge_db_path (~L254-L265)` et `_load_bridge_roles_ro (~L268-L314)` (zéro lecture `bridge.db` live), tout en conservant la lecture RO des compteurs archivés (`bridge_children_count`, `bridge_sessions`) dans `history.jsonl`.
- `tests/test_dashboard_providers.py` — adapter les tests providers (`4` onglets, découverte ateliers sans Bridge).
- `tests/test_metrics_provider_pending.py` — adapter les tests `pending` sans `bridge.db` live.

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF `\n`, zéro dépendance codée en dur vers les modules compagnons.
- Maintenir `tests/test_mcp_server.py` 100 % vert avant W3.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `build_dashboard_tabs` et `build_initial_summary` ne dépendent plus de `bridge` ni de `bridge.db`.
- [ ] `metrics_provider.py` lit proprement les anciens compteurs archivés `history.jsonl` sans toucher `bridge.db`.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`) et sortie exacte des 3 commandes.
