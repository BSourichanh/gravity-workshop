# Notes d'observation exportables — Onboarding & ergonomie écosystème Gravity

- **Date :** 2026-11-23
- **Statut :** `superseded` *(archivée après ventilation complète des notes actives dans le programme D1–D7)*
- **Projets impactés :** `gravity-architect` | `gravity-bridge` | `gravity` | `gravity-workflow`
- **Handoffs :** aucun

> **Sort des 8 notes lors de la revue sur l'écosystème à jour (`v0.4.x` / `v0.2.1`) :**
> - **Note 1 (`gravity-bridge/install.py --check`) :** intégrée dans [`../2026-11-23-consolidation-cli-lifecycle.md`](../2026-11-23-consolidation-cli-lifecycle.md) et son handoff [`../../handoffs/2026-11-23-gravity-bridge-cli-install-contract.md`](../../handoffs/2026-11-23-gravity-bridge-cli-install-contract.md).
> - **Note 2 (`resolve_workspace()` -> `default_architect_home()`) :** ventilée dans [`../2026-11-23-consolidation-cli-lifecycle.md`](../2026-11-23-consolidation-cli-lifecycle.md) (§4.4, Lot 4 `gravity-architect`).
> - **Note 3 (`Release (main)` sur fiches projet) :** résolue en `gravity-architect@0.4.0`.
> - **Note 4 (`/gravity-architect init` sans sur-exploration) :** couverte par `--discover --json` + `ask_question` (`v0.3.0`/`v0.4.0`), complétée par le garde-fou dépôt produit dans [`../2026-11-23-notes-export-init-agents-principes.md`](../2026-11-23-notes-export-init-agents-principes.md).
> - **Note 5 (`copy` vs `agy plugin list`) :** intégrée dans [`../2026-11-23-parcours-utilisateur-docs-ux.md`](../2026-11-23-parcours-utilisateur-docs-ux.md).
> - **Note 6 (sortie texte compacte `init_env.py` dans `SKILL.md`) :** ventilée dans [`../2026-11-23-optimisation-tokens-metrics-workflow.md`](../2026-11-23-optimisation-tokens-metrics-workflow.md).
> - **Note 7 (seuil anti-troncature `sync_tracking.py --print-delta`) :** ventilée dans [`../2026-11-23-consolidation-cli-lifecycle.md`](../2026-11-23-consolidation-cli-lifecycle.md) (§4.4, Lot 4 `gravity-architect`).
> - **Note 8 (`gravity-workflow/SKILL.md`) :** intégrée dans [`../2026-11-23-optimisation-tokens-metrics-workflow.md`](../2026-11-23-optimisation-tokens-metrics-workflow.md).

---

## 1. Problème & Critères de succès
Capitaliser les frictions d'usage observées en conditions réelles (installation complète des 5 plugins, chargement des skills `/gravity` et `/gravity-architect`, initialisation d'atelier et première synchronisation) sans modifier le snapshot local obsolète, afin de les re-vérifier rapidement sur la version à jour.

**Critères de succès lors de l'import sur la version à jour :**
- Chaque note ci-dessous est statuée (`déjà corrigé`, `toujours valable -> spec/handoff`, ou `non retenu`).
- Aucun handoff n'est émis avant validation contre le code actuel des dépôts à jour.

---

## 2. Capacités existantes vérifiées (sur le snapshot observé)
- L'installation des 5 plugins par copie (`~/.gemini/config/plugins/`), l'initialisation du registre (`~/.gemini/gravity/core/modules.json`), la création d'atelier (`init_workspace.py`) et la boucle delta/scellement (`sync_tracking.py --print-delta` -> `--offline --ack-editorial`) fonctionnent de bout en bout.
- Les 5 points ci-dessous relèvent uniquement de l'harmonisation CLI, de la cohérence d'affichage et de la réduction de tokens/frictions d'onboarding.

---

## 3. Notes re-vérifiées sur la version à jour

### Note 1 — `gravity-bridge` : absence de l'option `--check` dans `install.py`
- **Constat (snapshot `v0.1.0`) :** `python install.py --check` fonctionne sur `gravity`, `gravity-architect`, `gravity-metrics` et `gravity-workflow`, mais échoue sur `gravity-bridge` (`unrecognized arguments: --check`).
- **Verdict :** confirmé sur `v0.2.0`, pris en charge par `2026-11-23-consolidation-cli-lifecycle.md`.

### Note 2 — `gravity-architect` : `resolve_workspace()` ne replie pas sur `default_architect_home()`
- **Constat (snapshot `v0.2.0`) :** `sync_tracking.py` définit `default_architect_home()` (`$GRAVITY_ARCHITECT_HOME` > `$GRAVITY_HOME/architect` > `~/.gemini/gravity/architect`), mais `resolve_workspace()` n'inspecte que `--workspace`, `$GRAVITY_ARCHITECT_WORKSPACE`, le CWD et ses sous-dossiers directs.
- **Verdict :** confirmé sur `v0.4.0`, ventilé dans `2026-11-23-consolidation-cli-lifecycle.md` (§4.4).

### Note 3 — `gravity-architect` : incohérence `Release (main)` entre `ECOSYSTEM.md` et `tracking/projects/<id>.md`
- **Constat (snapshot `v0.2.0`) :** `Release (main) : aucune (?)` dans les fiches projet malgré le tableau `ECOSYSTEM.md`.
- **Verdict :** résolu en `gravity-architect@0.4.0`.

### Note 4 — `gravity-architect` : réduire la sur-exploration lors de `/gravity-architect init`
- **Constat (snapshot `v0.2.0`) :** sur-exploration lors d'un `init` vierge (`10` tours).
- **Verdict :** majoritairement couvert par `--discover --json` + `ask_question` (`v0.3.0`/`v0.4.0`) ; garde-fou dépôt produit repris dans `2026-11-23-notes-export-init-agents-principes.md`.

### Note 5 — `gravity` / écosystème : décalage `copy` (`~/.gemini/config/plugins/`) vs `agy plugin list`
- **Constat (snapshot `v0.1.0`) :** `install.py` par copie vs registre `agy plugin list`.
- **Verdict :** repris dans `2026-11-23-parcours-utilisateur-docs-ux.md`.

### Note 6 — `gravity` : sortie compacte par défaut pour `init_env.py` dans `SKILL.md` *(coût / tokens)*
- **Constat (snapshot `v0.1.0`) :** `SKILL.md` impose `--json` (`~6,5 Ko`) au lieu de la sortie texte compacte (`~900 o`) sur `/gravity` et `/gravity init`.
- **Verdict :** confirmé sur `gravity@0.1.0`, ventilé dans `2026-11-23-optimisation-tokens-metrics-workflow.md`.

### Note 7 — `gravity-architect` : éviter la double injection de `delta.md` sur gros delta *(coût / tokens)*
- **Constat (snapshot `v0.2.0`) :** aucun seuil anti-troncature `stdout` sur `sync_tracking.py --print-delta`.
- **Verdict :** confirmé sur `v0.4.0`, ventilé dans `2026-11-23-consolidation-cli-lifecycle.md` (§4.4).

### Note 8 — `gravity-workflow` : vigilance sur la taille de `SKILL.md`
- **Constat (snapshot `v0.2.0`) :** `gravity-workflow/SKILL.md` pèse `20 546 o`.
- **Verdict :** confirmé sur `v0.2.1`, traité par `2026-11-23-optimisation-tokens-metrics-workflow.md`.
