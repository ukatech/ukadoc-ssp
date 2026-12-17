# 啟動選項一覽

啟動 ssp.exe 時，可以附加以下選項（開關）。

## 什麼是啟動選項？

這是在啟動 Windows 軟體時，切換設定並執行的機制。<br>
如需了解詳情，請搜尋執行選項、命令列選項、啟動選項等詞彙。

## 使用方法

使用方法有很多種。<br>
例如，也可以從「命令提示字元」或「執行」使用。<br>
這裡介紹建立專用於啟動選項的捷徑的方法。

1. 建立 ssp.exe 的捷徑。<br>
   例：在 ssp.exe 上按右鍵→建立捷徑
2. 開啟所建立捷徑的內容。<br>
   例：在捷徑上按右鍵→內容
3. 確認內容的「目標」欄位中有 ssp.exe 的路徑後，用「""」將整個路徑括起來。
4. 在括起來的路徑後面加上一個半形空格，再輸入下列啟動選項。<br>
   例："C:/User/Document/略/SSP/ssp.exe" --random
5. 按下「確定」按鈕關閉內容視窗，並順便為捷徑取個容易辨識的名稱。<br>
   例：SSP-隨機啟動
6. 執行該捷徑時，與一般啟動 ssp.exe 不同，會套用選項設定後啟動。

## 選項一覽

建議各選項使用 `--オプション名` 格式。為了向下相容，仍可繼續使用 `/x` / `-x` 格式的短選項。

需要指定值的選項，請如 `--オプション名 値` 所示，以半形空格分隔選項名稱與值。若值中含有空白，請用「""」括起來。

2.8.97 之後也輔助支援 `--オプション名=値` 格式（例：`--sstp-listen=9900`）。本頁的說明以空格分隔為主。請注意，`/x` 格式的短選項不能使用 `=` 格式。

