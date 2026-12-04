# Antigravity App — Extrait officiel des dernières releases

- **Source officielle :** https://antigravity.google/docs/changelog.md
- **Synchronisé le :** `2026-12-04T11:23:13+01:00`
- **Dernière version :** `v2.38.0`
- **Versions archivées (5) :** v2.38.0, v2.37.0, v2.36.0, v2.35.2, v2.35.1

---

### [v2.38.0](/releases?tab=hub&version=2.38.0 "View release 2.38.0")

Latest

December 3, 2026

### Continuing automations, account privacy toggle, and context quota indicator

This release lets scheduled automations continue in the same conversation, adds a Hide name and email toggle for screen-sharing, and enables the context and quota indicator setting on personal plans. It also adds built-in browser tab muting and per-site cookie controls, and includes 12 improvements and 22 fixes.

**Improvements:**

*   Enabled scheduled automations on your computer to continue in the same conversation across runs instead of starting a new one each time. Choose Same conversation each run or New conversation each run in the Runs in dropdown when creating or editing an automation.
*   Added a Hide name and email toggle in Settings under Account to mask your display name, email address, and profile photo across Antigravity when screen-sharing or streaming.
*   Added a toggle for the message box context and quota indicator in Settings under Appearance and Advanced Settings. The toggle is available by default on personal plans and stays off until you enable it.
*   Muted built-in browser tabs opened by an agent by default, and automatically muted user-opened tabs while an agent step is actively running on them.
*   Added support in Settings under Browser for listing cookies by site, deleting cookies for an individual site, and clearing all built-in browser data for the signed-in account.
*   Updated large-file attachments so dragging, pasting, or picking a local file larger than the attachment size limit inserts it as a path mention in your message for the agent to read directly from disk instead of rejecting it. Images, audio, and video files keep their existing size limits.
*   Updated Cmd+F on macOS and Ctrl+F on Windows and Linux inside Settings to focus the search box and select any existing query so you can start typing immediately.
*   Added seasonal Frost and Snow Dust effects on the message box through January 1, 2027, with a hover-reveal Hide snow button in the top-right corner of the snowfall area to dismiss them.
*   Updated Workspace and Gemini Enterprise SaaS licenses to display your owning organization's name in Settings under Account and in the license picker instead of internal project IDs.
*   Enabled the updated permissions interface in Antigravity for Gemini Enterprise organizations configured with an administrator permission preset, capped at the administrator's configured preset ceiling.
*   Updated plugin theme previews to save as an overlay without overwriting your regular theme, so disabling or uninstalling the plugin restores your previous appearance.
*   Added thumbs up and thumbs down buttons below the post-call transcript card to rate a Live Voice call.

**Fixes:**

*   Fixed an issue where only the Windows installer was signed while installed app files remained unsigned, which could cause security software to block Antigravity on Windows.
*   Fixed an issue where WSL setup failed behind corporate proxy scripts by routing metadata and server downloads through the app's network stack and loading the WSL distribution's login-shell environment.
*   Fixed an issue where Edit and View menu commands such as Reload, Copy, Paste, and Select All could target an embedded MCP App instead of the main Antigravity window.
*   Fixed an issue where browser agents repeatedly reopened a collapsed side panel or stole tab focus between parallel browser tasks on every step.
*   Fixed an issue where browser permission notifications showed a generic title and selecting them opened a subagent view where you could not approve or deny the request instead of focusing the parent conversation.
*   Fixed an issue where opening the Review pane in a repository with thousands of changed or untracked files could freeze the interface. The file list now displays 200 rows at a time with a Show more button.
*   Fixed an issue where voice dictation could stay active after closing an artifact comment popup, switching conversations, or maximizing the side panel, drop spoken words when submitting comments, or fail without showing an error banner.
*   Fixed an issue where finished streamed responses remained split into per-word elements, causing VoiceOver to navigate word by word and ignoring the Reduce Motion accessibility setting.
*   Fixed an issue where the remove button on attached images in the message box blended into thumbnails and appeared only on hover.
*   Fixed an issue where stopping or failing a new conversation from the home screen and retrying within 30 seconds could leave the conversation stuck on Working.
*   Fixed an issue where saving settings on a scheduled automation that runs a custom command could overwrite its command arguments.
*   Fixed an issue where sandboxed commands failed to start when a file permission rule used a relative path such as .env or .git/.
*   Fixed an issue where the Send Immediately option under Queued Messages incorrectly stated that it interrupts the agent instead of clarifying that it sends after the current tool call.
*   Fixed an issue where following a Markdown heading or footnote link could jump to a matching target in an earlier message or fail on percent-encoded anchors.
*   Fixed an issue where the Reconnect and Disconnect buttons on expired plugin accounts looked identical, making the primary recovery action hard to distinguish.
*   Fixed an issue where Agent Plugins 1.1.0 plugins silently dropped their MCP servers or allowed pre-tool hooks to bypass confirmation prompts.
*   Fixed an issue where rules excluded in a subdirectory's rules configuration could still be re-injected mid-conversation when the agent read files in that folder.
*   Fixed an issue where deleting a conversation during an active Live Voice call could recreate local voice debug files and keep returning deleted call history, and restricted local voice recording and debug folders to user-only permissions.
*   Fixed an issue where accounts blocked during a model request did not see the full-screen appeal page while cached sign-in status was still active.
*   Fixed an issue where mobile push notifications could still fire when a run was canceled or when a background subagent finished before the main conversation.
*   Fixed an issue where the desktop background service retained the full output of every finished command in memory for the lifetime of the session.
*   Fixed an issue where focusing the file viewer drew a focus ring around the entire scrollable viewport.

