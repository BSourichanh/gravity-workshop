# 03 — Architecture cible et diagrammes de flux

> **Document :** `docs/conception/03-architecture-et-diagrammes.md` · **Statut :** Référentiel normatif (Milestone M1)  
> **Architecture retenue :** [`DEC-ARCH-01`](04-arbitrage-architecture-depots.md#4-décision-contraignante-dec-arch-01) (Option C2 — 5 dépôts conservés + SSOT `gravity/shared/gravity_shared/` synchronisé dans `*/plugin/_shared/` avec vérification SHA-256)  
> **Documents associés :** [`00-INDEX.md`](00-INDEX.md) · [`01-cahier-des-charges.md`](01-cahier-des-charges.md) · [`02-userflows.md`](02-userflows.md) · [`05-gouvernance-pm-et-plan-execution.md`](05-gouvernance-pm-et-plan-execution.md)

---

## 1. Topologie cible de l'écosystème (`DEC-ARCH-01` — Option C2)

Sous [`DEC-ARCH-01`](04-arbitrage-architecture-depots.md#4-décision-contraignante-dec-arch-01), les **5 dépôts Git** sont maintenus sous `<WORKSPACE_ROOT>/` avec une séparation stricte entre :

- **Le socle partagé SSOT** (`gravity/shared/gravity_shared/`, 100 % stdlib Python 3.10+), unique source éditable des briques transverses (`SPI-4`), projeté en lecture seule dans chacun des 4 `*/plugin/_shared/` avec empreinte `plugin/.shared_manifest.json` (`SHA-256`) par `gravity/scripts/sync_shared.py`.
- **Les copies installées Antigravity** sous `~/.gemini/config/plugins/<name>/` (ou `.agents/plugins/<name>/` en portée `workspace`), déployées dans l'ordre topologique par `ecosystem_install.py` -> `*/install.py` (`_shared.installer_core`) et validées par `validate.py --strict` (`_shared.validator_core`).
- **L'espace d'exécution `$GRAVITY_HOME`** (`~/.gemini/gravity/` par défaut, surchargeable par `$GRAVITY_HOME` et `$GRAVITY_<MOD>_HOME`), partitionné en 5 sous-dossiers : `core/`, `architect/`, `workflow/`, `metrics/` et `signals/` (`C1`, `SPI-3`).
- **Le plan de contrôle privé `gravity-workshop`** (`public_mode: false`), strictement en **lecture seule** sur les 4 dépôts de code et scindant `audits/code/` (exclusif à `gravity-architect`) de `audits/agents/` (exclusif à `gravity-metrics`).

```mermaid
flowchart TB
    subgraph WS["Workspace &lt;WORKSPACE_ROOT&gt;/ (5 depots Git distincts)"]
        direction TB
        subgraph G["gravity (Public - Core &amp; SSOT)"]
            SSOT["shared/gravity_shared/ (SSOT editable Python 3.10+ stdlib)"]
            SYNC["scripts/sync_shared.py (--apply / --check / --json)"]
            ECO_INST["scripts/ecosystem_install.py (ordre topologique)"]
            AUDIT_ECO["scripts/audit_ecosystem.py (--verify-parallel / --check-installed)"]
            G_PLG["gravity/plugin/ (_shared/ + .shared_manifest.json, mcp/, dashboard/, core/)"]
            SSOT -->|"1. --apply SHA-256"| SYNC
            SYNC -->|"copie RO + manifest"| G_PLG
        end

        subgraph WF["gravity-workflow (Public - Harnais &amp; Orchestration)"]
            WF_PLG["gravity-workflow/plugin/ (_shared/ + hooks/ + policy/ + workflows/ + observability/)"]
        end

        subgraph MET["gravity-metrics (Public - Telemetrie &amp; Signaux)"]
            MET_PLG["gravity-metrics/plugin/ (_shared/ + hooks/ + metrics/ + scripts/cli.py)"]
        end

        subgraph ARCH["gravity-architect (Public - Conception &amp; DAG)"]
            ARCH_PLG["gravity-architect/plugin/ (_shared/ + core/waves.py + scripts/sync_tracking.py)"]
        end

        subgraph WSH["gravity-workshop (Prive - Gouvernance PM &amp; Conception)"]
            WSH_HOT["Hot: AGENTS.md, ECOSYSTEM.md, projects.json, specs/, tasks/, tracking/"]
            WSH_WARM["Warm: docs/conception/ (00..05), docs/"]
            WSH_CODE["Cold RO Architect: audits/code/"]
            WSH_AGENTS["Cold RO Metrics: audits/agents/"]
        end
    end

    SYNC -->|"copie RO + SHA-256"| WF_PLG
    SYNC -->|"copie RO + SHA-256"| MET_PLG
    SYNC -->|"copie RO + SHA-256"| ARCH_PLG
    AUDIT_ECO -.->|"verifie SHA-256 + --verify-parallel"| G_PLG
    AUDIT_ECO -.->|"verifie SHA-256 + --verify-parallel"| WF_PLG
    AUDIT_ECO -.->|"verifie SHA-256 + --verify-parallel"| MET_PLG
    AUDIT_ECO -.->|"verifie SHA-256 + --verify-parallel"| ARCH_PLG

    subgraph INST["Plugins installes (~/.gemini/config/plugins/)"]
        I_G["gravity/"]
        I_WF["gravity-workflow/"]
        I_MET["gravity-metrics/"]
        I_ARCH["gravity-architect/"]
    end

    ECO_INST -->|"2. install topologique + --fix-python-cmd + --strict"| INST
    G_PLG -->|"copytree + validate"| I_G
    WF_PLG -->|"copytree + validate"| I_WF
    MET_PLG -->|"copytree + validate"| I_MET
    ARCH_PLG -->|"copytree + validate"| I_ARCH
    AUDIT_ECO -.->|"--check-installed (parite hashes)"| INST

    subgraph GHOME["$GRAVITY_HOME (~/.gemini/gravity/)"]
        GH_CORE["core/ (modules.json, sources.json)"]
        GH_ARCH["architect/ (ateliers.json)"]
        GH_WF["workflow/ (workspaces/&lt;slug&gt;/profile.json, runs.jsonl, live_state.json, worktrees/)"]
        GH_MET["metrics/ (session_meta.json, active_captures.json, data/history.jsonl, reports/)"]
        GH_SIG["signals/ (session-metrics/&lt;slug&gt;.json - signal_v1)"]
    end

    I_G <-->|"RW atomique"| GH_CORE
    I_ARCH <-->|"RW atomique"| GH_ARCH
    I_WF <-->|"RW verrouille"| GH_WF
    I_MET <-->|"RW verrouille"| GH_MET
    I_MET -->|"ecrit signal_v1"| GH_SIG
    I_WF -->|"lit signal_v1 RO"| GH_SIG

    I_ARCH -.->|"collecte git/docs RO"| WSH_HOT
    I_ARCH -.->|"ecrit/lit audits code RO produit"| WSH_CODE
    I_MET -.->|"lit audits/agents RO uniquement"| WSH_AGENTS
```

### Points clés de la topologie

1. **Symétrie du SSOT hors `plugin/` :** placer la source éditable dans `gravity/shared/gravity_shared/` et traiter `gravity/plugin/_shared/` comme une projection vendue au même titre que les 3 compagnons garantit une parité exacte des checksums `plugin/.shared_manifest.json` lors de `sync_shared.py --check`.
2. **Cloisonnement public/privé et RO/RW :** `gravity-workshop` ne contient aucun code Python exécutable et reste isolé des dépôts publics ; `gravity-architect` n'accède aux dépôts produits qu'en lecture seule (les modifications de code s'opèrent exclusivement dans des worktrees isolés créés par `gravity-workflow`).
3. **Isolation structurelle des audits (`C10`) :** `audits/code/` et `audits/agents/` suivent deux circuits étanches afin qu'aucune télémétrie d'agent (`gravity-metrics`) ne contamine les audits de code produit (`gravity-architect`), et inversement.

---

## 2. Contrats `$GRAVITY_HOME`, `module.json` v1 et découplage `SPI-1..SPI-4`

Cette vue détaille l'élimination des **3 couplages inversés** et des **~8 683 LOC dupliquées** (`C1–C12` et `SPI-1..SPI-4` dans [`01-cahier-des-charges.md`](01-cahier-des-charges.md#4-contrats-dinterface-12-contrats-de-base-c1c12--4-contrats-cibles-découplés-spi-1spi-4)) :

- **`SPI-4` (`_shared`) :** unifie `atomic_io`, `file_lock`, `path_safety`, `hook_runtime`, `installer_core`, `validator_core`, `transcript_reader` et `signal_bus` en Python 3.10+ stdlib pur.
- **`SPI-1` (Dashboard Provider SPI) :** remplace les `~3 900` LOC de logique métier compagnon imbriquées dans `gravity/plugin/dashboard/providers/` par une découverte dynamique via `core/modules.json` et exécution sous-processus (`shell=False`, timeout `15s`) des `scripts/dashboard_provider.py` propres à chaque compagnon.
- **`SPI-2` (`capture_policy` dans `module.json`) :** supprime les regexes `_ARCHITECT_*_RE` et l'import privé `collector._extract_label_keywords` dans `gravity-metrics/plugin/hooks/pre_invocation_metrics.py`.
- **`SPI-3` (Bus `signal_v1`) :** remplace la lecture directe de `$GRAVITY_HOME/metrics/data/history.jsonl` par `gravity-workflow/plugin/observability/metrics_signals.py` grâce au canal versionné `$GRAVITY_HOME/signals/session-metrics/<workspace_slug>.json`.

```mermaid
flowchart LR
    subgraph SPI4["SPI-4 : Socle partage _shared (Python 3.10+ stdlib)"]
        S_IO["atomic_io + file_lock + path_safety"]
        S_HR["hook_runtime + installer_core + validator_core"]
        S_TR["transcript_reader + signal_bus"]
    end

    subgraph MODS["Contrats config/module.json v1 (C2)"]
        M_ARCH["gravity-architect: module.json (dashboard SPI-1 + capture_policy SPI-2)"]
        M_MET["gravity-metrics: module.json (dashboard SPI-1 + signals.produces SPI-3)"]
        M_WF["gravity-workflow: module.json (dashboard SPI-1 + signals.consumes SPI-3)"]
        M_CORE["gravity: module.json (core + live_provider via transcript_reader)"]
    end

    INIT["gravity/init_env.py (C4)"] -->|scanne et valide| MODS
    INIT -->|ecrit atomiquement| REG["$GRAVITY_HOME/core/modules.json"]

    subgraph SPI1["SPI-1 : Dashboard MCP gravity_dashboard (0 token app)"]
        UI["HTML5 pure-DOM (&lt;150 KiB)"] <-->|SEP-1865 visibility app| MCP["mcp/server.py + dashboard/api.py"]
        MCP --> DISPATCH["dashboard/providers/spi.py (lit modules.json)"]
        DISPATCH -->|"subprocess --view --since-signature (15s)"| P_ARCH["architect/scripts/dashboard_provider.py"]
        DISPATCH -->|"subprocess --view / --action (15s/20s)"| P_MET["metrics/scripts/dashboard_provider.py"]
        DISPATCH -->|"subprocess --view (15s)"| P_WF["workflow/scripts/dashboard_provider.py"]
        MCP --> P_LIVE["live_provider.py + live_progress.py (0/0 defaut)"]
        P_LIVE --> S_TR
    end

    subgraph SPI2["SPI-2 : PreInvocation Capture Policy"]
        HOOK_MET["gravity-metrics: pre_invocation_metrics.py"] -->|lit capture_policy RO| REG
        HOOK_MET -->|demarre capture idempotente| CAP["$GRAVITY_HOME/metrics/active_captures.json"]
    end

    subgraph SPI3["SPI-3 : Bus de signaux decouple (signal_v1)"]
        MET_CLI["gravity-metrics: collector + cli.py"] -->|publie via signal_bus| SIG["$GRAVITY_HOME/signals/session-metrics/&lt;slug&gt;.json"]
        SIG -->|lit via signal_bus RO| EVO["gravity-workflow: metrics_signals.py + evo_engine.py"]
    end

    SPI4 -.->|"utilise par tous les plugins"| INIT
    SPI4 -.->|"verrous + ecritures atomiques"| MET_CLI
    SPI4 -.->|"verrous + ecritures atomiques"| EVO
```

```mermaid
sequenceDiagram
    autonumber
    actor User as Utilisateur / Hote MCP
    participant Host as Antigravity Host (UI)
    participant MCP as gravity/mcp/server.py
    participant API as dashboard/api.py + spi.py
    participant Reg as $GRAVITY_HOME/core/modules.json
    participant Comp as Compagnon dashboard_provider.py

    User->>Host: Ouvre onglet Projets ou Historique
    Host->>MCP: tools/call gravity_get_architect_state(since_signature)
    MCP->>API: route_provider_view("architect", since_signature)
    API->>Reg: lookup module "architect" (dashboard.provider_script)
    Reg-->>API: plugin_dir + script autorise (C4, SPI-1)
    API->>Comp: subprocess(python, script, --view, architect, --since-signature, sig)
    alt Signature inchangee
        Comp-->>API: {"changed": false, "unchanged": true}
    else Donnees mises a jour
        Comp-->>API: JSON borne (&lt;= 450 000 B)
    end
    API-->>MCP: reponse normalisee
    MCP-->>Host: JSON-RPC 2.0 (0 token LLM)
```

### Garanties de contrat (`C1–C12` et `SPI-1..SPI-4`)

| Contrat | Portée | Producteur(s) / Consommateur(s) | Rôle architectural clé |
|---|---|---|---|
| **`C1`** | Racine `$GRAVITY_HOME` | `gravity` -> 4 plugins | Résolution hiérarchique, écritures atomiques, rejet symlinks/jonctions |
| **`C2`** | `config/module.json` v1 | 4 plugins -> `gravity` (`init_env`, `validate`) | Schéma déclaratif intégrant `SPI-1`, `SPI-2`, `SPI-3` |
| **`C3`** | `plugin/plugin.json` | 4 plugins -> Antigravity / `validator_core` | 9 champs obligatoires, SemVer == `CHANGELOG.md`, 3 `suggestedPrompts` |
| **`C4`** | `core/modules.json` | `gravity` (`init_env`) -> `gravity_dashboard`, `SPI-2` | Annuaire atomique des modules, `plugin_dir`, `dashboard`, `capture_policy` |
| **`C5`** | `core/sources.json` | `*/install.py`, `updater.py` -> `/gravity update` | Provenance Git locale des dépôts installés (exclu des exports ZIP) |
| **`C6`** | `architect/ateliers.json` | `gravity-architect` -> fournisseur `SPI-1` `architect` | Registre MRU (max `20`) des ateliers suivis |
| **`C7`** | Télémétrie `metrics/` | `gravity-metrics` -> fournisseur `SPI-1` `metrics` | `session_meta.json`, `active_captures.json`, `history.jsonl` atomique |
| **`C8`** | État live `workflow/` | `gravity-workflow` -> `SPI-1` `workflow` & `live_progress.py` | `live_state.json` (`0/0` par défaut), `runs.jsonl`, `profile.json` |
| **`C9`** | `wave_plan_v1` | `gravity-architect` (`waves.py`) -> `swarm_wave` / `wave_runner` | Plan de vague JSON validé (`Spec source` + DAG + `<= 5` fichiers code) |
| **`C10`** | Layout `gravity-workshop` | `gravity-workshop` -> `gravity-architect`, `audits_reader.py` | Isolation stricte `audits/code/` vs `audits/agents/` + budgets Hot |
| **`C11`** | CLI `install.py` (11 flags) | 4 `*/install.py` -> `ecosystem_install.py` | Interface homogène portée par `_shared.installer_core` |
| **`C12`** | Hooks & `"python3"` | 4 `hooks.json` / `mcp_config.json` -> `validator_core` | Source `"python3"`, réécriture Windows `--fix-python-cmd`, fail-closed |
| **`SPI-1`..`SPI-4`** | Bus & socle découplés | `gravity_shared` + 4 plugins | Élimine `~3 900` L de couplage providers, regexes `/gravity-architect`, lecture directe `history.jsonl` et `~8 683` L dupliquées |

- **Isolation sans régression :** si un plugin compagnon est absent ou n'expose pas `dashboard.provider_script`, `spi.py` replie sur `generic_provider.py` (`C2`) sans faire planter la boucle JSON-RPC de `gravity_dashboard`.
- **Sécurité d'exécution sous-processus :** `spi.py` et `metrics_actions.py` valident l'existence du script dans `plugin_dir` (rejetant tout symlink/jonction via `_shared.path_safety`), vérifient les identifiants cibles par expression régulière stricte et invoquent `subprocess.run(..., shell=False, timeout=15|20)`.
- **Uniformité des verrous et écritures (`SPI-4`) :** l'élimination des verrous défaillants de `history.py` et `lifecycle.py` garantit qu'aucune écriture de télémétrie ni émission de signal `SPI-3` ne contourne `TimeoutError` sous Windows (`msvcrt.locking`) ou POSIX (`fcntl.flock`).

---

## 3. Pipeline des hooks Antigravity et portabilité Windows/Linux (`C12`)

Les 4 plugins partagent la primitive `_shared.hook_runtime` (`configure_utf8_stdio` contre `cp1252`, `read_stdin_text` avec timeout borné, `emit_json`, normalisation des commandes et détection `invocationNum`). Dans les manifestes sources (`hooks.json`, `mcp_config.json`), l'interpréteur reste `"python3"` ; l'installeur réécrit automatiquement la copie installée sous Windows via `validator_core --fix-python-cmd` (`has_real_python3()`).

```mermaid
flowchart TB
    IN["Entree Antigravity Hook (stdin JSON + invocationNum)"] --> HR["_shared.hook_runtime: configure_utf8_stdio() + read_stdin_text()"]

    HR --> PRE_INV{"Type = PreInvocation ?"}
    PRE_INV -->|"/gravity nu (inv=0)"| G_OV["gravity: overview RO -&gt; terminate (0 token LLM)"]
    PRE_INV -->|"/gravity-architect nu (inv=0)"| A_ST["architect: atelier_status RO -&gt; terminate (0 token LLM)"]
    PRE_INV -->|"/gravity-metrics start|stop|record|pending"| M_ACT["metrics: capture/collecte + SYSTEM_MESSAGE -&gt; open_gravity_dashboard"]
    PRE_INV -->|"autre commande + SPI-2 capture_policy"| M_CAP["metrics: auto-start capture idempotent ou passthrough vide"]
    PRE_INV -->|"JSON invalide / hors scope"| PASS_PI["emit objet vide exit 0 (passthrough LLM)"]

    HR --> S_START{"Type = SessionStart ? (desactive hooks.json)"}
    S_START -->|"gravity-workflow (enabled: false)"| WF_CAV["session_start_caveman (preserve): profile.json -&gt; /caveman"]
    S_START -->|"gravity-metrics (enabled: false)"| MET_SM["session_start_metrics (preserve): map cid -&gt; (cwd, project) hors worktree"]

    HR --> PRE_TOOL{"Type = PreToolUse (17 outils) ?"}
    PRE_TOOL -->|"evaluate(policy/*)"| PT_CHK["secrets + shell destructeur + self-edit harnais + AST python_ast*.py + inline_scripts/js_eval/stdin_inspect"]
    PT_CHK -->|"conforme"| ALLOW["decision = allow (exit 0)"]
    PT_CHK -->|"interdit"| DENY["decision = deny (exit 0)"]
    PT_CHK -->|"ambigu / stdin vide / JSON invalide / exception"| FASK["decision = force_ask (exit 0, FAIL-CLOSED)"]

    HR --> POST_TOOL{"Type = PostToolUse ?"}
    POST_TOOL -->|"fichier hors .agents/"| FMT["ruff / black / prettier si presents -&gt; emit objet vide exit 0"]

    HR --> STOP_H{"Type = Stop ?"}
    STOP_H -->|"gravity-workflow"| LOG_EVO["runs.jsonl (_shared.file_lock) + evo_engine lit SPI-3 -&gt; suggested_profile consultatif"]

    subgraph WIN_PORT["Portabilite installation Windows (--fix-python-cmd)"]
        SRC_H["Source hooks.json / mcp_config.json: command = 'python3'"] --> INST_STEP["_shared.installer_core copie vers cible"]
        INST_STEP --> PROBE{"has_real_python3() ?"}
        PROBE -->|"Non (Store stub Windows)"| REWRITE["--fix-python-cmd -&gt; sys.executable / python / py -3"]
        PROBE -->|"Oui (Linux / Python3 reel)"| KEEP["Conserve 'python3'"]
        REWRITE --> VAL_ST["validate.py --strict (rollback si echec)"]
        KEEP --> VAL_ST
    end
```

### Invariants de sécurité et de résilience des hooks

1. **Fail-closed asymétrique maîtrisé :** `PreToolUse` retourne `force_ask` (jamais `allow` ni code de sortie non nul) sur toute anomalie (`EC-2`), tandis que `PreInvocation`, `SessionStart` *(désactivés `"enabled": false`)*, `PostToolUse` et `Stop` retournent `{}` sortie `0` en erreur afin de ne jamais bloquer le tour conversationnel.
2. **Auto-clarté obligatoire :** même lorsque Caveman (`lite`/`full`/`ultra`) est actif via `/caveman` (`SessionStart` désactivé `"enabled": false`), les alertes `PreToolUse`, demandes de confirmation irréversible et phases `/grill-me` / `ask_question` basculent automatiquement en prose complète claire.
3. **Décomposition sous `< 800` L :** `python_ast.py` (`1 976` L FAIL -> 8 modules `< 650` L : `python_ast`, `_eval`, `_imports`, `_readonly`, `_state`, `_flow`, `_cands`, `_calls`) et `inline_scripts.py` (`1 379` L -> `js_eval.py` + `stdin_inspect.py` + `inline_scripts.py`) conservent 100 % de la couverture AST des 17 outils.

---

## 4. Flux Vagues, Worktrees, Confinement Snap et Audit Phase 4

Ce diagramme couvre le cycle complet en 4 phases (`Conception -> Planification -> Production -> Validation`) décrit dans la [Famille 3 de `02-userflows.md`](02-userflows.md#famille-3--cycle-de-vie-multi-dépôts-conception---planification---production---validation), incluant le moteur `/swarm` par défaut, l'option `wave_runner.py`, le repli Snap Linux (`EC-6`), la revue à froid et l'audit parallèle strict (`EC-1`, `EC-3`).

```mermaid
sequenceDiagram
    autonumber
    actor Human as Proprietaire humain
    participant Orch as Orchestrateur (gravity-workshop seul)
    participant Arch as gravity-architect (waves.py)
    participant WF as gravity-workflow (swarm_wave / wave_runner)
    participant WT as Worktree detache (~/gravity-worktrees sous Snap)
    participant Rev as Reviewer a froid (/swarm, 0 fork)
    participant Eco as gravity (audit_ecosystem + ecosystem_install)

    Note over Human,Orch: Phase 1 — Conception
    Orch->>Arch: sync_tracking.py --offline --print-delta
    Orch->>Human: /grill-me / ask_question (decisions figees)
    Orch->>Orch: Redige specs/YYYY-MM-DD-&lt;slug&gt;.md (SPEC-*, validated)

    Note over Orch,Arch: Phase 2 — Planification
    Orch->>Orch: Redige tasks/YYYY-MM-DD-wN-&lt;repo&gt;-&lt;slug&gt;.md (TASK-*, Spec source, &lt;=5 code, ::/~L)
    Orch->>Arch: waves.py --check-waves --workspace .
    alt Spec source invalide, cycle DAG, &gt;5 fichiers, collision ou &gt;1 tache/depot/vague
        Arch-->>Orch: FAIL-CLOSED exit 1 (aucun export wave_plan_v1)
    else DAG et traçabilite R2 valides
        Arch-->>Orch: PASS exit 0
    end
    Orch->>Human: 1 unique checkpoint humain (RequestFeedback=True)
    Human-->>Orch: Approbation plan de vagues

    Note over Orch,Rev: Phase 3 — Production (vague par vague)
    loop Pour chaque vague N
        Orch->>Arch: waves.py --export-wave N --out waveN.json
        Arch-->>Orch: wave_plan_v1 (C9)
        Orch->>WF: swarm_wave.py prepare --wave-plan waveN.json
        WF->>WF: EC-6 Snap Linux ? Si oui -&gt; ~/gravity-worktrees ($GRAVITY_WORKTREE_BASE)
        WF->>WT: git worktree add (detache depuis branche attendue)
        WF-->>Orch: briefs builder (&lt;=700 car., directive Caveman)
        Orch->>WT: Builder /swarm modifie code + tests + CHANGELOG.md + validate --strict + unittest
        Orch->>WF: swarm_wave.py diff --state s.json (git add -N selectif + .patch)
        Orch->>Rev: Audit a froid .patch + plan_file (Preuve ou Silence)
        alt Verdict FAIL (BLOCKER / MAJOR)
            Rev-->>Orch: Rejet motive -&gt; max 1 passe remediation
        else Verdict PASS
            Rev-->>Orch: Validation prouvee
            Orch->>WF: swarm_wave.py apply + cleanup (try/finally protege)
            Orch->>Orch: git commit [TASK-...] sur branche de travail
        end
    end

    Note over Orch,Eco: Phase 4 — Validation &amp; Cloture
    Orch->>Eco: sync_shared.py --check
    Orch->>Eco: audit_ecosystem.py --verify-parallel --strict (max_workers=4, 300s)
    alt Echec test, monolithe, BOM/LF, SHA-256 ou agy Snap
        Eco-->>Orch: FAIL exit 1 (blocage avant push/reinstall)
    else Tous controles verts (0 FAIL)
        Eco-->>Orch: PASS exit 0
        Orch->>Orch: git push origin &lt;branche&gt; (jamais --force)
        Orch->>Eco: ecosystem_install.py --update --strict + audit_ecosystem.py --check-installed
        Orch->>Arch: Archive specs/ &amp; tasks/ (done) + sync_tracking.py --ack-editorial
        Orch->>Human: Demande accord explicite pour merge -&gt; main + tag vX.Y.Z
    end
```

### Mécanismes critiques de fiabilité en production

- **Garde Snap `/snap/bin/agy` (`EC-6`) :** sous Linux, si `/snap/bin/agy` est détecté, `worktree_ops.py` et `swarm_wave.py` évitent `~/.gemini/...` au profit de `~/gravity-worktrees` (`$GRAVITY_WORKTREE_BASE`), et `validator_core` / `audit_checks.py` copient temporairement `plugin/` hors dotdir caché pour exécuter `agy plugin validate ./plugin --strict` avant nettoyage en `finally`.
- **Nettoyage protégé :** `cleanup_worktree_best_effort` refuse catégoriquement toute suppression ciblant la racine du workspace, `.git`, `.agents` ou `plugin/`.
- **Réinstallation différée en Phase 4 :** aucune installation locale intermédiaire n'a lieu entre les vagues afin d'éviter la désynchronisation entre le dépôt de travail et `~/.gemini/config/plugins/`.

---

## 5. Chaîne de traçabilité PM (`SPEC-*` -> `TASK-*` -> Code -> Audit -> Archive)

Ce flux illustre comment les **6 portes déterministes anti-dérive R2** (détaillées dans [`05-gouvernance-pm-et-plan-execution.md`](05-gouvernance-pm-et-plan-execution.md#2-les-6-portes-déterministes-anti-dérive-ia-r2)) empêchent l'IA de coder hors spécification ou de laisser des artefacts incohérents.

```mermaid
flowchart LR
    REQ["Exigences R1-R4 &amp; AC-1..AC-6 + Dossier 00..05"] --> SPEC["specs/YYYY-MM-DD-&lt;slug&gt;.md (SPEC-*, status=validated)"]
    SPEC -->|"reference obligatoire"| TASK["tasks/YYYY-MM-DD-wN-&lt;repo&gt;-&lt;slug&gt;.md (TASK-*, Spec ID, Spec source, AC, &lt;=5 code, ::/~L)"]
    TASK --> GATE1{"Porte 1 &amp; 2: waves.py --check-waves"}
    GATE1 -->|"Rejet si Spec != validated, &gt;5 fichiers, collision ou sans ::/~L"| BLOCK["Blocage fail-closed (exit 1)"]
    GATE1 -->|"Valide"| WPLAN["wave_plan_v1 JSON"]
    WPLAN -->|"Porte 3: workspace unique gravity-workshop"| PROD["Worktree isole: Code + Tests + CHANGELOG.md"]
    PROD -->|"Porte 4: commit Conventional"| CMT["Commit trace [TASK-...] / SPEC-..."]
    CMT --> COLD{"Porte 5a: Reviewer a froid (Preuve ou Silence)"}
    COLD -->|"FAIL"| PROD
    COLD -->|"PASS"| AUDIT{"Porte 5b: audit_ecosystem.py --verify-parallel --strict &amp; --check-installed"}
    AUDIT -->|"0 FAIL, 0 monolithe &gt;1500L, &lt;800L cible, 100% stdlib"| ARCHIVE["Archive specs/archive/ + tasks/archive/ (done)"]
    ARCHIVE --> SYNC["sync_tracking.py --ack-editorial + cli.py record --update"]
    SYNC -->|"Porte 6: accord humain explicite"| REL["Merge -&gt; main + Tag SemVer vX.Y.Z"]
```

### Boucle de fermeture sans tâche orpheline (`AUD-05-09`)

1. Avant toute écriture de code, `waves.py --check-waves` vérifie que chaque tâche pointe vers une `SPEC-*` au statut `validated` et couvre explicitement ses critères d'acceptation.
2. Après clôture, `atelier_status.py` et `audit_ecosystem.py` contrôlent qu'aucune tâche restée au statut `ready` ne référence des commits ou ancres déjà fusionnés et archivés (`AUD-05-09`), éliminant les reliquats bloquants entre jalons.
