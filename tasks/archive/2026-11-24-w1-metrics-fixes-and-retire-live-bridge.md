# Task — `gravity-metrics` : Correctifs `AUD-04-09` & retrait lecture Bridge live

- **Vague :** `1`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-24-native-production-optimization-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Contexte & Objectif
Corriger les deux faux positifs relevés dans l'Audit #04 (`AUD-04-09` : statut `Interrompu` lors de l'auto-archivage de la session racine en fin de cycle, et remédiations légitimes `Reviewer` post-`FAIL` comptées en `duplicate_spawns`) tout en retirant la lecture SQLite live `bridge.db` dans le moteur CLI/collector/hooks/audits, sans casser la lecture RO des anciens rapports archivés (`#01–#04`).

## Décisions figées
- Décision 7 & 8 : Retirer les appels live à `bridge.db` (`PendingBridgeJobsError` conservé en stub temporaire dans `store.py` durant W1 pour garder `plugin/mcp/server.py` vert avant W2) et préserver les champs historiques `#01–#04` dans `history.jsonl` / rapports.
- `AUD-04-09a` : Un auto-archivage déclenché depuis la session active (`cli.py archive` / `add`) ne doit pas marquer la racine en `clean_termination = False` (`Interrompu`).
- `AUD-04-09b` : Dans `collect_run_metrics`, une 2e passe `Reviewer` (`source == "workflow"`, `type_name == "reviewer"`) lancée après un verdict `FAIL` du `Reviewer` précédent est une remédiation attendue, jamais un `duplicate_role_spawns`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `plugin/metrics/collector.py`, `plugin/metrics/store.py`, `plugin/scripts/cli.py`, `plugin/hooks/pre_invocation_metrics.py`, `plugin/metrics/audits_reader.py` et tests unitaires associés.
- **Exclu :** `plugin/mcp/server.py`, `plugin/mcp/ui/app_js.py`, suppression finale de `PendingBridgeJobsError` et `bridge_links.py` (réservés à la Vague 2), aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `plugin/metrics/collector.py::parse_agent_transcript (~L1679-L1979)` — corriger `clean_termination (~L1881-L1897)` sur auto-archivage (`self_archiving: bool = False` ou détection dernier appel `cli.py archive`/`add`), exclure dans `collect_run_metrics (~L2626-L2659)` les secondes passes `Reviewer` (`source == "workflow"` & `type_name == "reviewer"`) suivant un `Reviewer` en `FAIL` de `dup_groups_map`, et ne plus lire `bridge.db` en live (`bridge_pending_jobs = []`).
- `plugin/metrics/store.py::record_session_metrics (~L117-L209)` — ne plus lever `PendingBridgeJobsError` (conserver classe stub temporaire en W1 pour compatibilité `mcp/server.py` avant W2) et propager `self_archiving` via `archive_conversation (~L212-L272)`.
- `plugin/scripts/cli.py::_cmd_archive (~L251-L291)` — retirer le blocage `PendingBridgeJobsError` live et activer `self_archiving` (ou auto-détection session appelante) sur `_cmd_add (~L163-L248)` et `_cmd_archive`.
- `plugin/hooks/pre_invocation_metrics.py::_run_metrics_command (~L141-L421)` — retirer le traitement/message `PendingBridgeJobsError` (`L154`, `L395`, `L507-L509`).
- `plugin/metrics/audits_reader.py::discover_audit_roots (~L122-L212)` — retirer `_load_bridge_workspace_dirs (~L51-L82)` et l'import `.bridge_links` (conserver `workspace`, `cwd`, `$GRAVITY_AUDITS_DIR`, `ateliers.json`).
- `tests/test_metrics.py` — ajouter tests dédiés `AUD-04-09a` (`clean_termination=True` sur auto-archivage) et `AUD-04-09b` (`Reviewer` post-`FAIL` exclu de `duplicate_role_spawns`).
- `tests/test_closure_and_pending_hygiene.py` — retirer assertions de blocage `PendingBridgeJobsError` live.
- `tests/test_hook.py` — aligner tests `PreInvocation` sans blocage Bridge.
- `tests/test_audits_reader.py` — retirer assertions `_load_bridge_workspace_dirs` / `bridge_db` live.
- `tests/test_wave2_analytics_and_validate.py` — vérifier analytics multi-vagues et rétrocompatibilité `bridge_children_count`.

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF `\n`, 9 champs sans BOM + `module.json` v1, zéro `.html`/fichier workspace, CLI non-interactif.
- Conserver `tests/test_mcp_server.py` et `tests/test_bridge_v030.py` 100 % verts en fin de W1.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `AUD-04-09a` et `AUD-04-09b` validés par tests unitaires dédiés.
- [ ] Zéro lecture `bridge.db` live dans `collector.py`, `store.py`, `cli.py`, `pre_invocation_metrics.py` et `audits_reader.py`.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`), sortie exacte des 3 commandes et résultat des tests `AUD-04-09`.
