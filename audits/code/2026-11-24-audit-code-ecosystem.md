# Audit Code & Architecture — Écosystème Gravity (`ecosystem`)

- **Date :** 2026-11-24
- **Cible :** `ecosystem` (`gravity`, `gravity-architect`, `gravity-bridge`, `gravity-metrics`, `gravity-workflow`, `gravity-studio`)
- **Branche & Commit :** `dev` @ `f3b8793` / `c1e2aaa` / `b7d878b` / `12c34e3` / `fe506c5`
- **Périmètre :** *Lecture seule — 5 dépôts `dev`, copies installées `~/.gemini/config/plugins/`, atelier `gravity-studio`, validateurs, `audit_ecosystem.py` et suites `unittest`.*
- **Verdict :** `FAIL`

---

## 1. Inventaire dépôts / branches / commits & versions

| Projet | Branche | Commit (`HEAD`) | Manifeste | Tag (`main`) | Installé local | Tests `unittest` | `audit_ecosystem.py` | État |
|---|---|---|---|---|---|---|---|---|
| `gravity` | `dev` | `f3b8793` (`+3`) | `0.3.0` | `v0.3.0` (`b7995a4`) | `0.3.0` *(aligné)* | **FAIL** `73/74` | `WARN` (`5` > 800 L) | **Écart** (1 test non isolé + docs) |
| `gravity-architect` | `dev` | `c1e2aaa` (`+5`) | `0.5.1` | `v0.5.1` (`d1dc3c9`) | `0.5.1` *(aligné)* | `PASS` `42/42` | `PASS` | Docs `[Unreleased]` / validateurs |
| `gravity-bridge` | `dev` | `b7d878b` (`+2` post-tag) | `0.3.1` | `v0.3.1` (`bdcd9f7` sur `origin/main`) | `0.3.1` *(aligné)* | `PASS` `76/76` | **FAIL** (`store.py` 2 098 L) | Pas de `main` locale + worktree `workflow-builder-7cd58ed0` |
| `gravity-metrics` | `dev` | `12c34e3` (`+3`) | `0.5.1` | `v0.5.1` (`773f4c6`) | `0.5.1` *(aligné)* | **FAIL** `75/76` | **FAIL** (`collector.py` 3 078 L) | **Écart** (1 test JS + `DOC-02` + `store`) |
| `gravity-workflow` | `dev` | `fe506c5` (`+3`) | `0.4.0` | `v0.4.0` (`658d8b9`) | `0.4.0` *(aligné)* | `PASS` `76/76` + `45/45` | `WARN` (`3` > 800 L) | Contradictions docs + templates |
| `gravity-studio` | *(sans Git)* | — | — | — | — | `sync --check` `NO_EDITORIAL_CHANGES` | Budgets Hot OK | `audits/agents/README.md`, `AGENTS.md`, backlog |

---

## 2. Qualité d'ingénierie (KISS / YAGNI / DRY / SOLID / CUPID)
- **Lisibilité & découpage :** `gravity-architect` (`PASS`, `0` fichier > 800 L) respecte les seuils. Deux monolithes critiques (`> 1 500 L`) persistent sur `gravity-metrics/plugin/metrics/collector.py` (`3 078 L`) et `gravity-bridge/plugin/core/store.py` (`2 098 L`) — chantier SRP dédié au backlog. `12` autres fichiers dépassent `800 L` (`WARN`).
- **Tests sur `dev` :**
  - `gravity` (`test_architect_discovery_precedence_and_code_audit_isolation` dans `tests/test_dashboard_providers.py:874,893,899`) échoue car `api.get_architect_state(...)` est appelé sans `gravity_home=g_home`, lisant le registre réel `~/.gemini/gravity/architect/ateliers.json`.
  - `gravity-metrics` (`test_markdown_view_no_loop_on_gt_entities` dans `tests/test_lifecycle_and_ux_v050.py:457,472`) échoue sous Node (`ReferenceError: esc is not defined`) car le harnais définit `escapeHtml` alors que `plugin/mcp/ui/markdown_view.py` appelle `esc(...)`.

## 3. Invariants & contrats (`config/module.json`, `plugin.json`, séparation Hot / Cold)
- **Validation `config/module.json` (`INT-01`) :** `gravity/scripts/audit_ecosystem.py:272-277` ne valide pas directement `plugin/config/module.json` (seulement la chaîne `"module.json"` dans `validate.py`). Les enums `ui.mode` divergent entre validateurs (`transition-mcp` absent dans `gravity-architect` et `gravity-workflow`).
- **Validation `plugin.json` & `suggestedPrompts` (`INT-06`) :** `gravity-architect/plugin/scripts/validate.py` ne vérifie ni SemVer ni les types de `displayName`/`author`/`homepage`/`repository` ; `gravity-metrics` met `suggestedPrompts != 3` en `warn` au lieu d'`error` ; 4/5 validateurs n'imposent pas `suggestedPrompts <= 100 c` et le format `/cmd — résumé`.
- **Dérives documentaires & templates :** `DOC-01..15` (contradictions cycle global vs `init` et `verification: unsafe` dans `gravity-workflow`, `suggestedPrompts[0]` actif au lieu de lecture seule dans `gravity-metrics`, versions `v0.1.0`/`v0.2.0` et `"future UI"` / `transition-sidecar` figées dans `gravity`), `TPL-01..10` (dérives `AGENTS.md`, `profile.json` vs `default_profile()`, `04-release-checklist.md`, liens cassés).

