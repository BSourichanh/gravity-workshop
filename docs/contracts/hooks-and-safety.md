---
id: hooks-and-safety
layer: warm
domain: contracts
scope: [gravity, gravity-architect, gravity-workflow, gravity-metrics]
ssot: false
depends_on: [storage-and-signals]
files:
  - ../gravity-metrics/plugin/hooks.json
  - ../gravity-metrics/plugin/hooks/session_start_metrics.py
  - ../gravity-metrics/plugin/hooks/pre_invocation_metrics.py
  - ../gravity-metrics/plugin/hooks/stop_auto_record.py
  - ../gravity-workflow/plugin/hooks.json
  - ../gravity-workflow/plugin/hooks/pre_tool_guard.py
  - ../gravity-workflow/plugin/hooks/post_tool_format.py
  - ../gravity-workflow/plugin/hooks/session_start_caveman.py
  - ../gravity-workflow/plugin/hooks/stop_session_logger.py
  - ../gravity-workflow/plugin/hooks/policy/evaluator.py
---

# Matrice des Hooks & Garde-fous Fail-Closed

Inventaire des hooks Antigravity des 4 plugins et socle `_shared.hook_runtime`.
**Hors-périmètre :** détail règles AST/shell (`../gravity-workflow/docs/safety-and-hooks.md`).

## Matrice exhaustive des hooks

| Plugin | Événement | Script (`plugin/hooks/`) | Timeout | Effet / Contrat |
|---|---|---|---|---|
| `gravity` | `PreInvocation` | `pre_invocation_gravity.py` *(M4)* | 10 s | `/gravity` nu → markdown overview 0-token + `terminate` |
| `gravity-architect` | `PreInvocation` | `pre_invocation_architect.py` *(M4)* | 10 s | `/gravity-architect` nu → statut atelier (`cwd=hook_cwd`) + `continuous`/compact |
| `gravity-metrics` | `SessionStart` *(off)* | `session_start_metrics.py` | 5 s | Entrée dédiée `"enabled": false` ; script `session_meta.json` préservé |
| `gravity-metrics` | `PreInvocation` | `pre_invocation_metrics.py` | 15 s | `/gravity-metrics` + auto-capture via `SPI-2` (`capture_policy`) |
| `gravity-metrics` | `Stop` *(act.)* | `stop_auto_record.py` | 10 s | Auto-upsert atomique (`keep_active=True`), `fullyIdle` + check symlink |
| `gravity-workflow` | `SessionStart` *(off)* | `session_start_caveman.py` | 10 s | `harness-session-caveman` `"enabled": false` ; script & `/caveman` préservés |
| `gravity-workflow` | `PreToolUse` | `pre_tool_guard.py` | 10 s | Garde-fou fail-closed (`allow`/`force_ask`/`deny`) sur 17 outils |
| `gravity-workflow` | `PostToolUse` | `post_tool_format.py` | 10 s | Formate via `ruff`/`black`/`prettier` (hors `.agents/`) |
| `gravity-workflow` | `Stop` | `stop_session_logger.py` | 10 s | Écrit `runs.jsonl` + suggestion consultative `evo` |

## Détail `PreToolUse` (`gravity-workflow`)
- **Surface interceptée (17 outils) :** `run_command`, `execute_command`, `bash`, `shell`, `run_workflow`, `write_to_file`, `write_file`, `replace_file_content`, `edit_file`, `multi_replace_file_content`, `view_file`, `read_file`, `grep_search`, `search_files`, `list_dir`, `find_by_name`, `call_mcp_tool`.
- **Fail-closed (`EC-2`) :** stdin vide, timeout `hook_runtime`, JSON invalide ou exception retournent `{"decision": "force_ask", ...}`, exit `0`.
- **Moteur `hooks/policy/` :** `evaluator.py::evaluate_tool_call` délègue à `shell_parser.py`, `inline_scripts.py` + `js_eval.py`/`stdin_inspect.py` (`< 600` L), `python_ast*.py` (`8` modules `< 650` L), `git_and_fs.py`, `paths.py`.

## Contrats transverses (`DEC-ARCH-01` & `SPI-2`)
- **Socle `_shared.hook_runtime` (M3) :** lecture bornée stdin avec timeout threadé et émission JSON uniforme sur les 4 plugins.
- **Portabilité & état (`C12`) :** `"python3"` conservé dans les `hooks.json` sources (réécrit Windows à l'install) ; `SessionStart` désactivés (`"enabled": false`), `PreInvocation`/`PreToolUse`/`PostToolUse`/`Stop` actifs.
- **Découplage `PreInvocation` (`SPI-2`, M5) :** `pre_invocation_metrics.py` lit `capture_policy` dans `$GRAVITY_HOME/core/modules.json` (zéro regex `/gravity-architect` codée en dur).
- **Mono-workspace :** ouvrir `gravity-workshop` seul en pilotage et neutraliser si besoin via `agy plugin disable <nom>` pour éviter la collision multi-root dans `defaultRulesBudget` (`20k`).
