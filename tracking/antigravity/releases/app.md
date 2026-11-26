# Antigravity App — Extrait officiel des dernières releases

- **Source officielle :** https://antigravity.google/docs/changelog.md
- **Synchronisé le :** `2026-11-26T09:11:47+01:00`
- **Dernière version :** `v2.35.2`
- **Versions archivées (5) :** v2.35.2, v2.35.1, v2.35.0, v2.34.0, v2.33.0

---

### [v2.35.2](/releases?tab=hub&version=2.35.2 "View release 2.35.2")

Latest

November 25, 2026

### Switch models while a turn is running

This release lets you change the selected model while a conversation turn is running, with a tooltip clarifying when the change takes effect. It includes 1 fix.

**Fixes:**

*   Fixed an issue where the model selector was locked while a turn was running, preventing you from switching models before sending a /btw side question or follow-up message. The selector now stays interactive with a tooltip noting when the change takes effect.

---

### [v2.35.1](/releases?tab=hub&version=2.35.1 "View release 2.35.1")

November 24, 2026

### Resume conversations after restart, auto-opening plugin panels, and compressed diagnostic uploads

This release automatically resumes active conversations after an app restart or update, opens plugin panel links directly in the side panel, and compresses background diagnostic uploads to reduce upload bandwidth while capping upload batch sizes. It includes 2 improvements and 1 fix.

**Improvements:**

*   Added automatic resumption on startup for active conversations interrupted by an app restart or update.
*   Updated plugin panel links in live agent replies to open their view automatically in the side panel.

**Fixes:**

*   Fixed an issue where background diagnostic uploads were sent uncompressed and without a batch size limit, using more upload bandwidth than necessary and causing oversized batches to fail.

---

### [v2.35.0](/releases?tab=hub&version=2.35.0 "View release 2.35.0")

November 23, 2026

### Unlimited conversation history, Conversation Management API, and HTML artifact search

This release keeps your local conversation history unlimited by default, offers a conversation management API for agents to create and manage Antigravity conversations, and adds Cmd+F search inside full-page HTML artifacts. It includes 20 improvements and 19 fixes.

**Improvements:**

*   Antigravity now keeps your local conversation history unlimited by default instead of pruning older conversations after 500.
*   Agents, scripts, plugins, and automations can now use the built-in Conversation Management API and conversations skill to create, list, inspect, rename, pin, star, archive, tag, group, and delete local Antigravity conversations.
*   The message box now places the Environment selector ahead of Project and Branch, putting SSH Host directly in the environment menu and scoping project lists with cloning submenus when remote agents are enabled.
*   Auto permission mode now approves file reads outside your current project automatically while keeping sensitive configuration directories protected.
*   Permission prompts for writing files outside your project now suggest directory scopes instead of single files, and bold target paths and patterns for faster scanning.
*   You can now search inside full-page HTML artifacts with Cmd+F (Ctrl+F on Windows and Linux), complete with match highlighting and navigation.
*   Markdown and plain-text file tabs now include a per-tab RTL text direction toggle in the header for reading RTL prose without flipping code blocks or other open tabs.
*   Opening large swarms in the Swarm board is now much faster with on-demand message paging, incremental board updates, and reduced background polling while hidden.
*   ClickUp, Midpage Legal Research, and Descrybe Legal Engine partner plugins are now available in the Marketplace.
*   Updated the official Gemini API Marketplace plugin to v2.8.0 with Gemini 4 Neon usage and migration guidance.
*   The queued messages card now names any active background tasks or subagents holding delivery after a turn ends, so you can see why a message is waiting or choose Send Now.
*   Consecutive parallel subagent launches now collapse into a single expandable row, and adjacent Worked for sections with no intervening output merge automatically.
*   The model and permissions selectors in the message box now lock with explanatory tooltips while a turn is running so changes are not mistaken as taking effect mid-turn.
*   Default Orchestrator and Executor models in Settings > Models now start at High thinking effort when available instead of the highest available effort level.
*   Selecting a side-question match in conversation search now opens both the parent conversation and its side-question tab directly.
*   The Installed tab in Customizations now starts non-plugin sections collapsed until you search, plugin detail pages show an Added badge once installed, and chat plugin cards display install errors inline.
*   Running conversations now include Archive right below Stop in sidebar and history menus.
*   The Open IDE header button is now borderless to match adjacent controls, and on Windows and Linux the menu bar uses a slimmer layout with muted labels and a muted app icon.
*   The Other License auto-assign screen now suggests your discoverable Google Cloud projects in a searchable dropdown during onboarding and in Settings.
*   Unbound the default Cmd+U (Ctrl+U on Windows and Linux) shortcut for Automations; you can still assign a custom shortcut in Settings > Shortcuts.

