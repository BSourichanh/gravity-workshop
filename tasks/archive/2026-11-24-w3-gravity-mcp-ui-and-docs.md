# Task — `gravity` : Retrait Bridge MCP/UI, suppression `bridge_provider.py` & docs `4` modules

- **Vague :** `3`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-24-w2-gravity-dashboard-providers`
- **Profil workflow :** `quick`
- **Spec source :** `specs/2026-11-24-native-production-optimization-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Contexte & Objectif
Finaliser le retrait complet de `gravity-bridge` dans le serveur MCP et l'interface Web UI (`4` onglets natifs + modules OCP), supprimer le module obsolète `bridge_provider.py`, aligner les tests MCP et mettre à jour toute la documentation de `gravity` Core (`docs/`, `README.md`, `SKILL.md`, `CHANGELOG.md`) sur l'architecture 100 % native à `4` modules.

## Décisions figées
- Décision 1 & 7 : Cockpit unifié à `4` onglets dédiés (`overview`, `workflow`, `metrics`, `architect` + modules OCP), outil `gravity_get_bridge_state` retiré, documentation parcours utilisateur 100 % native (`run_workflow` `wave_runner.py` / `/swarm` sans Bridge).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `plugin/mcp/server.py`, suppression `plugin/dashboard/providers/bridge_provider.py`, `plugin/mcp/ui/app_js.py`, `plugin/mcp/ui/views_js.py`, tests MCP/UI et documentation `docs/` + `SKILL.md` + `CHANGELOG.md`.
- **Exclu :** aucun `git commit`, `git push`, `tag`.

## Ancres exactes
- `plugin/mcp/server.py::_handle_open_gravity_dashboard (~L401-L511)` — retirer `"bridge"` de `VALID_VIEWS (~L25)`, `_normalize_ctx (~L112-L133)`, `_enforce_trajectory_budget (~L162-L208)`, supprimer `gravity_get_bridge_state` (`_tool_definitions ~L211-L398`, `_handle_get_bridge_state ~L596-L622`) et tout import de `bridge_provider`.
- `plugin/dashboard/providers/bridge_provider.py::get_bridge_state (~L365-L450)` — supprimer le fichier obsolète `plugin/dashboard/providers/bridge_provider.py`.
- `plugin/mcp/ui/app_js.py::resolveInitialTab (~L131-L145)` — retirer `bridge`/`bridgeStatus`/`bridgeSub` (`~L15-L27`), `loadBridgeState (~L252)` et les handlers d'onglet Bridge.
- `plugin/mcp/ui/views_js.py::renderBridgeView (~L728-L810)` — retirer `renderBridgeSvgChart (~L680-L726)` et `renderBridgeView` (cockpit propre à `4` onglets natifs + modules OCP).
- `tests/test_mcp_server.py` — aligner les tests sur `VALID_VIEWS` à `4` onglets et retrait `gravity_get_bridge_state`.
- `tests/test_dashboard_providers.py` — vérifier absence de `bridge_provider` et cohérence des `4` onglets.
- `README.md` — documenter les `4` modules actifs sans Bridge.
- `plugin/README.md` — documenter le cockpit à `4` onglets natifs sans Bridge.
- `plugin/skills/gravity/SKILL.md` — aligner la description cockpit/modules (`<= 6 000` octets).
- `docs/README.md` — retirer références actives Bridge du sommaire docs.
- `docs/architecture.md` — mettre à jour l'architecture `4` paliers/modules 100 % natifs.
- `docs/command-cheatsheet.md` — retirer les commandes `/gravity-bridge` actives et aligner les `4` modules.
- `docs/getting-started.md` — aligner le démarrage sur `4` modules sans Bridge.
- `docs/module-contract.md` — ajuster exemples/mentions contrat module sans Bridge actif.
- `docs/repo-standard.md` — aligner la liste des plugins compagnons actifs (`4` dépôts).
- `docs/roadmap.md` — actualiser la trajectoire 100 % native sans Bridge.
- `docs/troubleshooting-and-lifecycle.md` — retirer procédures sidecar Bridge actives et documenter workflows natifs.
- `docs/user-journey.md` — aligner le parcours utilisateur E2E 100 % natif (`wave_runner.py` / `/swarm`).
- `CHANGELOG.md` — ajouter les changements W1/W2/W3 sous `[Unreleased]`.

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF `\n`, `SKILL.md <= 6 000 o`.
- Aucune dépendance codée en dur vers les modules compagnons.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `open_gravity_dashboard` expose `4` onglets natifs sans `gravity_get_bridge_state` ni `bridge_provider.py`.
- [ ] Toute la documentation `docs/` et `SKILL.md` reflète l'écosystème 100 % natif à `4` modules.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`), sortie exacte des 3 commandes et entrée `CHANGELOG.md` proposée.
