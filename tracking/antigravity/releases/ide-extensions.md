# IDE Extensions — Extrait officiel des dernières releases

- **Source officielle :** https://antigravity.google/docs/changelog.md
- **Synchronisé le :** `2026-12-04T11:23:13+01:00`
- **Dernière version :** `v1.14.0`
- **Versions archivées (5) :** v1.14.0, v1.13.0, v1.12.0, v1.11.0, v1.10.0

---

VS CodeVisual StudioJetBrainsZedXcodeEclipse

[Extension docs→](/docs/ide/extensions/vscode)

### [v1.14.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

Latest

November 30, 2026

### Download Logs for Support, chat link detection, Ctrl+Enter send option, subagent grouping, and conversation scrolling fixes

Introduces a **Download Logs for Support** command, adds automatic link detection and an optional Ctrl+Enter send shortcut in chat, groups subagent launches, and resolves scrolling, queued message, inline diff, and rendering issues.

**Improvements:**

*   Download Logs for Support: Added an **Antigravity: Download Logs for Support** command that saves a redacted diagnostics archive locally, including chat interface logs.
*   Chat Link Detection: Added automatic linking of URLs typed or pasted into the chat input and shown in sent messages.
*   Send Message Shortcut: Added an optional setting to send messages with `Ctrl+Enter` / `Cmd+Enter` so `Enter` inserts a new line.
*   Older Message Loading: Added loading and error indicators, with a retry option, when loading earlier messages in long conversations.
*   Subagent Launch Grouping: Added a single collapsible row that groups consecutive subagent launches in the conversation.
*   Queued Message Status: Updated the queued messages card to show what a waiting message is blocked on, such as running tasks.

**Fixes:**

*   Provide Feedback Reliability: Fixed **Provide Feedback** sending a report without opening the feedback form while the extension reconnected.
*   Inline Diff Syntax Highlighting: Fixed inline diff reviews breaking syntax highlighting when agent edits touched multi-line comment or docstring boundaries.
*   Editor Comment Delivery: Fixed editor comments for the agent being dropped when the chat panel was opened after creating them.
*   Middle-Click Links: Fixed middle-clicking links and conversation pills in chat doing nothing.
*   Model Selection Persistence: Fixed the model selector showing **No Model Selected** after temporary connection errors.
*   Step Checklist Visibility: Fixed the agent's step checklist flickering or disappearing during long turns.
*   Conversation Scrolling: Fixed the conversation bouncing back down when scrolling up past the start of a long agent response.
*   Scroll Position After Approval: Fixed the conversation jumping after approving a command or permission request.
*   Input Method Typing: Fixed keys being ignored in the chat input after typing with an input method editor.
*   Quote Navigation: Fixed clicking quoted-text chips not jumping to the original passage in long conversations or math content.
*   Failed Response Cleanup: Fixed failed partial responses lingering after automatic retries and canceled responses continuing to animate.
*   Pasted Mention Links: Fixed the chat breaking when pasting prompts containing mention links escaped by external Markdown tools.
*   File Change Actions Layout: Fixed **Accept all** and **Reject all** buttons and file counts clipping in narrow sidebars.
*   Screen Reader Accessibility: Fixed duplicate link announcements and added screen reader announcements when copying content.
*   Stopped Follow-Up Recovery: Fixed follow-up messages being lost when generation was stopped right after sending them.
*   Queued Message Send Now: Fixed sending a queued message immediately clearing the chat input.
*   Permission Prompt Selections: Fixed permission prompts resetting a chosen scope or edited details after a connection refresh.
*   Question Card Formatting: Fixed text containing dollar signs in agent questions rendering as math formulas.
*   Math Rendering: Fixed labeled equations failing to render, shell variables displaying as math, and equations in subagent replies showing raw.
*   Voice Dictation Endings: Fixed the last spoken words being cut off when sending or stopping dictation immediately after speaking.
*   Code Copy Formatting: Fixed blank lines being dropped when copying from code blocks and raw Markdown views.
*   MCP Server Search: Fixed MCP server search results showing stale matches from earlier queries while typing.
*   Chat Header Menu: Fixed the chat header showing extra source control controls and missing **Settings** in its overflow menu.
*   Addressed other minor user interface issues.

---

Model launch·November 18, 2026

### Gemini 4 Neon

Gemini 4 Neon is now available on Google AI Ultra, Google AI Pro, and Gemini Enterprise, and it's the default model if you haven't chosen one, with four thinking levels and Orchestrator (Neon) for planning with Gemini 4 Neon and implementing with Gemini 4 Hydrogen.

[ Read on the Antigravity blog](/blog/gemini-4-neon-in-google-antigravity)

---

### [v1.13.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

November 16, 2026

