# Antigravity CLI — Extrait officiel des dernières releases

- **Source officielle :** https://antigravity.google/docs/changelog.md
- **Synchronisé le :** `2026-11-24T17:43:49+01:00`
- **Dernière version :** `v1.5.15`
- **Versions archivées (5) :** v1.5.15, v1.5.14, v1.5.13, v1.5.12, v1.5.11

---

### [v1.5.15](/releases?tab=cli&version=1.5.15 "View release 1.5.15")

Latest

November 23, 2026

### Auto-compaction threshold controls, Remote Control UI refinements, and ACP session fixes.

Antigravity CLI 1.5.15 adds customizable auto-compaction thresholds across eligible models, updates default Orchestrator thinking effort and conversation retention policies, refines the Remote Control browser view and Tokyo Night color scheme, and resolves multiple issues with ACP session handling, `/config` rendering warnings, and `/btw` side questions.

**Improvements:**

*   Added an auto-compaction threshold row under the capacity header in `/context`, and updated `AGY_CLI_AUTO_COMPACT_OVERRIDE` to support all eligible models: pass a token count (`700000`), a `K` or `M` shorthand (`800K`, `0.5M`), or a percentage (`80%`) up to the model's context window to set when conversations compact, and see the active override in `/context` and `/model`.
*   Improved text contrast in the `tokyo night` color scheme so expanded thoughts, tool output, and dimmed hints stand apart from agent responses while staying easy to read.
*   Improved the project picker on the home screen and new-conversation panes of the Remote Control browser view: it now shows a flat, scrollable list of projects sorted by recency instead of a three-item `Recent` group and nested submenus, and when remote environments are available, places the `This Computer` / `Remote` picker ahead of the project picker to filter projects by environment, remember your last-used project in each one, and open local GitHub projects remotely from `Clone from This Computer`.
*   Improved the queued-messages card in the Remote Control browser view when the agent's main turn has finished but background work is still holding the queue: instead of `Sends after agent finishes working`, the header now shows `Waiting on ...` with the active subagent count and up to two non-daemon background task or timer titles, while daemon tasks such as dev servers don't hold the queue and `Send Now` still sends right away.
*   Improved permission prompts in the Remote Control browser view by bolding the target folder path, command pattern, or domain in "always allow" option labels, updating live when you edit the target, so the scope a rule grants stands out at a glance.
*   Changed the default thinking `Effort` for the `Orchestrator` row's `Planner` and `Executor` roles in `/model` to `high` when available (falling back to the model family's highest offered level otherwise); previously unset roles and newly selected model families defaulted to the family's highest level, such as `xhigh` or `max`. Your saved `"orchestrator"` choices in `settings.json` are unchanged.
*   Changed local conversation storage to keep all saved conversations in `~/.gemini/antigravity-cli/conversations` by default; previously the CLI pruned older saved conversations beyond the `500` most recent at startup.

**Fixes:**

*   Fixed `/btw` side questions in conversations using `Orchestrator` dropping plan-and-execute instead of inheriting your configured `Planner` and `Executor` models and thinking `Effort`.
*   Fixed `/config` showing a false `⚠ terminal does not support alt screen` warning under `Rendering Mode` in Windows PowerShell and Command Prompt consoles when `TERM` is unset.
*   Fixed `/config` running `Rendering Mode` warnings (such as `⚠ alt screen unavailable - run ssh -t`) into the setting description in dim text, saying `terminal "unknown"` when the terminal name is unavailable, and cutting off multi-line setting descriptions past three lines.
*   Fixed `agy acp` replying to `session/load` before finishing history replay (or cutting off replay after 2 seconds on long conversations), dropping active permission or question prompts when attaching to a running session, and returning JSON-RPC error `-32603` instead of `-32002` when a session ID does not exist.
*   Fixed `agy acp` skipping leading slash commands or skills (such as `/plan` or `/compact`) when the editor attached files, selections, images, or links ahead of the prompt text, dropping empty (`0`\-byte) attached files, and treating web URLs or line-range resource links as local file paths.
*   Fixed `agy acp` ending a `session/prompt` turn as soon as the agent's initial reply finished while non-daemon background tasks or subagents were still running; the turn now stays open across background wake-ups until that work finishes and reports the combined token usage, while daemon tasks such as dev servers still let the turn end right away.
*   Fixed `agy acp` leaving in-progress tool calls stuck open in the editor when a turn is interrupted or canceled with `session/cancel`, and omitting error messages on failed tool calls that produced no command or diff output.
*   Fixed splitting a terminal tab in the side panel of the Remote Control browser view reloading the terminal and losing its scroll position and focus, kept the oldest pane as the group's lead pane and tab title when new split panes are added, and moved off an exited terminal tab when another terminal opened at the same time.
*   Fixed the keyboard- and screen-reader-focusable `Load older messages` pill at the top of long conversations in the Remote Control browser view clipping against the mobile title bar, scrolling back to the bottom of the chat when focused or clicked, and letting `Esc` close an enclosing mobile drawer instead of dismissing the pill.

