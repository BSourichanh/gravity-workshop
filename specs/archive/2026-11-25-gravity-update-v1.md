# `/gravity update` — Vérification Git, pull sécurisé et réinstallation coordonnée

- **Date :** 2026-11-25
- **Statut :** `validated`
- **Projets impactés :** `gravity` | `gravity-workflow` | `gravity-metrics` | `gravity-architect`
- **Tasks :**
  - Vague 1 : [`2026-11-25-w1-gravity-core-updater-and-sources.md`](../tasks/2026-11-25-w1-gravity-core-updater-and-sources.md), [`2026-11-25-w1-workflow-install-source-link.md`](../tasks/2026-11-25-w1-workflow-install-source-link.md), [`2026-11-25-w1-metrics-install-source-link.md`](../tasks/2026-11-25-w1-metrics-install-source-link.md), [`2026-11-25-w1-architect-install-source-link.md`](../tasks/2026-11-25-w1-architect-install-source-link.md)
  - Vague 2 : [`2026-11-25-w2-gravity-update-skill-validate-docs.md`](../tasks/2026-11-25-w2-gravity-update-skill-validate-docs.md)

---

## 1. Problème & Critères de succès

Aujourd'hui, `ecosystem_install.py --update` exécute uniquement `install.py --force` hors-ligne sans aucune vérification Git (`git fetch` / `git pull --ff-only`), et aucune commande `/gravity update` n'existe côté plugin Core. Les plugins installés sous `~/.gemini/config/plugins/` ignorent le chemin de leur dépôt clone source.

**Critères de succès :**
1. Chaque `install.py` (4 dépôts) enregistre atomiquement la provenance locale dans `$GRAVITY_HOME/core/sources.json` lors d'une installation globale (zéro écriture dans `~/.gemini/config/plugins/<mod>/` afin de préserver `INT-05` et `validate.py --strict`).
2. `plugin/core/updater.py` + `plugin/scripts/init_env.py --update` (et `--check-updates`, `--force`, `--modules`, `--link`, `--repos-root`, `--offline`, `--dry-run`, `--json`) inspecte l'état Git des dépôts liés, tire les mises à jour propres via `git pull --ff-only`, réinstalle uniquement les modules mis à jour ou en dérive locale (avec `gravity` Core en dernier), rafraîchit `core/modules.json` par subprocess frais et signale clairement si le serveur MCP `gravity_dashboard` doit être rechargé.
3. Chaque dépôt est traité en *fail-isolated* (`dirty`, `detached`, `no_upstream`, `diverged`, `unlinked`, `error_fetch`/`error_pull`) sans bloquer les dépôts propres.
4. `scripts/ecosystem_install.py` conserve le comportement hors-ligne par défaut et gagne une option opt-in `--pull` alignée sur les mêmes invariants `--ff-only` / *fail-isolated*.

---

## 2. Capacités existantes vérifiées

- `gravity/plugin/core/registry.py` : découverte data-driven par contrat `config/module.json` (`discover_modules`), écriture atomique de `$GRAVITY_HOME/core/modules.json` (`write_modules_registry`).
- `gravity/plugin/core/bundle.py` : écriture atomique JSON (`_atomic_write_json`), gestion config locale sous `core/` (`core/sync.json`), exclusion `_STRICT_EXCLUDED_EXACT` pour données spécifiques machine.
- `gravity/scripts/ecosystem_install.py` : orchestration topologique et rafraîchissement `init_env.py --json`.
- `gravity-workflow/install.py` : gestion robuste des verrous Windows in-place (`_is_lock_oserror`, WinError 5/32/33, `EACCES`/`EPERM`/`EBUSY`), à reprendre sur `gravity/install.py` pour sécuriser l'auto-mise à jour de Core sous Windows.

---

## 3. Options & Arbitrage

| Sujet | Option retenue | Alternatives rejetées |
|---|---|---|
| **Stockage provenance** | `$GRAVITY_HOME/core/sources.json` (exclu des backups `bundle.py`) | Fichier `.gravity-source.json` dans `~/.gemini/config/plugins/<mod>/` (casse `INT-05` et `PERSONAL_PATH_RE`), ou couplage `gravity-architect` (`ateliers.json`) |
| **Comportement par défaut** | Fetch + `pull --ff-only` + réinstall `--strict` ciblée (si nouveaux commits ou dérive SHA/version) ; `--check-updates` RO ; `--force` | RO par défaut exigeant `--apply`, ou réinstall aveugle systématique |
| **Politique Git** | Suivi de la branche courante trackée (`--ff-only`) et isolation *fail-isolated* par dépôt | Blocage global strict dès 1 dépôt dirty, ou canal imposé |
| **`ecosystem_install.py`** | Ajout `--pull` opt-in (hors-ligne par défaut) | Laisser strictement hors-ligne |

---

## 4. Architecture retenue

### Contrat `$GRAVITY_HOME/core/sources.json` (schéma v1)
```json
{
  "schema_version": 1,
  "updated_at": "2026-11-25T17:55:00Z",
  "sources": {
    "gravity": {
      "plugin_name": "gravity",
      "repo_dir": "../local/path/to/gravity",
      "repository": "https://github.com/BSourichanh/gravity.git",
      "install_method": "copy",
      "target_dir": "...",
      "git_branch": "dev",
      "git_sha": "df78437...",
      "installed_version": "0.3.0",
      "installed_at": "2026-11-25T17:55:00Z"
    }
  }
}
```
- Écrit atomiquement (`NamedTemporaryFile` + `fsync` + `os.replace`, UTF-8 LF) par chaque `install.py` après succès réel (`not dry_run`) uniquement quand `scope == "global" and target is None` (permettant aussi `GRAVITY_HOME` override en tests isolés).
- Enrichi/corrigé manuellement via `/gravity update --link <repo_path...>` ou `--repos-root <dir>` (validation `plugin/plugin.json` + correspondance normalisée `repository` si présent).
- Exclus dans `plugin/core/bundle.py::_STRICT_EXCLUDED_EXACT` (`"core/sources.json"`).

