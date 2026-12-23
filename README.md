# Unreal Engine Skills for Claude Code

Control Unreal Editor directly from Claude Code, Codex, or the ChatGPT desktop app via MCP. Hundreds of tools exposed via Unreal's ToolsetRegistry across 30+ toolsets: actors, blueprints, materials, Niagara, Control Rigs, Sequencer, State Trees, widgets, Gameplay Ability System, automation testing, and more.

## Contents

### Skills

- **`unreal-mcp`** (`skills/unreal-mcp`) - instructions and workflows for driving the Unreal Editor via MCP.
- **`create-toolset`** (`skills/create-toolset`) - authoring or extending a toolset registered with `ToolsetRegistry`.
- **`unreal-skill`** (`skills/unreal-skill`) - creating or reviewing an Unreal Engine Agent Skill.

Each skill also has an `agents/openai.yaml` with the display name and short description that Codex and ChatGPT show.

### Hooks

- **SessionStart** (`hooks/unreal-context.sh`) - injects a short note identifying the repo as an Unreal Engine project so the agent defaults to UE conventions (C++/`UObject`, Slate, UHT), prefers the `unreal-mcp` skill, and knows whether the MCP client config exists yet. Runs on `startup`, `resume`, and `clear`. Claude Code loads it from `hooks/hooks.json`; Codex loads `hooks/codex-hooks.json`, which passes `--client codex`.

### Manifests

| File | Read by |
|---|---|
| `.claude-plugin/plugin.json` | Claude Code |
| `.codex-plugin/plugin.json` | Codex CLI, the Codex IDE extension, and Codex in the ChatGPT desktop app |
| `.agents/plugins/marketplace.json` | Codex, when this repository is added as a marketplace |

Keep `version` the same in both `plugin.json` files.

## Prerequisites

1. **Unreal Editor** with the **ModelContextProtocol** and **AllToolsets** plugins enabled (`AllToolsets` provides the tools; the server exposes none without it)
2. **Editor running to execute tools**, with the MCP server started. Run `ModelContextProtocol.StartServer`, or enable `bAutoStartServer` through `skills/unreal-mcp/references/setup.md`. The optional proxy can keep the client connection open while the editor is stopped.
3. **A bash shell on `PATH`** - required for the `SessionStart` hook (see **Platform Support**)
4. **An MCP client on the same machine as the editor** - Claude Code, or Codex (CLI, IDE extension, or the ChatGPT desktop app). The server listens on `127.0.0.1`, so ChatGPT on the web and on mobile can't reach it.

## Platform Support

Supported: **macOS**, **Linux**, and **Windows via Git Bash or WSL**.

The `SessionStart` hook is a bash script (`hooks/unreal-context.sh`) invoked by `hooks/hooks.json` as `bash ${CLAUDE_PLUGIN_ROOT}/hooks/unreal-context.sh`. It requires a working `bash` on `PATH`:

- **macOS / Linux:** works out of the box.
- **Windows:** install **Git for Windows** (provides Git Bash) or run Claude Code or Codex under **WSL**. Native PowerShell without one of those does not have `bash` on `PATH`, and the hook will not run. The plugin's MCP tools still work; you just lose the short project-context note the hook injects at session start. There is no separate PowerShell companion script today.

Codex runs hooks through `$SHELL -lc` on macOS and Linux, and through `cmd.exe` on native Windows. `hooks/codex-hooks.json` therefore has a `commandWindows` variant that uses `%PLUGIN_ROOT%`; it still needs Git Bash's `bash` on `PATH`.

## Installation

### Claude Code

This plugin is published in Anthropic's official Claude Code plugin marketplace, `claude-plugins-official`, which is available automatically when you start Claude Code. Browse it at [claude.com/plugins](https://claude.com/plugins) or in the **Discover** tab of the `/plugin` panel.

#### Install for a single developer

In Claude Code:

```
/plugin install unreal-engine-skills-for-claude-code@claude-plugins-official
```

If the official marketplace is not present, add it first, then run the install command above:

```
/plugin marketplace add anthropics/claude-plugins-official
```

#### Install for a team

Commit this to `.claude/settings.json` in the project that should use the plugin. Anyone who trusts the project folder is prompted to install it automatically:

```json
{
  "enabledPlugins": {
    "unreal-engine-skills-for-claude-code@claude-plugins-official": true
  }
}
```

### Codex and the ChatGPT desktop app

The Codex CLI, the Codex IDE extension, and Codex in the ChatGPT desktop app share plugins and MCP configuration, so install once from a terminal:

```bash
codex plugin marketplace add mdedys/unreal-engine-skills-for-claude-code-plugin
```

```bash
codex plugin add unreal-engine-skills-for-claude-code@unreal-engine-skills
```

You can also install it from `/plugins` in Codex after adding the marketplace. Run `codex plugin marketplace upgrade unreal-engine-skills` to pick up new versions.

Then connect Codex to the editor. Pick one:

- **Per project (preferred):** run `ModelContextProtocol.GenerateClientConfig Codex` in the editor console. It writes `.codex/config.toml` at the workspace root. Codex reads project config only after you trust the project.
- **For every project:** add the server to your user config:

  ```bash
  codex mcp add unreal-mcp --url http://127.0.0.1:8000/mcp
  ```

The first time a session starts after installation, Codex lists the plugin's `SessionStart` hook as untrusted and does not run it. Review and approve it in `/hooks`.

