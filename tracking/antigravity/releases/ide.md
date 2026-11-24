# Antigravity IDE — Extrait officiel des dernières releases

- **Source officielle :** https://antigravity.google/docs/changelog.md
- **Synchronisé le :** `2026-11-22T00:09:01+01:00`
- **Dernière version :** `v2.8.0`
- **Versions archivées (5) :** v2.8.0, v2.7.0, v2.6.0, v2.5.5, v2.5.2

---

### [v2.8.0](/releases?tab=ide&version=2.8.0 "View release 2.8.0")

Latest

November 19, 2026

### Background update checks, instant startup, remote sign-in port forwarding, and Windows recovery fixes

This release adds recurring background update checks with instant backend startup, automatic port forwarding for remote sign-in, keyboard shortcuts to search within conversations, and custom certificate and proxy support during sign-in. It also fixes Windows logoff recovery loops, multi-window task notification routing, and unintended backend binary downgrades or re-downloads.

**Improvements:**

*   Increased the default backend startup readiness timeout from 30 to 60 seconds to improve startup reliability on Windows.
*   Added automatic port forwarding and authorization code fallback for sign-in across remote development environments.
*   Enabled immediate startup on installed backend binaries without blocking editor activation on release checks.
*   Added recurring background release checks and a notification prompt to restart when an update is ready.
*   Added keyboard shortcuts to search within conversations when the Agent panel is focused.
*   Added visually hidden semantic headings to conversation messages to improve turn-by-turn navigation for screen readers.
*   Added support for custom root certificate authorities and proxy configurations during sign-in.

**Fixes:**

*   Fixed background recovery loops attempting doomed restarts during Windows desktop logoff or system shutdown.
*   Fixed an issue where opening multiple editor windows on shared release channels could cause unintended backend binary downgrades.
*   Fixed an issue where transient recovery timeouts could wipe local metadata and trigger unnecessary binary re-downloads.
*   Fixed task completion notifications on Windows focusing the incorrect window across multi-window workspaces.
*   Addressed other minor user interface issues.

---

Model launch·November 18, 2026

### Gemini 4 Neon

Gemini 4 Neon is now available on Google AI Ultra, Google AI Pro, and Gemini Enterprise, and it's the default model if you haven't chosen one, with four thinking levels and Orchestrator (Neon) for planning with Gemini 4 Neon and implementing with Gemini 4 Hydrogen.

[ Read on the Antigravity blog](/blog/gemini-4-neon-in-google-antigravity)

---

Model launch·November 12, 2026

### Gemini 4 Hydrogen

Gemini 4 Hydrogen brings fast, dependable coding and agentic execution across four reasoning effort levels, alongside Orchestrator for dynamic multi-model planning and execution with Gemini 4 Carbon.

[ Read on the Antigravity blog](/blog/gemini-4-hydrogen-in-google-antigravity)

---

### [v2.7.0](/releases?tab=ide&version=2.7.0 "View release 2.7.0")

November 12, 2026

### Clickable terminal context pills, quick-access menus, clearer diff review commands, and multi-window sign-in sync

Terminal selections now become clickable context pills in the Agent panel, new menus put Antigravity actions one click away, and diff review commands now say which changes they apply to. This release also fixes several diff review, Auto Save, and sign-in issues.

**Improvements:**

*   Added clickable terminal context pills: send a terminal selection or output to the chat (`Ctrl+L` on Windows and Linux, `Cmd+L` on macOS), see a snippet preview in the composer, and click the pill to jump back to the terminal it came from.
*   Added quick-access menus for Antigravity actions in the status bar, in the editor right-click menu, and in the Agent panel title bar (**New Conversation**, **Provide Feedback**, and **More Actions...**).
*   Renamed diff review commands to show what they apply to (**Focused Change**, **Current File**, or **All Files**) and hid commands that don't apply to the current editor.

**Fixes:**