### Flux `plugin/core/updater.py` (`--update` / `--check-updates`)
1. **Résolution modules (`discover_modules` + `sources.json`) :**
   - Découverte des modules installés via `core.registry.discover_modules(plugins_dirs)` (100 % data-driven).
   - Si `--link` / `--repos-root` fourni (hors `--check-updates`/`--dry-run`), validation puis enregistrement atomique dans `sources.json`.
   - Filtrage optionnel `--modules m1,m2` (accepte `id` module ou `plugin_name`, fail-closed si inconnu).
2. **Inspection Git par dépôt (`shell=False`, `GIT_TERMINAL_PROMPT=0`, timeout 30s) :**
   - Statuts possibles : `unlinked`, `missing_repo`, `not_git_repo`, `dirty` (`git status --porcelain` non vide), `detached` (`symbolic-ref` absent), `no_upstream` (`@{u}` absent), `error_fetch`, `diverged` (`ahead > 0 and behind > 0`), `ahead` (`ahead > 0, behind == 0`), `update_available` (`behind > 0, ahead == 0`), `local_drift` (`behind == 0` mais `installed_sha != head_sha` ou version source != installée), `up_to_date`.
   - En `--offline`, zéro appel réseau (`git fetch` sauté) ; détecte quand même `dirty` et `local_drift`.
3. **Pull & Réinstallation ciblée (`not check_only and not dry_run`) :**
   - Pour chaque module éligible (`update_available` -> `git pull --ff-only` ; puis `pulled` / `local_drift` / `force` -> `<repo>/install.py --force --strict` avec `cwd=repo_dir`, timeout 120s).
   - Ordre de réinstallation : compagnons (`!= core`) d'abord, puis **`gravity` (`core`) en dernier** ; rafraîchissement final de `core/modules.json` par **subprocess frais** (`[sys.executable, "-B", new_init_env, "--json"]`).
   - Si `gravity` a été mis à jour ou réinstallé, émettre un avertissement explicite : redémarrer le serveur MCP `gravity_dashboard` / Antigravity pour recharger les modules Python en mémoire.
4. **Budget taille :** `plugin/core/updater.py < 500 L` ; câblage minimal dans `plugin/scripts/init_env.py` (`< 1 450 L` sous plafond `1 500 L`).

### Option `--pull` dans `scripts/ecosystem_install.py`
- Hors-ligne par défaut (aucun comportement existant cassé).
- `--pull` refusé avec `--check` ou `--uninstall` (exit `2`).
- Exécute `git fetch` + `git pull --ff-only` *fail-isolated* par dépôt avant réinstallation ; si un dépôt est sauté pour état Git impropre (`dirty`/`diverged`/`detached`/`no_upstream`), il est rapporté comme `skipped` dans `pull_results` sans bloquer les dépôts propres, et `ok` reflète uniquement les dépôts en échec dur (`error_fetch`/`error_pull`/installer fail).

---

## 5. Impacts & Invariants vérifiés

- Contrôle effectué contre [`gravity.md`](../tracking/projects/gravity.md), [`gravity-workflow.md`](../tracking/projects/gravity-workflow.md), [`gravity-metrics.md`](../tracking/projects/gravity-metrics.md), [`gravity-architect.md`](../tracking/projects/gravity-architect.md) et [`repo-standard.md`](../templates/repo-standard.md).
- **100 % stdlib Python 3.10+**, UTF-8 sans BOM, LF `\n`, `"python3"` préservé dans les manifests source, zéro dépendance codée en dur vers les compagnons dans `gravity/plugin/`.
- `gravity/plugin/rules/AGENTS.md` doit rester `<= 600` octets (`RULES_EDITORIAL_TARGET_BYTES`), `SKILL.md <= 6 000` octets.
- `audit_installed_sync` (`INT-05`) préservé (0 fichier extra dans `~/.gemini/config/plugins/<mod>/`).

---

## 6. Découpage en tasks (vagues)

1. [`2026-11-25-w1-gravity-core-updater-and-sources.md`](../tasks/2026-11-25-w1-gravity-core-updater-and-sources.md) — *Vague 1 — Moteur `updater.py`, CLI `init_env.py`, `sources.json` & `--pull` dans `ecosystem_install.py`.*
2. [`2026-11-25-w1-workflow-install-source-link.md`](../tasks/2026-11-25-w1-workflow-install-source-link.md) — *Vague 1 — Enregistrement provenance `$GRAVITY_HOME/core/sources.json` dans `gravity-workflow/install.py`.*
3. [`2026-11-25-w1-metrics-install-source-link.md`](../tasks/2026-11-25-w1-metrics-install-source-link.md) — *Vague 1 — Enregistrement provenance `$GRAVITY_HOME/core/sources.json` dans `gravity-metrics/install.py`.*
4. [`2026-11-25-w1-architect-install-source-link.md`](../tasks/2026-11-25-w1-architect-install-source-link.md) — *Vague 1 — Enregistrement provenance `$GRAVITY_HOME/core/sources.json` dans `gravity-architect/install.py`.*
5. [`2026-11-25-w2-gravity-update-skill-validate-docs.md`](../tasks/2026-11-25-w2-gravity-update-skill-validate-docs.md) — *Vague 2 — Exposition `/gravity update` dans `SKILL.md`, `AGENTS.md`, `validate.py` et `docs/`.*