### Keybinding scheme selector, standardized shortcuts, voice dictation, file attachments, and inline diff fixes

Introduces a keybinding scheme selector in **Shortcuts** settings with standardized commands and shortcuts, adds microphone voice dictation and Explorer file attachment actions, and resolves image download, inline diff, authentication, and layout issues.

**Improvements:**

*   Keybinding Scheme Selector: Added a **Shortcuts** settings page with **VS Code Default** and **Antigravity (AGY) Style** schemes and a native shortcuts link.
*   Standardized Commands & Shortcuts: Added keyboard shortcuts for conversation search, settings, model selection, history navigation, and canceling generation under consistent command titles.
*   Voice Dictation Support: Added microphone capture support in the chat input for dictating prompts directly inside the extension.
*   Context Menu Attachment: Added **Antigravity: Add to Antigravity Chat** to Explorer menus, editor tabs, and `Ctrl+L` / `Cmd+L` without a selection.
*   Proxy Certificate Fallback: Added fallback support for standard Node.js trusted certificate environment variables during extension sign-in and proxy connections.
*   Turn Navigation Shortcuts: Added keyboard shortcuts (`Ctrl+Alt+[` / `Ctrl+Alt+]` or `Cmd+Option+[` / `Cmd+Option+]`) to jump between conversation prompts.
*   Skill Pill Navigation: Updated skill pills so clicking a pill opens its definition file directly.

**Fixes:**

*   Chat File Drag-and-Drop: Fixed dragging and dropping local files, folders, and remote workspace items into chat.
*   Image & Diagram Downloads: Fixed downloading agent-generated images and diagrams from the chat preview modal.
*   Editor Find Shortcuts: Fixed `Alt+Enter` and `Option+Enter` shortcuts in the Find widget and terminal being intercepted during active chats.
*   Startup Connection Reliability: Fixed an issue where premature startup failure screens could appear while loading.
*   External File Reverts: Fixed inline diff reviews staying active and causing save conflicts after reverting files externally.
*   Background Inline Diffs: Fixed files with deletions opening as unsaved tabs when auto-opening edited files is disabled.
*   Auto-Open Edited Files: Fixed newly edited files not opening automatically when the auto-open files setting is enabled.
*   Integration Sign-In Links: Fixed authentication links for extensions and MCP servers failing to open in the system browser.
*   Subscription Selection Recovery: Fixed an issue where refreshing models could get stuck instead of reopening subscription selection.
*   Offline Sign-In Persistence: Fixed an issue where transient offline startups could sign out saved sessions.
*   Follow-Up Message Delivery: Fixed follow-up messages in new workspace conversations queuing instead of sending immediately.
*   Narrow Sidebar Layout: Fixed header controls, greeting text, and the chat input clipping in narrow sidebars.
*   Mention Menu Positioning: Fixed `@` and `/` suggestion menus clipping off-screen in top-docked new-conversation panels.
*   Question Input Drafts: Fixed custom text entered in single-select prompts clearing when switching between options.
*   Voice Permission Timeouts: Fixed voice capture hanging indefinitely when microphone permission prompts remain pending.
*   Voice Shortcut Focus: Fixed the voice dictation shortcut targeting the wrong input when comment boxes or side panes are open.
*   Screen Reader Accessibility: Fixed UI freezes on Markdown dividers and restored native link announcements for inline entities.
*   Addressed other minor user interface issues.

---

Model launch·November 12, 2026

### Gemini 4 Hydrogen

Gemini 4 Hydrogen brings fast, dependable coding and agentic execution across four reasoning effort levels, alongside Orchestrator for dynamic multi-model planning and execution with Gemini 4 Carbon.

[ Read on the Antigravity blog](/blog/gemini-4-hydrogen-in-google-antigravity)

---

Model launch·November 10, 2026

### Gemini 4 Carbon

Gemini 4 Carbon is our strongest model for long-horizon software engineering, knowledge work, scientific discovery, and cybersecurity.

[ Read on the Antigravity blog](/blog/gemini-4-carbon-in-google-antigravity)

---

### [v1.12.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

November 9, 2026

### Background update checks, instant startup, remote sign-in port forwarding, and Windows recovery fixes

Introduces background update checks with instant backend startup, adds automatic port tunneling for remote sign-in and in-conversation search shortcuts, and resolves Windows notification routing and background recovery issues.

**Improvements:**

*   Startup Readiness Budget: Increased the default backend startup readiness timeout from 30 to 60 seconds to improve startup reliability on Windows.
*   Remote Workspace Sign-In: Added automatic port forwarding and authorization code fallback for sign-in across remote development environments.
*   Fast Background Startup: Enabled immediate startup on installed backend binaries without blocking editor activation on release checks.
*   Background Update Checks: Added recurring background release checks and a notification prompt to restart when an update is ready.
*   Conversation Search Shortcuts: Added keyboard shortcuts to search within conversations when the Antigravity chat panel is focused.
*   Screen Reader Navigation: Added visually hidden semantic headings to conversation messages to improve turn-by-turn navigation for screen readers.
*   Enterprise Proxy Authentication: Added support for custom root certificate authorities and proxy configurations during extension sign-in.

