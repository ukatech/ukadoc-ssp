# 開發者說明：開發用面板

這個對話視窗集中了有助於開發的設定開關和工具啟動按鈕。<br>
不僅適用於人格開發，也有助於開發對話方塊和外殼。

![開發用面板示意圖](../assets/screenshots/dev/palette/palette.svg){ width="320" }

## 開啟方式

偏好設定的「[一般](../config/ippan.md)」中啟用「啟用開發者功能」時，可以從右鍵選單的「[公用程式](../functions/index.md)→開發用面板」開啟。快捷鍵是 Ctrl - Shift - D。<br>
暫時啟動的人格無法使用此功能。

面板會依人格分別開啟。視窗標題會加上人格名稱。<br>
若在面板開啟時結束 SSP，下次啟動該人格時面板也會開啟。

此面板的大多數設定都會依人格分別儲存。「[表面測試](#サーフィステスト)」的勾選和排列設定，以及「[虛擬變更目前時間](#現在時刻の仮想的変更)」是 SSP 全域設定。

## 核取方塊

### 顯示碰撞判定

核取方塊可在三種狀態之間切換。

- **勾選**<br>
  顯示碰撞判定區域及其判定名稱。
- **半勾選**<br>
  隱藏判定名稱，只顯示區域。可用於區域線條與判定名稱重疊而難以辨識等情況。
- **未勾選**<br>
  不顯示。

查看線條的重疊情形，也能大致了解判定區域的上下關係（位於下方的區域無法觸碰）。<br>
除了矩形，也支援多邊形和圓形等判定區域。

### 對話方塊測試模式

啟用後，會開啟專門用來確認對話方塊顯示效果的「對話方塊測試」面板。面板開啟期間即為測試期間。<br>
取消勾選、按下面板上的「結束測試」，或關閉面板，即可結束測試。

![對話方塊測試面板](../assets/screenshots/dev/palette/balloontest.svg){ width="320" }

面板上方的兩個「測試項目」可以同時使用。選擇的內容會儲存，以供下次開啟時使用。初始狀態只有「顯示測試」為啟用。

- **顯示測試（模擬顯示與範例文字）**<br>
  在選取的角色對話方塊中顯示下列內容。可用來調整顯示位置和大小。
  - 範例文字：字數尺規（半形80字、全形40字）與行號、2個選項、錨點，以及停用色文字。選取選項或錨點時，SHIORI 會收到與一般選取時相同的事件。
  - 更新進度顯示：顯示模擬值（128/256、訊息「Test」）。
  - 線上標記的循環動畫（由 `online*.png` 提供）
  - 捲動箭頭（`arrow0.png`、`arrow1.png`）：上下箭頭皆會持續顯示。
  - SSTP 標記：訊息欄會顯示「BalloonTestMode」。
- **矩形顯示（顯示文字框）**<br>
  以紅色虛線疊加顯示對話方塊的文字繪製範圍。可搭配實際腳本確認文字是否超出範圍。

面板中央是要顯示對話方塊的角色清單。

- 清單各列顯示角色編號和名稱（`0:`為さくら側、`1:`為うにゅう側、…），以及該角色使用的對話方塊編號。さくら側和うにゅう側即使尚未建立視窗，也會列出。
- 勾選的角色，其對話方塊會成為顯示測試的對象。初始狀態會勾選さくら側、うにゅう側，以及當時可見的角色。勾選狀態也會儲存。
- 選取某一列後，可以從下方的「所選角色的對話方塊編號」選擇該角色可用的對話方塊編號（`\b[n]` 的 n，為偶數）。編號會從對話方塊的定義中查出並列出。選取後，會以該對話方塊重新顯示。

按下「重新顯示範例文字」後，會再次顯示範例文字。<br>
停用顯示測試期間，無法使用清單、對話方塊編號和「重新顯示範例文字」。<br>
切換或重新載入外殼、對話方塊時，會重新建立清單，並重新顯示範例文字。

### 調整 SERIKO 等待時間

啟用後會開啟輸入框，讓您以百分比變更外殼動畫的等待時間。<br>
設為100%時，會依照設定的等待時間逐格播放。可指定的範圍為1〜5000，超出範圍的值會修正為最接近的值。<br>
停用後會回到100%。等待時間設為100%以外的值時，核取方塊會保持勾選。<br>
可用於檢查高速且影格數多的動畫中是否有錯誤影格等情況。

### 僅檢查更新

啟用此項目後執行線上更新，會觸發更新事件，但實際上不會覆寫檔案。每次更新時，都會顯示通知對話方塊告知此情況。<br>
除了防止誤執行更新而覆寫開發中的檔案，也可用來測試更新事件的運作。

### 變更 SHIORI 的 Sender

開啟後會顯示輸入方塊，讓您變更 SSP 向 SHIORI 表明的傳送者名稱（SHIORI 請求中 `Sender` 標頭的值）。<br>
輸入方塊的提示中列有原版伺か (Ukagaka)（Materia）的 `embryo`、CROW 的 `crow`，以及標準空白的範例。輸入 `ssp` 或留空後確認，即可恢復為不變更的狀態。<br>
關閉後，這項設定就會失效。

### 啟用 SHIORI 呼叫記錄

開啟後，SSP 與 SHIORI 之間的通訊會記錄為 `ssp_shiori_log.txt`，並輸出至 SHIORI 所在的資料夾（通常是人格的 `ghost\master` 資料夾）。<br>
每次通訊都會追加日期時間、對 SHIORI 的請求、SHIORI 的回應，以及呼叫所花費的時間（`***CallTime`，單位為毫秒）。

```
=========================================================
2026/12/13 09:41:05.123

-----send------------------------
GET SHIORI/3.0
Charset: Shift_JIS
Sender: SSP
SecurityLevel: local
ID: OnSecondChange
Reference0: 193
Reference1: 0
Reference2: 0
Reference3: 1
Reference4: 0


-----response--------------------
***CallTime:2msec.
SHIORI/3.0 204 No Content
Charset: Shift_JIS
```

每次在面板中開啟時，都會先清除先前的記錄再開始記錄。保持開啟狀態重新啟動人格時，則不會清除，而是繼續追加記錄。<br>
請注意不要將記錄檔包含在更新用檔案中。<br>
此外，若持續記錄而不加理會，等到發現時檔案可能已變得相當大，請多加留意。

### 啟用 SHIORI 內部記錄功能

開啟或關閉的狀態會透過 SHIORI 事件「[`enable_log`](https://ukatech.shillest.net/ukadoc-spec/list_shiori_event.html#enable_log)」通知。<br>
此功能讓 SHIORI 根據該資訊，控制是否開啟 SHIORI 本身的記錄功能。<br>
只有在下方的「啟用 SHIORI 除錯功能」開啟時，才能勾選這個核取方塊。<br>
SHIORI 自行寫入的記錄檔，可以從「[開啟／執行](#開く実行)」中的「SHIORI LOG」開啟。

### 啟用 SHIORI 除錯功能

開啟後，SHIORI 就會收到除錯用事件。開啟或關閉的狀態會透過 SHIORI 事件「[`enable_debug`](https://ukatech.shillest.net/ukadoc-spec/list_shiori_event.html#enable_debug)」通知。<br>
關閉時，由於存在安全風險，SSP 不會將 `enable_log`、`log_file` 等除錯用事件傳送給 SHIORI。<br>
請注意，有些 SHIORI 除錯功能必須開啟此選項才能運作。

### 停用自動切換

開啟後，SSP 的[自動切換功能](../config/ghost.md#ゴースト自動切換)會對該人格停用。效果與偏好設定「[資料夾](../config/folder.md#フォルダ個別設定)」中的「不自動切換」相同，但只套用於該人格。<br>
開發時經常需要讓人格持續待在桌面上，此選項可避免人格在這種情況下自行切換。

### 停用自動檢查

開啟後，該人格執行期間，無論設定為何，都不會自動檢查 RSS／線上新聞及郵件。效果與「個別資料夾設定」中的「不自動檢查線上新聞、郵件等」相同。

### 停用自動更新

開啟後，該人格就不會執行[啟動時的自動更新](../config/ghost.md#ネットワーク更新)。效果與「個別資料夾設定」中的「啟動時不自動更新」相同。<br>
這有助於防止開發中的人格資料因更新而遭到覆寫。

### 不因 `\-` 標籤而結束

開啟後，即使該人格正在執行的腳本中出現 `\-`（結束人格的指令），也會予以忽略。忽略時會顯示通知對話方塊告知您。<br>
除了避免開發中的人格意外結束，也可用於測試包含 `\-` 的談話。<br>
此設定不會被記住。重新啟動人格後會恢復為關閉狀態。

## 按鈕

### 腳本輸入

開啟 SEND 方塊，輸入 Sakura Script 即可直接執行。<br>
請注意，此處不能輸入各個 SHIORI 字典的語法。<br>
快捷鍵為 Ctrl - S。

### Surface 測試

開啟用來對外殼動作進行各種測試的對話視窗。快捷鍵為 Ctrl - T。<br>
視窗標題為使用中的外殼名稱和人格名稱。

![Surface 測試示意圖](../assets/screenshots/dev/palette/surfacetest.svg){ width="420" }

對話視窗中央有 4 個清單。

- **WND**<br>
  選擇要操作的 scope（`\0`、`\1`、`\p[2]`...）的清單。列有 `0(h)`、`1(u)`、`2`～`15`。
- **Surface**<br>
  列出已辨識的 surface。在此選擇 surface 後，WND 中所選 scope 的顯示就會切換為該 surface。<br>
  清單上方 Surface 旁的數字表示（surfaces.txt 中有定義的 surface 數量／包含未定義、只有圖片的 surface 在內的總數）。<br>
  沒有在 `surfaces.txt` 中定義、只有圖片的 surface，末尾會附上 `*`。<br>
  外殼中有 `surfacetable.txt`（記載 surface 名稱與分類的開發輔助檔案）時，也會一併顯示其中記載的名稱。如果 `surfacetable.txt` 中有 `option,DisableNoDefineSurfaces`，則不會列出在 `surfaces.txt` 和 `surfacetable.txt` 中都沒有定義的 surface。詳細資訊請參閱 UKADOC 的「[surfacetable.txt](https://ukatech.shillest.net/ukadoc-spec/descript_shell_surfacetable.html)」。<br>
  「Script」開啟時，也會以 `別名 [ALIAS->番号,…]` 的格式列出 surface 的別名。
- **ID**<br>
  所選 surface 中定義的動畫 ID。選取後，顯示該 surface 時就會執行該 ID 的動畫。顯示格式為 `ID:別名(種類)`。種類有 `ONCE` `ALWY` `BIND` `TALK` `STARTTALK` `ENDTALK` `YENE` `RAND` `PRDC`，有多種時以逗號分隔各種類的首字母。<br>
  清單上方 ID 旁的數字表示總數與排序方式（asc/desc）。
- **COL**<br>
  所選 surface 中定義的碰撞判定 ID 與名稱。在動畫中定義的判定會在 ID 前加上 `A`。<br>
  清單上方 COL 旁的數字表示總數與排序方式（asc/desc/none）。

按下左下角的「▼」會開啟包含下列項目的選單。

- **Copy Surface List**<br>
  將所有已辨識的 surface 中，以數字編號的項目以「`surface**`」格式逐行複製到剪貼簿。
- **ID Multi Select**<br>
  允許在 ID 清單中選取多個項目。此時會出現「GO」按鈕，可一次執行所選 ID 的動畫。
- **Sort by Name**<br>
  依名稱排序 surface。
- **Reverse Sort**<br>
  反向排序 surface。

其旁邊會顯示已載入圖片的總容量與檔案數（`〇 KB/〇 Files.`）。

再旁邊有 3 個核取方塊。

- **Sort**<br>
  開啟時，Surface 清單會依編號排序（遞增）。關閉時，則依 `surfaces.txt` 中的記載順序排列。預設為開啟。
- **Copy**<br>
  開啟時，每次選取 surface 或動畫，都會將切換至該項目的腳本複製到剪貼簿（例如將 `\0` 設為 surface1 時為 `\0\s[1]`，連同 ID 一起選取時為 `\0\s[1]\i[0]`）。
- **Script**<br>
  開啟時，會將選取的內容作為腳本（`\0\s[1]\i[0]\e` 格式）執行。關閉時，則不透過腳本，直接切換外殼的顯示。預設為開啟。

這些核取方塊與排序設定會在 SSP 中共用並記住。

### 顯示錯誤記錄

顯示已通知的錯誤歷史清單。<br>
詳情請參閱「[腳本記錄](scriptlog.md#エラーログ)」頁面。

### 虛擬變更目前時間

設定時間後，SSP 認知的目前日期和時間會虛擬替換為指定的日期和時間。<br>
如此一來，無須實際修改 OS 的時間，即可測試人格隨日期和時間而變化的行為。

![虛擬變更目前時間](../assets/screenshots/dev/palette/timemachine.svg){ width="340" }

- **變更目標時間**<br>
  輸入要替換成的日期和時間。
- **目前時間**<br>
  SSP 內部的日期和時間，每秒更新一次。替換期間，若往過去調整，末尾會加上 `<<`；若往未來調整，則會加上 `>>`。
- **系統時間**<br>
  OS 的實際日期和時間。
- **套用**<br>
  將 SSP 的目前日期和時間設為「變更目標時間」的日期和時間。時鐘不會停止，而是從該時間繼續走動。
- **重設**<br>
  停止替換，將 SSP 的日期和時間恢復為 OS 的時間。未替換時間時無法按下。

這項設定不僅影響開啟面板的人格，也會影響整個 SSP。<br>
替換狀態會被記住，因此即使結束 SSP 並再次啟動，仍會保持替換狀態。如果結束時此視窗仍開啟，下次啟動時也會重新開啟。<br>
如果啟動 SSP 時仍處於替換狀態，會出現通知氣泡，提示若要恢復正常時間，請從開發者面板解除設定。

也可以透過 SSP 的啟動選項 `--time-shift`，在啟動時指定時間差。請參閱「[啟動選項](../functions/option.md)」。

### SERIKO 檢視器

以樹狀檢視顯示外殼的定義。<br>
每個 surfaceID 下分為 element、collision、animation 節點（分支），再依各自的 ID 分出節點，接著列出其組成項目……讓您更容易直觀地掌握外殼定義的結構。

透過右下角的 **Dump** 按鈕，可開啟檔案儲存對話方塊，輸出以定位字元縮排呈現結構的文字檔（預設檔名為 `SERIKO.txt`）。<br>
使用左下角的「[+]Expand」和「[-]Collapse」，可展開或收合整個樹狀結構。

### 重新載入

重新載入選單中選取的項目。<br>
開發時若修改、增刪檔案，請使用此功能。

- **BALLOON**<br>
  重新載入對話方塊。
- **SHIORI**<br>
  重新載入 SHIORI。只有載入 SHIORI 時才能選取。
- **MAKOTO**<br>
  重新載入 MAKOTO。只有人格或外殼中有 MAKOTO 時才能選取。
- **GHOST**<br>
  重新載入人格。
- **SHELL**<br>
  重新載入外殼。
- **ICON**<br>
  重新載入系統匣圖示。

### 開啟/執行

開啟或執行選單中選取的項目。

- **BALLOON**<br>
  **GHOST**<br>
  **SHELL**<br>
  分別開啟目前使用中的對話方塊、人格（`ghost\master` 資料夾）、外殼資料夾。<br>
  開發時經常需要開啟這些資料夾，可在這類情況下使用。
- **SHIORI LOG**<br>
  開啟 SHIORI 自行寫入的記錄檔。檔案位置由 SHIORI 透過資源「[`log_path`](https://ukatech.shillest.net/ukadoc-spec/list_shiori_resource.html#log_path)」回覆指定；若沒有回覆則無法選取。<br>
  SSP 記錄的 `ssp_shiori_log.txt` 是透過前述的「[啟用 SHIORI 呼叫記錄](#shiori呼出ログ有効)」產生的，無法從這裡開啟。
- **Git Update**<br>
  **Git Commit**<br>
  **Git Log**<br>
  **Git Revert**<br>
  **Git Export**<br>
  可從這裡操作在偏好設定的「[外部應用程式](../config/extprog.md)」中設定的版本控制工具。人格資料夾由 Git 管理時顯示「Git」，由 Subversion 管理時顯示「SVN」。未受版本控制的資料夾會以灰色顯示「(VCS Update)」等文字。未設定版本控制工具時，這些項目不會出現。
- **Test Update Event:Normal**<br>
  **Test Update Event:None**<br>
  **Test Update Event:Error**<br>
  **Test Update Event:Normal w/balloon**<br>
  即使實際沒有更新，也能使用虛構的更新內容測試更新事件的行為。選取後，系統會詢問虛構的更新檔案數量。<br>
  **Normal** 會模擬找到更新檔案並正常完成更新時的行為。<br>
  **None** 會模擬找不到更新檔案時的行為。<br>
  **Error** 會模擬更新因錯誤而中斷（md5 不一致）時的行為。<br>
  **Normal w/balloon** 會模擬人格與對話方塊的更新同時正常完成時的行為。[視偏好設定而定](../config/ghost.md)，更新人格時也會一併更新對話方塊。
- **delete.txt Check**<br>
  依照人格資料夾中的 `delete.txt`，檢查哪些檔案會被刪除。實際上不會刪除任何檔案。結果會顯示在更新記錄中。<br>
  `delete.txt` 的寫法請參閱 UKADOC 的「[delete.txt](https://ukatech.shillest.net/ukadoc-spec/descript_install.html#delete.txt)」。
- **Update Full Check**<br>
  在不套用檔案的情況下，完整測試線上更新。取得所有更新檔案並檢查 md5，然後將結果輸出至更新記錄。人格檔案不會被更新。可用於公開更新檔案前確認運作是否正常。
- **Dump Surface**<br>
  開啟將 surface 圖片輸出為檔案的對話方塊。

  - **目標角色 ID**<br>
    以編號選擇要輸出的角色（`\0` = 0、`\1` = 1、`\p[2]` = 2、…）。
  - **輸出 surface 清單**<br>
    指定要輸出的 surface 編號，以逗號和連字號分隔。「0-10,12,15」表示 0 到 10、12 和 15 號。按下「取得目前的 surface」會填入目標角色目前顯示的 surface。
  - **檔名前綴**<br>
    加在輸出圖片檔名開頭的字串。省略時使用 `surface`，檔名會像 `surface0.png`。
  - **輸出資料夾**<br>
    使用「選擇資料夾」選取。按下「在資源管理器中開啟」可開啟該資料夾。
  - **捨棄左上角 0,0 的圖片資料**<br>
    與 Sakura Script `\![execute,dumpsurface]` 的「從零位置裁切」指定相同。

  輸出的內容及各項指定的意義與 `\![execute,dumpsurface]` 相同。請參閱 UKADOC 的「[`\![execute,dumpsurface,ディレクトリ,スコープID,サーフェスリスト]`](https://ukatech.shillest.net/ukadoc-spec/list_sakura_script.html#bang-execute-dumpsurface-ID-prefix-ID-ID)」。
- **Send Shiori Request**<br>
  開啟可直接將完整請求傳送給 SHIORI 的「Send SHIORI Request...」視窗。

  - 在上方輸入欄中填寫 `GET SHIORI/3.0` 等請求，包含標頭。
  - **選擇字元編碼（左下）**<br>
    設定將輸入欄文字傳送給 SHIORI 時使用的字元編碼。選取的編碼會被記住。若維持自動判定，則使用該 SHIORI 所使用的字元編碼傳送。
  - **Parse Response**<br>
    開啟時，會解析 SHIORI 的回應，並將回應中的 `Value` 作為腳本執行。關閉時只傳送請求，不使用回應。
  - **Send**<br>
    傳送請求。
  - **Close**<br>
    關閉視窗。

  可用來不受 SSP 狀態影響，以任意內容呼叫並測試 SHIORI 事件。如果結束 SSP 時視窗仍開啟，下次啟動該人格時也會開啟。
