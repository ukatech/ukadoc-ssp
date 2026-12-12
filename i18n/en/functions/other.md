# Features not in the menu

This page describes miscellaneous and experimental features that do not have entries in the [Features menu](index.md).

## MCP server features

MCP (Model context protocol) servers available for Ukagaka include the server built into SSP and online servers for searching documentation and ghosts.

### SSP's built-in MCP server

SSP can act as an MCP server, allowing AI (LLMs) to execute Sakura Script, read the property system, and more.<br>
To use this feature, start SSP, open [127.0.0.1:9801/api/mcp/help](http://127.0.0.1:9801/api/mcp/help), read the instructions, and add the appropriate configuration to `claude_desktop_config.json` or a similar file.<br>
The following features are currently available:

- `get_active_ghost_list` - Get a list of active ghosts (characters).
- `get_status` - Get the current state of each ghost (talking, waiting for a selection, etc.). Equivalent to SSTP EXECUTE GetStatus.
- `get_expression_table` - Get a list of expressions available for a particular ghost (character).
- `get_property` - Get a value from the property system.
- `get_log` - Get error, script, network, update, and status logs. Results can be filtered by ghost name or by entries since the last retrieval (`since_id`).
- SakuraScript - Execute Sakura Script. If strict is specified, references to nonexistent surfaces and similar issues are recorded in the error log, as with SSTP's Option: strict, and can be checked with `get_log`.
- `raise_event` - Raise a SHIORI event (equivalent to Event in SSTP NOTIFY) and play the script returned by the ghost. The returned script is also included in the result. Supports strict.
- reload - Reload ghosts, SHIORI (dictionaries), shells, balloons, and more. Errors during loading can be checked with `get_log`.
- `dump_surface` - Get an image of a character (transparent PNG). If the surface ID is omitted, returns the currently displayed appearance (before scaling and transparency are applied); if specified, returns that surface alone rendered in its initial state. Equivalent to `\![execute,dumpsurface]`; returns one image per call.
- `dump_balloon` - Get an image of a balloon (transparent PNG). Returns its last rendered state. Equivalent to `\![execute,dumpballoon]`. Specify balloonmarker or balloonnum in hide to return the image redrawn without them (2.9.08 and later).

Because the MCP server is a local-only feature, scripts sent through SakuraScript and similar tools are treated as the target ghost's own processing (Owned SSTP), so commands such as `\![reload,...]` can also be executed.<br>
The argument for specifying a ghost (`ghost_name`) accepts either the ghost name or the full path to the ghost's root folder (the folder containing ghost and shell).

### Search Ukagaka documentation with MCP

An MCP server is available for searching UKADOC, YAYA Wiki, Satori Wiki, and Aozora Wiki.<br>
To use the online version, add the following URL as a remote MCP server (such as a custom connector).<br>
<https://ssp.shillest.net/ukadoc/mcp><br>
To run it locally, install and configure ukagaka-doc-mcp, on which the online version is based.<br>
<https://github.com/finelagusaz/ukagaka-doc-mcp>

### Search for ghosts with MCP

An MCP server is available that provides the same search functionality as the ghost search site (<https://buynowforsale.shillest.net/ghosts/>). Add the following URL as a remote MCP server. It only handles public information, so no authentication is required.<br>
<https://buynowforsale.shillest.net/ghosts/mcp><br>
For details, see [here](https://buynowforsale.shillest.net/ghosts/about.html#mcp).

### Have an AI agent configure it

If you use an AI agent that runs on your PC, such as Claude Code, Codex CLI, or Cursor, you can start SSP and ask the agent to configure it with a request like this:

```
SSPのMCPサーバを使えるようにしたい。http://127.0.0.1:9801/api/mcp/help を読んで、あなた自身のMCP設定に追加して。
```

This method cannot be used with browser-based AI (such as claude.ai), because it cannot connect to 127.0.0.1.

#### Configuration instructions for AI agents

1. Fetch `http://127.0.0.1:9801/api/mcp/help`. If you cannot connect, SSP is not running; ask the user to start it.
2. Add an stdio MCP server with no arguments to your own MCP configuration, using the full path to mcp.exe in the page's JSON as the command. The JSON is an example for Claude Desktop, so adapt it to your own configuration format.
3. If the user wishes, also add the online MCP servers above (<https://ssp.shillest.net/ukadoc/mcp> and <https://buynowforsale.shillest.net/ghosts/mcp>) as remote MCP servers.
4. If a restart or a new session is required for the configuration to take effect, tell the user.

## Creating a ghost with an AI agent (Vibe Coding)

The YAYA ghost template "Konno Yayame" includes a development kit for AI coding agents (Vibe Coding Toolkit).<br>
It provides instructions for AI agents (AGENTS.md), procedures for validating dictionaries and surfaces.txt, and more.<br>
<https://github.com/YAYA-shiori/konnoyayame><br>
The repository downloaded as a zip is incomplete, so download it from Releases instead.<br>
For the shell check using SSP's --dump-error-log and the dictionary check using tamac from the [tama debugging tool](https://github.com/YAYA-shiori/tama/blob/master/docs/README_JP.md), which are used in the kit, see [Batch ghost checks (check.md)](https://github.com/YAYA-shiori/konnoyayame/blob/master/docs/agents/workflows/check.md) and [Development commands (commands.md)](https://github.com/YAYA-shiori/konnoyayame/blob/master/docs/agents/commands.md).