**Fixes:**

*   Fixed an issue where comments added on code artifacts did not appear in the Review button counter, sidebar badges, or combined review submissions.
*   Fixed an issue where pressing Stop right after sending a follow-up could drop the message instead of returning it to the message box.
*   Fixed an issue where using Send Now on a queued message could overwrite draft text in the message box or lose keyboard focus, and kept queue collapse state scoped per conversation.
*   Fixed an issue where sending a follow-up to an idle conversation could briefly flash a pending send card, and where a message waiting to send during a running turn could appear below the working indicator.
*   Fixed an issue where splitting a terminal in the side panel reloaded the pane and lost its scroll position and keyboard focus.
*   Fixed an issue where selecting a quote pill inside a side-question tab did not scroll the parent conversation to the quoted passage, and where closed side-question tabs were not restored when navigating back to them.
*   Fixed an issue where reconnecting to a conversation wiped edits made inside an open permission prompt.
*   Fixed an issue where approving a permission or question prompt could cause the conversation to jump.
*   Fixed an issue where shell commands containing dollar signs inside agent question cards rendered as math formulas.
*   Fixed an issue where single-line command and file pills could misalign their first letter by one pixel at fractional display zoom levels.
*   Fixed an issue where Fill conversation width left extra left padding in single-turn conversations and narrow views where the navigator rail is hidden.
*   Fixed an issue where focus rings around the Google Cloud project field and license cards were cut off during license selection.
*   Fixed an issue where closing media previews or the voice picker could move keyboard focus to the wrong control instead of returning to the button that opened it.
*   Fixed an issue where installed plugins disappeared from Customizations when disabled by an organization policy instead of showing as blocked and removable.
*   Fixed an issue where failed skill, rule, or agent loads in Project Customizations appeared as an empty list instead of displaying an error.
*   Fixed an issue where a Marketplace plugin card could briefly revert from a spinner back to the Add button after installation before showing the installed menu.
*   Fixed an issue where file tools or sandboxed commands could access internal session connection files, and where Auto mode safety checks inspected commands from the wrong working directory.
*   Fixed an issue where enterprise sign-in could save a token with stale project or license metadata, and where cached account status did not refresh right away after access was revoked.
*   Fixed an issue where the desktop app repeatedly polled unavailable remote Git status and retried permanent permission or request errors instead of stopping or backing off.

---

### [v2.34.0](/releases?tab=hub&version=2.34.0 "View release 2.34.0")

November 20, 2026

### Gemini 4 Neon, MCP Apps, and more

This release brings MCP App support and Gemini 4 Neon to eligible paid consumer plans. It includes 15 improvements and 24 fixes.

**Improvements:**

*   Gemini 4 Neon and Orchestrator (Neon) are now available for eligible paid consumer plans, and Gemini 4 Neon is available with Gemini API keys and Application Default Credentials. Enterprise and Application Default Credentials accounts also now support the Orchestrator.
*   You can now choose whether Enter or Ctrl+Enter (Cmd+Enter on macOS) sends messages under Settings > General > Input Box.
*   You can now start a side question directly from selected output in the integrated terminal using Cmd+E (Ctrl+E on Windows and Linux) or the selection popup.
*   Diff views now use a single-column line-number gutter with color-coded change strips, giving code more horizontal room before wrapping.
*   You can now drag conversation tabs from the side panel directly into the message box to reference them in a prompt.
*   URLs typed or pasted into the message box are now automatically formatted as interactive links.
*   Selecting a skill pill in a conversation now opens its skill definition file in the side panel.
*   The Antigravity Dock icon now adapts to Dark Mode and tinted icon styles on macOS 26 and later.
*   Added Clerk, Docusign, and TestMu AI partner plugins to the Marketplace.
*   The Installed tab in Customizations now shows the first two bundles above a See more toggle so your plugins stay near the top.
*   Sign out buttons for plugin accounts and plugin MCP servers now show a loading indicator while sign-out finishes.
*   The model selector effort submenu now includes a Thinking effort header with a tooltip explaining latency and quota tradeoffs.
*   Improved Git status refresh speed in large repositories by reusing recent status checks and limiting diffs to changed files.
*   Notifications now skip the banner and sound when you are already viewing the conversation that finished or asked for input.
*   Your reading position now stays anchored after approving a command prompt instead of jumping when the approval card collapses.

**Fixes:**