---

### [v1.5.14](/releases?tab=cli&version=1.5.14 "View release 1.5.14")

November 21, 2026

### Live thinking stream, swarm board overview, remote plan mode, and Orchestrator model controls

Antigravity CLI 1.5.14 adds `/thinking` for live thinking streaming, a live `Overview` section in `/swarm board`, `plan` mode for `--remote-agent` sessions, and configurable `Planner` and `Executor` models for the Orchestrator, alongside security and stability fixes.

**Improvements:**

*   Added `/thinking` (`/thinking [on|off]`, saved as `"showThinking"` in `settings.json` and off by default) to stream the model's full thinking live in the transcript while it thinks and keep finished thoughts expanded without pressing `Ctrl+O`.
*   Added a live `Overview` section to `/swarm board` on terminals at least 28 rows tall, showing the swarm's goal, overall task progress (`Overview · N of M tasks done` and any blocked count), and up to six workstream threads with status indicators for which workers are working, in review, waiting on a peer, failed, or done.
*   Added `plan` mode to `--remote-agent` sessions, so a remote agent can research and write a plan for your review before editing files or running commands: switch to it with `Shift+Tab`, start in it with `--mode plan`, or choose `plan` under `Agent Mode` on the `Remote Agent` tab of `/config`.
*   Added an `Agent Mode` setting (`default`, `accept-edits`, and `plan`) to the `Remote Agent` tab of `/config` in `--remote-agent` sessions: choosing a mode saves it as your default for new remote sessions and updates the current conversation, while `Shift+Tab` switches modes for the session without changing your saved default and `--mode` overrides a resumed conversation's saved mode.
*   Added a `Switch to RTL text direction` button to the header of Markdown (`.md`, `.markdown`) and `.txt` file tabs in the side panel of the Remote Control browser view, so right-to-left prose renders cleanly without paragraphs that start with English words snapping left, while code blocks and line numbers stay left-to-right.
*   Improved the `Orchestrator` row in `/model` on consumer plans in local sessions so you can pick both its `Planner` and `Executor` models and each one's thinking `Effort` (saved under `"orchestrator"` in `settings.json` and `--settings`): press `Tab` or `Shift+Tab` to move between `Planner`, `Executor`, and their `Effort` sliders, use `←` and `→` to change the focused choice, and see the active planner next to `Orchestrator` in the status line.
*   Improved expanded tool groups in `medium` verbosity: expanding a group with `Ctrl+O` or by clicking now keeps the summary header's colors, including red status markers on failed runs, instead of dimming it to gray, and indents the expanded tool calls behind a `│` gutter.
*   Improved permission prompts for creating or editing a file outside the workspace in the Remote Control browser view: the "always allow" options now suggest the enclosing repository or project folder (or the parent folder when there is none) instead of only that single file, while sensitive files such as `.env` or SSH keys and broad folders such as your home directory or `/tmp` stay limited to the exact file, and editing the target path in the prompt overrides the suggestion.
*   Improved turns that launch several subagents in a row in the Remote Control browser view: consecutive subagent launches now collapse into a single `Started N subagents` row (`Starting N subagents` while launching) that you can expand to see and open each subagent.
*   Changed Auto mode (the default `Agent Mode`) to allow reading files outside the workspace without asking for approval; previously Auto mode prompted before reading outside the workspace unless `Non-Workspace Access` was turned on in `/config`. Writing or editing files outside the workspace still asks for approval, and your `ask` and `deny` permission rules, protected configuration files such as `mcp_config.json`, other projects' conversations, and organization policies requiring outside-workspace file review still apply.

**Fixes:**

