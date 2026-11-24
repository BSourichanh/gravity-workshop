# Suivi Projet — Gravity Bridge (`gravity-bridge`)

<!-- AUTO:START:project-meta:gravity-bridge -->
- **Dépôt :** `../gravity-bridge`
- **Rôle :** Communication inter-projets (boîte SQLite WAL) et conversations natives App via micro-sidecars agentapi
- **Release (`main`) :** `v0.3.1` (`bdcd9f7`) — [`gravity-bridge-CHANGELOG.md`](../../archives/changelogs/gravity-bridge-CHANGELOG.md)
- **Branche `dev` :** `e394c4b` (`+2` vs `main`, +2 post-`v0.3.1`), manifeste `0.3.1`
- **Installé local :** `0.3.1` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-24`
<!-- AUTO:END:project-meta:gravity-bridge -->

---

## 1. Architecture actuelle
- **Plugin (`plugin/`) :** 9 champs, `config/module.json` v1 (`id: "bridge"`), zéro hook (`hooks.json` interdit).
- **Boîte SQLite WAL (`core/store.py`, `core/security.py`) :** `~/.gemini/gravity/bridge/bridge.db` (`$GRAVITY_BRIDGE_HOME` > `$GRAVITY_HOME/bridge`), barrières `batch_id` (`on_batch_complete`, fail-fast), verrou `1` job/dépôt & TTL `dispatched`, `depth=1`, max 32 Ko.
- **Sidecars, MCP & CLI (`sidecar_manager.py`, `sidecar_relay.py`, `mcp/server.py`, `install.py`) :** 6 sidecars `agentapi` (`approved=True`), milestones 1 ligne & auto-apply `patch`, 9 outils MCP, `install.py` (`--check` RO).

## 2. Dernière release (`v0.3.1` — `2026-11-24`)
- **`v0.3.1` (`bdcd9f7`) :** alignement UX (`suggestedPrompts` + hub `gravity/docs/`), `--no-fix-python` (`11/11`), `68/68` tests ([CHANGELOG](../../archives/changelogs/gravity-bridge-CHANGELOG.md)).
- **`0.3.0` (`254e8e7`) :** `--check` RO, `SKILL` (`3 441 o`), D4, callback `close=false`.

## 3. Invariants (source unique)
- **`dev`** obligatoire ; releases/tags `vX.Y.Z` sur `main` ; *Conventional Commits* ; SemVer (`plugin.json` + `CHANGELOG.md`).
- **100 % stdlib Python 3.10+** ; `module.json` v1 ; **zéro hook** ; **zéro pollution** workspace (`$GRAVITY_BRIDGE_HOME`) ; `"python3"` (`mcp_config.json`) ; tests isolés (`TemporaryDirectory`).
- Vérifs : `python plugin/scripts/validate.py --strict`, `agy plugin validate ./plugin`, `unittest discover -s tests`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity-bridge -->
- **Tasks en attente (`tasks/`) :** aucune.
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-24-gravity-bridge-workflow-profile.md`](../../tasks/archive/2026-11-24-gravity-bridge-workflow-profile.md) (`ready`)
  - [`2026-11-24-w1-bridge-workflow-autonomy.md`](../../tasks/archive/2026-11-24-w1-bridge-workflow-autonomy.md) (`done`)
  - [`2026-11-24-w2-bridge-wave-barrier.md`](../../tasks/archive/2026-11-24-w2-bridge-wave-barrier.md) (`done`)
  - *(+7 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-bridge -->

### Pistes actives
- `dev` (`e394c4b`) livre `batch_id`, verrou 1 job/dépôt, TTL `dispatched` & milestones `caveman` ; backlog : découper `core/store.py` (`2 191 L`) et release `main` sur accord humain.
