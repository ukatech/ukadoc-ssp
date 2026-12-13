# 開發者說明：開發相關連結集

這裡收集了有助於製作伺か (Ukagaka)／SSP 相關內容的資訊、程式、素材和工具等連結。

另外，為避免重複，這裡不再列出另一份[連結集](../about/links.md)中的網站。公開內容或在公開後宣傳時，可以善用那些網站，讓更多使用者看見，對大家都有好處。

- [規格文件與參考資料](#仕様書リファレンス)
- [SHIORI](#shiori)
- [素材、程式與工具的發布來源](#素材プログラムツール配布元)
- [其他](#その他)

## 規格文件與參考資料

| バナー | 網站 | 簡介 |
|---|---|---|
| [![UKAODC](../assets/banners/ukadoc_banner1.png)](https://ukatech.shillest.net/ukadoc-spec/) | **UKADOC**<br><https://ukatech.shillest.net/ukadoc-spec/> | SSP 的官方規格文件集。<br>提供 Sakura Script 和 SHIORI 事件的參考資料。<br>YAYA、里々、華和梨的文件，以及 UKADOC 和 SSP 說明，也可以透過能搜尋伺か (Ukagaka) 技術文件的 MCP 伺服器（<https://ssp.shillest.net/ukadoc/mcp>）查詢。使用 AI 代理程式時可以利用。 |
| [![SDN on the web.](../assets/banners/sdn.png)](http://www.boreas.dti.ne.jp/~sdn/saori.html) | **SAORI/1.0（SDN on the web 內）**<br><http://www.boreas.dti.ne.jp/~sdn/saori.html> | SHIORI 功能擴充模組「SAORI」的規格文件。<br>內容是供技術人員和 SAORI 開發者參考的，關於如何在人格中實際使用 SAORI，請參閱各個 SAORI 的說明。 |
| [![無圖片](../assets/banners/nobanner.png)](https://www.ooyashima.net/db/) | **大八洲.NET**<br><https://www.ooyashima.net/db/> | 伺か (Ukagaka) 相關的非官方規格文件集。<br>雖然是非官方資料，但資訊相當豐富且易於理解，不妨搭配其他資料閱讀。 |
| [![SAKURA SCRIPT WIKI](../assets/banners/sakurascriptwiki.png)](https://w.atwiki.jp/sakurascript/pages/1.html) | **Sakura Script wiki**<br><https://w.atwiki.jp/sakurascript/pages/1.html> | 彙整 Sakura Script 相關資訊的 wiki。<br>在使用範例等方面有許多比 ukadoc 更深入的解說，建議搭配使用。 |
| [![UKATEC](../assets/banners/ukatec.png)](https://wikiwiki.jp/ukatec/) | **UKATEC**<br><https://wikiwiki.jp/ukatec/> | 彙整伺か (Ukagaka) 相關內容製作資訊的 wiki。<br>不僅有人格，還收集了外殼、對話方塊及各種其他項目的製作者資訊連結與文章。 |
| [![駄でべwiki](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/) | **駄でべろぱの小ネタwiki**<br><https://emily.shillest.net/specwiki/> | 通稱駄でべ。這是開放給眾多開發者和技術人員自由記錄各種筆記的地方。<br>目前仍在更新的筆記與過去的資料（其中有些已近乎放棄）和討論紀錄混雜在一起，閱讀時請留意撰寫時間。 |
| [![無圖片](../assets/banners/nobanner.png)](http://crow.aqrs.jp/reference/all/) | **CROW・SSP 參考資料**<br><http://crow.aqrs.jp/reference/all/> | CROW 和 SSP 的參考資料。 |
| [![伺か (Ukagaka)](../assets/banners/usadasakura.png)](https://usada.sakura.vg/) | **うさださくら**<br><https://usada.sakura.vg/> | 原版伺か (Ukagaka) 的發布網站。<br>雖然已經停止更新很久，但開發時若需要查詢舊規格，不妨回來參考。 |

## SHIORI

這裡依照個人喜好挑選了幾個 SHIORI 介紹（不過也有考量是否持續開發、使用者是否眾多等因素）。<br>
除此之外還有各種 SHIORI，尤其是以通用語言為基礎的類型，有興趣的話可以自行搜尋。

### 里々

里々（さとり）是使用者眾多的 SHIORI。<br>
它使用全形符號，提供方便輕鬆撰寫對話的字典記法，並以貼心的設計自動處理複雜的部分，因此受到沒有程式設計經驗的人，以及特別想製作以隨機談話為核心的人格的族群支持。<br>
此外，熱心人士提供了完善的文件，也開發了實用的人格製作工具和範本人格，可以說是擁有良好周邊資源的 SHIORI。

另一方面，由於許多處理在內部自動完成，缺乏透明度可能妨礙對 SHIORI 和 SSP 原有功能及職責的理解，讓初學者在進行進階開發時容易遇到困難。<br>
此外，它不擅長高速執行複雜處理，也因為無法區分語法符號和一般字串，而有「函式引數分隔字元問題」等特有弱點。整體而言，它不太適合處理困難或複雜的工作。

對沒有程式設計經驗的初學者來說，里々是首先推薦的 SHIORI；但如果想製作具備小遊戲的人格等，依照人格的目標，即使初學門檻稍高，也可以考慮使用 YAYA 或華和梨等其他 SHIORI。

| バナー | 網站 | 簡介 |
|---|---|---|
| [![維護團隊](../assets/banners/maintenance.png)](https://github.com/ukatech/satoriya-shiori/releases/latest) | **里々的最新版本（GitHub）**<br><https://github.com/ukatech/satoriya-shiori/releases/latest> | 里々的發布處。原開發團隊結束開發後，由 Ukagaka Tech Team 接手維護。 |
| [![無圖片](../assets/banners/nobanner.png)](https://ukatech.shillest.net/satori-docs/) | **里々手冊**<br><https://ukatech.shillest.net/satori-docs/> | 里々的語法、內建函式和系統變數等文件。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/ukatech/POST_and_KOMAINU_V2) | **ポストと狛犬（範本人格）**<br><https://github.com/ukatech/POST_and_KOMAINU_V2> | 用來開始使用里々製作人格的範本人格。 |
| [![里々wiki](../assets/banners/satorib.png)](https://soliton.sub.jp/satori/) | **里々wiki**<br><https://soliton.sub.jp/satori/> | 提供里々相關解說和技巧的 wiki。雖然是非官方網站，但從使用者的角度來看，實際上發揮了里々手冊的作用。<br>與其他 SHIORI 的 wiki 相比，資訊也相當豐富，是容易向初學者推薦里々的理由之一。 |
| [![さとりすと](../assets/banners/satolist.png)](https://wikiwiki.jp/satolist/) | **さとりすとwiki**<br><https://wikiwiki.jp/satolist/> | 里々人格編輯器「さとりすと」的線上手冊。<br>它不只是文字編輯器，還內建各種有助於開發的工具，可說是接近整合開發環境的軟體。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/kanadelab/Satolist2) | **さとりすと2**<br><https://github.com/kanadelab/Satolist2> | 里々人格編輯器「さとりすと」的第2版。<br>如果剛開始使用里々製作人格，不妨先安裝試試。 |

### 文/YAYA

文（Aya）是採用類似 C 語言語法的 SHIORI。<br>
文結束開發後，YAYA（Yaya）繼承了其基本語法和功能，並以非官方形式持續開發。

它具備分支、迴圈等基本控制結構，相較於里々，對有程式設計經驗的人來說，是較容易憑直覺使用的 SHIORI。<br>
此外，它還透過內建函式提供文字與檔案操作、基本數學運算，以及使用正規表示式處理字串等功能，適合用於需要實作較複雜功能的人格。

不過，它的陣列是一維的（雖然有模擬多維陣列的方法），而且尚未實作關聯陣列。<br>
它也沒有類別等機制，因此無法以物件導向方式撰寫，不如通用語言類型的 SHIORI 強大且靈活。<br>
此外，雖然語法類似 C 語言，但也有各種獨特的慣用方式，某些部分可能需要一段時間適應。

文和 YAYA 的一項特色是，它們本身被設計為單純的通用語言 DLL。<br>
SHIORI 等通訊規格的支援，以及人格基本功能的提供，全都交由字典處理（隨範本人格附帶）。<br>
因此，只要替換系統字典，文和 YAYA 不僅能作為 SHIORI 使用，也能作為 SAORI、PLUGIN 等以 DLL 為核心的其他伺か (Ukagaka) 子系統使用。

| バナー | 網站 | 介紹 |
|---|---|---|
| [![維護團隊](../assets/banners/maintenance.png)](https://github.com/YAYA-shiori/yaya-shiori/releases/latest) | **YAYA 最新發行版本（GitHub）**<br><https://github.com/YAYA-shiori/yaya-shiori/releases/latest> | 這是作文的非官方後繼版本的 YAYA 下載處。<br>它目前仍持續獲得支援，並且比文增加了一些功能，因此如果是剛開始使用，建議選擇這個版本。 |
| [![文屋](../assets/banners/ayaya.png)](https://yaya-shiori.github.io/yaya-docs/) | **YAYA 手冊**<br><https://yaya-shiori.github.io/yaya-docs/> | 這是關於 YAYA 語法、內建函式及實用技巧的文件。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/konnoyayame) | **紺野ややめ（範本人格）**<br><https://github.com/YAYA-shiori/konnoyayame> | 這是 YAYA 的範本人格。<br>其中包含將 YAYA 作為 SHIORI 使用時必備的系統字典，以及提供額外功能的範本字典，因此如果要開始使用 YAYA 製作人格，請先下載試用。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/ayalilith) | **紺野りりす（範本人格）**<br><https://github.com/YAYA-shiori/ayalilith> | 這是另一個 YAYA 範本人格。 |
| [![無圖片](../assets/banners/nobanner.png)](http://umeici.onjn.jp/) | **umeici.onjn.jp**<br><http://umeici.onjn.jp/> | 這是原版文的下載處。<br>此處也提供文專用的偵錯工具「玉」，似乎也能搭配 YAYA 使用。 |

### 華和梨

華和梨（Kawari）是以能夠建立階層結構的字典，以及容易撰寫的多層項目呼叫為特色的 SHIORI，能簡單而強大地產生「どこいつ」式隨機談話。<br>
它也具備完善的程式撰寫與偵錯功能，能夠實現複雜的操作。<br>
由於它也能作為 SAORI 使用，因此可以彌補里々等系統的不足。

不過，由於它的通用性很高，可以從系統核心開始撰寫處理程序，也就意味著必須這麼做，因此一般會透過代為處理這些部分的「中介軟體」來使用。

此外，華和梨被移植到許多環境，因此在 Windows 以外的系統上執行人格通常也不會有問題。<br>
可以說它是支撐伺か (Ukagaka) 生態系的重要 SHIORI。

| バナー | 網站 | 介紹 |
|---|---|---|
| [![華和梨](../assets/banners/kawari.png)](https://kawari.github.io/) | **可程式化準 AI 華和梨**<br><https://kawari.github.io/> | 這是華和梨的發布網站。<br>參考手冊等資料也可在此找到。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/ukatech/kawari/releases/latest) | **華和梨最新發行版本（GitHub）**<br><https://github.com/ukatech/kawari/releases/latest> | 這是由 Ukagaka Tech Team 維護的華和梨下載處。 |
| [![無圖片](../assets/banners/nobanner.png)](https://ukatech.shillest.net/kawari-docs/) | **華和梨手冊**<br><https://ukatech.shillest.net/kawari-docs/> | 這是關於字典語法、KIS（行內腳本）指令，以及 SHIORI/SAORI 介面等內容的文件。 |
| [![駄でべ維基](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/index.php?%E3%82%89%E3%81%8F%E3%81%A0%E5%B1%8B%2F%E9%87%8C%E3%80%85%E3%81%8B%E3%82%89%E8%8F%AF%E5%92%8C%E6%A2%A8%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C%E3%82%AC%E3%82%A4%E3%83%89%E3%83%BB%E3%83%9F%E3%83%89%E3%83%AB%E3%82%A6%E3%82%A7%E3%82%A2%E4%BD%BF%E3%82%8F%E3%81%AA%E3%81%84%E7%B7%A8) | **從里々移轉至華和梨指南・不使用中介軟體篇（駄でべ維基內）**<br><https://emily.shillest.net/specwiki/index.php?%E3%82%89%E3%81%8F%E3%81%A0%E5%B1%8B%2F%E9%87%8C%E3%80%85%E3%81%8B%E3%82%89%E8%8F%AF%E5%92%8C%E6%A2%A8%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C%E3%82%AC%E3%82%A4%E3%83%89%E3%83%BB%E3%83%9F%E3%83%89%E3%83%AB%E3%82%A6%E3%82%A7%E3%82%A2%E4%BD%BF%E3%82%8F%E3%81%AA%E3%81%84%E7%B7%A8> | 這篇文章介紹華和梨特色之一的「中介軟體」，說明它是什麼，以及不使用中介軟體製作華和梨人格時會遇到什麼情況。<br>如果想深入了解華和梨的設計，或想嘗試製作中介軟體，這篇文章會很有幫助。<br>如標題所示，這篇文章屬於從里々移轉系列的一部分，但內容大致上可以獨立閱讀。 |
| [![K.Hmix 1st Edition](../assets/banners/K.Hmix.png)](https://khmix.sakura.ne.jp/ghost.shtml) | **華和梨範例人格「GOA Lilith」（K.Hmix 1st Edition 網站內）**<br><https://khmix.sakura.ne.jp/ghost.shtml> | 這是使用華和梨中介軟體（範本）的範例人格。 |

### 灯

灯（あかり）是具備許多特色鮮明的內建函式的 SHIORI。<br>
具體來說，它一開始就具備 FTP 通訊、收發電子郵件、序列通訊、使用 SQLite 操作資料庫、多執行緒處理等功能。<br>
其辭書語法比起標榜採用 C 語言風格寫法的文和 YAYA，更明顯地接近 C 語言的語法。<br>
它也具備關聯陣列（字典型別）和多維陣列，足以實作一定程度的複雜處理和進階功能。

使用範例人格中實作的系統辭書，也能以里々風格的語法編寫對話。<br>
不過，它的支援不如里々本家、YAYA 和華和梨的各種中介軟體那麼完善，若要自行擴充，就必須正面鑽研 C 語言風格的語法，因此對完全沒有程式設計經驗的人來說可能有些困難。<br>
由於這種獨樹一幟的設計，能發揮其潛力的人格或許有限，但它是具有獨特優點的 SHIORI。

此外，只要準備好用來建立標頭的辭書，也能將它作為 SAORI 使用。<br>
它還具備讓後述的通用語言型 SHIORI「tkytk」作為擴充 DLL 呼叫的機制，因此可以從 tkytk 使用灯的獨特功能。

| バナー | 網站 | 簡介 |
|---|---|---|
| [![無圖片](../assets/banners/yaten.png)](http://le.silk.to/?p=dll) | **夜天燈火**<br><http://le.silk.to/?p=dll> | 灯的開發與發布網站。<br>除了官方參考文件，也提供範例人格和測試工具等。 |

### MiyoJS

Miyo（美代・みよ）是以「方便程式設計師使用的 SHIORI」為理念的 SHIORI。MiyoJS 是以 JavaScript 實作的版本。<br>
它採用現有語言 JavaScript 和其他通用技術、分離「處理」與「資料」，並以最基本的 SHIORI 功能搭配外掛程式擴充，藉此協助製作易於維護的人格。<br>
基本上以辭書＝資料為核心，只需編寫辭書，就能輕鬆製作處理邏輯簡單的人格。<br>
即使想實現更複雜的功能，也能以清晰易懂的方式擴充。

| バナー | 網站 | 簡介 |
|---|---|---|
| [![MiyoJS](../assets/banners/miyojs.png)](https://github.com/Narazaka/miyojs/blob/master/Readme.ja.md) | **MiyoJS - JavaScript 版 SHIORI 子系統「美代」**<br><https://github.com/Narazaka/miyojs/blob/master/Readme.ja.md> | MiyoJS（及美代整體）的開發與發布網站。<br>範例人格和官方文件也在這裡。 |

### tkytk

tkytk（ツキヨタケ）是通用語言型 SHIORI 的一種，以指令碼語言 Lua 實作。<br>
基本上不僅是辭書部分，SHIORI 協定的處理也需要在一定程度上以 Lua 編寫（換句話說，可以自由設計）。<br>
文件方面，也需要參考現有的 Lua 相關文件。<br>
不過，關於人格基本功能的部分，可以參考本家公開的範例人格，以及實際以 tkytk 製作的人格「スチームにしき」中的範例。

不僅是 tkytk，所有通用語言型 SHIORI 都是如此：沒有經驗的人要入門可能會遇到許多困難。<br>
但對有相關經驗的人來說，應該有許多容易上手的地方。<br>
或者，也可以趁這個機會，以學習程式語言（tkytk 的話就是 Lua）的心態來試試看。

| バナー | 網站 | 簡介 |
|---|---|---|
| [![無圖片](../assets/banners/nobanner.png)](https://kinoko.pw/ukagaka/tkytk.html) | **きのこぱわー**<br><https://kinoko.pw/> | tkytk 的開發與發布網站。<br>範例人格也在這裡。 |

### 蒼空・Pasta・湊・powershiori

除了前面提到的名稱之外，近年也有其他 SHIORI。Ukagaka Tech Team 的網站上也有介紹。

- **蒼空（aosora）**<br>
  供伺か (Ukagaka) 人格使用的 SHIORI。也提供展示用人格和 VSCode 擴充功能。
- **Pasta**<br>
  將可用日文編寫的 Pasta DSL 辭書轉換為 Lua 執行的 SHIORI。它也是桌面吉祥物和劇情遊戲的對話指令碼引擎。
- **湊（Minato）**<br>
  以 Rust 編寫的 SHIORI。可以在 `.mnt` 檔案的同一個區塊中編寫台詞和邏輯。目前為測試版，規格可能會有重大變更。
- **powershiori**<br>
  以純 PowerShell 編寫的 SHIORI/3.0 SHIORI。使用 ps12exe 編譯成原生 DLL 後使用，辭書可以直接在 `.dic.ps1` 中以 PowerShell 編寫。

| バナー | 網站 | 簡介 |
|---|---|---|
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/kanadelab/aosora-shiori/wiki) | **蒼空 Wiki**<br><https://github.com/kanadelab/aosora-shiori/wiki> | 蒼空的文件。儲存庫位於 <https://github.com/kanadelab/aosora-shiori>。 |
| [![無圖片](../assets/banners/nobanner.png)](https://ekicyou.github.io/pasta/) | **Pasta 手冊**<br><https://ekicyou.github.io/pasta/> | Pasta 的文件。儲存庫位於 <https://github.com/ekicyou/pasta>。 |
| [![無圖片](../assets/banners/nobanner.png)](https://mizuki-yura.github.io/minato/) | **湊文件**<br><https://mizuki-yura.github.io/minato/> | 湊的文件。儲存庫位於 <https://github.com/mizuki-yura/minato>。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/ukatech/powershiori) | **powershiori**<br><https://github.com/ukatech/powershiori> | powershiori 的儲存庫。 |

### 美坂

美坂（みさか）是由原版伺か (Ukagaka)（MATERIA）的作者所設計的 SHIORI。<br>
即使不自行編寫系統程式，也能立即使用人格通常具備的功能；從這點來看，它與里々的設計理念相似。<br>
它雖然不像里々那樣包辦所有事情，但透過均衡地取捨功能，可說是一個相對容易掌握的 SHIORI。

如果要用於現在開始製作的人格，與里々等相比，開發已經結束這點可以說是個缺點，但運作上並無重大障礙。

## 素材、程式與工具的發布來源

| バナー | 網站 | 介紹 |
|---|---|---|
| [![freeshell wiki](../assets/banners/freeshellwiki.png)](https://wikiwiki.jp/feeshell/) | **freeshell wiki**<br><https://wikiwiki.jp/feeshell/> | 彙整免費外殼的 wiki。<br>想尋找可免費使用的外殼素材，請參考這裡。 |
| [![整備班 The Maintenance Shop](../assets/banners/maintenance.png)](https://ukatech.shillest.net/) | **Ukagaka Tech Team**<br><https://ukatech.shillest.net/> | 開發與維護伺か (Ukagaka) baseware 相關 SHIORI 和工具的團隊網站。<br>前身「整備班」（<http://ms.shillest.net/>）發布的內容與資訊正陸續移轉至此。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/ukatech/ghostdist) | **GhostDist**<br><https://github.com/ukatech/ghostdist> | 自動產生人格線上更新檔案、建立 NAR 及透過 FTP 上傳的 Windows 工具。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/ukatech/SSPBundleTool) | **SSPBundleTool**<br><https://github.com/ukatech/SSPBundleTool> | 將 `initial_install.nar` 加入自解壓縮格式的 SSP，製作內含人格的 SSP 版本的 Windows 工具。 |
| [![無圖片](../assets/banners/nobanner.png)](https://ukatech.shillest.net/jsstp-lib/) | **jsstp-lib**<br><https://ukatech.shillest.net/jsstp-lib/> | 從網頁或 Node.js 透過 SSTP 與人格通訊的 JavaScript 函式庫。 |
| [![無圖片](../assets/banners/nobanner.png)](https://ukatech.shillest.net/metainfo-standard/) | **metainfo-standard**<br><https://ukatech.shillest.net/metainfo-standard/> | 用來描述人格資訊（如預覽圖片和連結）的共通規格。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/ukatech/csaori) | **CSAORI**<br><https://github.com/ukatech/csaori> | 使用 C++ 製作 SAORI 和外掛程式的基礎函式庫。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/tama) | **Tama**<br><https://github.com/YAYA-shiori/tama> | YAYA 的除錯與主控台工具。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/yaya-as-saori) | **YAYA as SAORI**<br><https://github.com/YAYA-shiori/yaya-as-saori> | 將 YAYA 作為 SAORI 呼叫的模組。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/ukatech/ssp-i18n) | **ssp-i18n**<br><https://github.com/ukatech/ssp-i18n> | SSP 的多語言資源，管理英文、中文（簡體／繁體）和韓文語言套件。 |
| [![無圖片](../assets/banners/nobanner.png)](https://github.com/ukatech/ukagaka-developer) | **ukagaka-developer**<br><https://github.com/ukatech/ukagaka-developer> | 用來與 AI 一起製作、修改 YAYA 和里々人格，在 SSP 中執行確認，並發布人格的技能。可作為外掛程式安裝至 Claude Code。 |

## 其他

| バナー | 網站 | 介紹 |
|---|---|---|
| [![無圖片](../assets/banners/nobanner.png)](http://ukadev.shillest.net/) | **伺か (Ukagaka) 開發資訊搜尋**<br><http://ukadev.shillest.net/> | 可一次搜尋多個伺か (Ukagaka) 相關開發資訊網站的搜尋表單。<br>想查詢資料時，除了使用一般搜尋網站，也可以試著在這裡搜尋，或許更容易找到所需資訊。 |
| [![無圖片](../assets/banners/nobanner.png)](http://ghosttown.mikage.jp/cgi-bin/check/gd_checker.cgi) | **重複名稱檢查工具**<br><http://ghosttown.mikage.jp/cgi-bin/check/gd_checker.cgi> | 人格名稱或人格資料夾名稱若與其他人格重複，有時會造成問題（例如人格的通訊對象出錯）。<br>此工具會在資料庫中搜尋輸入的字串，若與現有資料重複便會提醒您。<br>不過，由於資料庫來源較舊，未收錄近期的人格，即使這裡沒有查出重複，也建議不要掉以輕心。 |
| [![想要發布人格的話](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/index.php?%E7%A5%9E%E5%A4%9C%E3%81%BF%E3%82%85%E3%82%93%2F%E3%82%B4%E3%83%BC%E3%82%B9%E3%83%88%E9%85%8D%E5%B8%83%E3%81%99%E3%82%8B%E3%81%AA%E3%82%89) | **想要發布人格的話（駄でべwiki 內）**<br><https://emily.shillest.net/specwiki/index.php?%E7%A5%9E%E5%A4%9C%E3%81%BF%E3%82%85%E3%82%93%2F%E3%82%B4%E3%83%BC%E3%82%B9%E3%83%88%E9%85%8D%E5%B8%83%E3%81%99%E3%82%8B%E3%81%AA%E3%82%89> | 彙整免費空間租用服務的文章。<br>人格作為創作作品的一項優點，就是具備線上更新功能。<br>而免費空間租用服務是取得實現此功能所需伺服器的重要途徑。<br>不過，某些服務的內容可能不適合發布人格等內容，因此需要事先調查。<br>這篇文章對此會有很大的幫助。<br>如果您知道這裡沒有的資訊，也歡迎主動提供，幫助更多人。 |