*   Fixed a security issue on Windows where network (UNC), device, and NT object paths in workspace permission rules, `@` file mentions, plugins, `sidecars.json`, and custom agents could trigger a lookup that sent Windows credentials to a remote host; those paths are now rejected without being accessed.
*   Fixed model responses that error out, are canceled, or are cut off partway through running partial tool calls from the incomplete response or resending that broken attempt on retry, which could make later turns fail with thinking-signature validation errors.
*   Fixed wide Markdown tables in agent responses cutting off column headers with `…` and squeezing text columns until words broke mid-word on narrow terminals; headers now wrap and columns are sized to keep words intact while breaking long paths and URLs.
*   Fixed `/plugin`, `agy plugin list`, `agy plugin enable`, and `agy plugin install` listing the wrong skills, subagents, MCP servers, and hooks for plugins whose `plugin.json` declares an Agent Plugins `$schema` (such as reading `mcp_config.json` instead of `mcp.json` or reporting `hooks.json` as hooks named `$schema` and `hooks`), and fixed the `agy plugin install` summary cutting off subagent names at a `.`.
*   Fixed `agy plugin install <plugin>@<marketplace>` failing with `unknown marketplace` when you connect with a `GEMINI_API_KEY` instead of a saved sign-in.
*   Fixed plugin suggestions in agent responses telling you `The <id> plugin needs you to sign in. Open /plugin to sign in.` with a raw marketplace catalog ID even when the plugin was not installed; they now say `Open /plugin to install or sign in to this plugin.`
*   Fixed the status line permanently showing a red `AI: Out of credits` warning when AI credits are enabled and your credit balance is `0`, even while normal model quota is still available; the status line now shows AI credits only when you have a positive balance.
*   Fixed `--remote-agent` sessions offering local-only and custom models that remote agents cannot run, and showing an unexplained error when a model is unavailable remotely: `/model` now marks models that remote agents don't support as `not available for remote agents` and omits local custom models, and requests with an unsupported model report `<model> isn't available for remote conversations yet. Choose another model and try again.`
*   Fixed pressing `Esc` right after submitting a message, while the CLI already showed `esc to cancel` during pre-send checks, failing to stop the message from being sent and running a full agent turn; canceling in that window now aborts the send and shows `Message not sent: canceled before it was sent`.
*   Fixed pressing `Esc` to cancel a turn while it is still tearing down clearing the `Interrupted` status hint and rejecting an immediate follow-up message with `executor has not processed the previous input yet`; the `Interrupted` hint now stays visible and follow-up messages queue until cancellation finishes.
*   Fixed command hooks in `hooks.json` on Linux and macOS leaving child processes running in the background after a hook times out or is canceled; stopping a hook now terminates its entire process group.
*   Fixed `run_workflow` failing with `workflow syntax error: 'return' outside function` when a Python workflow script ends with a top-level `return` statement; a trailing `return` is now evaluated as the workflow's result.
*   Fixed pressing `Stop` right after submitting a follow-up message in the Remote Control browser view, before the message finished sending, dropping your message; it is now put back in the message box with its `@` mentions, attachments, and review comments, after anything new you've started typing.
*   Fixed clicking `Send Now` on a queued message in the Remote Control browser view clearing or overwriting a draft, attachments, or review comments you were typing in the message box, and kept multiple `Send Now` clicks in order.
*   Fixed inline comments added to code and other non-Markdown artifacts in the side panel of the Remote Control browser view leaving the `Review` button at zero comments, missing comment-count badges in the sidebar and Overview Panel, and splitting into separate pills when you click `Proceed`.
*   Fixed the message box in the Remote Control browser view on iPhone either sliding behind the on-screen keyboard or floating with a blank gap above it in conversations, on the home screen, and in side-panel drawers such as subagent tabs.

---

### [v1.5.13](/releases?tab=cli&version=1.5.13 "View release 1.5.13")

November 19, 2026

### Gemini 4 Neon support, column-aware table selection, faster multi-step tasks, and ACP fixes.

Antigravity CLI 1.5.13 adds support for Gemini 4 Neon via ADC and enterprise model gateways, introduces column-aware mouse selection for Markdown tables, and speeds up multi-step agent tasks by batching independent operations. This release also resolves several issues across custom model configurations, non-QWERTY keyboard shortcuts, ACP editor integrations, and the Remote Control browser view.

**Improvements:**

*   Added Gemini 4 Neon (Low, Medium, High, and XHigh) to `/model` and `--model` when you sign in with Application Default Credentials (`AGY_ADC_AUTH`), and added support for Gemini 4 Neon through an enterprise model gateway.
*   Improved mouse selection in Markdown tables in the `full screen (altscreen)` rendering mode and the artifact viewer: a drag that starts in a table now follows its columns, so you copy only the text of the column you drag in, or whole cells separated by tabs when you drag across columns, instead of the borders and the text of neighboring columns.
*   Improved how the agent works through multi-step tasks: it now runs independent searches, file reads, and edits together in one step and chains related shell commands into a single command, so tasks take fewer turns.

**Fixes:**

*   Fixed custom models in `settings.json` ignoring `modelFeatures` flags set to `false`, such as `supportsThinking` and `supportsToolCalls`, so the CLI no longer requests thinking or tool calls from a model you've marked as not supporting them.
*   Fixed agents starting a swarm on their own when you hadn't typed `/swarm`, which can use far more of your quota than a single agent; the swarm skill is no longer offered to the agent, and `/swarm` works as before.
*   Fixed `Ctrl` and `Alt` shortcuts, such as `Ctrl+C` and `Ctrl+D`, acting as a different key on non-QWERTY keyboard layouts like Neo2, Dvorak, AZERTY, or German QWERTZ in terminals such as Ghostty; shortcuts now follow your keyboard layout.
*   Fixed `Enter` adding a new line instead of running the command in `!` shell mode when Vim mode is on.
*   Fixed `agy update` on Android (Termux) failing with a `directory /apex/com.android.runtime/bin is not fully accessible` error.
*   Fixed the `/config` hint for the `Send Immediately` option of `Queued Messages`, which said it interrupts the agent; it now says your message joins the current turn and the agent reads it after its current step.
*   Fixed the `status` of `--output-format json` and `stream-json` results reading `ERROR`, with the error of a failed attempt, for runs that succeeded after the CLI retried a model request; they now report `SUCCESS`.
*   Fixed `agy acp` running the agent's shell commands in the directory the editor launched it from, such as your home directory, instead of the session's project folder.
*   Fixed `agy acp` ignoring the file contents an editor attaches to a prompt, such as a file with unsaved changes in Zed; the agent now sees the editor's copy instead of the last saved version on disk.
*   Fixed model pickers in editors connected through `agy acp`, such as Zed and JetBrains AI Chat, showing internal `MODEL_PLACEHOLDER_...` IDs and several rows with the same name when you use an enterprise model gateway; each model is now listed once under its model ID, and models that share a name show their ID next to it.
*   Fixed `agy acp` showing an `API error (attempt N)` message in the editor's chat each time the CLI retried a model request, even when the retry succeeded; retries are now silent, as in the terminal, and the chat shows an error only when every retry fails.
*   Fixed the built-in `/antigravity-guide` skill reading a redirect notice instead of the page when the agent looked up the Antigravity docs or changelog to answer your questions, such as what's new in the latest release.
*   Fixed the Remote Control browser view jumping when you answer a permission prompt; the conversation now stays where you were reading instead of sliding down as the prompt closes.
*   Fixed permission prompts in the Remote Control browser view resetting after a brief connection drop, which lost the option you had picked, your edits to the command or path, and anything you had typed for the `No` option.

---

### [v1.5.12](/releases?tab=cli&version=1.5.12 "View release 1.5.12")

November 19, 2026

### Remote Control split view, Gemini 4 Neon API key support, and faster conversation forking.

Antigravity CLI 1.5.12 introduces split view in the Remote Control browser view, adds Gemini 4 Neon support when connecting with a `GEMINI_API_KEY`, improves `/fork` speed for large conversations, and resolves several network retry, rendering, and Remote Control bugs.

**Improvements:**

*   Added split view to the Remote Control browser view, so you can keep several conversations open side by side: choose `Split Right` or `Split Down` from the `Split` submenu of a conversation's menu in the sidebar or of the ⋮ menu in its title bar (not available on phones).
*   Added Gemini 4 Neon (Low, Medium, High, and XHigh) to `/model` and `--model` when you connect with a `GEMINI_API_KEY`.
*   Added a scroll position indicator to the `full screen (altscreen)` rendering mode: while you're scrolled up, the line above the prompt shows how much of the conversation is below what you're reading, such as `↓ 25 lines · 2 turns`.
*   Improved Markdown headings in agent responses and artifacts, which now show only their text, set apart by bold, italic, or underline, instead of starting with `##` to `######` markers that looked like Markdown that failed to render.
*   Improved `/fork` for conversations whose artifact folder has grown large, for example after the agent cloned a repository or kept build output in `scratch/`: the fork now leaves those files with the original conversation and points the forked agent to them instead of copying every file, so forking takes seconds instead of up to an hour, and deleting the original conversation also deletes those files.
*   Improved scrolling back through a long conversation in the Remote Control browser view: `Loading older messages…` now shows while earlier messages load, and if they fail to load, `Couldn't load older messages · Retry` lets you try again instead of the view retrying silently every time you scroll up.
*   Improved Auto mode's review of commands that would leave the terminal sandbox so it decides faster, times out less often, and asks you to approve safe commands less often: when the review runs on Gemini 4 Hydrogen, it now uses medium instead of high thinking.