---

### [v2.37.0](/releases?tab=hub&version=2.37.0 "View release 2.37.0")

November 30, 2026

### Model selector upgrade prompts and drag-in links and conversations

This release adds plan upgrade prompts to the model selector and resolves links and conversations you drag into the message box. It includes 4 improvements and 7 fixes.

**Improvements:**

*   Updated the model selector to group models that are not included in your current plan under an upgrade prompt and show your current plan with an upgrade button in its footer. This appears only on plans that have an upgrade available.
*   Updated the View Usage panel in the model selector to highlight any quota with 20% or less remaining, and to show an upgrade option when a quota is running low on plans that have an upgrade available.
*   Updated dragged links in the message box to show their titles the same way pasted links do, and added support for dragging a conversation from the sidebar into the message box to mention it.
*   Stopped suggesting plugins on the home screen or offering to add them from chat when an organization administrator disables the Marketplace, and updated plugin suggestions in chat to explain why they are unavailable.

**Fixes:**

*   Fixed an issue where conversations with a very large number of artifact files could stall for several seconds before every turn.
*   Fixed an issue where pressing Send or Stop right after speaking quickly could cut the last word or two from your dictated prompt.
*   Fixed an issue where the agent's reply could stay hidden inside the collapsed Worked for section when an MCP App appeared at the end of the same turn.
*   Fixed an issue where some emoji and words in Persian, Urdu, Hindi, and Malayalam in your prompts were altered before they reached the agent.
*   Fixed an issue where an Always allow rule that your organization's administrator had blocked could be restored during a turn and approve an action without asking.
*   Fixed an issue where a plugin that needs sign-in showed no sign-in button and no explanation when its authorization link was missing. The plugin page now shows a notice with a Try again button.
*   Fixed an issue where the Swarm panel could get stuck on Reconnecting in long-running swarms with hundreds of members.

---

### [v2.36.0](/releases?tab=hub&version=2.36.0 "View release 2.36.0")

November 27, 2026

### Floating composer in maximized panels, Auto mode edits, and voice context

This release adds a floating composer with live status inside maximized side panels, expands Auto mode to approve safe file edits outside your current project, and carries spoken context from ended voice calls into local conversations. It includes 13 improvements and 26 fixes.

**Improvements:**

