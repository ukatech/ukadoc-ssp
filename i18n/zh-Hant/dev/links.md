# 開發者說明：開發資源連結集

這裡收集了有助於製作伺か (Ukagaka)/SSP 相關內容的資訊、程式、素材和工具等連結。

為避免重複，這裡不再列出另一份[連結集](../about/links.md)中的網站。發布內容及發布後宣傳時，善用這些網站讓更多使用者看到，對大家都有幫助。

- [規格書與參考文件](#仕様書リファレンス)
- [SHIORI](#shiori)
- [素材、程式與工具的發布網站](#素材プログラムツール配布元)
- [其他](#その他)

## 規格書與參考文件

| バナー | 網站 | 介紹 |
|---|---|---|
| [![UKAODC](../assets/banners/ukadoc_banner1.png)](https://ukatech.shillest.net/ukadoc-spec/) | **UKADOC**<br><https://ukatech.shillest.net/ukadoc-spec/> | SSP 的官方規格文件集。<br>提供 Sakura Script 和 SHIORI Event 的參考文件。<br>YAYA、里々、華和梨的文件，以及 UKADOC 和 SSP 說明，也可以透過搜尋伺か (Ukagaka) 技術文件的 MCP 伺服器（<https://ssp.shillest.net/ukadoc/mcp>）查詢。使用 AI 代理程式等工具時可以善加利用。 |
| [![SDN on the web.](../assets/banners/sdn.png)](http://www.boreas.dti.ne.jp/~sdn/saori.html) | **SAORI/1.0（位於 SDN on the web）**<br><http://www.boreas.dti.ne.jp/~sdn/saori.html> | SHIORI 功能擴充模組「SAORI」的規格書。<br>內容面向技術人員和 SAORI 開發者；關於人格如何實際使用 SAORI，請參閱各個 SAORI 的說明。 |
| [![無圖片](../assets/banners/nobanner.png)](https://www.ooyashima.net/db/) | **大八洲.NET**<br><https://www.ooyashima.net/db/> | 伺か (Ukagaka) 相關的非官方規格集。<br>雖然是非官方文件，但資訊相當豐富易懂，您可能會需要搭配其他資料一起參閱。 |
| [![SAKURA SCRIPT WIKI](../assets/banners/sakurascriptwiki.png)](https://w.atwiki.jp/sakurascript/pages/1.html) | **Sakura Script wiki**<br><https://w.atwiki.jp/sakurascript/pages/1.html> | 彙整 Sakura Script 相關資訊的 wiki。<br>在使用範例等方面有許多比 ukadoc 更深入的解說，建議搭配使用。 |
| [![UKATEC](../assets/banners/ukatec.png)](https://wikiwiki.jp/ukatec/) | **UKATEC**<br><https://wikiwiki.jp/ukatec/> | 彙整伺か (Ukagaka) 相關內容製作資訊的 wiki。<br>收集了面向製作者的資訊連結和文章，內容不限於人格，還包含外殼、對話方塊及其他各種主題。 |
| [![駄でべwiki](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/) | **駄でべろぱの小ネタwiki**<br><https://emily.shillest.net/specwiki/> | 通稱駄でべ，是開放各方開發者和技術人員自由記錄各種筆記的地方。<br>這裡混有進行中的筆記，以及過去留下的資料和討論紀錄（部分已近乎遭到棄置），閱讀時請留意撰寫時間。 |
| [![無圖片](../assets/banners/nobanner.png)](http://crow.aqrs.jp/reference/all/) | **CROW、SSP 參考文件**<br><http://crow.aqrs.jp/reference/all/> | CROW 和 SSP 的參考文件。 |
| [![伺か (Ukagaka)](../assets/banners/usadasakura.png)](https://usada.sakura.vg/) | **うさださくら**<br><https://usada.sakura.vg/> | 原版伺か (Ukagaka) 的發布網站。<br>雖然已停止更新多年，但開發時若需要查詢舊規格，可以回來參考。 |

## SHIORI

這裡依個人喜好挑選了幾款 SHIORI（不過也有參考是否持續開發、使用者是否眾多等因素）。<br>
除此之外還有各種 SHIORI，尤其是使用通用語言的 SHIORI；有興趣的話，不妨搜尋看看。

### 里々

里々（さとり）是一款擁有眾多使用者的 SHIORI。<br>
它使用全形符號設計了易於撰寫對話的字典記法，並能自動處理複雜的底層工作，這些貼心的設計深受沒有程式設計經驗的人，以及想製作以隨機談話為核心的人格的使用者支持。<br>
此外，志願者提供了完整的文件，也開發了實用的人格製作工具和範本人格，可說是一款周邊資源豐富的 SHIORI。

另一方面，由於處理過程是在內部自動進行的，其不透明性可能妨礙使用者理解 SHIORI 和 SSP 原本的功能與職責，讓初學者在進行進階開發時容易遇到困難。<br>
此外，它不擅長高速執行複雜處理，也因為無法區分語法符號與一般字串而有「函式引數分隔符問題」等特有弱點；整體而言，較不適合處理困難或複雜的工作。

對於沒有程式設計經驗的初學者，我們會優先推薦里々；不過，若您想製作具有小遊戲的人格等，依照人格的目標，即使初學門檻稍高，也建議考慮使用 YAYA 或華和梨等其他 SHIORI。

| バナー | 網站 | 介紹 |
|---|---|---|
| [![維護團隊](../assets/banners/maintenance.png)](https://github.com/ukatech/satoriya-shiori/releases/latest) | **里々的最新版本（GitHub）**<br><https://github.com/ukatech/satoriya-shiori/releases/latest> | 里々的發布頁面。原開發團隊停止開發後，由 Ukagaka Tech Team 接手維護。 |
| [![無圖片](../assets/banners/nobanner.png)](https://ukatech.shillest.net/satori-docs/) | **里々手冊**<br><https://ukatech.shillest.net/satori-docs/> | 里々的語法、內建函式和系統變數等文件。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/ukatech/POST_and_KOMAINU_V2) | **ポストと狛犬（範本人格）**<br><https://github.com/ukatech/POST_and_KOMAINU_V2> | 用來開始以里々製作人格的範本人格。 |
| [![里々wiki](../assets/banners/satorib.png)](https://soliton.sub.jp/satori/) | **里々wiki**<br><https://soliton.sub.jp/satori/> | 提供里々相關解說和使用技巧的 wiki。雖然是非官方網站，但以使用者的角度提供資訊，實際上扮演了里々手冊的角色。<br>與其他 SHIORI 的 wiki 相比，這裡的資訊也很豐富，是選擇 SHIORI 時容易向初學者推薦里々的原因之一。 |
| [![さとりすと](../assets/banners/satolist.png)](https://wikiwiki.jp/satolist/) | **さとりすとwiki**<br><https://wikiwiki.jp/satolist/> | 里々人格編輯器「さとりすと」的線上手冊。<br>它不只是文字編輯器，還內建各種實用的開發工具，可說是接近整合開發環境的工具。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/kanadelab/Satolist2) | **さとりすと2**<br><https://github.com/kanadelab/Satolist2> | 里々人格編輯器「さとりすと」的第2版。<br>如果您正要開始使用里々製作人格，不妨先安裝試試看。 |

### 文/YAYA

文（あや）是使用類似 C 語言寫法的 SHIORI。<br>
文停止開發後，YAYA（やや）繼承了其基本語法與功能，並以非官方形式持續開發。

它具備分支與迴圈等基本控制結構，相較於里々，可以說是有程式設計經驗的人較容易直覺上手的 SHIORI。<br>
此外，它也提供文字與檔案操作、基本數學計算，以及使用正規表示式處理字串等內建函式，適合用於需要實作較複雜功能的人格。

不過，陣列只有一維（雖然有模擬多維陣列的方法），也尚未實作關聯陣列。<br>
由於沒有類別等機制，因此無法以物件導向方式撰寫，也不如使用通用程式語言的 SHIORI 強大且靈活。<br>
此外，雖說寫法類似 C 語言，但有許多獨特的特性，某些部分可能需要時間適應。

文與 YAYA 的一項特色是，它們本身被設計成單純的通用語言 DLL。<br>
SHIORI 等通訊規格的支援，以及基本人格功能的提供，全部交由字典處理（隨範本人格一同提供）。<br>
因此，只要替換系統字典，文與 YAYA 不僅能作為 SHIORI 使用，也能作為 SAORI、PLUGIN 等以 DLL 為核心的其他伺か (Ukagaka) 子系統使用。

| バナー | 網站 | 簡介 |
|---|---|---|
| [![維護團隊](../assets/banners/maintenance.png)](https://github.com/YAYA-shiori/yaya-shiori/releases/latest) | **YAYA 最新版本（GitHub）**<br><https://github.com/YAYA-shiori/yaya-shiori/releases/latest> | 這裡提供文的非官方後繼版本 YAYA 下載。<br>YAYA 目前仍持續獲得支援，且相較於文新增了一些功能，因此建議初次使用者選擇 YAYA。 |
| [![文屋](../assets/banners/ayaya.png)](https://yaya-shiori.github.io/yaya-docs/) | **YAYA 手冊**<br><https://yaya-shiori.github.io/yaya-docs/> | 這裡提供 YAYA 的語法、內建函式與實用技巧文件。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/konnoyayame) | **紺野ややめ（範本人格）**<br><https://github.com/YAYA-shiori/konnoyayame> | 這是 YAYA 的範本人格。<br>其中包含將 YAYA 用作 SHIORI 時必備的系統字典，以及提供額外功能的範本字典；如果要開始使用 YAYA 製作人格，請先下載試用。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/ayalilith) | **紺野りりす（範本人格）**<br><https://github.com/YAYA-shiori/ayalilith> | 這是另一個 YAYA 範本人格。 |
| [![無圖片](../assets/banners/nobanner.png)](http://umeici.onjn.jp/) | **umeici.onjn.jp**<br><http://umeici.onjn.jp/> | 這裡提供原版文的下載。<br>也提供文用的除錯工具「玉」，似乎也能用於 YAYA。 |

### 華和梨

華和梨（かわり）是一款 SHIORI，其特色是利用可建立階層結構的字典和容易撰寫的多層項目呼叫，簡單且有效地產生どこいつ式的隨機談話。<br>
它也具備充分的程式撰寫與除錯功能，能夠確實處理複雜的工作。<br>
由於也能作為 SAORI 使用，因此可以補足里々等工具的不足。

不過，由於其通用性高，可以從系統核心開始撰寫處理程序，也就意味著必須自行撰寫，因此通常會透過補足這部分的「中介軟體」來使用。

此外，華和梨有許多移植版本，即使在 Windows 以外的環境，人格通常也能順利運作。<br>
可以說是支撐伺か (Ukagaka) 生態系的 SHIORI。

| バナー | 網站 | 簡介 |
|---|---|---|
| [![華和梨](../assets/banners/kawari.png)](https://kawari.github.io/) | **可程式化準 AI 華和梨**<br><https://kawari.github.io/> | 這是華和梨的發布網站。<br>參考手冊等文件也可在此找到。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/ukatech/kawari/releases/latest) | **華和梨最新版本（GitHub）**<br><https://github.com/ukatech/kawari/releases/latest> | 這裡提供由 Ukagaka Tech Team 維護的華和梨下載。 |
| [![無圖片](../assets/banners/nobanner.png)](https://ukatech.shillest.net/kawari-docs/) | **華和梨手冊**<br><https://ukatech.shillest.net/kawari-docs/> | 這裡提供字典語法、KIS（行內腳本）指令及 SHIORI/SAORI 介面等文件。 |
| [![駄でべwiki](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/index.php?%E3%82%89%E3%81%8F%E3%81%A0%E5%B1%8B%2F%E9%87%8C%E3%80%85%E3%81%8B%E3%82%89%E8%8F%AF%E5%92%8C%E6%A2%A8%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C%E3%82%AC%E3%82%A4%E3%83%89%E3%83%BB%E3%83%9F%E3%83%89%E3%83%AB%E3%82%A6%E3%82%A7%E3%82%A2%E4%BD%BF%E3%82%8F%E3%81%AA%E3%81%84%E7%B7%A8) | **從里々轉移至華和梨的指南・不使用中介軟體篇（駄でべwiki 內）**<br><https://emily.shillest.net/specwiki/index.php?%E3%82%89%E3%81%8F%E3%81%A0%E5%B1%8B%2F%E9%87%8C%E3%80%85%E3%81%8B%E3%82%89%E8%8F%AF%E5%92%8C%E6%A2%A8%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C%E3%82%AC%E3%82%A4%E3%83%89%E3%83%BB%E3%83%9F%E3%83%89%E3%83%AB%E3%82%A6%E3%82%A7%E3%82%A2%E4%BD%BF%E3%82%8F%E3%81%AA%E3%81%84%E7%B7%A8> | 這篇文章從華和梨的特色之一「中介軟體」是什麼，以及不使用中介軟體製作華和梨人格會如何等角度進行說明。<br>如果想深入了解華和梨的設計，或嘗試製作中介軟體，這篇文章會非常有幫助。<br>如標題所示，這篇文章雖然是從里々轉移至華和梨系列文章的一部分，但內容大致上可以獨立閱讀。 |
| [![K.Hmix 1st Edition](../assets/banners/K.Hmix.png)](https://khmix.sakura.ne.jp/ghost.shtml) | **華和梨範例人格「GOA Lilith」（K.Hmix 1st Edition 內）**<br><https://khmix.sakura.ne.jp/ghost.shtml> | 這是使用華和梨中介軟體（範本）製作的範例人格。 |

### 灯

灯（あかり）是具備獨特內建函式的 SHIORI。<br>
具體來說，它一開始就具備 FTP 通訊、電子郵件收發、序列通訊、使用 SQLite 操作資料庫、多執行緒處理等功能。<br>
其字典語法相較於標榜使用 C 語言風格語法的文和 YAYA，更明顯地接近 C 語言的語法。<br>
它也具備關聯陣列（字典型別）和多維陣列，應足以應付一定程度的複雜處理與進階功能實作。

使用範例人格中實作的系統字典，也可以用類似里々的語法撰寫對話。<br>
不過，它不像里々本家或 YAYA、華和梨的各種中介軟體那樣提供周全的支援；若要自行擴充，就必須正面挑戰 C 語言風格的語法，因此對完全沒有程式設計經驗的人來說可能有些困難。<br>
由於這種鮮明的設計，能發揮其潛力的人格可能有限，但它可以說是具有獨特優點的 SHIORI。

此外，只要準備好用來建構標頭的字典，也可以將它作為 SAORI 使用。<br>
它也具備讓後述通用語言系 SHIORI「tkytk」以擴充 DLL 呼叫的機制，因此可以從 tkytk 使用灯的獨特功能。

| バナー | 網站 | 簡介 |
|---|---|---|
| [![無圖片](../assets/banners/yaten.png)](http://le.silk.to/?p=dll) | **夜天燈火**<br><http://le.silk.to/?p=dll> | 灯的開發與發布網站。<br>除了官方參考文件，也可以在此找到範例人格和測試工具等。 |

### MiyoJS

Miyo（美代・みよ）是以「方便程式設計師使用的 SHIORI」為概念的 SHIORI。MiyoJS 是其 JavaScript 實作。<br>
它採用既有語言 JavaScript 和其他通用技術、分離「處理」與「資料」，並以最基本的 SHIORI 功能搭配外掛程式擴充，協助製作易於維護的人格。<br>
它基本上以字典，也就是資料為核心，處理方式簡單的人格只要撰寫字典就能輕鬆製作。<br>
即使想實現更複雜的功能，也能以清晰易懂的方式擴充。

| バナー | 網站 | 簡介 |
|---|---|---|
| [![MiyoJS](../assets/banners/miyojs.png)](https://github.com/Narazaka/miyojs/blob/master/Readme.ja.md) | **MiyoJS - JavaScript 版 SHIORI 子系統「美代」**<br><https://github.com/Narazaka/miyojs/blob/master/Readme.ja.md> | MiyoJS（以及美代整體）的開發與發布網站。<br>範例人格和官方文件也可以在此找到。 |

### tkytk

tkytk（ツキヨタケ）是通用語言系 SHIORI 之一，使用指令碼語言 Lua 實作。<br>
基本上不只是字典部分，SHIORI 協定的處理也需要以 Lua 撰寫一定程度的程式碼（反過來說，也能自由設計）。<br>
文件方面則需要參考現有的 Lua 相關文件。<br>
不過，關於人格基本功能的部分，可以參考本家公開的範例人格，以及實際使用 tkytk 製作的人格「スチームにしき」中的範例。

不只 tkytk，所有通用語言系 SHIORI 都一樣，沒有經驗的人可能會遇到許多困難。<br>
不過，對有相關經驗的人來說，應該有許多方便使用的地方。<br>
或者，也可以趁這個機會抱著學習程式語言（tkytk 使用 Lua）的心態嘗試看看。

| バナー | 網站 | 簡介 |
|---|---|---|
| [![無圖片](../assets/banners/nobanner.png)](https://kinoko.pw/ukagaka/tkytk.html) | **きのこぱわー**<br><https://kinoko.pw/> | tkytk 的開發與發布網站。<br>範例人格也可以在此找到。 |

### 蒼空・Pasta・湊・powershiori

除了前面提到的名稱之外，近年還有其他 SHIORI。Ukagaka Tech Team 的網站也有介紹。

- **蒼空（aosora）**<br>
  這是供伺か (Ukagaka) 人格使用的 SHIORI，也提供展示人格和 VSCode 擴充功能。
- **Pasta**<br>
  這是將以日文撰寫的 Pasta DSL 字典轉換為 Lua 後執行的 SHIORI，也是一款供桌面吉祥物與劇情型遊戲使用的對話腳本引擎。
- **湊（Minato）**<br>
  這是以 Rust 撰寫的 SHIORI，可以在 `.mnt` 檔案的同一個區塊中撰寫台詞和邏輯。目前為測試版，可能會有重大的規格變更。
- **powershiori**<br>
  這是完全以 PowerShell 撰寫、使用 SHIORI/3.0 的 SHIORI。使用時以 ps12exe 編譯為原生 DLL，字典則可直接在 `.dic.ps1` 中以 PowerShell 撰寫。

| バナー | 網站 | 簡介 |
|---|---|---|
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/kanadelab/aosora-shiori/wiki) | **蒼空 Wiki**<br><https://github.com/kanadelab/aosora-shiori/wiki> | 蒼空的文件。程式庫位於 <https://github.com/kanadelab/aosora-shiori>。 |
| [![無圖片](../assets/banners/nobanner.png)](https://ekicyou.github.io/pasta/) | **Pasta 使用手冊**<br><https://ekicyou.github.io/pasta/> | Pasta 的文件。程式庫位於 <https://github.com/ekicyou/pasta>。 |
| [![無圖片](../assets/banners/nobanner.png)](https://mizuki-yura.github.io/minato/) | **湊文件**<br><https://mizuki-yura.github.io/minato/> | 湊的文件。程式庫位於 <https://github.com/mizuki-yura/minato>。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/ukatech/powershiori) | **powershiori**<br><https://github.com/ukatech/powershiori> | powershiori 的程式庫。 |

### 美坂

美坂（みさか）是由原版伺か (Ukagaka)（MATERIA）的作者設計的 SHIORI。<br>
它的設計理念與里々相似，不需自行編寫系統，就能立即使用人格通常具備的功能。<br>
它不像里々那樣幾乎什麼都包辦，而是均衡地取捨功能，因此結構相對清楚。

若要用於現在開始製作的人格，與里々等工具相比，開發已結束是它的缺點，但運作上並無重大問題。<br>
由於無法連上發布網站，因此未列出連結。

## 素材、程式與工具的發布網站

| バナー | 網站 | 介紹 |
|---|---|---|
| [![freeshell wiki](../assets/banners/freeshellwiki.png)](https://wikiwiki.jp/feeshell/) | **freeshell wiki**<br><https://wikiwiki.jp/feeshell/> | 彙整免費外殼的 Wiki。<br>尋找可免費使用的外殼素材時，請參考這裡。 |
| [![整備班 The Maintenance Shop](../assets/banners/maintenance.png)](https://ukatech.shillest.net/) | **Ukagaka Tech Team**<br><https://ukatech.shillest.net/> | 開發及維護伺か (Ukagaka) 的 baseware 相關 SHIORI 與工具的團隊網站。<br>前身「整備班」（<http://ms.shillest.net/>）發布的資源與資訊正陸續移轉至此。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/ukatech/ghostdist) | **GhostDist**<br><https://github.com/ukatech/ghostdist> | 自動產生人格線上更新檔案、製作 NAR 及透過 FTP 上傳的 Windows 工具。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/ukatech/SSPBundleTool) | **SSPBundleTool**<br><https://github.com/ukatech/SSPBundleTool> | 將 `initial_install.nar` 打包至自解壓縮格式的 SSP，製作內含人格的 SSP 版本的 Windows 工具。 |
| [![無圖片](../assets/banners/nobanner.png)](https://ukatech.shillest.net/jsstp-lib/) | **jsstp-lib**<br><https://ukatech.shillest.net/jsstp-lib/> | 從網頁或 Node.js 透過 SSTP 與人格通訊的 JavaScript 函式庫。 |
| [![無圖片](../assets/banners/nobanner.png)](https://ukatech.shillest.net/metainfo-standard/) | **metainfo-standard**<br><https://ukatech.shillest.net/metainfo-standard/> | 用於描述人格資訊（例如預覽圖片及連結）的共通規格。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/ukatech/csaori) | **CSAORI**<br><https://github.com/ukatech/csaori> | 用 C++ 製作 SAORI 與外掛程式的基礎函式庫。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/tama) | **Tama**<br><https://github.com/YAYA-shiori/tama> | YAYA 的除錯與主控台工具。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/yaya-as-saori) | **YAYA as SAORI**<br><https://github.com/YAYA-shiori/yaya-as-saori> | 將 YAYA 作為 SAORI 呼叫的模組。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/ukatech/ssp-i18n) | **ssp-i18n**<br><https://github.com/ukatech/ssp-i18n> | SSP 的多語言資源，管理英語、中文（簡體／繁體）及韓語的語言套件。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/ukatech/ukagaka-developer) | **ukagaka-developer**<br><https://github.com/ukatech/ukagaka-developer> | 讓您與 AI 一起製作、修改 YAYA 與里々人格，並在 SSP 中執行確認及發布的技能。可在 Claude Code 中作為外掛程式安裝。 |

## 其他

| バナー | 網站 | 介紹 |
|---|---|---|
| [![無圖片](../assets/banners/nobanner.png)](http://ukadev.shillest.net/) | **伺か (Ukagaka) 開發資訊搜尋**<br><http://ukadev.shillest.net/> | 可一次搜尋多個伺か (Ukagaka) 開發資訊網站的搜尋表單。<br>查找資料時，除了使用一般搜尋網站，也可以試試在這裡搜尋，或許更容易找到所需資訊。 |
| [![無圖片](../assets/banners/nobanner.png)](http://ghosttown.mikage.jp/cgi-bin/check/gd_checker.cgi) | **重複名稱檢查工具**<br><http://ghosttown.mikage.jp/cgi-bin/check/gd_checker.cgi> | 人格名稱或資料夾名稱若與其他人格重複，有時會造成問題（例如與人格通訊時找錯對象）。<br>這個工具會在資料庫中搜尋輸入的字串，並在與現有項目重複時提醒您。<br>不過，由於資料庫來源較舊，未收錄近期的人格。即使這裡沒有檢查出重複，也最好不要掉以輕心。 |
| [![發布人格的話](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/index.php?%E7%A5%9E%E5%A4%9C%E3%81%BF%E3%82%85%E3%82%93%2F%E3%82%B4%E3%83%BC%E3%82%B9%E3%83%88%E9%85%8D%E5%B8%83%E3%81%99%E3%82%8B%E3%81%AA%E3%82%89) | **發布人格的話（駄でべ Wiki 內）**<br><https://emily.shillest.net/specwiki/index.php?%E7%A5%9E%E5%A4%9C%E3%81%BF%E3%82%85%E3%82%93%2F%E3%82%B4%E3%83%BC%E3%82%B9%E3%83%88%E9%85%8D%E5%B8%83%E3%81%99%E3%82%8B%E3%81%AA%E3%82%89> | 彙整免費網站空間資訊的文章。<br>人格這類創作的一項優點是具備線上更新功能。<br>免費網站空間是取得實現此功能所需伺服器的重要途徑。<br>不過，某些服務可能不適合發布人格等內容，因此需要事先調查。<br>這篇文章便能提供很大的幫助。<br>如果您知道這裡未收錄的資訊，也歡迎積極提供，幫助更多人。 |