**ChatGPT on the web and on mobile** runs in OpenAI's cloud and can't connect to a server on `127.0.0.1`. Use Codex on the machine that runs Unreal Editor for anything that touches the editor.

## Verification

1. Launch Unreal Editor, then run `ModelContextProtocol.StartServer` in the console to start the MCP server.
2. Check the Output Log for MCP server startup messages.
3. In Claude Code, run `/plugin`. The **Installed** tab should list `unreal-engine-skills-for-claude-code` as enabled. This confirms the plugin itself (skills, hooks) is loaded.
4. Run `/mcp`. Check for `unreal-mcp`, or `unreal-mcp-proxy` if you installed the proxy. A connected proxy does not prove that Unreal is reachable.
5. Try: "List all actors in the current level".

In Codex, step 3 is `/plugins` (or `codex plugin list`), and step 4 is `/mcp` (or `codex mcp list`).

## Configuration

The default port is **8000** with URL path `/mcp`. If the port is in use, run `ModelContextProtocol.StartServer <port>` in the console with a different port number.

> **Note:** This plugin does not ship a static `.mcp.json` or `.codex/config.toml`. Run `ModelContextProtocol.GenerateClientConfig ClaudeCode` (or `Codex`) in the editor console to generate it from the current server port and URL; re-run after changing either. The Codex writer will not overwrite an existing `.codex/config.toml`, so edit that file by hand after a port change.

### Optional proxy for editor recovery

If your engine build includes `Engine/Plugins/Experimental/ModelContextProtocol/Extras/Proxy`, you can use its `unreal_mcp_proxy` executable.

The proxy keeps the client-facing MCP session open while Unreal is unavailable and reconnects when Unreal starts again. It stores Unreal's native tool catalog as a temporary fallback. Cached tools do not prove that live calls can succeed. Without a cache, it exposes only `unreal_mcp_status` until the client fetches the recovered catalog.

See [proxy setup](skills/unreal-mcp/references/setup.md#4-optional-install-the-proxy) for platform binaries and installation commands. See [proxy recovery](skills/unreal-mcp/references/operations.md#proxy-recovery) for status, cached catalogs, and connection failures.

**Tool search** is enabled by default: the MCP server exposes three meta-tools (`list_toolsets`, `describe_toolset`, `call_tool`) instead of the full tool catalog, so the agent discovers toolsets on demand, the prompt cache stays warm, and discovered tools are callable on the same turn through `call_tool`. Toggle with the `bEnableToolSearch` setting in `[/Script/ModelContextProtocolEngine.ModelContextProtocolSettings]`; when disabled, every tool is registered upfront (path used by the hash-mapping commandlet). The model-facing usage contract lives in `skills/unreal-mcp/SKILL.md`.

## Security

Installing this plugin gives the agent (Claude or Codex) broad, live access to the running Unreal Editor. Treat that access the same way you would treat running arbitrary code from an assistant, because in practice it is.

**Localhost is not a trust boundary.** The MCP server binds to `localhost:8000` with origin validation. Origin validation protects against a browser tab talking to the server, but any process running as the same user on the same machine can connect. Do not run the MCP server on shared or untrusted machines, and do not expose the port outside the loopback interface.

**`ProgrammaticToolset.execute_tool_script` executes arbitrary Python** inside the editor process. That script has full access to every toolset API, the project on disk, the asset database, and editor-privileged functions. Treat every invocation as a privileged operation that can mutate, move, or delete project content, and expect it to succeed without a second confirmation when approvals are disabled.

**`--dangerously-skip-permissions` (Claude Code) and `--dangerously-bypass-approvals-and-sandbox` (Codex) remove the per-tool approval gate.** In that mode the agent can drive the editor and run Python through `execute_tool_script` with no further consent. A bad prompt in that mode can reach into the project and modify a large amount of state before you notice. Prefer not to use either flag while this plugin is loaded; if you do, keep the blast radius small (narrow prompts, read-heavy tasks, a throwaway sandbox project).

**Source-control hygiene.** MCP tools edit live `UObject` state and can mutate, move, or delete VCS-tracked assets in a single call. Save and commit (or shelve) before any long MCP-driven session so the working copy is recoverable if the agent produces an unexpected result. Review the diff before submitting.

## What's Available

All tools are auto-discovered by the MCP client. No manual configuration needed. Tools cover the full editor surface across these domains:

- **Actors and Scene** - spawn, transform, inspect, and delete actors; manage components and outliner folders
- **Blueprints** - create, edit graphs, add nodes, connect pins, manage variables, compile
- **Assets and Content** - find, load, save, move, duplicate assets; edit Data Tables, Curve Tables, String Tables
- **Materials** - author material graphs, create and configure material instances
- **Meshes and Textures** - inspect/edit static and skeletal meshes, LODs, collisions, Nanite, sockets, bones
- **Animation** - build Control Rigs, inspect State Trees and Behavior Trees
- **Sequencer** - create and edit Level Sequences, keyframe animation, manage cameras, Control Rig integration, FBX import/export
- **VFX** - author Niagara systems and Dataflow graphs
- **UI** - build UMG widget blueprints, automate Slate UI interaction
- **Gameplay** - manage gameplay tags, inspect GAS state, create Game Feature Plugins, edit physics assets
- **Testing** - discover, run, and inspect C++ automation tests with detailed results
- **Editor** - screenshots, camera control, actor/asset selection, content browser, log inspection
- **Scripting** - batch multiple tool calls into a single Python script execution
