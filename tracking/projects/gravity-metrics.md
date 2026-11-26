# Suivi Projet — Gravity Metrics (`gravity-metrics`)

<!-- AUTO:START:project-meta:gravity-metrics -->
- **Dépôt :** `../gravity-metrics`
- **Rôle :** Collecte de métriques Antigravity, coûts/tokens et futurs signaux d'optimisation pour le mode auto
- **Release (`main`) :** `v0.5.1` (`773f4c6`) — [`gravity-metrics-CHANGELOG.md`](../../archives/changelogs/gravity-metrics-CHANGELOG.md)
- **Branche `dev` :** `94bf14c` (`+16` vs `main`, +16 post-`v0.5.1`), manifeste `0.5.1`
- **Installé local :** `0.5.1` *(aligné)*
- **WIP en cours :** Propre (`0` fichier)
- **Dernière synchro :** `2026-11-26`
<!-- AUTO:END:project-meta:gravity-metrics -->

---

## 1. Architecture actuelle
- **Plugin (`plugin/`) :** 9 champs (`0.5.1`), `module.json` v1 (`metrics`, `transition-mcp`), hooks `PreInvocation` (`/gravity-metrics` RO, `start`/`stop`/`archive`/`pending`) + `SessionStart` (exclut worktrees), `rules/AGENTS.md` (`<= 545 B`), `SKILL.md`.
- **MCP App (`mcp/`, `mcp/ui/`) :** stdio JSON-RPC, détection hôte (`[WARN UI]` `< 2.34`), 3 espaces (`Synthèse` | `Sessions` | `Audits Agents`), rendu RO préservé des anciens rapports archivés (`#01–#04`, badge `bridge:N`).
- **Moteur (`metrics/`) :** `pricing`, `collector` (`AUD-04-09a` auto-archivage racine propre + `AUD-04-09b` exclusion 2e passe `Reviewer` post-`FAIL`, `0` lecture live `bridge.db`), `store` (sans `PendingBridgeJobsError`), `audits_reader`, `~/.gemini/gravity/metrics/`.

## 2. Dernière release (`v0.5.1` — `2026-11-24`)
- **`v0.5.1` (`main`, `773f4c6`) :** UX, `--strict` (`install.py` `11/11`), `68/68` tests ([CHANGELOG](../../archives/changelogs/gravity-metrics-CHANGELOG.md)).
- **`0.5.0` / `0.4.3` :** P0 audits/cache `< 5 ms`, cycle hybride + `SessionStart`.

## 3. Invariants (source unique)
- **`dev`** ; Git chef d'orchestre ; **KISS/YAGNI/DRY/SOLID/CUPID** ; 100 % stdlib Python 3 ; 9 champs + `module.json` v1 ; zéro `.html`/fichier workspace ; `"python3"` ; pas de `/metrics` ; CLI non-interactif.
- Vérifs : `python plugin/scripts/validate.py --strict`, `agy plugin validate ./plugin`, `unittest discover -s tests`.

## 4. Tasks & Pistes actives
<!-- AUTO:START:project-tasks:gravity-metrics -->
- **Tasks en attente (`tasks/`) :** aucune.
- **Tasks archivées (`tasks/archive/`) :**
  - [`2026-11-24-w2-metrics-wave-analytics.md`](../../tasks/archive/2026-11-24-w2-metrics-wave-analytics.md) (`done`)
  - [`2026-11-25-w1-metrics-fix-capture-truncation.md`](../../tasks/archive/2026-11-25-w1-metrics-fix-capture-truncation.md) (`done`)
  - [`2026-11-25-w1-metrics-install-source-link.md`](../../tasks/archive/2026-11-25-w1-metrics-install-source-link.md) (`done`)
  - *(+16 plus anciennes dans `tasks/archive/`)*
<!-- AUTO:END:project-tasks:gravity-metrics -->

### Pistes actives
- `dev` (`94bf14c`, `+16`) livre `AUD-04-09a/b`, provenance `sources.json`, ancrage `expected_prompt` anti-troncature & `--from-step` (`ACT-05-01`, `95/95` tests verts) ; backlog : Lot B (`ACT-05-03/04`), SRP `collector.py` (`3 588 L`) & release `main`.
