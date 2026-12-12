# 選單中沒有的功能

這裡說明[功能選單](index.md)中沒有列出的各種功能，以及實驗性功能。

## MCP 伺服器支援功能

可用於伺か (Ukagaka) 相關用途的 MCP (Model context protocol) 伺服器，除了 SSP 內建的伺服器外，還有用於搜尋規格文件和人格的線上伺服器。

### SSP 內建的 MCP 伺服器

SSP 可以作為 MCP 伺服器運作，讓 AI（LLM）執行 Sakura Script、讀取屬性系統等。<br>
若要使用此功能，請在 SSP 執行時開啟 [127.0.0.1:9801/api/mcp/help](http://127.0.0.1:9801/api/mcp/help)，閱讀說明，並依照指示加入至 `claude_desktop_config.json` 等設定檔。<br>
目前可使用以下功能。

- `get_active_ghost_list` - 取得作用中的人格（角色）清單
- `get_status` - 取得各人格目前的狀態（對話中、等待選項等），相當於 SSTP EXECUTE GetStatus
- `get_expression_table` - 取得特定人格（角色）可用的表情清單
- `get_property` - 取得屬性系統的值
- `get_log` - 取得錯誤記錄、腳本記錄、網路記錄、更新記錄及狀態記錄。可依人格名稱或上次取得的項目之後（`since_id`）篩選
- SakuraScript - 執行 Sakura Script。指定 strict 時，與 SSTP 的 Option: strict 一樣，指定不存在的 surface 等情況會記錄在錯誤記錄中，可透過 `get_log` 確認
- `raise_event` - 觸發 SHIORI 事件（相當於 SSTP NOTIFY 的 Event），並播放人格回傳的腳本。回傳的腳本也會包含在結果中。可指定 strict
- reload - 重新載入人格、SHIORI（辭典）、外殼、對話方塊等。載入時的錯誤可透過 `get_log` 確認
- `dump_surface` - 取得角色的圖片（透明 PNG）。省略 surface ID 時，會回傳目前顯示的樣貌（套用縮放及透明度之前）；指定時，則回傳以初始狀態繪製的該 surface 單獨圖片。相當於 `\![execute,dumpsurface]`，每次取得一張
- `dump_balloon` - 取得對話方塊的圖片（透明 PNG），回傳最後繪製的狀態。相當於 `\![execute,dumpballoon]`。在 hide 中指定 balloonmarker、balloonnum 時，會回傳排除這些項目後重新繪製的圖片（2.9.08 以後版本）

由於 MCP 伺服器是僅供本機使用的功能，透過 SakuraScript 等方式傳送的腳本會視為目標人格自身的處理（Owned SSTP），也可以執行 `\![reload,...]` 等指令。<br>
指定人格的引數（`ghost_name`）除了人格名稱外，也可以指定人格根資料夾（包含 ghost 和 shell 的資料夾）的完整路徑。

### 透過 MCP 搜尋伺か (Ukagaka) 的規格

有一個 MCP 伺服器可以搜尋 UKADOC、YAYA Wiki、里々Wiki 和蒼空Wiki。<br>
使用線上版時，請將以下 URL 新增為遠端 MCP 伺服器（自訂連接器等）。<br>
<https://ssp.shillest.net/ukadoc/mcp><br>
若要在本機執行，請安裝線上版所使用的 ukagaka-doc-mcp，並完成適當的設定。<br>
<https://github.com/finelagusaz/ukagaka-doc-mcp>

### 透過 MCP 搜尋人格

有一個 MCP 伺服器可以進行與人格搜尋網站（<https://buynowforsale.shillest.net/ghosts/>）相同的搜尋。請將以下 URL 新增為遠端 MCP 伺服器。由於僅處理公開資訊，因此不需要設定驗證。<br>
<https://buynowforsale.shillest.net/ghosts/mcp><br>
詳情請參閱[這裡](https://buynowforsale.shillest.net/ghosts/about.html#mcp)。

### 請 AI 代理程式進行設定

如果您使用 Claude Code、Codex CLI、Cursor 等在本機執行的 AI 代理程式，可以在 SSP 執行時，向代理程式提出以下要求，讓它協助設定。

```
SSPのMCPサーバを使えるようにしたい。http://127.0.0.1:9801/api/mcp/help を読んで、あなた自身のMCP設定に追加して。
```

在瀏覽器中執行的 AI（例如 claude.ai）無法連線至 127.0.0.1，因此無法使用此方法。

#### 給 AI 代理程式的設定步驟

1. 取得 `http://127.0.0.1:9801/api/mcp/help`。如果無法連線，表示 SSP 尚未啟動，請使用者啟動 SSP。
2. 將頁面中 JSON 所列的 mcp.exe 完整路徑設為 command，並以不帶引數的 stdio 格式 MCP 伺服器加入自身的 MCP 設定。JSON 是 Claude Desktop 的範例，請轉換為自身的設定格式。
3. 如果使用者希望，也可將上述線上 MCP 伺服器（<https://ssp.shillest.net/ukadoc/mcp> 和 <https://buynowforsale.shillest.net/ghosts/mcp>）新增為遠端 MCP 伺服器。
4. 如果需要重新啟動或開啟新的工作階段才能套用設定，請告知使用者。

## 想使用 AI 代理程式製作人格（Vibe Coding）

YAYA 用人格範本「紺野ややめ」包含供 AI 程式撰寫代理程式使用的開發工具套件（Vibe Coding Toolkit）。<br>
其中備有供 AI 代理程式使用的指示文件（AGENTS.md），以及辭典和 surfaces.txt 的驗證步驟等。<br>
<https://github.com/YAYA-shiori/konnoyayame><br>
以 zip 下載的儲存庫內容並不完整，請從 Releases 下載。<br>
套件內使用 SSP 的 --dump-error-log 檢查外殼，以及使用[除錯工具 tama](https://github.com/YAYA-shiori/tama/blob/master/docs/README_JP.md) 的 tamac 檢查辭典的步驟，請參閱[人格批次檢查（check.md）](https://github.com/YAYA-shiori/konnoyayame/blob/master/docs/agents/workflows/check.md)及[開發指令一覽（commands.md）](https://github.com/YAYA-shiori/konnoyayame/blob/master/docs/agents/commands.md)。
