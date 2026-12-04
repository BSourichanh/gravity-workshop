# Task — `gravity` : Lecteur RO `_shared/metrics_captures.py` & durcissement scripts

- **Task ID :** `TASK-AUD-09`
- **Spec ID :** `SPEC-AUD-02`
- **Spec source :** `specs/2026-12-04-audit-04-security-perf-contracts.md`
- **Acceptance Criteria Covered :** `AC-3`
- **Date / Statut :** `2026-12-04` — `done`
- **Vague :** `1`
- **Nom de vague :** `Sécurité P0, Metrics & Socle Partagé`
- **Dépôt cible :** `gravity` (../gravity)
- **Branche attendue :** `dev`
- **Dépendances :** `aucune`
- **Profil workflow :** `standard`

---

## Contexte & Objectif
Créer le lecteur RO partagé `shared/gravity_shared/metrics_captures.py` (`CODE-04-9`) afin que les compagnons (dont `gravity-architect`) n'inspectent plus directement les fichiers internes de `gravity-metrics`, corriger le masquage `FAIL -> WARN` dans `audit_ecosystem.py:629`, et borner/gérer `subprocess.TimeoutExpired` dans `installer_core.py`, `ecosystem_install.py` et `validate.py` (`CODE-04-11`).

## Décisions figées
- Décision 1 : Créer `shared/gravity_shared/metrics_captures.py` (100 % stdlib Python 3.10+) avec résolution sûre du `metrics_home` (`gemini_home` explicite ignorant `GRAVITY_METRICS_HOME`, rejet symlinks/jonctions sur `metrics_home` et ses fichiers `active_captures.json` / `data/history.jsonl` / `history.jsonl`, lecture bornée ligne par ligne de `history.jsonl`) exposant des fonctions RO propres (`resolve_metrics_home_ro`, `read_active_captures_ro`, `is_cid_captured_or_sealed_ro`).
- Décision 2 : Exécuter `python3 scripts/sync_shared.py --apply --repos gravity` dans le worktree afin de projeter `plugin/_shared/metrics_captures.py`, `plugin/_shared/installer_core.py` et `plugin/.shared_manifest.json`.
- Décision 3 : Dans `scripts/audit_ecosystem.py::audit_ecosystem (~L628-L629)`, évaluer `FAIL` si `not item["ok"]` ou `item["errors"]` **avant** `"WARN"`.
- Décision 4 : Ajouter des timeouts bornés et la capture propre de `subprocess.TimeoutExpired` dans `shared/gravity_shared/installer_core.py`, `scripts/ecosystem_install.py` et `plugin/scripts/validate.py`.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :**
  - `shared/gravity_shared/metrics_captures.py` *(code — nouveau fichier SSOT)*
  - `shared/gravity_shared/installer_core.py` *(code)*
  - `scripts/audit_ecosystem.py` *(code)*
  - `scripts/ecosystem_install.py` *(code)*
  - `plugin/scripts/validate.py` *(code)*
  - `tests/test_audit_ecosystem.py` *(test, non-code)*
  - `tests/test_validate.py` *(test, non-code)*
  - `tests/test_ecosystem_install.py` *(test, non-code)*
  - `CHANGELOG.md` *(entrée `[Unreleased]` produite en worktree, non-code hors quota `<= 5`)*
- **Exclu :** `plugin/dashboard/*`, `plugin/mcp/*` *(traités en `W2` / `W3`)*.

## Ancres exactes
- `shared/gravity_shared/metrics_captures.py::read_active_captures_ro (~L1)` — *nouveau lecteur RO anti-symlink borné pour `active_captures.json` et `history.jsonl`*
- `shared/gravity_shared/installer_core.py::_run_subprocess (~L162-L185)` — *timeout borné et gestion `TimeoutExpired` (`~L162-L185`, `~L441`, `~L457`)*
- `scripts/audit_ecosystem.py::audit_ecosystem (~L588-L641)` — *prioriser `FAIL` sur `WARN` lorsque `errors` ou `not ok` (`~L628-L629`)*
- `scripts/ecosystem_install.py::_run_sync_shared_preflight (~L177-L266)` — *timeouts bornés et capture `TimeoutExpired` (`~L200`, `~L244`, `~L393`)*
- `plugin/scripts/validate.py::_run_e2e_dry_run (~L143-L303)` — *capturer `subprocess.TimeoutExpired` aux appels `~L161`, `~L171`, `~L214`*
- `tests/test_audit_ecosystem.py` — *tester `FAIL` non masqué par `warnings` + lecteur `metrics_captures`*
- `CHANGELOG.md (~L1-L40)` — *entrée `[Unreleased]` en worktree*

## Invariants à respecter
- Branche `dev` (`../gravity`), 100 % stdlib Python 3.10+, zéro `shell=True`, tous `.py < 800 L`, `sync_shared.py --check --repos gravity` PASS dans le worktree, UTF-8 sans BOM, LF.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `metrics_captures.py` validé contre symlinks, isolation `gemini_home` et lecture bornée ; `plugin/_shared/` synchronisé dans le worktree.
- [ ] `audit_ecosystem.py:629` renvoie `"FAIL"` quand erreurs et warnings coexistent ; `TimeoutExpired` géré proprement dans les 3 scripts.
- [ ] Entrée `[Unreleased]` ajoutée dans `CHANGELOG.md` en worktree.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 scripts/sync_shared.py --check --repos gravity && python3 plugin/scripts/validate.py --strict && agy plugin validate ./plugin --strict && python3 -m unittest discover -s tests -p "test_*.py"
  ```

## Retour attendu pour l'atelier
Fournir fichiers modifiés (incluant `plugin/_shared/` projeté), résumé des tests ajoutés/passés et confirmation de l'entrée `CHANGELOG.md`.
