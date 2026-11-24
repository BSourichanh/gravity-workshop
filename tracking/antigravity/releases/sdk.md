# Antigravity SDK — Extrait officiel des dernières releases

- **Source officielle :** https://antigravity.google/docs/changelog.md
- **Synchronisé le :** `2026-11-22T00:09:01+01:00`
- **Dernière version :** `v0.1.24`
- **Versions archivées (5) :** v0.1.24, v0.1.23, v0.1.22, v0.1.21, v0.1.18

---

### [v0.1.24](/download#antigravity-sdk "View release 0.1.24")

Latest

November 16, 2026

### Default model gemini-4-hydrogen, LiteRT vision and prefix caching, and cancellation cleanup.

Antigravity SDK v0.1.24 updates the default model to gemini-4-hydrogen and maps ThinkingLevel.EXTRA\_HIGH to xhigh, expands LiteRTAgentConfig with on-device vision support, multi-turn KV prefix caching, and thought-channel streaming, and strengthens runtime reliability with deterministic subprocess and transport cleanup on cancellation, structured LocalOpenAIConnection error and usage reporting, and multi-turn state isolation.

**Improvements:**

*   **Default Model (`gemini-4-hydrogen`) & `ThinkingLevel.EXTRA_HIGH` Mapping**: Updated the SDK default model (`DEFAULT_MODEL`) from `"gemini-3.8-flash"` to `"gemini-4-hydrogen"` and mapped `ThinkingLevel.EXTRA_HIGH` to `"xhigh"` across Gemini API, Vertex AI, and Interactions API surfaces (normalizing per-request `"extra_high"` overrides in `localharness`). Override the default anytime via `model` or `ModelTarget` on `LocalAgentConfig`.<pre><code>from google.antigravity import (
*   **On-Device Vision Support (`LiteRTAgentConfig`)**: Added automatic vision capability and hardware backend detection (`"gpu"` / `"cpu"`) via `litert_lm.ModelInfo` (with optional `vision_backend` override) and OpenAI-to-LiteRT multimodal image translation (`from_file`, `Image`) for vision-capable `.litertlm` checkpoints such as Gemma 4 26B (requires `litert-lm >= 0.19.1`).<pre><code>from google.antigravity import Agent, LiteRTAgentConfig, from\_file
*   **LiteRT Multi-Turn Prefix Caching**: Reuses the active `LiteRT-LM` conversation KV cache across sequential loopback turns when message prefixes and tool schemas match, prefilling only newly added prompts and tool responses.
*   **`LocalOpenAIConnection` Usage, Latency, and Retry Metadata**: Populates token usage (`Usage`) and latency metadata on streaming SSE chunks for OpenAI Chat Completions and Responses APIs, and parses HTTP `Retry-After` headers to support automatic retries on transient 429 and 5xx responses.
*   **Tool Media Return Values (`struct_converter`)**: Added support for returning SDK media primitives (`Image`, `Audio`, `Video`, `Document`) and Pydantic models directly from custom tools, serializing them as `Content` protos while summarizing inline binary media cleanly in JSON step content.
*   **Callable Tool Wrapping (`ToolRunner`)**: Preserved underlying function names, docstrings, and deferred stringified type hints (`from __future__ import annotations`) when wrapping `functools.partial` callables and callable class instances as tools.

**Fixes:**

*   **Reliable Subprocess and Transport Cleanup on Cancellation**: Session startup, cancellation via `asyncio.CancelledError`, and disconnection now reliably terminate and reap local runtime subprocesses and close stdio pipes and WebSocket or loopback transports without blocking on non-UTF-8 `stderr` or child file descriptors. Non-zero runtime exits during teardown now surface `AntigravityExecutionError` directly (resolving GitHub issue #279).<pre><code>import asyncio
*   **LiteRT Thought Channel Streaming**: Resolved an issue where model thought tokens were omitted from LiteRT responses by emitting the thought channel as `reasoning` and `reasoning_content` fields in streaming SSE deltas and synchronous payloads (GitHub issue #267).
*   **`LocalOpenAIConnection` Error Classification**: Non-200 HTTP responses now surface as `AntigravityConnectionError` (consistent with Gemini local connections) rather than generic execution errors, marking transient 429 and 5xx errors as retryable.
*   **`ToolCall.canonical_path` Path Traversal Normalization**: Wire path normalization now resolves `.` and `..` segments for `file://` URIs and plain paths so traversal paths cannot bypass prefix-based workspace checks in user hooks.
*   **Conversation Compaction Tracking**: `Conversation.compaction_indices` now records only root-level (`depth == 0`) `StepType.COMPACTION` steps once they reach `StepStatus.DONE`, ignoring in-progress `ACTIVE` updates and subagent compactions (`depth > 0`).
*   **Multi-Turn `ChatResponse` & `Conversation` State Isolation**: Isolated per-turn response state by snapshotting `structured_output()`, `usage_metadata`, and `stop_reason` on turn completion, scoping `Conversation.get_last_structured_output()` to root (`depth == 0`) steps of the current turn, re-raising stream errors on repeat `structured_output()` calls, and draining any active unconsumed `ChatResponse` before starting a new turn.
*   **Documentation & Examples**: Fixed the `types.AntigravityCancelledError` import in the cancellation guide, updated prioritized inference documentation to pass `GeminiAPIEndpoint` via `ModelTarget`, clarified default tool permissions (`confirm_run_command` gating `run_command`) in `README.md`, and updated Gemini documentation URLs to `aistudio.google.com`.

---

### [v0.1.23](/download#antigravity-sdk "View release 0.1.23")

October 26, 2026

### Programmatic workflow tool calls, multi-turn workflow agents, LiteRT conversation caching, and custom system instruction titles

Google Antigravity Python SDK v0.1.23 expands dynamic workflow orchestration with programmatic tool execution, reusable multi-turn workflow agents, and structured workflow input arguments, while adding multi-turn conversation caching for local LiteRT models and custom section titles for replacement system instructions. This release also improves OpenAPI/JSON Schema metadata preservation, deterministic tool path normalization, media home-directory expansion, and workflow JSON-RPC stream resilience.

**Improvements:**

*   **Programmatic Tool Execution, Multi-Turn Agents & Workflow Args (`beta.workflows`)**: Execute built-in and custom tools programmatically via `beta.workflows.call_tool`, run stateful multi-turn workflow agents with `WorkflowAgent` (`beta.workflows.agent`), and pass structured runtime inputs via `beta.workflows.args` and `agent.beta.run_workflow(..., args=...)`.
*   **Multi-Turn Conversation Caching (`LiteRTAgentConfig`)**: Enable multi-turn conversation caching and KV cache reuse in `LiteRTAgentConfig`'s local loopback server to reduce latency and resource overhead across consecutive model turns and tool calls.
*   **Custom System Instruction Section Titles (`CustomSystemInstructions`)**: Configure an optional `title` on `CustomSystemInstructions` to render custom prompt instructions under dedicated `<title>` XML tags rather than the generic `<System>` section.
*   **Tool Schemas**: Preserved literal metadata fields (`title`, `description`, `summary`, `format`, `pattern`) without altering type-like strings and added `read_only` (`readOnly`) and `write_only` (`writeOnly`) OpenAPI/JSON Schema keyword mappings.
*   **Tool Execution & Argument Normalization**: Stripped injected `ToolContext` parameters from public callable annotations in `ToolRunner`, cached callable signatures in `_coerce_args`, and normalized wire tool path arguments and `canonical_path` in a single deterministic pass.
*   **Tool Responses**: Serialized custom tool JSON responses without ASCII escaping (`ensure_ascii=False`) so non-ASCII UTF-8 text is delivered to the model unescaped.
*   **Media Loaders & MIME Validation**: Expanded user home directory (`~`) prefixes in `from_file` media loaders and normalized MIME type strings via case-insensitive, whitespace-trimmed validation.

**Fixes:**

*   **Workflow Execution & Validation**: Prevented `stderr` output from corrupting workflow JSON-RPC streams, rejected `print()` calls during `@beta.workflows.define` AST validation while preserving trailing expression nodes, generalized temporary workflow script materialization fallback across read-only workspace mounts, and fixed `ToolExecutionError` argument ordering in `Agent.run_workflow`.

---

### [v0.1.22](/download#antigravity-sdk "View release 0.1.22")

October 12, 2026

### Dynamic workflow orchestration, in-memory skill definitions, and configurable per-step output token limits

Google Antigravity Python SDK v0.1.22 introduces beta support for dynamic workflow orchestration, in-memory skill definitions, and configurable per-step output token limits for extended model decodes. This release also standardizes subagent invocation naming on `BuiltinTools.INVOKE_SUBAGENT` and provides fine-grained controls over MCP tool payload limits and eager tool registration.

**Improvements:**

*   **Dynamic Workflow Orchestration (`beta.workflows`)**: Author and execute multi-step agent workflows with typed workflow primitives (`phase`, `log`, `agent`, `parallel`, `pipeline`), the `@beta.workflows.define` decorator, and `agent.beta.run_workflow()`.
*   **In-Memory Skills (`InlineSkill`)**: Define and register in-memory skills directly on agent configurations using `InlineSkill`, eliminating the requirement for disk-based skill files.
*   **Configurable Output Token Limits (`GeminiModelOptions`)**: Configure per-step output generation limits via `max_output_tokens` in `GeminiModelOptions` to support long decodes exceeding 64k tokens.
*   **Canonical Subagent Tool Naming (`BuiltinTools.INVOKE_SUBAGENT`)**: Standardize subagent invocation around `BuiltinTools.INVOKE_SUBAGENT`, deprecating `BuiltinTools.START_SUBAGENT` while retaining automatic coercion and dictionary lookup compatibility.
*   **Configurable MCP Output Byte Limits (`CapabilitiesConfig`)**: Configure byte thresholds for Model Context Protocol (MCP) tool responses via `mcp_max_output_bytes` on `CapabilitiesConfig` to handle large payloads without truncation.
*   **Eager MCP Tool Loading (`force_all_tools_eager`)**: Opt out of lazy tool-search loading to force all tools from an MCP server into the model's eager tool list.
*   **Dynamic Workflows**: Added the `google.antigravity.beta.workflows` module with orchestration primitives (`phase`, `log`, `agent`, `parallel`, `pipeline`), `@beta.workflows.define` decorator, AST script extraction, and the `agent.beta.run_workflow` entry point.
*   **In-Memory Skills**: Exposed `InlineSkill` at the root package level and added the `inline_skills` parameter across `AgentConfig`, `LocalAgentConfig`, `LiteRTAgentConfig`, and `LocalOpenAIAgentConfig`. Passing both `skills_paths` and `inline_skills` simultaneously is validated and rejected.
*   **Subagent Model Configuration**: Added support for assigning dedicated model configurations to individual subagents via `SubagentConfig(model=...)`, enabling multi-tier or multi-provider agent swarms.
*   **SandboxStatus Type Export**: Added `SandboxStatus` to `google.antigravity` root exports and surfaced `is_sandboxed` across session contexts.
*   **UsageMetadata Reflected Subtraction**: Implemented `__rsub__` on `UsageMetadata` to support reverse subtraction against numeric zero values.
*   **Tool Lifecycle Call IDs**: Propagated `call_id` across tool hooks (`pre_tool_call`, `post_tool_call`) to correlate execution timing and telemetry traces.
*   **Workflow Tool Default**: `BuiltinTools.RUN_WORKFLOW` is now enabled by default across standard tool suites.
*   **Gemini Max Output Tokens**: Added `max_output_tokens` to `GeminiModelOptions`, allowing models to generate responses up to target token lengths.
*   **Subagent Invocation Tool Name**: Replaced `BuiltinTools.START_SUBAGENT` with `BuiltinTools.INVOKE_SUBAGENT` across tool definitions and documentation.
*   **MCP Lazy Loading Opt-Out**: Added `force_all_tools_eager` to MCP server configuration to disable lazy tool search and load all server tools immediately.
*   **MCP Output Byte Limit**: Added `mcp_max_output_bytes` to `CapabilitiesConfig` for customizable tool response payload limits.

**Fixes:**

*   **Skill Lookup Steps**: Server-side skill lookups were misclassified as `StepType.AGENT_ACTION` instead of `StepType.SKILL_LOOKUP` in trajectory parsing.
*   **ToolContext Type Detection**: Import aliases ending in `.ToolContext` (such as `import foo as ToolContext`) were incorrectly matched as tool context injections.

---

### [v0.1.21](/download#antigravity-sdk "View release 0.1.21")

October 5, 2026

### Experimental API isolation with @beta namespaces, declarative subagent skills configuration, and bulk hook registration

This release introduces experimental API isolation using the `@beta` decorator and `.beta` namespaces, granular skills configuration for subagents, and bulk hook registration during agent initialization. It also expands typing support for tool context annotations, refines `UsageMetadata` arithmetic operations, and resolves an issue where tool calls with empty string IDs were unintentionally deduplicated.

**Improvements:**

*   **Experimental API isolation with beta namespaces**: Introduces the `@beta` decorator and `google.antigravity.beta` module, enabling access to preview and experimental features on class and instance namespaces without polluting the stable API surface.
*   **Declarative subagent skills configuration**: Adds `skills_config` support to `SubagentConfig`, allowing developers to explicitly configure subagent skill inheritance, override skills, or isolate subagents from parent skills.
*   **Bulk hook registration**: Enables registering sequences of hooks at once during `Agent` session initialization and within `HookRunner`.
*   **Beta API decorator and namespace**: Added `@beta` and `BetaNamespace` support to expose preview classes, methods, and properties under dedicated `.beta` accessors and `google.antigravity.beta`.
*   **Subagent skills management**: Added `SubagentSkillsConfig`, `SubagentInheritSkillsConfig`, `SubagentNoneSkillsConfig`, and `SubagentOverrideSkillsConfig` to `SubagentConfig` for declarative control over subagent skills.
*   **Session hook collections**: Updated `HookRunner` and `Agent` session initialization to accept collections of hooks in addition to individual registrations.
*   **Qualified typing in tool annotations**: Expanded `ToolRunner` string annotation inspection to resolve qualified typing wrappers (`typing.Optional`, `typing.Union`, and `typing.Annotated`) when injecting `ToolContext`.
*   **UsageMetadata arithmetic**: Harmonized `UsageMetadata.__sub__` typing and zero-value identity behavior to align with `UsageMetadata.__add__`.
*   **Tool inspection**: Added `__repr__` to `ToolWithSchema` for clearer terminal output and debugging inspection.

**Fixes:**

*   **Tool call deduplication**: Fixed an issue in `Conversation.receive_chunks()` where tool calls with empty string IDs (`id=''`) were treated as duplicate IDs and dropped; they are now treated as absent IDs and yielded correctly.

---

### [v0.1.18](/download#antigravity-sdk "View release 0.1.18")

September 21, 2026

### Local model support with LiteRT and LocalOpenAI, standardized evaluation presets, and custom subagent models

This release announces official Antigravity SDK local model support with first-class `LiteRTAgentConfig` and `LocalOpenAIAgentConfig` configurations, introduces a standardized evaluation preset (`AgentConfig.eval()`) for core coding evaluations, enables custom subagent model overrides, turns on the `schedule` tool by default across standard tool groups, and pairs background task management with command execution.

**Improvements:**

*   **Antigravity SDK and local models support**: Official local model support is now ready to use with first-class `LiteRTAgentConfig` and `LocalOpenAIAgentConfig` configurations. Developers can execute on-device models with automated lightweight presets or integrate with local OpenAI-compatible endpoints.
*   **Standardized Evaluation Preset (`AgentConfig.eval()`)**: Adds a standardized, benchmark-ready preset that configures autonomous permissions, benchmark retry behavior, daemon execution in commands, and strips image generation and subagents to focus on core coding evaluations.
*   **Custom subagent models**: Allows developers to assign specific model targets to subagents independently of the root agent configuration.
*   **Built-in schedule tool**: Enables the `schedule` tool by default across standard tool groups, permitting agents and subagents to set timers and cron-based background jobs alongside task management.
*   **Automatic lightweight presets for LiteRT**: Instantiating `LiteRTAgentConfig` now automatically applies optimized lightweight presets—including reduced prompt overhead and synchronous context compaction—without requiring an explicit call to `.lightweight()`.
*   **Task management pairing**: Automatically enables the `manage_task` tool whenever `run_command` or `schedule` is active, allowing background task lifecycle management.
*   **LiteRT and local model examples**: Added getting-started guides and end-to-end examples demonstrating on-device execution with `LiteRTAgentConfig` (Gemma 4 26B) and OpenAI-compatible local endpoints using `LocalOpenAIAgentConfig`.
*   **Sandbox availability warning**: Added a session startup warning when `enable_sandbox=True` is requested on an environment or OS backend where sandbox isolation cannot be enforced.
*   **Extended JSON Schema normalization**: Added schema normalization support for OpenAPI and JSON Schema Draft 7 / 2020-12 keywords (such as `multipleOf`, `prefixItems`, and `dependentSchemas`) and prevented accidental mutation of uppercase sample values.
*   **Optimized ToolRunner coercion**: Improved type resolution for closure-scoped tools and forward-referenced `ToolContext` parameters, and introduced TypeAdapter caching to accelerate tool call execution.
*   **Top-Level `ServiceTier` Export**: Re-exported `ServiceTier` at the root package namespace for easier import parity.
*   **Excluded `ASK_QUESTION` from Default Tools**: Excluded `BuiltinTools.ASK_QUESTION` from `BuiltinTools.default()`. Default configurations run autonomously; agents in headless workflows will no longer attempt interactive user prompts. To re-enable interactive questions, explicitly pass `BuiltinTools.ASK_QUESTION` in `enabled_tools`.
*   **Single compaction threshold dial**: Simplified `CompactionConfig` to a single `token_threshold` property, deprecating legacy context token limits and interval dials. To configure context compaction, specify `CompactionConfig(token_threshold=...)`.

**Fixes:**

*   **Service tier ingestion**: Fixed an unhandled `ValueError` when connecting using gateways reporting unlisted backend service tiers (such as Vertex AI `PROVISIONED_THROUGHPUT`) by safely ignoring unknown tier values while preserving token counts.

**Patches:**

*   **Removed Deprecated `modified_arguments_json`**: Removed the legacy JSON string fallback in tool hook interception in favor of `modified_args`.