## 4. Sécurité, hygiène & tests (stdlib, UTF-8, LF)
- **Encodage & copies installées :** 100 % stdlib Python 3.10+, `0` BOM UTF-8, `0` CRLF sur les 6 dépôts, `5/5` copies installées identiques à `dev`, `5/5` `validate.py --strict` et `agy plugin validate ./plugin --strict` `PASS`.
- **Angles morts des garde-fous (`INT-02`, `INT-03`, `INT-04`, `INT-05`) :** seul `gravity/plugin/scripts/validate.py` vérifie les liens Markdown relatifs ; le scan BOM/LF est partiel dans `audit_ecosystem.py`, `architect`, `bridge` et `metrics` ; la détection de chemins personnels manque dans `audit_ecosystem.py`, `metrics` et `workflow` ; aucun check ne compare `repo/plugin` vs `~/.gemini/config/plugins/` dans `audit_ecosystem.py`.
- **Fuite chemin & lien cassé en atelier (`DOC-03`/`TPL-01`) :** `gravity-studio/audits/agents/README.md:10-11` contient un lien cassé `[_TEMPLATE.md](_TEMPLATE.md)` et une URL locale absolue (`file:` vers `<home>/.gemini/gravity/metrics/METRICS.md`).

## 5. Constats `CODE-XX-N` (`P0` / `P1` / `P2`)

| ID | Sévérité | Fichier / Symbole | Constat factuel | Action recommandée |
|---|---|---|---|---|
| `CODE-01-1` | `P0` | `gravity/tests/test_dashboard_providers.py:874,893,899` | `get_architect_state(...)` appelé sans `gravity_home=g_home` lit `~/.gemini/gravity/architect/ateliers.json` (`1` FAIL sur `74`). | Isoler tous les appels avec `gravity_home=g_home`. |
| `CODE-01-2` | `P0` | `gravity-metrics/tests/test_lifecycle_and_ux_v050.py:457` & `plugin/mcp/ui/markdown_view.py` | Harnais définit `escapeHtml` alors que `markdown_view.py` appelle `esc()` (`ReferenceError`, `1` FAIL sur `76`). | Aligner le helper `esc` / harnais et vérifier l'absence de régression `&gt;`. |
| `CODE-01-3` | `P0` | `gravity/scripts/audit_ecosystem.py:272-277`, `architect` & `workflow` `validate.py` | `INT-01` : `config/module.json` non validé directement par `audit_ecosystem.py` ; enum `ui.mode` incohérent (`transition-mcp` manquant). | Valider `module.json` via `registry.validate_module_contract` et unifier l'enum `ui.mode`. |
| `CODE-01-4` | `P0` | `gravity-workflow/docs/{safety-and-hooks,evals-and-learning}.md`, `references/{06,07}*.md`, `README.md` | `DOC-01` & `DOC-04` : décrivent encore `init` obligatoire, `verification: unsafe`, stockage `.agents/` et lien cassé `../gravity/`. | Mettre à jour docs + references sur le cycle global `v0.3+` et `$GRAVITY_WORKFLOW_HOME`. |
| `CODE-01-5` | `P0` | `gravity-metrics/plugin/plugin.json:10`, `gravity-studio/audits/agents/README.md:10-11` | `DOC-02` (`suggestedPrompts[0]` contredit mode RO) et `DOC-03`/`TPL-01` (lien mort + URL `file:` machine). | Corriger `suggestedPrompts[0]` et assainir `audits/agents/README.md`. |
| `CODE-01-6` | `P1` | `gravity/scripts/audit_ecosystem.py`, 5 `validate.py`, `gravity-architect/plugin/core/delta.py` | `INT-02..09` : liens relatifs, BOM/LF complet, chemins personnels, `--check-installed`, SemVer/`suggestedPrompts`, drift templates. | Durcir `audit_ecosystem.py`, les 5 validateurs et ajouter alerte hygiène `sync_tracking.py`. |
| `CODE-01-7` | `P1` | `gravity*` docs/templates (`DOC-05..12`, `TPL-02..06`) | Versions figées (`v0.2.0`, `v0.3.0`, `v0.5.0`), `"future UI"`, `--no-fix-python` absent, `profile.json` sans `signals.metrics`, `handoff`/`spec` incomplets. | Synchroniser docs/templates des 5 dépôts et renforcer les modèles `gravity-studio`. |
| `CODE-01-8` | `P1` | `gravity-metrics/plugin/metrics/collector.py` (`3 078 L`), `gravity-bridge/plugin/core/store.py` (`2 098 L`) | `2` monolithes critiques `> 1 500 L` (`audit_ecosystem.py` `FAIL`) ; hors périmètre du présent lot docs/templates. | Maintenir au backlog SRP pour lot dédié après release. |
| `CODE-01-9` | `P2` | `gravity-bridge` dépôt Git, `gravity*` (`DOC-13..15`, `TPL-07..10`) | Branche locale `main` absente dans `gravity-bridge` (+ worktree `workflow-builder-7cd58ed0`) ; écarts mineurs docs/templates. | Signaler l'état Git `gravity-bridge` et appliquer les correctifs `P2`. |

## 6. Plan d'actions priorisé
1. **P0 (bloquant) :** Corriger `DOC-03`/`TPL-01` + templates dans `gravity-studio`, puis livrer via handoffs les correctifs tests (`CODE-01-1`, `CODE-01-2`), `DOC-01`/`DOC-02`/`DOC-04` et `INT-01`.
2. **P1 (important) :** Déployer `INT-02..09` dans `audit_ecosystem.py`, les 5 validateurs et `sync_tracking.py` ; synchroniser `DOC-05..12` et `TPL-02..06`. Planifier le découpage SRP `collector.py` / `store.py` séparément.
3. **P2 (amélioration) :** Appliquer `DOC-13`/`DOC-15` et `TPL-07..10` ; assainir la branche locale `main` / worktree résiduel dans `gravity-bridge` avant release.