**Fixes:**

*   Windows Recovery Handling: Fixed background recovery loops attempting doomed restarts during Windows desktop logoff or system shutdown.
*   Backend Binary Management: Fixed an issue where opening multiple editor windows on shared release channels could cause unintended backend binary downgrades.
*   Recovery Re-Download Prevention: Fixed an issue where transient recovery timeouts could wipe local metadata and trigger unnecessary binary re-downloads.
*   Notification Window Routing: Fixed task completion notifications on Windows focusing the incorrect window across multi-window workspaces.
*   Addressed other minor user interface issues.

---

### [v1.11.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

November 2, 2026

### Clickable terminal context pills, status bar and editor menus, scoped diff review commands, and multi-window sign-in sync

Introduces clickable terminal context pills with snippet previews and dedicated terminal shortcuts, adds quick-access status bar, editor context, and view title menus, disambiguates diff accept and reject commands by scope, and delivers faster Cloud Workstation startup alongside multi-turn diff review, Auto Save, and multi-window authentication fixes.

**Improvements:**

*   Improved **Antigravity: Add Terminal Selection or Output to Chat** (`antigravity.insertTerminalSnippet`, `Ctrl+L` or `Ctrl+Alt+L` on Windows and Linux when text is selected, `Ctrl+Alt+L` when no text is selected, and `Cmd+L` on macOS) with a dedicated bottom terminal context-menu group, clickable `<terminal>: <snippet preview>` composer pills that focus the originating terminal on click, fallback `terminal:<name>` pills on fresh terminals, and lossless clipboard preservation when `terminal.integrated.copyOnSelection` is enabled.
*   Added three quick-access command surfaces in VS Code: a grouped status bar menu (**Antigravity: Show Menu**, `antigravity.statusMenu`) for Chat, Review, Settings, Help, and Account actions, an **Antigravity** editor right-click submenu with selection, comment, inline diff, and panel focus commands, and **New Conversation** (`+`), **Provide Feedback**, and **More Actions...** (`...`) actions in the Antigravity view title bar.
*   Updated diff review commands in the Command Palette and **Antigravity** editor context submenu to clearly distinguish target scope across **Accept Focused Change** / **Reject Focused Change** (`antigravity.inlineDiff.acceptFocusedHunk` / `antigravity.inlineDiff.rejectFocusedHunk`, `Alt+Enter` / `Alt+Shift+Enter` on Windows and Linux or `Option+Enter` / `Option+Shift+Enter` on macOS), **Accept Changes in Current File** / **Reject Changes in Current File** (`antigravity.inlineDiff.acceptAll` / `antigravity.inlineDiff.rejectAll`), and **Accept Changes in All Files** / **Reject Changes in All Files** (`antigravity.acceptAllChanges` / `antigravity.rejectAllChanges`), hiding commands that do not apply to the current editor state.
*   Improved startup in Cloud Shell and Cloud Workstations by using the pre-installed `/usr/bin/agy` binary directly when present, avoiding redundant binary downloads into `$HOME` and enabling startup in restricted-VPC workstations without internet egress.
*   Updated onboarding billing and license selection copy to present **Subscription** ("Use Antigravity through your Gemini subscription.") and **Choose a Subscription** alongside updated pay-as-you-go billing descriptions.

**Fixes:**

*   Fixed multi-turn diff review tracking when follow-up prompts are queued while an agent turn is still editing files so Non-Cumulative mode (`antigravity.autoAcceptOnChat: true`) automatically accepts earlier-turn background files and shows only the latest turn's diff on re-edited files, while Cumulative mode (`antigravity.autoAcceptOnChat: false`) keeps all modified files open in **Changes Overview** and merges same-file edits against the initial baseline.
*   Fixed false `"The content of the file is newer"` save conflicts and dirty editor tab indicators when staging inline diff reviews with Auto Save (`files.autoSave: afterDelay`) or manual Save (`Ctrl+S` / `Cmd+S`), and preserved background inline diff reviews across closed tabs and preview-tab navigation.
*   Fixed inline diff reviews on new files and pure-addition edits with `files.autoSave: off` stripping trailing newlines or mismatching `CRLF` line endings and leaving the editor tab marked unsaved.
*   Fixed side-by-side diff reviews (`antigravity.enableInlineDiff: false`) and the **Files With Changes** overview bar displaying `+0 -0` on in-place line replacements instead of actual line-level insertion and deletion counts.
*   Fixed signing in, signing out, or switching Google Accounts in one VS Code window leaving other open VS Code windows showing stale account state in the sidebar chat, **Account** settings tab, and status bar until reload.
*   Fixed **Antigravity: Sign In** appearing instead of **Antigravity: Sign Out** in the Command Palette and view title menu when running with older backend CLI builds (`<= 1.4.7`), and suppressed premature sign-in or sign-out menu items until authentication status is initialized.
*   Fixed startup failures on Windows when an OS-allocated ephemeral port collides with a Hyper-V, WSL2, or system reserved port range (`WSAEACCES`) by automatically retrying once on a fresh ephemeral port without showing a false-positive crash error.
*   Fixed **Provide Feedback** and **Give Feedback** entry points appearing in the Command Palette, view title bar, status menu, and Settings for Gemini Enterprise accounts where consumer feedback submission is disabled.

