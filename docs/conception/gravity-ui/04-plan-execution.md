# 04 — Plan d'exécution incrémental (`U1–U5`) & Impacts Écosystème

> **Document :** `docs/conception/gravity-ui/04-plan-execution.md` · **Statut :** Exécution achevée sur `dev` (`SPEC-UI-01` `done`)
> **Documents associés :** [`00-INDEX.md`](00-INDEX.md) · [`01-cahier-des-charges.md`](01-cahier-des-charges.md) · [`03-architecture-et-diagrammes.md`](03-architecture-et-diagrammes.md)

---

## 1. Découpage optimisé en 6 lots sur 5 vagues (`U1–U5`)

Chaque lot respecte strictement `waves.py` (**`<= 5` fichiers de code logique** hors plomberie/assets/`.md`/`tests/*`, grâce à `SPEC-ARCH-03`) et le plafond `< 800 L`/fichier `.py`.

| Jalon | Lot (`TASK-UI-*`) | Vague | Dépôt cible | Périmètre technique exact (`<= 5` fichiers code) | Vérifications de sortie obligatoires |
|---|---|---|---|---|---|
| **`U1`** *(Socle & `SPI-4`)* | `TASK-UI-01` | `1` | `../gravity-ui` | Création `../gravity-ui` (`main` + `dev`), `plugin/plugin.json`, `plugin/config/module.json`, `install.py`, `plugin/scripts/validate.py`, projection initiale `_shared` + plomberie (`.gitattributes`, `.gitignore`, `logo.svg`, `.shared_manifest.json`) + docs (`AGENTS.md`, `rules/AGENTS.md`, `SKILL.md`). | `validate.py --strict`, `agy plugin validate ./plugin --strict`, `unittest` (`test_validate_and_install.py`). |
| **`U2`** *(Domaine pur & store)* | `TASK-UI-02` | `2` | `../gravity-ui` | `plugin/core/{models,url_policy,session_store}.py` + `__init__.py` (`[UX-PIN]` v2, anti-SSRF loopback, persistance eager atomique `$GRAVITY_HOME/ui/`). | `unittest` (`test_models_and_ux_pin.py`, `test_url_policy.py`, `test_session_store.py`), `validate.py --strict`. |
| **`U3`** *(Cibler UI & Studio)* | `TASK-UI-03` | `3` | `../gravity-ui` | `plugin/mcp/ui/cibler_ui_js.py`, `plugin/core/overlay_bundle.py`, `plugin/mcp/ui/{styles,studio_js,studio_html}.py` (`0` `innerHTML`/`eval`, WCAG 2.1, anti-Tailwind, bridge SEP-1865, viewports, thème, scénarios, `< 450 Ko`). | `unittest` (`test_cibler_ui_dom.py`, `test_studio_ui.py` + `node --check`), `validate.py --strict`. |
| **`U4`** *(Serveur MCP & Proxy)* | `TASK-UI-04` | `4` | `../gravity-ui` | `plugin/mcp_config.json`, `plugin/mcp/{tools_schema,server}.py`, `plugin/proxy/{html_injector,loopback_proxy}.py` + `__init__.py` (`ui://gravity-ui/studio.html`, `127.0.0.1:<P>`, `gzip`, CSP, `502`, token/sync navigateur). | `unittest` (`test_mcp_server.py`, `test_url_policy_and_proxy.py`), `validate.py --strict`, `agy plugin validate ./plugin --strict`. |
| **`U5`** *(CLI & `SPI-1`)* | `TASK-UI-05` | `5` | `../gravity-ui` | `plugin/scripts/cli.py` (`--json`, `export-overlay`, `inspect-url`, `pins`, `sessions`) & `plugin/scripts/dashboard_provider.py` (`SPI-1` RO `--view health`, `--view ui-summary`). | `unittest` (`test_cli.py`, `test_dashboard_provider.py`), `validate.py --strict`. |
| **`U5`** *(Registre Core 5/5)* | `TASK-UI-06` | `5` | `../gravity` | Ajout `"gravity-ui"` dans `scripts/sync_shared.py::DEFAULT_REPOS`, `scripts/ecosystem_install.py::TOPOLOGICAL_ORDER`, `scripts/audit_ecosystem.py::DEFAULT_REPOS` (`VERIFY_PARALLEL_MAX_WORKERS = 5`). | `sync_shared.py --check`, `ecosystem_install.py --update --strict`, `audit_ecosystem.py --verify-parallel --strict --check-installed` (`5/5` `OK+INST`). |

---

## 2. Impacts exacts sur l'écosystème existant (`DEC-ARCH-01`)

| Dépôt | Impact requis | Raison |
|---|---|---|
| **`../gravity`** *(Vague `5` — `TASK-UI-06`)* | Ajout de `"gravity-ui"` dans [`scripts/sync_shared.py`](../../../../gravity/scripts/sync_shared.py), [`scripts/ecosystem_install.py`](../../../../gravity/scripts/ecosystem_install.py) et [`scripts/audit_ecosystem.py`](../../../../gravity/scripts/audit_ecosystem.py). | `ui.mode: "mcp-app"` est **déjà autorisé** dans `audit_checks.py::ALLOWED_UI_MODES` ; aucune modification de `core/registry.py` ni du Dashboard Core n'est requise (`SPI-1` dynamique). |
| **`../gravity-metrics`** | **Aucun (`0` fichier modifié).** | Lit déjà dynamiquement `capture_policy` dans `core/modules.json` (`SPI-2`). |
| **`../gravity-workflow`** | **Aucun (`0` fichier modifié).** | Aucun couplage direct. |
| **`../gravity-architect`** | **Aucun (`0` fichier modifié).** | `waves.py` et `sync_tracking.py` pilotés uniquement par `projects.json`. |
| **`gravity-workshop`** *(Phase 2)* | Ajout de `"gravity-ui"` dans `projects.json` et création de `tracking/projects/gravity-ui.md` (statut planifié) dès la Phase 2 pour valider le DAG `waves.py --check-waves` avant l'initialisation effective de `../gravity-ui` en `TASK-UI-01`. | Permet le contrôle `waves.py --check-waves` dès la planification sans bloquer sur projet inconnu. |

---

## 3. Contrôles Phase 2 (Planification) validés

1. [`SPEC-UI-01`](../../../specs/archive/2026-12-04-gravity-ui-module.md) passée au statut `done` (archivée après `5/5` `OK+INST` sur `dev`).
2. Isolation confirmée vis-à-vis de `SPEC-UX-12` (refonte Dashboard v2 terminée et archivée le 2026-12-04 dans `specs/archive/2026-12-04-dashboard-ux-refonte-v2.md`).
3. Les 6 lots `TASK-UI-01..06` répartis sur **5 vagues** respectent `<= 5` vrais fichiers code (`waves.py` optimisé via `SPEC-ARCH-03`).
