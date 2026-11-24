# Alignement documentaire, renforcement des templates & intégrité écosystème

- **Date :** 2026-11-24
- **Statut :** `superseded` *(remplacée par [`2026-11-24-gravity-userflow-v1.md`](../2026-11-24-gravity-userflow-v1.md))*
- **Projets impactés :** `gravity` | `gravity-architect` | `gravity-bridge` | `gravity-metrics` | `gravity-workflow`
- **Handoffs :**
  - [`2026-11-24-gravity-docs-templates-integrity.md`](../handoffs/2026-11-24-gravity-docs-templates-integrity.md)
  - [`2026-11-24-gravity-architect-docs-templates-integrity.md`](../handoffs/2026-11-24-gravity-architect-docs-templates-integrity.md)
  - [`2026-11-24-gravity-bridge-docs-templates-integrity.md`](../handoffs/2026-11-24-gravity-bridge-docs-templates-integrity.md)
  - [`2026-11-24-gravity-metrics-docs-templates-integrity.md`](../handoffs/2026-11-24-gravity-metrics-docs-templates-integrity.md)
  - [`2026-11-24-gravity-workflow-docs-templates-integrity.md`](../handoffs/2026-11-24-gravity-workflow-docs-templates-integrity.md)

---

## 1. Problème & Critères de succès
L'audit écosystème du `2026-11-24` ([`2026-11-24-audit-code-ecosystem.md`](../audits/code/2026-11-24-audit-code-ecosystem.md)) a relevé :
1. **Des contradictions documentaires `P0`/`P1`** (`DOC-01..15`) entre le code réel sur `dev` et les documentations (`gravity-workflow` cycle sans `init` et `$GRAVITY_WORKFLOW_HOME`, `gravity-metrics` `/gravity-metrics` lecture seule, `gravity` versions/statut `"future UI"` / `transition-sidecar`, `gravity-bridge` `--no-fix-python`, `gravity-architect` `[Unreleased]` contradictoire).
2. **Des dérives templates (`TPL-02..10`)** : modèles `gravity-architect/plugin/templates/` à synchroniser avec les modèles renforcés de `gravity-studio`, et `gravity-workflow` (`profile.json` sans `signals.metrics`, `04-release-checklist.md`, `PROGRESS.md`).
3. **Des angles morts d'intégrité (`INT-01..09`)** : `audit_ecosystem.py` ne valide pas directement `plugin/config/module.json`, les enums `ui.mode` divergent entre validateurs, la vérification des liens Markdown relatifs / BOM / LF / chemins machine / `suggestedPrompts` est inégale entre les 5 plugins, et `sync_tracking.py` ne signale pas le drift des `_TEMPLATE.md`.
4. **2 tests unitaires en échec sur `dev`** bloquant toute release : `test_architect_discovery_precedence_and_code_audit_isolation` (`gravity`) et `test_markdown_view_no_loop_on_gt_entities` (`gravity-metrics`).

**Critères de succès :** `5/5` suites `unittest` `100 % PASS`, `5/5` `validate.py --strict` et `agy plugin validate ./plugin --strict` `PASS`, `audit_ecosystem.py` avec 0 erreur sur les nouveaux contrôles d'intégrité (hors monolithes SRP déjà au backlog), et 0 dérive docs/templates.

## 2. Capacités existantes vérifiées
- `gravity/plugin/core/registry.py` expose déjà `validate_module_contract()`, réutilisable directement par `gravity/scripts/audit_ecosystem.py`.
- `gravity/plugin/scripts/validate.py` dispose déjà d'un contrôleur de liens Markdown relatifs portable dans `audit_ecosystem.py`.
- `gravity-workflow/plugin/scripts/validators/plugin_validator.py` vérifie déjà `TEMPLATE_MAPPINGS` et `evals/cases.json` ; il suffit d'y ajouter les vérifications `profile.json`, `PROGRESS.md` et `live_state.json`.

## 3. Options & Arbitrage
| Option | Avantages | Risques / Coût | Verdict |
|---|---|---|---|
| A. Durcir `audit_ecosystem.py` + harmoniser les 5 `validate.py` locaux en 1 lot | Zéro dépendance externe, contrat uniforme (`ui.mode`, `plugin.json`, BOM/LF), coût faible | Légère duplication de petites constantes entre dépôts autonomes (assumé) | **Retenue** |
| B. Importer `gravity` au runtime depuis les 4 autres `validate.py` | Zéro duplication | Viole le découplage strict entre dépôts autonomes | Rejetée |