*   Added a floating composer pill at the bottom of maximized side panels with a live status bar showing agent progress, unread replies, and saved drafts; expand it to send follow-ups or start dictation without leaving the maximized view.
*   Expanded Auto mode to automatically approve safe file edits in other version-controlled repositories and non-replacing file additions outside your current project without prompting for confirmation.
*   Carried spoken context from live voice calls that end before handoff into the local conversation so the agent remembers what you discussed.
*   Added discovery for custom skills stored in `~/.agents/skills`, with skills in `~/.gemini` taking precedence if two skills share the same name.
*   Kept disabled plugin and Marketplace controls visible in Customizations as grayed-out options with an explanation tooltip when an organization administrator turns them off, while built-in plugins continue to work.
*   Enabled authorizing cloud automations for remote agents directly from the desktop app using a Google sign-in prompt that opens in your system browser.
*   Organized app logo menu actions on Windows and Linux into dedicated File and Zoom submenus.
*   Updated the Installed tab in Customizations to display up to 16 plugins initially and reveal all remaining installed plugins at once when you select See more.
*   Rendered LaTeX mathematical equations in subagent replies inside the main conversation thread instead of displaying raw TeX markup.
*   Requested offline access during OAuth sign-in for MCP servers that support it, allowing refresh tokens to be issued automatically and reducing repeated sign-in prompts.
*   Added a dashed circle icon alongside strikethrough text for skipped steps in task checklists so they stand out clearly from pending steps.
*   Displayed a standalone info icon with a hover tooltip for models with descriptions in the model selector even when they do not have a status badge.
*   Reduced disk reads and memory usage when updating conversation summaries during active turns.

**Fixes:**

*   Fixed an issue where typing `localhost` or a local port into the built-in browser address bar defaulted to HTTPS and failed to load local HTTP development servers.
*   Fixed an issue where the default Open Keyboard Shortcuts binding did not work on macOS by changing it to `Option+Cmd+/` and removing the unreachable `?` shortcut.
*   Fixed an issue where selecting the same model for both Orchestrator planner and executor fell back to a different default model instead of running as a single agent on the chosen model.
*   Fixed an issue where selecting System default as your microphone could open a previously used physical microphone instead of following your operating system's default input device.
*   Fixed an issue where LaTeX equations containing `\label` commands failed to render and displayed an error banner.
*   Fixed an issue where unformatted shell variables in chat messages were mistakenly rendered as LaTeX math.
*   Fixed an issue where copying text from raw markdown and code viewers collapsed blank lines.
*   Fixed an issue where an empty organization prepaid wallet was misreported as a temporary model quota limit with retry prompts instead of showing a clear notice.
*   Fixed an issue where attaching a truncated or corrupt image could cause subsequent turns in the conversation to fail repeatedly.
*   Fixed an issue where long-running turns could fail with an authentication error when an OAuth token expired mid-session by preserving early token refresh and retrying once on expired credentials.
*   Fixed an issue where, on Windows, installed plugins were not found when the active project lived on a different drive than your `.gemini` directory.
*   Fixed an issue where failed plugin or skill actions showed error messages across other Customizations pages without a dismiss button and rendered in plain gray text.
*   Fixed an issue where hovering over a running conversation in the sidebar showed a Stop button instead of the Archive action, and restored hover Archive on sidebar conversations outside Inbox Mode.
*   Fixed an issue where an unsent message draft deleted in one tab or window could reappear when switching or closing another open tab.
*   Fixed an issue where sending an immediate follow-up or using Send Now behind an in-flight message could fail to cancel the active generation.
*   Fixed an issue where closing a maximized side panel or resizing the window could leave the conversation area blank.
*   Fixed an issue where Enterprise accounts saw an empty agent selector and could not open the in-app Give Feedback screen from the command palette.
*   Fixed an issue where allowing non-project file access under legacy permissions could bypass protections on sensitive configuration files.
*   Fixed an issue where typing quickly in the Add MCP Server search box could display stale results from an earlier query or clear the loading spinner early.
*   Fixed an issue where interrupted remote agent turns did not display an error card with a retry button.
*   Fixed an issue where Markdown tables repeatedly re-measured their columns during sidebar resize animations.
*   Fixed an issue where the collapsed Update Available icon in narrow windows had no tooltip on hover or keyboard focus.
*   Fixed an issue where the empty middle area of the New Conversation title bar could not be dragged to move the window.
*   Fixed an issue where opening a deep link to a specific setting failed to scroll to and highlight that row.
*   Fixed an issue where switching between conversations caused the conversation navigator rail to briefly flash.
*   Fixed an issue where dismissed onboarding suggestions containing commas could reappear after reloading the app.

---

### [v2.35.2](/releases?tab=hub&version=2.35.2 "View release 2.35.2")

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