**Fixes:**

*   Fixed agent turns stopping with an error after a brief connection problem, such as a connection the server reset, a model response that broke off partway through, or the network not being ready yet right after your computer wakes from sleep; the CLI now retries these requests automatically.
*   Fixed Remote Control, `--remote-agent`, and voice dictation being offered when you connect with a `GEMINI_API_KEY`, where they could only fail, for example with a Remote Control link that never connected: `--remote-control` and `--remote-agent` now exit with code 2 at launch, and `/remote-control`, `/voice`, and `/record` are left out of autocomplete and `/help` and explain that they aren't available with a Gemini API key.
*   Fixed the status line showing a red `AI: Out of credits` when you connect with a `GEMINI_API_KEY` and AI credits are turned on in your settings; API keys don't use AI credits, so that status and the `Use AI Credits` setting in `/config` no longer appear.
*   Fixed copying a long prompt with the mouse in the `full screen (altscreen)` rendering mode putting a line break wherever the prompt wrapped on screen; a prompt you sent, or the text in the prompt box, now copies as you typed it.
*   Fixed bold text next to Chinese, Japanese, or Korean text showing its `**` markers when the bold part starts or ends with punctuation, such as `**注意：**这里`.
*   Fixed the Remote Control browser view crashing on a conversation that contains `@` mentions pasted back from a Markdown export, such as Google Docs' Copy as Markdown; such mentions now paste as plain text, and affected conversations open normally again.
*   Fixed pressing `Enter` in the Remote Control browser view sending your message while the send button was disabled, such as before an attachment finished uploading or while the conversation was still loading; `Enter` now waits until you can send, and your draft stays in the message box.

