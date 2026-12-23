# Pi Usage Guide — Orchestrating Subagents to Build Your Project

Pi is a minimal, extensible coding-agent harness. Out of the box it deliberately
**skips** features like sub-agents and plan mode. Instead of baking one rigid
"agent swarm" into the core, Pi gives you the building blocks to *compose* the
orchestration you actually want — or install a package that already does.

This guide shows you how to use **orchestration with subagents** to take a
project from an idea to a working, reviewed codebase: spin up isolated worker
agents, run them in parallel, chain them into pipelines, and wire it all into
your normal Pi session.

---

## Table of Contents

1. [Mental model](#mental-model)
2. [The building blocks](#the-building-blocks)
3. [Recommended starting point: the `subagent` extension](#recommended-starting-point-the-subagent-extension)
4. [Installing the subagent extension](#installing-the-subagent-extension)
5. [Defining your own agents](#defining-your-own-agents)
6. [Using subagents](#using-subagents)
7. [Workflow prompts](#workflow-prompts)
8. [A complete worked example](#a-complete-worked-example)
9. [Rolling your own orchestration](#rolling-your-own-orchestration)
10. [Orchestration design patterns](#orchestration-design-patterns)
11. [Best practices](#best-practices)
12. [Security considerations](#security-considerations)
13. [Limitations](#limitations)
14. [Troubleshooting](#troubleshooting)

---

## Mental model

Think of a Pi session as an **orchestrator**. The main session (the "lead
agent") keeps the big picture: your goal, the decisions made, and the plan. When
a piece of work is self-contained and would otherwise flood the context window,
you **delegate it to a subagent**.

A subagent is just another `pi` process, launched with:

- a focused **system prompt** (its role and output format),
- a restricted **tool set** (read-only recon vs. full write access),
- optionally a **different, cheaper model** (Haiku for search, Sonnet for code),
- its own **isolated context window**.

The subagent does the work, streams progress back, and returns a compact result
to the orchestrator. The orchestrator's context stays clean.

```
┌─────────────────────────────────────────────────────────┐
│  Main Pi session (orchestrator / lead agent)            │
│                                                         │
│   ┌────────┐   ┌────────┐   ┌────────┐                 │
│   │ scout  │──▶│planner │──▶│ worker │   (chain)        │
│   └────────┘   └────────┘   └────────┘                 │
│   ┌────────┐   ┌────────┐   ┌────────┐                 │
│   │ worker │   │ worker │   │ worker │   (parallel)     │
│   └────────┘   └────────┘   └────────┘                 │
│                                                         │
│   Each box = a separate `pi` process with its own       │
│   context, model, tools, and system prompt.             │
└─────────────────────────────────────────────────────────┘
```

---

## The building blocks

Pi's extensibility surface is what makes orchestration possible. You will touch
these four concepts:

| Concept | What it is | Role in orchestration |
|---|---|---|
| **Extensions** | TypeScript modules that register custom tools, commands, and lifecycle hooks | The engine: the `subagent` tool lives here |
| **Agents** | Markdown files with YAML frontmatter (name, description, tools, model) | The roles: scout, planner, worker, reviewer |
| **Prompt templates** | Markdown presets invoked as `/name` | Reusable multi-step workflows |
| **Skills** | `SKILL.md` directories with instructions + bundled files | On-demand specialized instructions |

The rest of this guide is organized around the canonical example that ships with
Pi itself: the **`subagent` extension** at
`node_modules/@earendil-works/pi-coding-agent/examples/extensions/subagent/`.

---

## Recommended starting point: the `subagent` extension

The `subagent` example is a complete, production-style implementation of
delegation. It registers a single custom tool — `subagent` — that the lead agent
can call. Key features:

- **Isolated context** — each subagent runs in a separate `pi` process.
- **Streaming output** — tool calls and progress appear live.
- **Parallel streaming** — multiple tasks stream simultaneously.
- **Usage display** — turns, tokens, cost, and context per subagent.
- **Abort support** — Ctrl+C propagates and kills subagent processes.

### The three modes

| Mode | Parameters | Description |
|------|-----------|-------------|
| **Single** | `{ agent, task }` | One agent, one task |
| **Parallel** | `{ tasks: [...] }` | Multiple agents run concurrently (max 8, 4 at a time) |
| **Chain** | `{ chain: [...] }` | Sequential, with a `{previous}` placeholder for prior output |

The bundled **sample agents** model a healthy division of labor:

| Agent | Purpose | Model | Tools |
|-------|---------|-------|-------|
| `scout` | Fast codebase recon, returns compressed context | Haiku | read, grep, find, ls, bash |
| `planner` | Creates implementation plans (read-only) | Sonnet | read, grep, find, ls |
| `reviewer` | Code review (read-only, `git diff`/`show`) | Sonnet | read, grep, find, ls, bash |
| `worker` | General-purpose, full capabilities | Sonnet | (all default tools) |

---

## Installing the subagent extension

Copy (or symlink) the extension and its resources into Pi's discovery locations.

**Linux / macOS:**

```bash
SRC=~/.pi/agent/install/releases/*/node_modules/@earendil-works/pi-coding-agent/examples/extensions/subagent
# adjust SRC to the actual installed path; use the first glob match, e.g.:
SRC=$(ls -d ~/.pi/agent/install/releases/*/node_modules/@earendil-works/pi-coding-agent/examples/extensions/subagent | head -1)

# 1. The extension (auto-discovered from a subdirectory with index.ts)
mkdir -p ~/.pi/agent/extensions/subagent
ln -sf "$SRC/index.ts"   ~/.pi/agent/extensions/subagent/index.ts
ln -sf "$SRC/agents.ts"  ~/.pi/agent/extensions/subagent/agents.ts

# 2. Agent definitions
mkdir -p ~/.pi/agent/agents
for f in "$SRC"/agents/*.md; do
  ln -sf "$f" ~/.pi/agent/agents/"$(basename "$f")"
done

# 3. Workflow prompt templates
mkdir -p ~/.pi/agent/prompts
for f in "$SRC"/prompts/*.md; do
  ln -sf "$f" ~/.pi/agent/prompts/"$(basename "$f")"
done
```

**Windows (PowerShell):**

```powershell
$src = Get-ChildItem "$env:USERPROFILE\.pi\agent\install\releases\*\node_modules\@earendil-works\pi-coding-agent\examples\extensions\subagent" -Directory | Select-Object -First 1

New-Item -ItemType Directory -Force "$env:USERPROFILE\.pi\agent\extensions\subagent" | Out-Null
Copy-Item "$src\index.ts"  "$env:USERPROFILE\.pi\agent\extensions\subagent\index.ts"
Copy-Item "$src\agents.ts" "$env:USERPROFILE\.pi\agent\extensions\subagent\agents.ts"

New-Item -ItemType Directory -Force "$env:USERPROFILE\.pi\agent\agents"  | Out-Null
New-Item -ItemType Directory -Force "$env:USERPROFILE\.pi\agent\prompts" | Out-Null
Copy-Item "$src\agents\*.md"  "$env:USERPROFILE\.pi\agent\agents\"
Copy-Item "$src\prompts\*.md" "$env:USERPROFILE\.pi\agent\prompts\"
```

Then restart Pi (or run `/reload` in an active session). If you only want to try
it once without installing, launch with:

```bash
pi -e path/to/subagent/index.ts
```

> **Extension locations:** `~/.pi/agent/extensions/` (global) or
> `.pi/extensions/` (project-local) are auto-discovered. Subdirectory layouts
> with an `index.ts` work too — which is why the symlink above places the files
> under `extensions/subagent/`.

---

## Defining your own agents

An agent is a Markdown file with YAML frontmatter. The body is the system prompt
the subagent receives.

```markdown
---
name: my-agent
description: What this agent does (used for routing)
tools: read, grep, find, ls      # comma-separated or YAML list
model: claude-haiku-4-5          # optional; omit to inherit the session model
---

System prompt goes here. Define the role, how to work,
and the exact output format the orchestrator will consume.
```

**Locations and scope:**

| Location | Scope |
|----------|-------|
| `~/.pi/agent/agents/*.md` | User-level |
| `.pi/agents/*.md` | Project-level (repo-controlled) |

By default the `subagent` tool only loads **user-level** agents
(`agentScope: "user"`). To enable project-local agents pass
`agentScope: "both"` (or `"project"`). Project agents override user agents with
the same name when scope is `"both"`.

**Tips for good agent definitions:**

- Make `description` precise — it's the routing signal the lead agent uses.
- Give every agent an explicit **output format** (headings, file paths, line
  ranges). Downstream agents rely on it.
- Restrict `tools` to the minimum the role needs. A `scout` should not write;
  a `reviewer` should only run read-only bash (`git diff`, `git show`).
- Use a cheap model for high-volume recon (`scout`) and a strong model for
  planning and implementation.

---

## Using subagents

Once the extension is installed, the lead agent gains a `subagent` tool and can
be prompted in plain language.

### Single agent

```
Use scout to find all authentication-related code in this repo.
```

```
Have the worker add input validation to the /api/users endpoint.
```

### Parallel execution

```
Run 3 scouts in parallel: one to map the data models, one to map the
API routes, and one to map the auth flow.
```

The tool enforces **max 8 tasks, 4 concurrent**, streams each task live, and
returns a per-task summary to the lead agent.

### Chained workflow

```
Use a chain: first have scout find the read tool, then have planner
suggest improvements.
```

In a chain, each step can reference the previous step's output with the
`{previous}` placeholder:

```
Use a chain:
1. scout — find every place that queries the users table
2. planner — create a migration plan for {previous}
3. worker — implement the migration for {previous}
```

The chain stops at the first failing step and reports which one failed.

---

## Workflow prompts

The example bundles three **prompt templates** that package common chains:

| Prompt | Flow |
|--------|------|
| `/implement <task>` | scout → planner → worker |
| `/scout-and-plan <task>` | scout → planner (no implementation) |
| `/implement-and-review <task>` | worker → reviewer → worker |

Use them like any slash command:

```
/implement add Redis caching to the session store
/scout-and-plan refactor auth to support OAuth
/implement-and-review add input validation to API endpoints
```

Prompt templates are plain Markdown files in `~/.pi/agent/prompts/` with a
`description` in frontmatter. They are essentially instructions that tell the
lead agent *how* to assemble the subagent calls.

---

## A complete worked example

Here's an end-to-end flow for creating a project from scratch using orchestrated
subagents.

### Step 1 — Plan with a read-only chain

Start a Pi session in an empty or existing repo and ask for a plan without
writing anything:

```
/scout-and-plan Build a small REST API that tracks book inventory:
list, create, update, delete, and search books, with SQLite storage.
```

What happens under the hood:

1. **scout** (Haiku, read-only) inspects the repo and returns compressed context
   — files, key code, architecture, and where to start.
2. **planner** (Sonnet, read-only) turns that context plus your requirements
   into a concrete plan: goal, numbered steps, files to modify, new files, risks.

Review the plan in the session before any code is written.

### Step 2 — Implement

```
/implement Build the book inventory REST API from the plan we just made.
```

1. **scout** re-confirms the relevant code locations.
2. **planner** produces the implementation plan.
3. **worker** (full tools) implements it, and reports the files it changed.

### Step 3 — Review and fix

```
/implement-and-review Review and fix the book inventory API for bugs,
security issues, and code smells.
```

1. **worker** implements any remaining pieces.
2. **reviewer** runs `git diff`, reads changed files, and returns
   *Critical / Warnings / Suggestions* with file paths and line numbers.
3. **worker** applies the feedback.

### Step 4 — Parallel recon for a big change

When a change touches many areas, fan out first:

```
Run 3 scouts in parallel:
1. every route handler and where validation happens
2. the SQLite schema and migrations
3. error handling and logging across the app
```

Then feed the combined findings into a planner and worker chain.

### What you get

- The lead session stays **small and focused** — no re-reading huge files.
- Each step returns a **compact, structured handoff** instead of raw dumps.
- Per-subagent **usage stats** (turns, tokens, cost, model) let you see where
  the budget went.

---

## Rolling your own orchestration

If the sample extension isn't a perfect fit, build your own. The core pattern is
surprisingly small: **register a tool that spawns a `pi` subprocess in JSON mode,
streams its events, and returns the result.**

### The core recipe

```typescript
// ~/.pi/agent/extensions/my-orchestrator/index.ts
import { spawn } from "node:child_process";
import { type ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { Type } from "typebox";

export default function (pi: ExtensionAPI) {
  pi.registerTool({
    name: "delegate",
    label: "Delegate",
    description: "Run an isolated subagent on a task and return its result.",
    parameters: Type.Object({
      task: Type.String({ description: "Task for the subagent" }),
      systemPrompt: Type.String({ description: "Role/system prompt for the subagent" }),
      tools: Type.Optional(Type.String({ description: "Comma-separated tool list" })),
      model: Type.Optional(Type.String({ description: "provider/model id" })),
    }),
    async execute(_toolCallId, params, signal, onUpdate, ctx) {
      const args = ["--mode", "json", "-p", "--no-session"];
      if (params.model) args.push("--model", params.model);
      if (params.tools) args.push("--tools", params.tools);
      if (params.systemPrompt) args.push("--append-system-prompt", params.systemPrompt);
      args.push(`Task: ${params.task}`);

      let output = "";
      const child = spawn("pi", args, {
        cwd: ctx.cwd,
        stdio: ["ignore", "pipe", "pipe"],
      });

      // Stream progress back to the lead agent's tool view.
      child.stdout.on("data", (data) => {
        output += data.toString();
        onUpdate?.({ content: [{ type: "text", text: "(working...)" }] });
      });

      // Abort propagation.
      const abort = () => child.kill("SIGTERM");
      signal?.addEventListener("abort", abort, { once: true });

      const exitCode: number | null = await new Promise((resolve) =>
        child.on("close", resolve),
      );
      signal?.removeEventListener("abort", abort);

      if (exitCode !== 0) {
        return {
          content: [{ type: "text", text: `Subagent failed with exit ${exitCode}` }],
          details: { isError: true },
        };
      }
      return { content: [{ type: "text", text: output }], details: {} };
    },
  });
}
```

### Key API points

| API | Purpose |
|-----|---------|
| `pi.registerTool({...})` | Add a callable tool with a TypeBox parameter schema |
| `pi.on("tool_result", ...)` | Post-process a tool's result (e.g., set error state) |
| `execute(toolCallId, params, signal, onUpdate, ctx)` | Run the tool; `ctx.cwd`, `ctx.model`, `ctx.hasUI` available |
| `onUpdate(partial)` | Stream partial results to the UI while the tool runs |
| `spawn("pi", ["--mode","json","-p","--no-session", ...])` | Launch an isolated subagent |
| `--append-system-prompt <file>` | Inject a role/system prompt into the child |
| `--tools read,grep,find` | Restrict the child's tool set |
| `--model provider/model` | Override the child's model |

### Why JSON mode

`pi --mode json -p --no-session` emits one JSON object per line (session events).
Parse the `message_end` events to accumulate the assistant's text, tool calls,
and per-message usage. This is exactly what the example extension does to build
its live progress display and usage stats.

### Codemode workers (in-process parallelism)

For lightweight, script-level parallelism you can use **codemode** — Pi's
JavaScript sandbox — which can call tools concurrently via
`Promise.allSettled`. It runs worker scripts up to
`PI_CODEMODE_MAX_WORKERS` at once (default 2). This is useful when the "subtask"
is a scripted, deterministic job (bulk file operations, filtering large output)
rather than a full open-ended agent.

### SDK-based orchestrators

For a headless orchestrator that coordinates many sessions programmatically, use
the [Pi TypeScript SDK](https://pi.dev/docs) (see `docs/sdk.md` in the installed
package). This is the route when you want a service that runs an entire build
pipeline with retries, fan-out, and result aggregation outside the interactive
TUI.

---

## Orchestration design patterns

These patterns recur in every serious subagent setup:

### 1. Role specialization

Give agents narrow, non-overlapping jobs and explicit output contracts.

- **scout** → compressed findings (files + line ranges + key code + architecture)
- **planner** → numbered, concrete steps + files + risks (no edits)
- **worker** → makes changes, reports what changed
- **reviewer** → read-only critique with paths and line numbers

### 2. Chain with a handoff contract

Pass output forward with `{previous}`. Make each agent's output self-contained
for the next agent, because the next agent has **not** seen the original files.

### 3. Fan-out / fan-in

Run independent recon tasks in **parallel**, then aggregate the results into a
single planner/worker chain. Parallel mode is ideal for "map every subsystem"
before a cross-cutting change.

### 4. Context isolation

Delegate anything that would bloat the lead session: long search-and-report
jobs, exhaustive file reads, large diffs. The subagent absorbs the tokens and
returns a digest.

### 5. Model tiering

Route by cost/complexity. Cheap model for search and summarization, strong model
for design and edits. The example does exactly this (Haiku scout, Sonnet
everything else). You can also use a **virtual model** (see the `jev-router.ts`
example) to route planning vs. implementation to different models transparently.

### 6. Session handoff instead of compaction

When a session grows too large, instead of lossy compaction, use a **handoff**
extension (`examples/extensions/handoff.ts`) to summarize the context and start
a fresh session with a self-contained prompt.

---

## Best practices

- **Keep the lead agent small.** The whole point is to protect its context.
- **Write strict output formats** in agent prompts — downstream steps and the
  lead agent both parse them.
- **Restrict tools per role.** Recon and review agents should be read-only.
- **Use chains for sequential dependencies**, parallel for independent work.
- **Let the plan be a checkpoint.** Run `/scout-and-plan` and review before any
  writes happen.
- **Watch the usage stats** per subagent to find where cost/context is spent.
- **Version your agent definitions** by keeping them in `.pi/agents/` and
  committing them to the repo.
- **Package it.** When your orchestration stabilizes, bundle the extension,
  agents, prompts, and skills as a [Pi package](https://pi.dev/docs/packages) and
  install it with `pi install git:github.com/you/your-package`.

---

## Security considerations

- **Extensions run with your full OS permissions.** Only install from trusted
  sources, and review the code.
- **Project-local agents are repo-controlled.** By default the `subagent` tool
  loads only user-level agents. Enabling `agentScope: "both"`/`"project"` lets a
  repository's `.pi/agents/*.md` prompt subagents to read files and run commands.
  Only enable this for repositories you trust.
- The example **prompts for confirmation** before running project-local agents
  (unless the session project is trusted and the agents come from that project's
  own `.pi/agents` directory). Set `confirmProjectAgents: false` only if you
  accept the risk.
- **Reviewers and scouts** should be given read-only tools; treat their "no
  writes" rule as guidance, not a hard sandbox — a tool-scoped model can still
  be instructed to do more if it has `bash`.
- For real isolation, run agents in a **container or micro-VM** (see
  `docs/containerization.md` and the `gondolin/` example).

---

## Limitations

- Single and chain output is **capped at 50 KB / 2,000 lines**; full results are
  kept in tool details (expand with Ctrl+O in the TUI).
- Parallel output has a separate **50 KB budget per task** (up to ~400 KB across
  8 tasks).
- Parallel mode is limited to **8 tasks, 4 concurrent**.
- **Child usage is not added** to the calling session's usage totals (it's shown
  in tool details).
- Agents are snapshotted from each task's effective `cwd` at invocation; relative
  `cwd` values resolve from the session `cwd`.
- Collapsed results show the last ~10 items; expand to see everything.

---

## Troubleshooting

| Symptom | Likely cause / fix |
|---------|--------------------|
| `subagent` tool not available | Extension not installed or not reloaded — check `~/.pi/agent/extensions/subagent/index.ts` and run `/reload`. |
| "Unknown agent: xyz" | Agent `.md` missing from `~/.pi/agent/agents/` (or wrong scope). The error lists available agents. |
| Project agents not found | Default scope is `"user"`. Pass `agentScope: "both"` or `"project"`. |
| Subagent exits non-zero | Expand the tool result — stderr and partial output are preserved. |
| No streaming / no output | Ensure the child is launched with `--mode json` and stdout is piped; check the spawn command with `pi --help`. |
| Child model mismatch | Agents without `model:` inherit the session's model. Set `model:` in the agent or pass `--model`. |

---

## Further reading

- Installed docs: `~/.pi/agent/install/releases/*/node_modules/@earendil-works/pi-coding-agent/docs/`
  — notably `extensions.md`, `skills.md`, `packages.md`, `prompt-templates.md`, `sdk.md`, `codemode.md`.
- Working examples: `.../examples/extensions/` — `subagent/`, `handoff.ts`, `jev-router.ts`, `plan-mode/`, `gondolin/`.
- Pi site: <https://pi.dev> · docs: <https://pi.dev/docs>