*   Fixed diff review tracking when you queue a follow-up prompt while the agent is still editing files.
*   Fixed false "The content of the file is newer" save conflicts and stuck unsaved tab indicators when reviewing inline diffs with Auto Save or manual save.
*   Fixed inline diff reviews on new files stripping trailing newlines or changing `CRLF` line endings.
*   Fixed side-by-side diff reviews and the **Files With Changes** bar showing `+0 -0` for replaced lines.
*   Fixed signing in, signing out, or switching accounts in one window leaving other windows showing the old account until reload.
*   Fixed startup failures on Windows when the chosen port fell in a Hyper-V, WSL2, or system-reserved port range.

---

Model launch·November 10, 2026

### Gemini 4 Carbon

Gemini 4 Carbon is our strongest model for long-horizon software engineering, knowledge work, scientific discovery, and cybersecurity.

[ Read on the Antigravity blog](/blog/gemini-4-carbon-in-google-antigravity)

---

### [v2.6.0](/releases?tab=ide&version=2.6.0 "View release 2.6.0")

October 26, 2026

### Gemini 4 Argon, Refreshed Agent Interface, and Inline Diff Shortcuts

Gemini 4 Argon is now available in the IDE, alongside a refreshed agent interface and architecture, keyboard shortcuts for inline diffs, inline editor comments, and faster multi-window startup.

**Improvements:**

*   Enabled Gemini 4 Argon in Antigravity IDE for eligible tiers, bringing Google's next-generation reasoning model directly into your development workflow.
*   Updated the agent interface and architecture powered by the built-in Antigravity extension, delivering faster startup, automatic background updates, and seamless feature parity.
*   Added keyboard shortcuts (`Alt+Enter` or `Option+Enter` to accept, `Alt+Shift+Enter` or `Option+Shift+Enter` to reject) to accept or reject focused inline diff changes.
*   Added inline code comments directly from the editor (`Ctrl+Alt+M` / `Cmd+Alt+M`) to queue feedback for your next prompt.
*   Added drag-and-drop support for files or screenshots directly onto the Agent panel.
*   Improved multi-window startup performance and reduced background network traffic.

**Fixes:**

*   Fixed file drops onto the chat panel failing or getting dropped on macOS and Linux.
*   Restored open conversations automatically by reconnecting if the background service is interrupted.

---

Model launch·October 13, 2026

### Gemini 4 Argon

Gemini 4 Argon is built for the most complex software engineering and knowledge work.

[ Read on the Antigravity blog](/blog/gemini-4-argon-in-google-antigravity)

---

### [v2.5.5](/releases?tab=ide&version=2.5.5 "View release 2.5.5")

August 13, 2026

### Windows Media Attachments and Chat Responsiveness Improvements

Bug fixes addressing media attachment failures on Windows and improving message responsiveness when interacting with the agent.

**Fixes:**

*   Fixed an issue where the agent failed when attaching images or media files on Windows machines.
*   Improved responsiveness and reduced hanging issues when sending messages to the agent.

---

### [v2.5.2](/releases?tab=ide&version=2.5.2 "View release 2.5.2")

August 12, 2026

### Queued Messages, File Attachments, and Performance Improvements

Support for queued messages, plain text, PDF, and markdown file attachments, model thinking level selector, and major conversation performance improvements.

**Improvements:**

*   Improved the ask questions panel: clearer option selection, and continue now only activates once you've answered the current question.
*   Added support for queued messages, including settings to configure execution behavior, a "Send Now" option, and an improved input card layout.
*   Added support for attaching and rendering plain text (.txt), pdf (.pdf) and markdown (.md) files in conversations.
*   Added a new built-in Antigravity Guide skill to provide helpful guidance when users ask about Antigravity.
*   Improved the model selector dropdown to choose thinking levels per-model (Low, Medium, High).
*   Updated icons for built-in slash commands and redesigned mentions/slash commands menu alignment in the chat input box.

**Fixes:**

*   Opening long conversations is now dramatically faster.
*   Reduced typing lag while the agent streams responses.
