# Refonte `gravity-architect` (`_shared`, WIP, `SPI-1`/`SPI-2` & `validate.py` mince)

- **Spec ID :** `SPEC-ARCH-01`
- **Date :** 2026-11-26
- **Statut :** `validated`
- **Critères d'acceptation :** `AC-4`, `AC-5`
- **Projets impactés :** `gravity-architect`
- **Tasks :** [`2026-11-26-w7-architect-install-validate-and-hook.md`](../tasks/archive/2026-11-26-w7-architect-install-validate-and-hook.md), [`2026-11-26-w8-architect-core-wip-and-locks.md`](../tasks/archive/2026-11-26-w8-architect-core-wip-and-locks.md), [`2026-11-26-w9-architect-spi-dashboard-and-module.md`](../tasks/archive/2026-11-26-w9-architect-spi-dashboard-and-module.md)

---

## 1. Problème & Critères de succès
- **Problème (`#11–#16`, `SPI-1`, `SPI-2`):** Sur `main` (`d1dc3c9`), `gravity-architect` duplique `install.py` (`562`/`726` L sans `_is_symlink_or_junction` ni `_is_lock_oserror`) et `validate.py` (`524`/`876` L WARN), ne dispose pas encore du hook `pre_invocation_architect.py` (`dev`) ni du portage des 12 fichiers WIP préservés sur `archive/pre-refonte-wip` (`ed9e78e` : liens directs `CHANGELOG.md`, retrait `archives-readme.md`), ni du fournisseur `SPI-1` `dashboard_provider.py` et du bloc `capture_policy` (`SPI-2`) dans `config/module.json`.
- **Exigences & contrats couverts :** `R3`, `R4`, `AC-4`, `AC-5`, `#11`, `#13–#16`, `#29`, `EC-3`, `EC-5`, `C2`, `C3`, `C6`, `C9`, `C11`, `C12`, `SPI-1`, `SPI-2`, `SPI-4`.
- **Résultat mesurable :**
  1. `install.py` (`~70` L) et `plugin/scripts/validate.py` (`< 300` L) délèguent à `_shared.{installer_core,validator_core}` ; `pre_invocation_architect.py` branché sur `_shared.hook_runtime` ; `hooks.json` et `plugin.json` alignés (`description <= 160` c, 3 `suggestedPrompts`, `SKILL.md <= 160` c, docs publiques 100 % EN).
  2. Portage sélectif de `archive/pre-refonte-wip` (`ed9e78e`) et `dev` (`wave_name` dans `waves.py`, liens directs `CHANGELOG.md` dans `git_collector.py` & `renderers.py`, retrait `archives/` dans `init_workspace.py` & `sync_tracking.py` + adoption `_shared.{atomic_io,file_lock}`).
  3. Nouveau `plugin/scripts/dashboard_provider.py` (`SPI-1`, `< 550` L, parsing FR/EN) et déclaration `dashboard` + `capture_policy` (`SPI-2`) dans `plugin/config/module.json` ; nettoyage `gravity-studio` dans les tests.

## 2. Capacités existantes vérifiées
- `gravity-architect/install.py` (`562` L `[main]`), `plugin/scripts/validate.py` (`524` L `[main]`), `plugin/core/{git_collector,renderers}.py`, `plugin/scripts/{init_workspace,sync_tracking}.py`.
- Sources `dev` (`673a582`) & `wip` (`ed9e78e`) : `pre_invocation_architect.py` (`128` L), `hooks.json`, `references/workflows-and-hygiene.md`, retrait `archives-readme.md`.
- Conception M1 : [`01-cahier-des-charges.md`](../docs/conception/01-cahier-des-charges.md) (`#11–#16`, `SPI-1`, `SPI-2`) et [`05-gouvernance-pm-et-plan-execution.md`](../docs/conception/05-gouvernance-pm-et-plan-execution.md) (§ 4.2).

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| **A — Portage modulaire en 3 vagues post-`TASK-ARCH-01` (`W7..W9`)** | Respecte strictement `<= 5` fichiers code/task, intègre WIP `ed9e78e` sans merge aveugle, découple dashboard & capture | Dépend de `TASK-SHARED-05` (`W5`) et `TASK-ARCH-01` (`W6`) | **Retenue** |
| B — Merger directement `archive/pre-refonte-dev` | Réintroduit monolithe `validate.py` `876` L et code sans `_shared` | Viole `R3` et `DEC-ARCH-01` | Rejetée |

## 4. Architecture retenue
- **`TASK-ARCH-02` (`W7`) :** `install.py` mince, `validate.py` mince, `pre_invocation_architect.py` (`_shared.hook_runtime`), `hooks.json`, `plugin.json` (+ docs EN & `SKILL.md <= 160` c).
- **`TASK-ARCH-03a` (`W8`) :** `core/waves.py` (`wave_name`), `core/git_collector.py`, `core/renderers.py`, `scripts/init_workspace.py`, `scripts/sync_tracking.py` (WIP `ed9e78e` + `_shared.atomic_io`/`file_lock`, retrait `templates/archives-readme.md`).
- **`TASK-ARCH-03b` (`W9`) :** `plugin/scripts/dashboard_provider.py` (`SPI-1` `< 550` L) et `plugin/config/module.json` (`SPI-1` `dashboard` + `SPI-2` `capture_policy`).

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre [`tracking/projects/gravity-architect.md`](../tracking/projects/gravity-architect.md) et [`docs/conception/00-INDEX.md`](../docs/conception/00-INDEX.md).
- Posture RO stricte maintenue sur les dépôts suivis ; isolation `audits/code/` vs `audits/agents/` préservée.

## 6. Découpage en tasks (vagues)

| Task ID | Vague | Dépôt cible | Fichier task | Résumé |
|---|---|---|---|---|
| `TASK-ARCH-02` | `7` *(done)* | `gravity-architect` | [`2026-11-26-w7-architect-install-validate-and-hook.md`](../tasks/archive/2026-11-26-w7-architect-install-validate-and-hook.md) | Slimmer `install.py` & `validate.py` sur `_shared`, `pre_invocation_architect.py`, `hooks.json`, `plugin.json`, docs EN |
| `TASK-ARCH-03a` | `8` *(done)* | `gravity-architect` | [`2026-11-26-w8-architect-core-wip-and-locks.md`](../tasks/archive/2026-11-26-w8-architect-core-wip-and-locks.md) | `wave_name`, portage WIP `ed9e78e` (`CHANGELOG.md`, retrait `archives/`), verrous/I/O `_shared` |
| `TASK-ARCH-03b` | `9` *(done)* | `gravity-architect` | [`2026-11-26-w9-architect-spi-dashboard-and-module.md`](../tasks/archive/2026-11-26-w9-architect-spi-dashboard-and-module.md) | Créer `dashboard_provider.py` (`SPI-1`) & déclarer `SPI-1`/`SPI-2` dans `config/module.json` |
