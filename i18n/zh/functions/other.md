# 菜单中没有的功能

这里介绍[功能菜单](index.md)中没有列出的各种功能和实验性功能。

## MCP 服务器支持功能

可用于伺か (Ukagaka)的 MCP（Model context protocol）服务器，除了 SSP 内置的服务器外，还有用于搜索规格文档和人格的在线服务器。

### SSP 内置的 MCP 服务器

SSP 可以充当 MCP 服务器，支持从 AI（LLM）执行 Sakura Script、读取属性系统等操作。<br>
要使用此功能，请在 SSP 运行时打开 [127.0.0.1:9801/api/mcp/help](http://127.0.0.1:9801/api/mcp/help)，阅读说明，并尝试将相应配置添加到 `claude_desktop_config.json` 等配置文件中。<br>
目前可以使用以下功能。

- `get_active_ghost_list` - 获取活动人格（角色）的列表
- `get_status` - 获取各人格的当前状态（对话中、等待选择等），相当于 SSTP EXECUTE GetStatus
- `get_expression_table` - 获取特定人格（角色）可用的表情列表
- `get_property` - 获取属性系统的值
- `get_log` - 获取错误日志、脚本日志、网络日志、更新日志和状态日志。可以按人格名称或上次获取位置之后的记录（`since_id`）筛选
- SakuraScript - 执行 Sakura Script。指定 strict 后，与 SSTP 的 Option: strict 一样，指定不存在的 Surface 等操作会被记录到错误日志中，可通过 `get_log` 查看
- `raise_event` - 触发 SHIORI 事件（相当于 SSTP NOTIFY 的 Event），并播放人格返回的脚本。返回的脚本也包含在结果中。可指定 strict
- reload - 重新载入人格、SHIORI（词典）、外壳、对话框等。载入时的错误可通过 `get_log` 查看
- `dump_surface` - 获取角色的图像（透明 PNG）。省略 Surface ID 时返回当前显示的形象（应用缩放和透明度之前）；指定 ID 时返回该 Surface 单独以初始状态绘制的图像。相当于 `\![execute,dumpsurface]`，每次获取一张
- `dump_balloon` - 获取对话框的图像（透明 PNG），返回最后绘制的状态。相当于 `\![execute,dumpballoon]`。在 hide 中指定 balloonmarker、balloonnum 时，返回不包含这些元素的重新绘制图像（2.9.08 及以后版本）

由于 MCP 服务器是仅限本地使用的功能，通过 SakuraScript 等发送的脚本会被视为目标人格自身的处理（Owned SSTP），因此也可以执行 `\![reload,...]` 等操作。<br>
指定人格的参数（`ghost_name`）除了可以填写人格名称，也可以填写人格根文件夹（包含 ghost 和 shell 的文件夹）的完整路径。

### 通过 MCP 搜索伺か (Ukagaka)规格

有一个 MCP 服务器可以搜索 UKADOC、YAYA Wiki、里々Wiki 和 蒼空Wiki。<br>
使用在线版时，请将以下 URL 添加为远程 MCP 服务器（自定义连接器等）。<br>
<https://ssp.shillest.net/ukadoc/mcp><br>
如果希望在本地运行，请安装在线版所基于的 ukagaka-doc-mcp，并进行相应配置。<br>
<https://github.com/finelagusaz/ukagaka-doc-mcp>

### 通过 MCP 搜索人格

有一个 MCP 服务器可以提供与人格搜索网站（<https://buynowforsale.shillest.net/ghosts/>）相同的搜索功能。请将以下 URL 添加为远程 MCP 服务器。由于只处理公开信息，无需配置身份验证。<br>
<https://buynowforsale.shillest.net/ghosts/mcp><br>
详情请参阅[此处](https://buynowforsale.shillest.net/ghosts/about.html#mcp)。

### 让 AI 代理进行配置

如果使用 Claude Code、Codex CLI、Cursor 等在本地电脑上运行的 AI 代理，可以在 SSP 运行时向代理提出如下请求，让它帮您配置。

```
SSPのMCPサーバを使えるようにしたい。http://127.0.0.1:9801/api/mcp/help を読んで、あなた自身のMCP設定に追加して。
```

由于在浏览器中运行的 AI（如 claude.ai）无法连接到 127.0.0.1，因此无法使用此方法。

#### 面向 AI 代理的配置步骤

1. 获取 `http://127.0.0.1:9801/api/mcp/help`。如果无法连接，说明 SSP 尚未启动，请让用户启动 SSP。
2. 将页面内 JSON 中的 mcp.exe 完整路径作为 command，以无参数的 stdio 形式 MCP 服务器添加到自身的 MCP 配置中。JSON 是 Claude Desktop 的配置示例，请转换为自身使用的配置格式。
3. 如果用户需要，也可以将上述在线 MCP 服务器（<https://ssp.shillest.net/ukadoc/mcp> 和 <https://buynowforsale.shillest.net/ghosts/mcp>）添加为远程 MCP 服务器。
4. 如果需要重启或开启新会话才能使配置生效，请告知用户。

## 使用 AI 代理创建人格（Vibe Coding）

YAYA 人格模板「紺野ややめ」包含面向 AI 编程代理的开发工具包（Vibe Coding Toolkit）。<br>
其中提供了面向 AI 代理的指令文件（AGENTS.md），以及词典和 surfaces.txt 的验证步骤等所需内容。<br>
<https://github.com/YAYA-shiori/konnoyayame><br>
以 zip 格式获取的仓库内容不完整，请从 Releases 下载。<br>
工具包内部使用 SSP 的 --dump-error-log 检查外壳，以及使用[调试工具 tama](https://github.com/YAYA-shiori/tama/blob/master/docs/README_JP.md)的 tamac 检查词典，具体步骤请参阅[人格批量检查（check.md）](https://github.com/YAYA-shiori/konnoyayame/blob/master/docs/agents/workflows/check.md)和[开发命令一览（commands.md）](https://github.com/YAYA-shiori/konnoyayame/blob/master/docs/agents/commands.md)。
