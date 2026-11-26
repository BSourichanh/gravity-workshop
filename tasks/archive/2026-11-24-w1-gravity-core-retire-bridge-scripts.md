# Task — `gravity` : Retrait Bridge CLI/scripts & validation parallèle `--verify-parallel`

- **Vague :** `1`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`
- **Spec source :** `specs/2026-11-24-native-production-optimization-v1.md`
- **Date / Statut :** `2026-11-24` — `done`

---

## Contexte & Objectif
Retirer `gravity-bridge` de la couche CLI/scripts/registre/export de `gravity` Core (`4` modules actifs au lieu de `5`) et ajouter le mode `--verify-parallel` à `audit_ecosystem.py` pour exécuter `validate.py --strict`, `agy plugin validate` et `unittest discover` en parallèle sur les `4` dépôts en `~60–75s`.

## Décisions figées
- Décision 1 & 7 : Passage à `4` modules actifs (`gravity`, `gravity-architect`, `gravity-workflow`, `gravity-metrics`) ; tolérer proprement un éventuel dossier résiduel `bridge/` dans `$GRAVITY_HOME` sans erreur.
- Décision 5 : `audit_ecosystem.py --verify-parallel` exécute les `3` vérifications sur les `4` dépôts via `ThreadPoolExecutor` en mode *fail-closed* (retour `!= 0` si au moins `1` dépôt échoue).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `scripts/ecosystem_install.py`, `scripts/audit_ecosystem.py`, `plugin/core/registry.py`, `plugin/core/bundle.py`, `plugin/scripts/init_env.py` et leurs tests unitaires.
- **Exclu :** `plugin/dashboard/` et `plugin/mcp/` (réservés aux Vagues 2 et 3), docs/skills (Vague 3), aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `scripts/ecosystem_install.py::resolve_selected_repos (~L43-L74)` — retirer `"gravity-bridge"` (`L22`) pour passer à `4` modules actifs (`gravity`, `gravity-architect`, `gravity-workflow`, `gravity-metrics`).
- `scripts/audit_ecosystem.py::audit_ecosystem (~L466-L501)` — retirer `"gravity-bridge"` des dépôts par défaut (`L62`) et ajouter `--verify-parallel` (`ThreadPoolExecutor` exécutant `validate.py --strict`, `agy plugin validate ./plugin --strict` et `unittest discover` sur les `4` dépôts avec résumé JSON/console fail-closed).
- `plugin/core/registry.py::discover_modules (~L206-L240)` — retirer `("gravity-bridge", "bridge", (".gemini", "gravity-bridge"))` (`L18`) du mapping actif.
- `plugin/core/bundle.py::export_bundle (~L298-L425)` — retirer le snapshot actif `bridge/bridge.db` (`L332-L345`), `_snapshot_sqlite_ro (~L264-L278)` si exclusif à Bridge, et les filtres `bridge/logs` (`L89`, `L223`), tout en ignorant proprement un éventuel dossier résiduel `bridge/` sans erreur.
- `plugin/scripts/init_env.py::_inspect_module_health_ro (~L713-L803)` — retirer `_inspect_bridge_health_ro (~L553-L605)`, `BRIDGE_ONLINE_TTL_SECONDS (~L28)` et les mentions Bridge actives dans `--overview`, `--status`, `--check`, doctor.
- `tests/test_ecosystem_install.py` — mettre à jour les tests pour `4` modules actifs.
- `tests/test_audit_ecosystem.py` — couvrir `4` dépôts et `--verify-parallel` (succès + échec fail-closed).
- `tests/test_registry.py` — retirer assertions `gravity-bridge` du mapping actif.
- `tests/test_bundle.py` — vérifier export/import sans `bridge.db` (et tolérance dossier résiduel).
- `tests/test_init_env.py` — vérifier `--overview`/`--status`/`--check` sans sonde Bridge.
- `tests/test_migration_plan.py` — aligner le plan de migration sans `gravity-bridge`.

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- 100 % stdlib Python 3.10+, UTF-8 sans BOM, LF `\n`.
- Zéro dépendance codée en dur vers les modules compagnons dans `plugin/` (découverte via `config/module.json`).
- Maintenir `tests/test_dashboard_providers.py` et `tests/test_mcp_server.py` 100 % verts en fin de Vague 1.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `ecosystem_install.py` et `audit_ecosystem.py` ciblent `4` modules sans `gravity-bridge`, et `--verify-parallel` vérifie les dépôts en parallèle de façon *fail-closed*.
- [ ] `registry.py`, `bundle.py` et `init_env.py` fonctionnent sans `bridge` tout en restant résilients face à d'anciens artefacts sur disque.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`), sortie exacte des 3 commandes et résumé des tests `--verify-parallel`.
