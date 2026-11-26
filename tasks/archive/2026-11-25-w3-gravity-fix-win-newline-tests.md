# Task — `gravity` : Forcer `newline="\n"` dans `test_live_and_metrics_actions.py` sous Windows

- **Vague :** `3`
- **Dépôt cible :** `gravity` (`../gravity`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-25-w2-gravity-update-skill-validate-docs`
- **Profil workflow :** `quick`
- **Spec source :** `specs/2026-11-25-gravity-update-v1.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Corriger les 3 échecs d'assertion `+1` octet sous Windows dans `tests/test_live_and_metrics_actions.py` où `tpath.open("a", encoding="utf-8")` écrit `\r\n` au lieu de `\n` lors de la vérification `bytes_read` contre `len(...encode("utf-8"))`.

## Décisions figées
- Passer `newline="\n"` aux 3 appels `.open("a", encoding="utf-8", newline="\n")` dans `tests/test_live_and_metrics_actions.py` uniquement (0 modification du code produit).

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `tests/test_live_and_metrics_actions.py`, `CHANGELOG.md`.
- **Exclu :** `plugin/`, `scripts/`, `install.py`, aucun `git commit`/`push`/`tag`.

## Ancres exactes
- `tests/test_live_and_metrics_actions.py::TestLiveProvider.test_incremental_offset_read_and_since_signature (~L120-L138)` — passer `newline="\n"` à `tpath.open("a", encoding="utf-8", newline="\n")` (`~L123`).
- `tests/test_live_and_metrics_actions.py::TestLiveProvider.test_excludes_bridge_and_run_workflow_children_without_bytes_read_drift (~L416-L431)` — passer `newline="\n"` à `tpath.open("a", encoding="utf-8", newline="\n")` (`~L419`).
- `tests/test_live_and_metrics_actions.py::TestLiveProvider.test_recursive_run_workflow_depth2_anti_cycle_and_signature (~L656-L665)` — passer `newline="\n"` à `.open("a", encoding="utf-8", newline="\n")` (`~L658`).
- `CHANGELOG.md` — mentionner brièvement le correctif de portabilité Windows dans `[Unreleased]` si pertinent.

## Invariants à respecter
- Branche `dev` uniquement ; 0 `git commit`, 0 `git push`, 0 `tag`.
- UTF-8 sans BOM, LF `\n`, 100 % stdlib Python 3.10+.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `python -m unittest discover -s tests -p "test_live_and_metrics_actions.py" -v` passe à 100 % sous Windows.
- [ ] Commandes passées avec 0 erreur :
  ```powershell
  python plugin/scripts/validate.py --strict
  agy plugin validate ./plugin --strict
  python -m unittest discover -s tests -p "test_*.py" -v
  ```

## Retour attendu pour l'atelier
Mode `caveman ultra` : fournir `changed_files` (`1..20`), sortie exacte des vérifications et entrée `CHANGELOG.md` si modifiée.