*   Fixed an issue where closing Antigravity on Windows while an update was staged could corrupt the installation, and ensured background processes shut down before installing updates.
*   Fixed an issue where maximizing, restoring, or entering full screen on Linux could leave window content sized incorrectly and cut off the bottom of the sidebar.
*   Fixed an issue where overflowing tabs in the side panel on macOS could make the window title bar undraggable.
*   Fixed an issue where desktop Antigravity sessions missing a required authentication scope were not signed out when idle so you could sign back in with the required permissions.
*   Fixed an issue where a transient background status poll error could clear your loaded account state and display No Model Selected.
*   Fixed an issue where scrolling up past the top of a long agent response could bounce the view back down.
*   Fixed an issue where a failed step update or subagent wakeup could cause the turn step checklist to flash or disappear.
*   Fixed an issue where canceled agent responses kept animating indefinitely and retried stream errors could show discarded partial text.
*   Fixed an issue where streamed Chinese, Japanese, and other spaceless-script text appeared in abrupt chunks instead of fading in word by word.
*   Fixed an issue where plugins whose manifest file started with a UTF-8 byte order mark installed without error but failed to load.
*   Fixed an issue where skills without a name field in their frontmatter could collide with each other instead of taking their folder name.
*   Fixed an issue where number or arrow keys could select disabled options in permission and question prompts.
*   Fixed an issue where exiting an IME composition without a standard end event could cause follow-up keystrokes in the message box to be ignored.
*   Fixed an issue where selecting a quote chip did not scroll to the quoted message in longer paginated conversations.
*   Fixed an issue where a fade gradient in the title bar painted over the overview button even when the side panel was closed.
*   Fixed an issue where the focus outline around the search bar in Settings > Shortcuts was cut off on the sides.
*   Fixed an issue where the Learn more link in the Google Cloud project picker pointed to a broken page.
*   Fixed an issue where newly opened file and artifact tabs showed their inner sidebar expanded by default.
*   Fixed an issue where Settings > General could show an empty Advanced Settings toggle when no nested options were visible.
*   Fixed an issue where stopping voice dictation immediately after starting it could leave the microphone active.
*   Fixed an issue where network paths in project customization files on Windows could be probed instead of rejected immediately.
*   Fixed an issue where loading older messages in long conversations showed no loading indicator or error feedback.
*   Fixed an issue where Trello and Zoho Books plugin icons appeared tiny or low-contrast in dark themes.
*   Fixed an issue where window minimize, maximize, and close icons on Windows and Linux rendered brighter than adjacent header icons.

---

Model launch·November 18, 2026

### Gemini 4 Neon

Gemini 4 Neon is now available on Google AI Ultra, Google AI Pro, and Gemini Enterprise, and it's the default model if you haven't chosen one, with four thinking levels and Orchestrator (Neon) for planning with Gemini 4 Neon and implementing with Gemini 4 Hydrogen.

[ Read on the Antigravity blog](/blog/gemini-4-neon-in-google-antigravity)

---

### [v2.33.0](/releases?tab=hub&version=2.33.0 "View release 2.33.0")

November 17, 2026

### Connect over SSH and GitHub pull request integration

This release adds SSH host connections for running projects and agents on remote Linux machines, along with live GitHub pull request status pills, hover cards, and an Overview Pull Requests section. It also brings in-page Cmd/Ctrl+F search to the built-in browser and opens /swarm and UI plugin panels to business and enterprise accounts. It includes 16 improvements and 21 fixes.

**Improvements:**

*   You can now connect the Antigravity App to a remote 64-bit Linux machine over SSH from the sidebar, the project menu (SSH Host...), or the command palette (Connect to SSH Host...). Antigravity installs its remote server automatically over OpenSSH using your ~/.ssh/config so projects, Git worktrees, agents, and terminals run on the host and keep working even after you close the window.
*   GitHub pull request links in chat and URL artifact cards now render as live status pills with hover cards, alongside a new Pull Requests section in the Overview panel and an optional conversation sidebar indicator.
*   Finished /btw side-question answers now include an Insert into main conversation action, and you can start a side question from selected subagent text or promote a subagent tab to Full View when running /btw.
*   You can now search within pages in the built-in browser with Cmd/Ctrl+F from either the browser toolbar or the page itself, while web apps with their own search keep handling the shortcut.
*   You can now choose the Nord dark theme and matching syntax palette in Settings > Appearance.
*   Added syntax highlighting for R and R Markdown (.R, .Rmd, .Rprofile, .Renviron, and NAMESPACE), including YAML frontmatter and inline or fenced R code chunks.
*   Business and enterprise accounts can now use /swarm and open UI plugin panels from the side panel, Overview, New Tab, and title bar when allowed by organization admin settings.
*   Added Cloudflare, Grafana Cloud, SonarQube, incident.io, Better Stack, Tavily, and Levels.fyi to the partner plugin marketplace, and updated the Gemini API plugin and 15 partner plugins.
*   You can now open and play audio and video files up to 200 MB in the side panel instead of hitting a 20 MB limit, and attach .amr voice recordings in Gemini conversations.
*   Text-heavy and dense PDFs now open and scroll faster in the side panel by deferring text-layer rendering, with a toolbar toggle to turn text selection on for very large documents.
*   Settings > Shortcuts now lists additional navigation, conversation, and layout shortcuts for customization and stops showing false conflict warnings for inactive bindings.
*   Messages sent immediately while the agent is working now appear as sent without pulsing and keep the turn above them steady on delivery. Agent response actions are now left-aligned below the status line, and a single running subagent opens from the status line in one step.
*   Improved performance when switching conversations, typing in long chats, scrolling large file diffs in Review, reverting turns, and playing the welcome intro.
*   Selected conversations now have stronger contrast in light themes, disabled Download and Export actions stay visible with a reason when a file cannot load, and shell commands run in the first listed project folder.
*   Device management policies in admin\_settings.json can now lock sign-in and project settings, enforce permission ceilings, disable remote control, and restrict plugins or marketplace access.
*   If you use remote agents, editing env-setup.sh now shows Saved setup routine with an Open in settings link, project setup scripts are labeled Environment, and multiple open windows share a single cloud polling loop.

