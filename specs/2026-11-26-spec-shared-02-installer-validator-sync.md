# Moteurs partagés `installer_core`, `validator_core` & projection `sync_shared.py`

- **Spec ID :** `SPEC-SHARED-02`
- **Date :** 2026-11-26
- **Statut :** `validated`
- **Critères d'acceptation :** `AC-4`, `AC-5`
- **Projets impactés :** `gravity` | `gravity-architect` | `gravity-workflow` | `gravity-metrics`
- **Tasks :** [`2026-11-26-w3-gravity-shared-installer-and-sync.md`](../tasks/archive/2026-11-26-w3-gravity-shared-installer-and-sync.md), [`2026-11-26-w4-gravity-shared-validator-core.md`](../tasks/archive/2026-11-26-w4-gravity-shared-validator-core.md)

---

## 1. Problème & Critères de succès
- **Problème (`#29`, `DEC-ARCH-01`, `EC-6`):** Les 4 dépôts dupliquent `~8 683` LOC entre `install.py` (`562`–`1 877` L) et `validate.py` (`524`–`1 066` L), avec des divergences de sécurité sous Windows (`_is_symlink_or_junction`, `_is_lock_oserror`), des incohérences sur `--json` et `ALLOWED_LOCAL_MODULES` (nécessitant `"_shared"` et `"dashboard_provider"`), et le confinement Snap `/snap/bin/agy` refusant les dossiers cachés `$HOME/.gemini/...` (`EC-6`).
- **Exigences & contrats couverts :** `R4`, `AC-4`, `AC-5`, `#29`, `EC-6`, `C2`, `C3`, `C5`, `C11`, `C12`, `SPI-4`.
- **Résultat mesurable :**
  1. `shared/gravity_shared/installer_core.py` (`< 550` L) unifie les 11 flags (`C11`), la parité Windows (`_is_symlink_or_junction`, `_is_lock_oserror`, réécriture `"python3"` sur la copie installée), le rollback automatique sur échec `validate --strict`, et la provenance `$GRAVITY_HOME/core/sources.json` (`C5`).
  2. `scripts/sync_shared.py` (`< 300` L) projette `gravity/shared/gravity_shared/*.py` vers `<repo>/plugin/_shared/*.py` + `<repo>/plugin/.shared_manifest.json` (`SHA-256`), et échoue (`exit 1`) sous `--check` en cas d'écart.
  3. `shared/gravity_shared/validator_core.py` (`< 650` L) unifie validation `plugin.json` (9 champs `C3`), `module.json` (`C2`), `SKILL.md` (`<= 160` car.), `--fix-python-cmd` (`C12`), BOM/LF/liens/chemins personnels, analyse AST 100 % stdlib 3.10+ (autorisant `"_shared"` et `"dashboard_provider"`), support `--json`, et copie temporaire non cachée sous `$HOME` pour `/snap/bin/agy plugin validate ./plugin --strict` (`EC-6`, nettoyage `finally`).
  4. Tests `test_shared_installer.py`, `test_sync_shared.py`, `test_shared_validator.py` (incluant essai réel `/snap/bin/agy` sous dossier non caché si CLI `agy` présent) passent à 100 %.

## 2. Capacités existantes vérifiées
- `gravity/install.py` (`660` L `[main]`), `gravity-workflow/install.py` (`1 762` L `[main]`), `gravity-metrics/install.py` (`631` L `[main]`), `gravity-architect/install.py` (`562` L `[main]`).
- `gravity/plugin/scripts/validate.py` (`896` L), `gravity-workflow/plugin/scripts/validators/{base,plugin_validator}.py`, `gravity-metrics/plugin/scripts/validate.py` (`845` L), `gravity-architect/plugin/scripts/validate.py` (`524` L).
- Caveat M1 (`sub_orch_m1/handoff.md:58`) : ajout de `"_shared"` et `"dashboard_provider"` dans `ALLOWED_LOCAL_MODULES`, support `--json` et validation Snap non cachée.

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Moteurs paramétriques `installer_core.py` & `validator_core.py` + `sync_shared.py` SHA-256** | Réduit chaque `install.py` à `~70` L et chaque `validate.py` à `< 350` L, garantit parité Linux/Windows et autonomie `plugin/` | Exige de synchroniser `audit_ecosystem.py` pour l'inspection AST vers `_shared/` (`TASK-CORE-05`) | **Retenue** |
| B — Copier-coller des correctifs sur les 4 dépôts | Zéro refonte | Maintient la duplication et les dérives | Rejetée |

## 4. Architecture retenue
- **`installer_core.py` :** expose `InstallSpec` (métadonnées plugin, validation flags C11, `--uninstall`, `--dry-run`, `--check`, `--no-fix-python`, `--strict`, rollback transactionnel, mise à jour `sources.json` via `atomic_io`/`file_lock`/`path_safety`).
- **`sync_shared.py` :** CLI `--apply`, `--check`, `--json`, `--repos-root`, `--repos` générant des copies UTF-8 LF reproductibles et `.shared_manifest.json` trié par chemin avec empreintes SHA-256.
- **`validator_core.py` :** validation générique paramétrée par `ValidatorConfig` (`allowed_local_modules` incluant `"_shared"`, `"dashboard_provider"`), drapeaux `--strict`, `--fix-python-cmd`, `--plugin-root`, `--json`, plus helper `run_agy_plugin_validate` isolant le plugin hors dotfile caché sous Linux Snap.

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/_TEMPLATE.md`](../tracking/projects/_TEMPLATE.md) et [`docs/conception/00-INDEX.md`](../docs/conception/00-INDEX.md).
- Les 4 dépôts gardent `"python3"` dans les manifestes sources (`hooks.json`, `mcp_config.json`) ; `--fix-python-cmd` réécrit uniquement la copie installée sous Windows (`C12`).

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-SHARED-03` | `3` *(done)* | `gravity` | [`2026-11-26-w3-gravity-shared-installer-and-sync.md`](../tasks/archive/2026-11-26-w3-gravity-shared-installer-and-sync.md) | Créer `installer_core.py` (11 flags, parité Windows) + `scripts/sync_shared.py` (SHA-256) + tests |
| `TASK-SHARED-04` | `4` *(done)* | `gravity` | [`2026-11-26-w4-gravity-shared-validator-core.md`](../tasks/archive/2026-11-26-w4-gravity-shared-validator-core.md) | Créer `validator_core.py` (`_shared`, `dashboard_provider`, `--json`, AST 3.10+, Snap non caché) + tests |