---

### [v1.10.0](/docs/ide/extensions/vscode "View Visual Studio Code extension docs")

October 26, 2026

### Agent editor comments, status bar sign-in indicator and Sign Out command, automatic backend recovery, and sidecar startup caching

Introduces inline editor and diff commenting to queue feedback for the agent, adds a live status bar sign-in indicator and Command Palette sign-out action, enables automatic background server recovery and webview reconnection by default, and improves startup performance with sidecar version caching and cross-window install locking alongside port fallback, CPU diagnostic, and VS Code Web origin fixes.

**Improvements:**

*   Added inline editor and diff commenting for the agent (`antigravity.enableComments`, enabled by default), providing `+` commenting gutters on local, remote, Git, and diff documents along with **Antigravity: Add Comment** (`antigravity.commentForSelection`, `Ctrl+Alt+M` on Windows and Linux or `Cmd+Alt+M` on macOS) and **Antigravity: Clear All Comments** (`antigravity.clearComments`) to queue line-scoped code comments for your next prompt.
*   Added the **Antigravity: Sign Out** (`antigravity.signOut`) Command Palette command, added an **Open Antigravity panel** button to the **Authentication Required** card in standalone **Antigravity - Settings** tabs when signed out, and updated the status bar item to reflect live sign-in status ("Antigravity: Sign in" when signed out, or "Antigravity — signed in as <email>" on hover when signed in) and route clicks to the sign-in sidebar (`antigravity.signIn`) or the `Antigravity:` command menu (`antigravity.statusMenu`).
*   Enabled automatic recovery by default when the language server crashes or stops responding, displaying an in-panel `"Reconnecting to Antigravity (attempt n of 3)..."` progress state and automatically reconnecting the chat sidebar and open secondary panels (**Settings**, **Artifact**, and **Terminal**) once the server recovers.
*   Improved warm startup speed and multi-window binary management by caching verified backend binary and release-channel metadata in `~/.gemini/bin/agy.version.json`, coordinating concurrent updates across windows with `.agy-install.lock` so secondary windows start immediately on the existing binary while an upgrade downloads in the background, and treating 15-second version-check timeouts on existing binaries as valid instead of triggering a blocking re-download.
*   Improved startup and mid-session error diagnostics by detecting unsupported Linux x86\_64 CPU instruction sets (`SIGILL` when `SSE4.1` or `SSE4.2` is missing in virtual machines) and incompatible backend CLI flags, skipping futile auto-recovery retries on non-retriable errors, and displaying actionable remediation steps (`-cpu host` / `x86-64-v3` or `antigravity.serverUrl`) directly in the error screen.
*   Added a bundled `CHANGELOG.md` so the extension's **Changelog** tab renders in the VS Code Extensions view and Marketplace, and added the **Antigravity: Open Changelog** (`antigravity.openChangelog`) Command Palette command.
*   Added support for the `antigravity.defaultGroupByNone` setting to open the conversation list with no grouping by default until a grouping mode is selected.

**Fixes:**

*   Fixed multi-window startup failures when a fixed `antigravity.serverPort` is configured by detecting when the port is already bound on `127.0.0.1`, automatically falling back to an available ephemeral port for additional windows, and displaying a notification with an **Open Settings** action.
*   Fixed the Antigravity panel rendering blank in VS Code Web (`code serve-web`) and custom-domain Cloud Developer Environments by validating `*.vscode-cdn.net` webview origins against trusted top-level frames, populating `AGY_ALLOWED_DOMAINS` from the workstation environment (`$WEB_HOST`), and propagating `cde=true` for all Cloud Developer Environment sessions.
*   Fixed clicking file pills for binary files (such as images and PDFs) failing with a binary file error by opening them with VS Code's default viewer, fixed symlinked directory pills so they reveal in the Explorer view, and removed duplicate trailing spaces when inserting context pills or terminal snippets.