## 4. Architecture retenue
- **Contrat unifié `ui.mode` :** `{none, core, transition-sidecar, transition-mcp, mcp-app}` (et `"native-mcp-app"` si déjà toléré en compatibilité dans `gravity-architect`, ou alignement explicite dans `audit_ecosystem.py` et `docs/module-contract.md` sur les 5 valeurs actives).
- **Contrat unifié `plugin.json` (`validate.py` × 5 + `audit_ecosystem.py`) :** 9 champs obligatoires, SemVer strict `^\d+\.\d+\.\d+$`, types vérifiés, `3` `suggestedPrompts` max `100` caractères au format `/commande — résumé` en **erreur** bloquante (`error`, plus `warn`).
- **Hygiène transversale (`audit_ecosystem.py` + `validate.py`) :** scan UTF-8 sans BOM + LF sur tous `.py/.md/.json/.svg/.tmpl`, détection de chemins machine personnels (`/home/<user>/`, `/Users/`, `C:\Users\`, schéma `file:`, hors fixtures explicites de tests), liens Markdown relatifs valides dans les docs/skills (hors `templates/` et archives figées), option `--check-installed` comparant `repo/plugin` aux plugins installés sous `~/.gemini/config/plugins/`.
- **Atelier (`gravity-architect` `sync_tracking.py`) :** alerte hygiène légère si un `_TEMPLATE.md` d'atelier dérive de `plugin/templates/` ou si un lien relatif cassé / URL `file:` apparaît en couche Hot ou dans `audits/*/README.md`.
- **Correctifs tests `dev` :**
  - `gravity` : isoler tous les appels `api.get_architect_state(...)` dans `tests/test_dashboard_providers.py` (`gravity_home=g_home`) pour ne jamais lire `~/.gemini/gravity/architect/ateliers.json`.
  - `gravity-metrics` : aligner `plugin/mcp/ui/markdown_view.py` et `tests/test_lifecycle_and_ux_v050.py` sur un unique nom d'échappement (`esc`) et vérifier l'absence de régression/double-échappement sur `&gt;`.

### Hors-périmètre explicite
- Découpage SRP des 2 monolithes `> 1 500 L` (`gravity-metrics/plugin/metrics/collector.py`, `gravity-bridge/plugin/core/store.py`) — traité dans un lot dédié ultérieur.
- Opérations `merge dev -> main`, tags SemVer et releases (accord humain séparé requis après clôture `dev`).

## 5. Impacts & Invariants vérifiés
- Contrôle effectué contre les 5 fiches [`tracking/projects/`](../tracking/projects/) (`gravity`, `gravity-architect`, `gravity-bridge`, `gravity-metrics`, `gravity-workflow`).
- **Impacts docs, templates & validateurs :** `README.md`, `plugin/README.md`, `AGENTS.md`, `docs/*.md`, `SKILL.md` / `references/`, `plugin/templates/*`, `validate.py`, `audit_ecosystem.py` et `CHANGELOG.md` (`[Unreleased]`) dans les 5 dépôts.
- **Non-régression & budgets :** `AGENTS.md <= 2 500 o`, `plugin/rules/AGENTS.md <= 600 o`, `SKILL.md` sous plafond existant, compatibilité `python3` POSIX / `python` Windows, 100 % stdlib Python 3.10+, tests isolés `TemporaryDirectory`.

## 6. Découpage en handoffs
1. [`2026-11-24-gravity-docs-templates-integrity.md`](../handoffs/2026-11-24-gravity-docs-templates-integrity.md) — `DOC-05`/`06`, `TPL-10`, `INT-01..05`/`08` (`audit_ecosystem.py`) + fix test `ateliers.json`.
2. [`2026-11-24-gravity-architect-docs-templates-integrity.md`](../handoffs/2026-11-24-gravity-architect-docs-templates-integrity.md) — `DOC-08`, `TPL-02..04`/`07`/`08` (`plugin/templates/`), `INT-01`/`03`/`06`/`07`.
3. [`2026-11-24-gravity-bridge-docs-templates-integrity.md`](../handoffs/2026-11-24-gravity-bridge-docs-templates-integrity.md) — `DOC-07`, `TPL-10`, `INT-01`/`03`/`06` + signalement état Git `main`/worktree.
4. [`2026-11-24-gravity-metrics-docs-templates-integrity.md`](../handoffs/2026-11-24-gravity-metrics-docs-templates-integrity.md) — `DOC-02`/`09`, `INT-01`/`03`/`04`/`06` + fix test `markdown_view.py` (`esc`).
5. [`2026-11-24-gravity-workflow-docs-templates-integrity.md`](../handoffs/2026-11-24-gravity-workflow-docs-templates-integrity.md) — `DOC-01`/`04`/`10`/`15`, `TPL-05`/`06`/`09`/`10`, `INT-01`/`03`/`04`/`06`/`09`.