- [--option 選項](#--option-オプション)
- [一般選項](#一般オプション)
- [離線 Surface 傾印](#オフラインサーフェスダンプ)
- [離線工具](#オフラインツール)
- [主程式更新](#本体更新)
- [其他](#その他)

### --option 選項

--option 選項可以用逗號分隔，指定多個選項（例：`--option bootunlock,standalone`）。

| 開關 | 功能 |
|---|---|
| --option nobootcheck<br>（舊版：/o nobootcheck） | 停用異常結束檢查 |
| --option layered<br>（舊版：/o layered） | 啟用半透明視窗 |
| --option region<br>（舊版：/o region） | 停用半透明視窗（區域模式） |
| --option bootunlock<br>（舊版：/o bootunlock） | 略過重複啟動檢查 |
| --option standalone<br>（舊版：/o standalone） | 當 SSP.exe 已經啟動時，停用將安裝或啟動人格等處理交給執行中的 SSP.exe 的機制，一律由自身啟動人格或進行安裝。<br>如 --option bootunlock,standalone 般與略過重複啟動檢查的選項一併指定，即可完全不顯示警告，同時啟動多個 SSP.exe。 |
| --option kiosk<br>（舊版：/o kiosk） | 啟用 KIOSK 模式。其行為如下。 \[2.6.54～\]<br>啟用 --option bootunlock,standalone<br>alignmenttodesktop 一律設為 free<br>不接受滑鼠及鍵盤輸入<br>完全不干預重複啟動檢查<br>不顯示通知區域圖示及工作列圖示<br>不儲存 SSP 所管理的人格與外殼設定<br>不顯示表示啟動中的視窗<br>不顯示錯誤通知 |
| --option readonly<br>（舊版：/o readonly） | 啟用唯讀模式。 \[2.8.96 之後\]<br>啟動時不對使用者環境進行任何永久性變更。適合用於不想影響設定就測試功能，或在他人的電腦上暫時使用 SSP 等情況。<br>畫面上的行為及與人格的互動皆與平常相同，不會像 KIOSK 模式一樣封鎖輸入或限制顯示。此模式獨立於 KIOSK 模式，也可以如 --option kiosk,readonly 般搭配使用。<br><br>其行為如下。<br>啟用 --option bootunlock,standalone（因為若將處理交給執行中的 SSP，該 SSP 仍會寫入設定）<br>完全不干預重複啟動檢查<br>完全不儲存偏好設定、人格、外殼、對話方塊及外掛程式的設定<br>不儲存啟動記錄、使用統計、快取、Cookie、vanish 記錄、SSTP 設定、POP 設定，以及伺か (Ukagaka) 即時通訊的資訊與記錄<br>不儲存行事曆的行程（schedule.ics）<br>不進行存檔共享（既不匯出至雲端，也不從雲端還原至本機）<br>不寫入登錄。不進行檔案關聯、建立捷徑、登錄跳躍清單或新增至「最近使用的項目」<br>不變更桌面桌布及背景色<br>不清空資源回收筒<br>即使執行 vanish 也不刪除人格資料夾<br>不自動更新主程式、人格、對話方塊、外掛程式及語言資源。也不手動進行線上更新或安裝 NAR<br>不安裝 `initial_install.nar`<br>不透過 SNTP 進行 NTP 時間同步<br><br>設定值本身仍可照常變更，但由於結束時不會寫回檔案，因此不會保留至下次啟動。<br>請注意，運作所需的暫存檔（暫存資料夾）仍會照常建立，並在結束時捨棄。2.9.50 之後，為避免影響其他執行中的 SSP 的暫存檔，會使用此 SSP 專用的資料夾（`temp\ssptmp_プロセスID`）。<br>2.9.50 之後，異常結束時會先輸出 `STACKTRC.TXT`，然後直接結束，不顯示提示回報的對話方塊（避免在刻意使程式當機的測試或自動化使用時停住）。 |
| --option dontloadmodule<br>（舊版：/o dontloadmodule） | 不載入 SHIORI/MAKOTO/PLUGIN/HEADLINE/CALENDAR 類模組 |
| --option dpiaware<br>（舊版：/o dpiaware） | 將 DPI 感知模式設為 Per-Monitor V2 後啟動 |
| --option callghost<br>（舊版：/o callghost） | 與 --install 同時使用時，安裝完成後會自動呼叫人格。 |
| --option deletesource<br>（舊版：/o deletesource） | 與 --install 同時使用時，成功安裝 NAR 後會刪除該 NAR。 |

### 一般選項

| 參數 | 功能 |
|---|---|
| --fmo-name FMO名稱<br>（舊版: /f FMO名稱） | 強制將寫入的 FMO 名稱改為指定的名稱。 |
| --random<br>（舊版: /r） | 不論設定為何，隨機啟動人格。 |
| --boot-background \[2.9.41以後\] | 啟動 SSP 時，將啟動的人格顯示在其他應用程式視窗後方。此功能可避免在 Windows 啟動後立即透過啟動項目啟動 SSP 時，人格出現在其他工作視窗前方。<br>啟動多個人格時（例如透過 `--ghost` 指定多個人格，或上次結束時啟動了多個人格），所有人格都會顯示在後方。<br>即使啟用了「說話時顯示在最前方」設定，啟動後第一次說話時也不會顯示在最前方。第二次以後則會依照設定顯示在最前方。<br>僅在本次啟動時覆寫偏好設定「人格(1)」中的「[啟動時將人格顯示在其他視窗後方](../config/ghost.md)」。此選項優先於設定，且不會儲存至設定中。<br>`--boot-background` 和 `--boot-background=on` 會啟用此功能，`--boot-background=off` 則會停用（即使設定為 ON 也會顯示在前方）。在 `--boot-background` 後方以空格分隔放置非其他選項的字詞時，該字詞會被讀取為值，因此建議使用 `=` 連接。<br>設定為永遠顯示在最前方的人格不受影響。重新載入、切換或呼叫人格時，此功能不會作用。<br>在視窗模式下，會將人格所在的視窗顯示在後方（每個人格獨立時為該人格的視窗，共用時為所有人格共用的視窗）。<br><br>範例：`ssp.exe --boot-background --ghost "ゴースト名"` |
| --ghost 資料夾名稱/人格名稱<br>（舊版: /g 資料夾名稱/人格名稱） | 啟動指定的人格。以空格分隔可啟動多個人格。2.9.35 以後，也可以指定人格的 UUID（屬性系統中的 `uuid`，格式如 `R5dVNluBvKjtQqjP0dAuoA==`），取代資料夾名稱/人格名稱。在 SSP 啟動時指定的話，會將指定人格中的第一個作為第 1 組人格啟動。<br>2.8.99 以後，在 SSP 啟動時指定人格資料夾的絕對路徑（例如：`ssp.exe --ghost "C:\Users\user\Desktop\myGhost"`）時，若該人格不在讀取資料夾中，會僅在本次執行期間將其上層資料夾（此例中為 `C:\Users\user\Desktop\`）暫時加入人格讀取資料夾，再啟動人格。僅適用於包含 `ghost\master\descript.txt` 的資料夾。<br>暫時加入的資料夾不會儲存至設定中，在資料夾設定畫面會顯示為「(temporary)」，無法編輯或刪除等，也不會成為人格安裝位置的候選項目。若從資料夾設定畫面明確加入相同的資料夾，則會將其儲存為一般讀取資料夾。<br>如果 SSP 已經啟動（即指定內容會轉交給執行中的 SSP），則不會執行此處理。 |
| --help<br>（舊版: /?） | 在瀏覽器中開啟啟動選項的說明頁面。 |
| --help 檔案名稱<br>（舊版: /? 檔案名稱） | 在瀏覽器中開啟指定檔案名稱的說明頁面。 |
| --ukagaka-link x-ukagaka-link:URL<br>（舊版: /m x-ukagaka-link:URL） | 執行與開啟 x-ukagaka-link:URL 時相同的動作。在 SSP 啟動時指定的話，會等到第 1 組人格啟動後才執行。<br>2.9.41 以後，在 SSP 啟動時指定 `type=event&ghost=ゴースト名` 格式的 URL 時，會啟動該人格（若有指定 `--ghost`，則優先使用該選項）。若找不到對應的人格，則會啟動一般的啟動人格。如果 SSP 已經啟動，則不會額外啟動人格。 |
| --install NAR檔案名稱<br>（舊版: /i NAR檔案名稱） | 安裝 NAR。如果已有執行中的 SSP，會將安裝處理交給該 SSP；否則會自行完成安裝處理後繼續啟動。<br>以空格分隔指定多個 NAR 時，會依序安裝。<br>即使接手處理的 SSP 正在顯示未安裝人格的警告對話視窗（「請想辦法處理」對話視窗），也能處理。<br>此外，在此情況下若同時指定 --option callghost，會自動按下警告對話視窗中的繼續啟動按鈕，繼續啟動。 |
| --ssf SSF檔案名稱<br>（舊版: /s SSF檔案名稱） | 執行 [SSF 檔案](https://emily.shillest.net/specwiki/?SSP/%E4%BB%95%E6%A7%98%E6%9B%B8/SSF%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)。在 SSP 啟動時指定的話，會等到第 1 組人格啟動後才執行。 |
| --windowmode 模式 \[可省略\] | 2.8.78 起，以實驗性功能「[視窗模式](windowmode.md)」啟動。將視窗內視為一個虛擬螢幕來啟動人格，方便進行擷取等操作，並避免影響整個桌面。<br>2.8.86 起可指定模式。可指定的值如下。省略時會依照上次的設定（初始值為 shared）。<br>shared：將所有執行中的人格集中在同一個視窗中。<br>perghost：每個人格各自使用一個視窗。<br>2.8.86 以後，視窗模式的狀態會儲存為設定，因此即使不加此選項，也會以上次的狀態啟動。若要關閉，請從右鍵選單的「選項」或偏好設定的「直播」切換。 |
| --sstp-listen 接聽位址 | 暫時指定 SSTP 伺服器的接聽位址並啟動。 \[2.8.97以後\]<br>不會讀取已儲存的 SSTP 伺服器接聽設定，只會在指定的位址接聽。<br>本次執行期間的接聽設定不會儲存。偏好設定中的 SSTP 伺服器清單僅供檢視，無法新增、刪除或編輯（只能使用重新接聽的「Retry Listen」）。<br>此選項預期與 --option readonly 搭配使用，以啟動不會干擾其他執行中 SSP 的測試用 SSP。<br><br>可用逗號分隔指定多個接聽位址。格式如下。<br>連接埠號碼：在 IPv4 和 IPv6 的迴路位址（127.0.0.1 和 ::1）接聽。例如：9801<br>localhost:連接埠號碼：與只指定連接埠號碼時相同。<br>IPv4位址:連接埠號碼：只在指定的位址接聽。指定 0.0.0.0 時，會在所有 IPv4 網路介面上接聽。例如：192.168.0.5:9801<br>\[IPv6位址\]:連接埠號碼：IPv6 位址須以 \[\] 括住。指定 \[::\] 時，會在所有 IPv6 網路介面上接聽。例如：\[::1\]:9801<br>none：完全不接聽。省略接聽位址時也相同。<br><br>位址須以數值指定（除了 localhost，不能使用主機名稱）。<br>格式錯誤或接聽失敗的位址會被忽略，並記錄在錯誤記錄中。即使如此，也不會恢復使用已儲存的設定。<br>請注意，指定迴路位址以外的位址時，將會接受來自其他電腦的 SSTP。<br><br>範例：`ssp.exe --option readonly --sstp-listen 9900,[::1]:9901` |
| --guifont 字型名稱 \[2.8.75以後\] | 指定 GUI 使用的字型。並非所有字型都會完全替換，目前選單的部分項目和標題列等仍不會變更。 |
| --time-shift 值 \[2.9.39以後\] | 在啟動時指定「虛擬變更目前時間」（時光機）的時間差，供測試會依日期或時間改變行為的人格使用。<br>請使用 `--time-shift=+3600` 這類以 `=` 連接的格式指定（因為以 `-` 開頭的值若以空格分隔，將無法與選項名稱區別）。<br>此指定僅在本次執行期間有效，不會儲存至設定中。即使設定中已儲存時間差，也會以此指定為優先。<br><br>值為下列其中一種。<br>+秒 或 -秒：時間差本身（秒數），必須包含正負號。例如：+86400（1天後）、-3600（1小時前）<br>0：將時間差設為0（維持實際時間）。<br>ISO8601 格式的日期時間：計算與實際時間的差值，使時間變為指定的日期時間。若未指定時區，則視為本地時間。時鐘不會停止，而是從該日期時間繼續前進。例如：2026-12-31T23:59:50<br><br>時間差的範圍最大約為200年，不足一秒的部分會捨去。無法解析的值會被忽略（時間差維持為0），並記錄在錯誤記錄中。<br>使用此選項啟動時，不會顯示提醒設定中仍有時間差的提示（面向開發者的對話方塊）。<br><br>範例：`ssp.exe --option readonly --time-shift=2026-12-31T23:59:50` |
| --allow-timemachine-control \[2.9.39以後\] | 允許透過 Sakura Script `\![timemachine,set,値]` / `\![timemachine,reset]` 及 SSTP 的 EXECUTE `SetTimeShift`，在執行期間「虛擬變更目前時間」。供測試使用。<br>啟動時若未指定此選項，這些指令不會執行任何動作，並會在錯誤記錄中記錄警告（以防止人格腳本或外部程式變動整體時鐘）。<br>時間差值的格式與 --time-shift 相同。 |

### 離線表面圖片匯出

| 參數 | 功能 |
|---|---|
| --offline-dump 資料夾路徑 | 以離線匯出模式啟動。不需實際啟動人格，讀取指定人格資料夾中的 surfaces.txt，匯出表面圖片後立即結束。不會載入 SHIORI/MAKOTO/PIRO，也不會建立視窗或訊息迴圈。<br>引數請指定人格的資料夾路徑（末尾的 \\ 可省略）。<br>自 2.8.98 起，離線匯出相關選項（此選項、--dump-output-dir、--dump-error-log）若指定相對路徑，會以啟動 SSP 時的目前工作目錄為基準解析。<br><br>範例：`ssp.exe --offline-dump "C:\SSP\ghost\myGhost" --dump-surface-list "0,1" --dump-output-dir "C:\dump"` |
| --dump-shell 資料夾名稱或名稱 \[可省略\] | 與 --offline-dump 搭配使用。以資料夾名稱（即 shell 下的相對路徑）或名稱指定要匯出的外殼。省略時使用 descript.txt 指定的預設外殼（通常是 master）。<br>自 2.8.98 起，若找不到指定的外殼，不會改用預設外殼匯出，而是在錯誤記錄中記錄 Error，且不輸出任何內容。 |
| --dump-scope (範圍 ID) \[可省略\] | 與 --offline-dump 搭配使用。指定匯出圖片的範圍 ID。省略時為 0。 |
| --dump-surface-list 清單 \[可省略\] | 與 --offline-dump 搭配使用。以逗號分隔要匯出的表面。可省略 surface 編號的前綴（surface）。也可使用 [surfaces.txt 的表面 ID 指定擴充格式](https://ssp.shillest.net/ukadoc/manual/descript_shell_surfaces.html#caption_surfacebraceID)。<br>範例：`--dump-surface-list "0,1,10"`<br>省略此選項時不會匯出表面（可搭配 --dump-error-log，僅輸出解析錯誤）。<br>自 2.8.98 起，不僅第一個項目，各個項目都可省略前綴（例如 `"0,surface1"`）。此外，以單一編號而非範圍指定的表面不存在時，會在錯誤記錄中記錄 Warning（不記錄指定範圍內缺少的編號）。 |
| --dump-output-dir 目錄 \[可省略\] | 與 --offline-dump 搭配使用。指定匯出圖片的輸出目錄。省略時使用目前工作目錄（2.8.97 以前省略時不會匯出）。 |
| --dump-output-prefix 前綴 \[可省略\] | 與 --offline-dump 搭配使用。指定輸出檔名中表面編號前面的部分。預設的「surface」會被此字串取代（而非附加在後面）。省略時為「surface」。<br>範例：指定 `--dump-output-prefix "x_"` 時，表面 0 的檔名為 `x_0.png`（不是 `x_surface0.png`）。 |
| --dump-error-log 檔案路徑 \[可省略\] | 與 --offline-dump 搭配使用。將載入外殼時的錯誤記錄（例如 surfaces.txt 的解析錯誤）寫入指定路徑。<br>省略 --dump-surface-list 並只指定此選項，即可不匯出圖片，僅執行錯誤檢查。<br>範例：`ssp.exe --offline-dump "C:\SSP\ghost\myGhost" --dump-error-log "C:\dump\error.csv"`<br><br>輸出格式：附有 BOM 的 UTF-8 CSV（換行使用 CRLF）。每行一筆，各欄位以 " 括住，欄位中的 " 會以 "" 跳脫。<br>`"時刻","ゴースト名","レベル","内容"`<br>時間：HH:MM:SS 格式。<br>層級：Info / Notice / Warning / Error / Critical / System 其中之一。<br>內容：記錄的正文。自 2.8.94 起，SERIKO 相關記錄會如 `[SERIKO] shell\master\surfaces.txt:Line=12:Surface=10 ...` 所示，附上定義來源的檔案（相對於人格資料夾的路徑）和行號。重複定義的記錄也會以 `(ファイル名:Line=n)` 的形式一併列出先前定義的位置。<br>自 2.8.94 起，指定此選項時最多保留 10000 筆記錄，也不會將內容相似的記錄合併為摘要列（層級為 System），因此不會遺漏記錄。<br>若沒有任何記錄，則不會建立檔案（即使相同路徑已有檔案，也不會覆寫或刪除）。<br><br>結束代碼：自 2.8.94 起，程序會依記錄中最嚴重的層級，以對應的結束代碼結束。<br>0：沒有記錄，或只有 Info/Notice<br>1：有 Warning（沒有 Error/Critical）<br>2：有 Error（沒有 Critical）<br>3：有 Critical<br>若人格本身載入失敗（例如無法讀取指定資料夾的 descript.txt），則不會輸出記錄，結束代碼也會是 0。 |
| --dump-surface-option 選項 \[可省略\] \[2.8.57 以後\] | 指定離線匯出功能的選項。可指定的選項如下。<br>backlog：裁切與對話記錄功能相同的區域（臉部周圍）。但不會縮放，會直接輸出合成圖片。<br>collision：繪製碰撞判定（collision）的形狀和名稱後輸出。與開發用面板的碰撞判定顯示相同，但名稱一律顯示，且不會繪製表面外框、有效範圍、重疊判定範圍等外接矩形。\[2.8.98 以後\]<br>自 2.8.98 起，可用逗號分隔來指定多個選項（例如：`--dump-surface-option backlog,collision`）。<br>若此選項未指定 collision，則不論使用者設定（開發用面板的碰撞判定顯示）為何，都不會繪製碰撞判定。 |
| --dump-bind 換裝指定 \[可省略\] \[2.9.05 以後\] | 與 --offline-dump 搭配使用。指定匯出時的換裝狀態。<br>可用分號分隔，指定多組「類別名稱,部件名稱,ON/OFF」。意義與 [`\![bind]`](https://ssp.shillest.net/ukadoc/manual/list_sakura_script.html#_!_bind,カテゴリ名,パーツ名,数値_) 相同，在互斥的類別中將部件設為 ON 時，同一類別的其他部件會變成 OFF。<br>部件名稱留白或設為 `__ALL__` 時，會套用至類別內的所有部件。<br>ON/OFF 使用 1 或 true 表示 ON，0 或 false 表示 OFF。省略時視為 ON（`\![bind]` 省略時會反轉，此處則不會反轉）。<br>範例：`--dump-bind "頭,帽子;服,制服;アクセサリ,__ALL__,0"`<br><br>基準狀態為外殼的 descript.txt 所指定的各部件預設值（`sakura.bindgroup*.default`），不會使用使用者最後換裝的狀態（`shell\profile` 內的儲存值）。只有指定的部件會在此基礎上變更。<br>換裝會套用至 --dump-scope 指定的範圍。<br>指定不存在的類別或部件時，會記錄 Warning（--dump-error-log 的結束代碼為 1），僅忽略該項指定並繼續匯出。<br>類別名稱和部件名稱前後的空白不會被移除，請勿在逗號後加入空白。 |
| --dump-animation 動畫 ID \[可省略\] \[2.9.05 以後\] | 與 --offline-dump 搭配使用。如同 `\i[ID]` 一樣播放指定的動畫，並以連續編號輸出每一影格的圖片。只能指定一個 ID（除了數值外，也可如同 `\i[ID]` 一樣使用 surfaces.txt 中為動畫設定的名稱）。<br>對每個表面，首先以 `surface0.png` 輸出與一般匯出相同的圖片（runonce 動畫播放一輪後的狀態），接著每當指定動畫的圖樣前進，就以 `surface0_0000.png`、`surface0_0001.png`…等從 0 開始的 4 位數連續編號輸出。--dump-output-prefix 和 --dump-surface-option 的設定也會套用至連續編號的圖片。<br>範例：`ssp.exe --offline-dump "C:\SSP\ghost\myGhost" --dump-surface-list "0" --dump-animation 10 --dump-output-dir "C:\dump"`<br><br>runonce、always 等動畫會與一般匯出時一樣運作，指定的動畫會疊加在其上。只有指定動畫本身的圖樣會產生連續編號圖片，即使 always 動畫前進，圖片數量也不會增加。<br>指定動畫前進至最後一個圖樣時（always 的情況下為播放一輪時）結束。若因其他動畫的 stop 或互斥而停止，也會在該處結束。<br>由 start、alternativestart、parallelstart 啟動的其他動畫不會產生連續編號圖片。若指定動畫包含這些圖樣，會記錄 Warning（輸出仍會繼續）。<br>start、stop 類型的圖樣不會改變圖片，因此不計為連續編號中的一個影格。<br>若指定的 ID 不存在於該表面，或因換裝停用、互斥中等原因無法播放，會記錄 Warning，且該表面只輸出一般的單張圖片。<br>連續編號最多輸出 10000 張（至 `_9999`），達到上限時會記錄 Warning 並中止。 |

### 離線工具

| 開關 | 功能 |
|---|---|
| --offline-tool 類型 \[2.9.01以後\] | 以離線工具模式啟動。從 --target-dir 指定的資料夾建立 NAR、更新定義檔或壓縮檔後立即結束，不會啟動人格。不會觸發任何人格事件，也不會建立視窗或訊息迴圈。<br>處理方式與 Sakura Script 的 `\![execute,createnar]` / `\![execute,createupdatedata]` / `\![execute,compressarchive]` 相同，但輸出位置不受限制（例如僅限 SSP 管理的資料夾等），可以自由指定。<br>類型請指定以下其中一種（不區分大小寫）。<br><br>nar：建立 NAR 檔案。`developer_options.txt` 的 nonar 設定及 .narignore 等排除規則，與一般建立 NAR 時相同，均會套用。若資料夾根目錄下沒有 install.txt，會從 descript.txt（或 `ghost\master\descript.txt`）判定類型與名稱，在目標資料夾中建立 install.txt 後將其打包。若無法判定類型與名稱，則會失敗。<br>updatedata：建立更新定義檔。若 --output 的檔名以 .dau 結尾，則使用與 updates2.dau 相同的格式；否則使用 updates.txt 格式，只建立指定的單一檔案。不會建立或刪除目標資料夾根目錄及 `ghost\master` 中的 updates2.dau / updates.txt。`developer_options.txt` 的 noupdate 設定及 .updateignore 等排除規則，與一般情況相同，均會套用。<br>archive：直接壓縮目標資料夾。不會讀取 .narignore 等排除設定（不會打包隱藏檔案及隱藏資料夾）。格式由 --output 的副檔名決定，.7z 使用 7z 格式，其他則使用 zip 格式。<br><br>無論使用哪種類型，若輸出檔案已存在，都會覆寫。若輸出位置位於目標資料夾內，則不會將該檔案本身打包進去。輸出資料夾必須事先存在。<br>若 --target-dir 或 --output 指定相對路徑，會以啟動 SSP 時的目前工作目錄為基準解析。<br><br>結束代碼：<br>0：成功<br>1：引數無效（類型不明、省略 --target-dir 或 --output、--target-dir 不存在或不是資料夾）<br>2：建立失敗（無法寫入輸出位置、無法判定 NAR 的類型與名稱、updatedata 遇到無法讀取的檔案或過深的目錄層級（超過32層）等）。失敗時也可能留下建立到一半的檔案<br><br>範例：`ssp.exe --offline-tool nar --target-dir "C:\src\myGhost" --output "C:\out\myGhost.nar"`<br>範例：`ssp.exe --offline-tool updatedata --target-dir "C:\src\myGhost" --output "C:\out\updates2.dau"`<br>範例：`ssp.exe --offline-tool archive --target-dir "C:\src\data" --output "C:\out\data.7z" --password "pass"` |
| --target-dir 資料夾路徑 \[2.9.01以後\] | 與 --offline-tool 一起使用（必填）。指定要處理的資料夾（末尾的\\可有可無）。建立 NAR 或更新定義檔時，請指定人格等項目的根資料夾（包含 descript.txt、install.txt 或 ghost 資料夾的資料夾）。 |
| --output 檔案路徑 \[2.9.01以後\] | 與 --offline-tool 一起使用（必填）。指定要建立的檔案路徑。<br>2.9.50以後也可用來指定 --self-update 的結果檔案（請參閱[主程式更新](#本体更新)）。 |
| --password 密碼 \[可省略\] \[2.9.01以後\] | 與 --offline-tool 的 nar 或 archive 一起使用。使用指定的密碼建立 AES 加密 ZIP（若為 7z 格式則使用 7z 加密）。updatedata 會忽略此選項。<br>密碼會直接留在命令列中，請注意處理方式。 |

### 主程式更新

| 開關 | 功能 |
|---|---|
| --self-update 動作 \[2.9.50以後\] | 不啟動人格，檢查並執行 SSP 主程式更新後立即結束。供指令碼、工作排程器、AI 代理程式等自動化工具明確執行主程式更新。不會顯示確認對話方塊。<br>動作請指定以下其中一種（不區分大小寫；省略時為 check）。<br><br>check：只檢查是否有新版本，不進行任何變更。<br>apply：若有新版本，則下載並檢查後開始更新。若沒有新版本則不執行任何動作。<br><br>apply 更新使用與選單中的主程式更新相同的機制。ssp.exe 準備好更新檔案後，會將解壓縮工作交給 `data\SSPH2.exe` 並先行結束，SSPH2.exe 等待 ssp.exe 結束後才會解壓縮。因此，ssp.exe 結束時，更新尚未完成。若要等待更新完成，請先等待 --output 結果檔案中 `helper_pid` 所指定的處理程序結束，再重新讀取結果檔案。<br>若有從同一個 ssp.exe 啟動的 SSP 正在執行，apply 會直接失敗，不執行任何動作（請參閱 --force）。其他資料夾中的 SSP 不在此限。<br>不會寫入任何 SSP 設定（運作方式與 --option readonly 相同）。待處理的自動更新（已在背景下載的更新檔案）會在執行 apply 時捨棄。<br>由於 ssp.exe 是視窗應用程式，直接從命令提示字元或 PowerShell 執行時不會等待其結束。若要取得結束代碼，請使用 `start /wait` 或 PowerShell 的 `Start-Process -Wait -PassThru` 啟動。<br><br>結束代碼：<br>0：成功（check：沒有新版本。apply：沒有新版本，或已將更新交給 SSPH2.exe。SSPH2.exe：已解壓縮）<br>1：引數無效<br>2：無法取得或讀取版本資訊<br>3：下載或檢查更新檔案失敗<br>4：有從同一個 ssp.exe 啟動的 SSP 正在執行（未使用 --force），或無法透過 --force 將其結束<br>5：無法準備或啟動 SSPH2.exe<br>6：解壓縮失敗（SSPH2.exe 的結束代碼）<br>10：有新版本（check）<br><br>範例：`ssp.exe --self-update check --output "C:\work\update.json"`<br>範例：`ssp.exe --self-update apply --force --restart --output "C:\work\update.json"`<br><br>在 PowerShell 中等待完成的範例：<br>`$p = Start-Process "C:\SSP\ssp.exe" -ArgumentList '--self-update','apply','--output','"C:\work\update.json"' -Wait -PassThru`<br>`$r = Get-Content "C:\work\update.json" -Raw -Encoding utf8 \| ConvertFrom-Json`<br>`if ($r.status -eq 'launched') { Wait-Process -Id $r.helper_pid -ErrorAction SilentlyContinue; $r = Get-Content "C:\work\update.json" -Raw -Encoding utf8 \| ConvertFrom-Json }` |
| --channel 類型 \[可省略\] \[2.9.50以後\] | 與 --self-update 一起使用。指定要取得的版本類型。<br>stable：穩定版<br>test：測試版。若未公開測試版，則使用穩定版。<br>省略時，依照偏好設定「[開發／其他](../config/dev.md)」中的「自動更新時也納入測試版」設定。 |
| --force \[可省略\] \[2.9.50以後\] | 與 --self-update apply 一起使用。若有從同一個 ssp.exe 啟動的 SSP 正在執行，會以與選單中的主程式更新相同的方式將其結束後再更新。結束操作會在更新檔案下載及檢查完成後執行。<br>最多等待120秒，若尚未結束，則以結束代碼4回報失敗。 |
| --restart \[可省略\] \[2.9.50以後\] | 與 --self-update apply 一起使用。更新後啟動 SSP。若未指定則不會啟動。<br>即使解壓縮失敗，也會啟動現存版本的 SSP。 |
| --output 檔案路徑 \[可省略\] \[2.9.50以後\] | 與 --self-update 一起使用。以 JSON（UTF-8）格式輸出結果。相對路徑會以啟動 SSP 時的目前工作目錄為基準解析。<br>執行 apply 並交接更新時，SSPH2.exe 會在解壓縮後重新寫入同一個檔案（重寫後只包含 mode、restart、status、exit_code）。<br><br>主要項目：<br>status：結果。為 latest（沒有新版本）、available（有新版本。check）、launched（已將更新交給 SSPH2.exe）、updated（已解壓縮。SSPH2.exe）、running（有 SSP 正在執行）、error_network、error_download、error_launch、error_extract、bad_argument 其中之一。<br>exit_code：結束代碼（請參閱上方的 --self-update）<br>mode：check 或 apply<br>current_version：執行的 ssp.exe 版本<br>latest_version・latest_type：取得的最新版本之版本號與類型（Diff・Full・Test）<br>update_available：是否有新版本（true / false）<br>running_ssp：從同一個 ssp.exe 啟動且正在執行的 SSP 數量（apply）<br>helper_pid：接手解壓縮的 SSPH2.exe 處理程序 ID（狀態為 launched 時）<br>restart：更新後是否啟動 SSP（apply） |

### 其他

| 參數 | 功能 |
|---|---|
| `initial_install.nar` | 這不是啟動選項，但如果在與 ssp.exe 相同的資料夾中放置名為 <strong>`initial_install.nar`</strong> 的 NAR 檔案，啟動 SSP 時就會以靜默方式（不顯示確認對話方塊）覆寫安裝。安裝完成後，`initial_install.nar` 會自動刪除。可用於隨 SSP 一併提供人格等內容的情況。 \[2.7.52～\] |