**Fixes:**

*   Fixed an issue where the Continue button on the Terms of Service dialog could be pushed off screen in shorter windows and where the Creating a Project tip overlapped the welcome dialog on first launch.
*   Fixed an issue where opening Antigravity offline or hitting a temporary network failure signed you out instead of keeping your saved session.
*   Fixed an issue where macOS could repeatedly show Keychain Not Found dialogs every hour after a keychain write failed.
*   Fixed an issue where Workforce Identity Federation (SSO) accounts had to re-enter their sign-in configuration after token expiry or an app restart.
*   Fixed an issue where refreshing models or restarting after an enterprise license was revoked left the model selector empty instead of reopening subscription selection, and where top-tier Google AI plans still showed Upgrade links.
*   Fixed an issue where, on Windows, timed-out Git status checks could leave background git.exe processes running and consuming gigabytes of memory.
*   Fixed an issue where, on Windows, custom agent, rule, and hooks.json files saved with a UTF-8 byte order mark were ignored, command hooks with quoted paths failed, and multi-line scheduled automation prompts were truncated to the first line.
*   Fixed an issue where attaching an empty text, Markdown, JSON, or HTML file caused that turn and every later message in the conversation to fail.
*   Fixed an issue where sent voice memos and audio attachments showed 0:00 without playing, and where removing an audio attachment in the composer transferred its playback state to the next recording.
*   Fixed an issue where dragging a file onto the edge padding of the message box failed with an editor error, and where moving up to another choice in a single-select question card erased your custom Other answer.
*   Fixed an issue where @ and / menus in a split-view new-conversation pane were cut off at the top edge, and where pressing Ctrl+D on Windows or Linux split the pane instead of canceling an active turn or prompt.
*   Fixed an issue where switching between View File and View Diff could leave the diff pane blank, where files over 500 KB showed a false trailing change, and where resizing the side panel briefly shifted Markdown scroll position.
*   Fixed an issue where custom file viewers from plugins and MCP apps still showed non-working Preview, Raw, Word Wrap, and Export as PDF controls in the side panel.
*   Fixed an issue where built-in browser approval prompts from the browser agent timed out after 60 seconds while you were away, where Comment and Quote missed text in same-origin iframes, and where the desktop app opened a local debug port on startup.
*   Fixed an issue where remote MCP servers using OAuth signed you out after an hour when tokens refreshed, where configured MCP headers were sent across cross-origin redirects, and where OAuth sign-in callbacks failed on IPv6-only machines.
*   Fixed an issue where empty internal plugin projects appeared in project pickers, where Create with Prompt on the Automations page could target a remote project instead of This Computer, and where /learn appended past rule file size limits.
*   Fixed an issue where Mark all as read failed if an older conversation file was missing on disk, where files opened in the side panel were missing from Recent Files, and where renaming a conversation in the sidebar lost keyboard focus.
*   Fixed an issue where long reasoning turns timed out after five minutes of thinking, where stale pooled network connections failed retries, and where a corrupt queued message file could block later messages in a conversation.
*   Fixed an issue where unanswered microphone permission prompts in Voice mode waited indefinitely instead of timing out with a retryable error.
*   Fixed an issue where organization file-access policies reset Always Proceed terminal settings on admin-managed accounts, and where hooks or wildcard rules could bypass enforced command or outside-project file review.
*   Fixed an issue where, in remote conversations, post-clone setup scripts left the status stuck on Cloning repositories or Copying files instead of showing Setting up environment.
