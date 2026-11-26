# Task — `gravity-metrics` : CLI `record`, exports et wording rapports

- **Vague :** `2`
- **Dépôt cible :** `gravity-metrics` (`../gravity-metrics`)
- **Branche attendue :** `dev`
- **Dépendances :** `2026-11-25-w1-gravity-metrics-capture-phases-core`
- **Profil workflow :** `quick`
- **Spec source :** `specs/2026-11-25-metrics-lifecycle-record-and-phases.md`
- **Date / Statut :** `2026-11-25` — `done`

---

## Contexte & Objectif
Aligner les exports Python, la CLI (`cli.py`) et les formateurs/rapports Markdown (`formatters.py`, `markdown_report.py`) sur la terminologie **Enregistrer / `record`** avec rétrocompatibilité complète (`archive`, `--update-sealed`, `--self-archiving`).

## Décisions figées
- Sous-commande canonique CLI : `record` avec `aliases=["archive"]`.
- Flags CLI : `--update` (alias `--update-sealed`) et `--self-recording` (alias `--self-archiving`).
- Badge affiché pour `status == "archived"` : `"enregistrée"` (le JSON disque reste `status: "archived"`).
- Colonne `Statut` de `render_terminal_table` élargie à 12 caractères pour afficher `"enregistrée"` sans troncature.

## Périmètre (`<= 5` fichiers code hors tests/docs)
- **Inclus :** `plugin/metrics/__init__.py`, `plugin/scripts/cli.py`, `plugin/metrics/formatters.py`, `plugin/metrics/markdown_report.py` + tests `unittest` associés.
- **Exclu :** fichiers noyau vague 1, serveur MCP et UI (`server.py`, `app_js.py`, `charts.py`), docs/manifestes (vague 3).

## Ancres exactes
- `plugin/metrics/__init__.py (~L35-L45)` & `(~L138-L146)` — *exporter `current_turn_start_step_in_transcript` et l'alias `record_conversation`.*
- `plugin/scripts/cli.py::_print_archived_summary (~L89-L110)` — *wording « Session enregistrée » / « déjà enregistrée » et rappel `--update`.*
- `plugin/scripts/cli.py::_cmd_add (~L161-L244)` — *lire `update_sealed` / `self_archiving` et aligner les libellés.*
- `plugin/scripts/cli.py::_cmd_archive (~L247-L291)` — *servir `record` et son alias `archive`.*
- `plugin/scripts/cli.py::build_parser (~L358-L453)` — *déclarer `sub.add_parser("record", aliases=["archive"], ...)` et les options `--update`/`--update-sealed` et `--self-recording`/`--self-archiving`.*
- `plugin/metrics/formatters.py::_status_badge (~L56-L58)` — *mapper `status == "archived"` vers `"enregistrée"`.*
- `plugin/metrics/markdown_report.py::_mode_cell_md (~L27-L39)` — *fallback `"enregistrée"`.*
- `plugin/metrics/markdown_report.py::render_terminal_table (~L182-L213)` — *élargir colonne `Statut` à 12 caractères (éviter troncature `"enregistrée"`) et pied `"session(s) enregistrée(s)"`.*
- `plugin/metrics/markdown_report.py::render_pending_table (~L216-L242)` — *wording « en attente d'enregistrement » et `cli.py record <id>`.*
- `plugin/metrics/markdown_report.py::render_pending_markdown (~L245-L282)` — *wording « Sessions en attente d'enregistrement », « tout est enregistré », `/gravity-metrics record <id>`.*
- `plugin/metrics/markdown_report.py::render_session_detail_markdown (~L382-L605)` — *`- **Statut** : \`enregistrée\``.*
- `plugin/metrics/markdown_report.py::render_chat_summary_markdown (~L612-L661)` — *statut « enregistrée » / « déjà enregistrée ».*
- `tests/test_metrics.py`, `tests/test_lifecycle_and_ux_v050.py`, `tests/test_closure_and_pending_hygiene.py` — *tester `cli.py record`, alias `cli.py archive`, `--update`, badge `enregistrée` et non-troncature du tableau terminal.*

## Invariants à respecter
- Branche `dev`, 100 % stdlib Python 3, UTF-8 sans BOM, LF strict.
- Zéro rupture des scripts appelant `cli.py archive <uuid> --update-sealed` depuis d'autres dépôts.

## Critères d'acceptation & Vérifications obligatoires
- [ ] `cli.py record` et `cli.py archive` produisent un enregistrement identique, `--update` et `--update-sealed` fonctionnent à parité.
- [ ] `render_terminal_table` affiche `"enregistrée"` en entier sans coupure.
- [ ] Commandes passées avec 0 erreur :
  ```bash
  python3 plugin/scripts/validate.py --strict
  agy plugin validate ./plugin
  python3 -m unittest discover -s tests
  ```

## Retour attendu pour l'atelier
Fichiers modifiés, résumé des tests ajoutés/passés et résultat exact des 3 vérifications (`<= 10` lignes).