---

Model launch·November 18, 2026

### Gemini 4 Neon

Gemini 4 Neon is now available on Google AI Ultra, Google AI Pro, and Gemini Enterprise, and it's the default model if you haven't chosen one, with four thinking levels and Orchestrator (Neon) for planning with Gemini 4 Neon and implementing with Gemini 4 Hydrogen.

[ Read on the Antigravity blog](/blog/gemini-4-neon-in-google-antigravity)

---

### [v1.5.11](/releases?tab=cli&version=1.5.11 "View release 1.5.11")

November 18, 2026

### Drag-to-mention subagents, native Vim undo behavior, and remote plugin validation

This release introduces drag-to-mention for subagent tabs in the Remote Control browser view, refines Vim mode undo behavior, and expands `agy plugin validate` to support `.zip` files and GitHub URLs, alongside fixes for API key quota commands, UTF-8 BOM plugin manifests, and large file uploads.

**Improvements:**

*   Added dragging a subagent's tab from the side panel into the message box in the Remote Control browser view, which adds an `@` mention of that subagent's conversation to your message.
*   Improved undo in Vim mode to work like Vim: `u` now undoes one command at a time instead of grouping edits made close together, a change that enters Insert mode, such as `cw` or `o`, undoes together with everything you typed before `Esc`, and undoing or redoing an operator such as `dd` or `diw` puts the cursor at the start of the changed text.
*   Improved `agy plugin validate` so you can check a plugin before you install it: besides a local folder, it now accepts a plugin `.zip` file, an `https://` link to one, or a GitHub repository URL, using `https://github.com/<owner>/<repo>/tree/<branch>/<path>` for a plugin in a subfolder.
*   Changed file and artifact tabs in the side panel of the Remote Control browser view to open with their sidebar closed, so the file or artifact gets the panel's full width; previously the file tree or artifact list opened on its own whenever the panel was wide enough, and you can still open it with `Toggle sidebar` in the tab's header.

**Fixes:**

*   Fixed `/usage`, `/quota`, and `/credits` loading forever or showing an empty quota when you connect with a `GEMINI_API_KEY`, which has no account quota to show; they are now left out of autocomplete and `/help`, running one explains why and points you to the key's usage in AI Studio, and in `-p` runs they exit with code 2.
*   Fixed plugins whose `plugin.json` starts with a UTF-8 byte order mark (BOM), as some Windows editors save it, not loading even though `agy plugin install` reported success, and `agy plugin validate` rejecting them.
*   Fixed files larger than a few megabytes, such as photos and videos, failing to upload when you attach them in the Remote Control browser view; attachments up to 20 MB now upload.
*   Fixed clicking a quote in one of your messages in the Remote Control browser view doing nothing when the quoted passage was too far back in a long conversation to have loaded yet; the view now loads that part of the conversation and scrolls to the passage.
*   Fixed installing the CLI printing routine progress messages as lines starting with `ERROR: logging before google.Init`, which made a successful install look like it had failed.
