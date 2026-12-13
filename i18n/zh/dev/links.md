# 开发者帮助：开发资源链接集

这里汇集了有助于制作伺か (Ukagaka)/SSP 相关内容的信息、程序、素材和工具等链接。

为避免重复，这里不再列出另一份[链接集](../about/links.md)中的网站。发布作品及在发布后宣传时，可以利用这些网站，让更多用户看到作品，皆大欢喜。

- [规格书与参考资料](#仕様書リファレンス)
- [SHIORI](#shiori)
- [素材、程序和工具的发布站点](#素材プログラムツール配布元)
- [其他](#その他)

## 规格书与参考资料

| バナー | 网站 | 简介 |
|---|---|---|
| [![UKAODC](../assets/banners/ukadoc_banner1.png)](https://ukatech.shillest.net/ukadoc-spec/) | **UKADOC**<br><https://ukatech.shillest.net/ukadoc-spec/> | SSP 的官方规格文档集。<br>其中包括 Sakura Script 和 SHIORI Event 的参考资料。<br>YAYA、里々、華和梨的文档以及 UKADOC、SSP 帮助，也可以通过可搜索伺か (Ukagaka) 技术文档的 MCP 服务器（<https://ssp.shillest.net/ukadoc/mcp>）查询。使用 AI 智能体等工具时可以试试。 |
| [![SDN on the web.](../assets/banners/sdn.png)](http://www.boreas.dti.ne.jp/~sdn/saori.html) | **SAORI/1.0（SDN on the web 站内）**<br><http://www.boreas.dti.ne.jp/~sdn/saori.html> | SHIORI 功能扩展模块“SAORI”的规格书。<br>内容面向技术人员和 SAORI 开发者，关于如何在人格中实际使用 SAORI，请参阅各 SAORI 的说明。 |
| [![无图片](../assets/banners/nobanner.png)](https://www.ooyashima.net/db/) | **大八洲.NET**<br><https://www.ooyashima.net/db/> | 伺か (Ukagaka) 相关的非官方规格集。<br>虽然是非官方资料，但信息相当丰富易懂，可以结合其他资料一起阅读。 |
| [![SAKURA SCRIPT WIKI](../assets/banners/sakurascriptwiki.png)](https://w.atwiki.jp/sakurascript/pages/1.html) | **Sakura Script wiki**<br><https://w.atwiki.jp/sakurascript/pages/1.html> | 汇总 Sakura Script 相关信息的 wiki。<br>其中有许多在用例等方面比 ukadoc 更深入的说明，可以一起参考。 |
| [![UKATEC](../assets/banners/ukatec.png)](https://wikiwiki.jp/ukatec/) | **UKATEC**<br><https://wikiwiki.jp/ukatec/> | 汇总伺か (Ukagaka) 相关内容制作信息的 wiki。<br>收集了面向制作者的信息链接和文章，内容不只涵盖人格，还有外壳、对话框及其他各种项目。 |
| [![駄でべ wiki](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/) | **駄でべろぱの小ネタ wiki**<br><https://emily.shillest.net/specwiki/> | 通称駄でべ。这里是众多开发者和技术人员自由记录各种笔记的地方。<br>由于正在更新的笔记与过去的资料和讨论痕迹（有些已半途放弃）混杂在一起，阅读时请留意写作时间。 |
| [![无图片](../assets/banners/nobanner.png)](http://crow.aqrs.jp/reference/all/) | **CROW・SSP 参考资料**<br><http://crow.aqrs.jp/reference/all/> | CROW 和 SSP 的参考资料。 |
| [![伺か (Ukagaka)](../assets/banners/usadasakura.png)](https://usada.sakura.vg/) | **うさださくら**<br><https://usada.sakura.vg/> | 原版伺か (Ukagaka) 的发布网站。<br>虽然早已停止更新，但在开发过程中需要查阅旧规格时，可以回到这里查看。 |

## SHIORI

这里凭个人喜好介绍几种 SHIORI（当然也考虑了是否仍在持续开发、用户是否众多等因素）。<br>
除此之外，还有各种其他 SHIORI，尤其是通用语言类的 SHIORI，感兴趣的话不妨找找看。

### 里々

里々（さとり）是一款用户众多的 SHIORI。<br>
它使用全角符号设计了易于编写对话的词典记法，并能自动处理复杂部分，设计十分贴心，因此受到没有编程经验的人以及尤其想制作以随机谈话为核心的人格的用户支持。<br>
此外，志愿者编写的文档也很齐全，还有实用的人格制作工具和模板人格，可谓一款周边环境优越的 SHIORI。

另一方面，由于处理是在内部自动进行的，这种不透明性可能妨碍用户理解 SHIORI 和 SSP 本身的功能与作用，使初学者在进行进阶开发时容易遇到困难。<br>
此外，它不擅长高速执行复杂处理，而且由于无法区分语法符号和普通字符串，还存在“函数参数分隔符问题”等各种固有弱点，总体来说不太适合处理“困难或复杂的事情”。

对于没有编程经验的初学者，里々是首选推荐的 SHIORI；但如果想制作带有小游戏的人格等，根据人格的目标，即使入门门槛稍高，也不妨考虑使用 YAYA、華和梨等其他 SHIORI。

| バナー | 网站 | 简介 |
|---|---|---|
| [![维护组](../assets/banners/maintenance.png)](https://github.com/ukatech/satoriya-shiori/releases/latest) | **里々的最新发布版本（GitHub）**<br><https://github.com/ukatech/satoriya-shiori/releases/latest> | 里々的发布地址。原作者结束开发后，由 Ukagaka Tech Team 接手维护。 |
| [![无图片](../assets/banners/nobanner.png)](https://ukatech.shillest.net/satori-docs/) | **里々手册**<br><https://ukatech.shillest.net/satori-docs/> | 里々的语法、内置函数和系统变量等文档。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/ukatech/POST_and_KOMAINU_V2) | **ポストと狛犬（模板人格）**<br><https://github.com/ukatech/POST_and_KOMAINU_V2> | 帮助您开始使用里々制作人格的模板人格。 |
| [![里々 wiki](../assets/banners/satorib.png)](https://soliton.sub.jp/satori/) | **里々 wiki**<br><https://soliton.sub.jp/satori/> | 收录里々相关说明和技巧的 wiki。虽然是非官方资料，但从用户视角来看，实际上起到了里々手册的作用。<br>与其他 SHIORI 的 wiki 相比，它的信息也十分丰富，这是容易向初学者推荐里々的理由之一。 |
| [![さとりすと](../assets/banners/satolist.png)](https://wikiwiki.jp/satolist/) | **さとりすと wiki**<br><https://wikiwiki.jp/satolist/> | 里々人格编辑器“さとりすと”的在线手册。<br>它不只是文本编辑器，还内置了各种有助于开发的工具，可以说更接近集成开发环境。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/kanadelab/Satolist2) | **さとりすと2**<br><https://github.com/kanadelab/Satolist2> | 里々人格编辑器“さとりすと”的第2版。<br>如果您正要开始使用里々制作人格，不妨先安装试试看。 |

### 文/YAYA

文（AYA）是一款采用类似 C 语言语法的 SHIORI。<br>
文停止开发后，YAYA 继承了其基本语法和功能，作为非官方版本继续开发。

它具备分支、循环等基本控制结构，与里々相比，有编程经验的用户可以更直观地使用。<br>
此外，它还通过内置函数提供文本操作、文件操作、基本数学运算以及使用正则表达式处理字符串等功能，适合用于需要实现较复杂功能的人格。

不过，它的数组只有一维（虽然有模拟多维数组的方法），也尚未实现关联数组。<br>
由于没有类等机制，无法以面向对象的方式编写代码，因此不及基于通用语言的 SHIORI 强大和灵活。<br>
另外，虽然语法类似 C 语言，但也有各种独特的用法，有些地方需要时间适应。

文和 YAYA 的一个特点是，它们本身被设计为通用语言 dll。<br>
对 SHIORI 等通信规范的支持，以及作为人格所需的基本功能，全部交由词典部分提供（随模板人格附带）。<br>
因此，通过替换系统词典，文和 YAYA 不仅可以作为 SHIORI 使用，还可以作为 SAORI、PLUGIN 等以 dll 为核心的其他伺か (Ukagaka) 子系统使用。

| バナー | 站点 | 简介 |
|---|---|---|
| [![维护组](../assets/banners/maintenance.png)](https://github.com/YAYA-shiori/yaya-shiori/releases/latest) | **YAYA 最新版本（GitHub）**<br><https://github.com/YAYA-shiori/yaya-shiori/releases/latest> | 这里提供作为文的非官方后继版本的 YAYA。<br>它目前仍在获得支持，也比文增加了一些功能，因此建议新用户使用 YAYA。 |
| [![文屋](../assets/banners/ayaya.png)](https://yaya-shiori.github.io/yaya-docs/) | **YAYA 手册**<br><https://yaya-shiori.github.io/yaya-docs/> | 介绍 YAYA 的语法、内置函数和实用技巧的文档。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/konnoyayame) | **绀野ややめ（模板人格）**<br><https://github.com/YAYA-shiori/konnoyayame> | YAYA 的模板人格。<br>其中包含将 YAYA 用作 SHIORI 所必需的系统词典，以及提供额外功能的模板词典。如果打算使用 YAYA 创建人格，请先下载试用。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/ayalilith) | **绀野りりす（模板人格）**<br><https://github.com/YAYA-shiori/ayalilith> | 另一个 YAYA 模板人格。 |
| [![无图片](../assets/banners/nobanner.png)](http://umeici.onjn.jp/) | **umeici.onjn.jp**<br><http://umeici.onjn.jp/> | 文的原版发布站点。<br>这里还提供文的调试器「玉」，似乎也可以用于 YAYA。 |

### 華和梨

華和梨（Kawari）是一款 SHIORI，其特点是通过支持层级结构的词典和易于编写的多级条目调用，方便而强大地生成类似《どこでもいっしょ》的随机谈话。<br>
它也具备完善的编程和调试功能，能够实现复杂的功能。<br>
它还可以作为 SAORI 使用，弥补里々等工具的不足。

但由于通用性很高，可以从系统核心开始编写处理逻辑，也就意味着必须自行编写，因此通常需要通过负责这些工作的「中间件」来使用。

此外，它被移植到了许多环境，在 Windows 以外的系统上运行人格通常也没有问题。<br>
可以说，它是支撑伺か (Ukagaka) 社区的一款 SHIORI。

| バナー | 站点 | 简介 |
|---|---|---|
| [![華和梨](../assets/banners/kawari.png)](https://kawari.github.io/) | **可编程准 AI 華和梨**<br><https://kawari.github.io/> | 華和梨的发布站点。<br>这里还提供参考手册等资料。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/ukatech/kawari/releases/latest) | **華和梨最新版本（GitHub）**<br><https://github.com/ukatech/kawari/releases/latest> | 这里提供由 Ukagaka Tech Team 维护的華和梨。 |
| [![无图片](../assets/banners/nobanner.png)](https://ukatech.shillest.net/kawari-docs/) | **華和梨手册**<br><https://ukatech.shillest.net/kawari-docs/> | 介绍词典语法、KIS（内联脚本）命令、SHIORI/SAORI 接口等的文档。 |
| [![駄でべ Wiki](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/index.php?%E3%82%89%E3%81%8F%E3%81%A0%E5%B1%8B%2F%E9%87%8C%E3%80%85%E3%81%8B%E3%82%89%E8%8F%AF%E5%92%8C%E6%A2%A8%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C%E3%82%AC%E3%82%A4%E3%83%89%E3%83%BB%E3%83%9F%E3%83%89%E3%83%AB%E3%82%A6%E3%82%A7%E3%82%A2%E4%BD%BF%E3%82%8F%E3%81%AA%E3%81%84%E7%B7%A8) | **从里々迁移到華和梨指南：不使用中间件篇（駄でべ Wiki 内）**<br><https://emily.shillest.net/specwiki/index.php?%E3%82%89%E3%81%8F%E3%81%A0%E5%B1%8B%2F%E9%87%8C%E3%80%85%E3%81%8B%E3%82%89%E8%8F%AF%E5%92%8C%E6%A2%A8%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C%E3%82%AC%E3%82%A4%E3%83%89%E3%83%BB%E3%83%9F%E3%83%89%E3%83%AB%E3%82%A6%E3%82%A7%E3%82%A2%E4%BD%BF%E3%82%8F%E3%81%AA%E3%81%84%E7%B7%A8> | 这篇文章从中间件是什么、不使用中间件制作華和梨人格会怎样等角度，介绍了華和梨的一大特色「中间件」。<br>如果想深入了解華和梨的设计，或尝试制作中间件，这篇文章会非常有帮助。<br>虽然如标题所示，它属于从里々迁移的系列文章，但内容基本可以独立阅读。 |
| [![K.Hmix 1st Edition](../assets/banners/K.Hmix.png)](https://khmix.sakura.ne.jp/ghost.shtml) | **華和梨示例人格「GOA Lilith」（K.Hmix 1st Edition 内）**<br><https://khmix.sakura.ne.jp/ghost.shtml> | 使用華和梨中间件（模板）的示例人格。 |

### 灯

灯（あかり）是一个拥有独特内置函数的 SHIORI。<br>
它一开始就具备 FTP 通信、邮件收发、串行通信、使用 SQLite 操作数据库、多线程处理等功能。<br>
它的词典语法比号称采用 C 语言风格写法的文和 YAYA 更接近 C 语言语法。<br>
它还支持关联数组（字典类型）和多维数组，足以实现一定程度的复杂处理和高级功能。

利用示例人格中实现的系统词典，也可以使用类似里々的语法编写对话。<br>
不过，其支持不如原版里々以及 YAYA、華和梨的各种中间件周全，如果要自行扩展，就必须正面应对 C 语言风格的语法，因此对完全没有编程经验的人来说可能有些困难。<br>
由于这种独特的设计，能够发挥其潜力的人格可能比较有限，但它可以说是一个独具特色的 SHIORI。

另外，只要准备好用于构建头部的词典，也可以将它作为 SAORI 使用。<br>
此外，它还具备让后文介绍的通用语言类 SHIORI「tkytk」将其作为扩展 DLL 调用的机制，使 tkytk 可以使用灯的独特功能。

| バナー | 网站 | 介绍 |
|---|---|---|
| [![无图片](../assets/banners/yaten.png)](http://le.silk.to/?p=dll) | **夜天燈火**<br><http://le.silk.to/?p=dll> | 灯的开发与发布网站。<br>除了官方参考文档，这里还提供示例人格和测试工具等。 |

### MiyoJS

Miyo（美代・みよ）是以「方便程序员使用的 SHIORI」为理念的 SHIORI。MiyoJS 是其 JavaScript 实现。<br>
它采用现有的 JavaScript 语言及其他通用技术，将「处理」与「数据」分离，并以最基本的 SHIORI 功能配合插件扩展，帮助制作易于维护的人格。<br>
它基本上以词典（数据）为中心，处理逻辑简单的人格只需编写词典即可轻松制作。<br>
即使想实现更复杂的功能，也可以清晰地进行扩展。

| バナー | 网站 | 介绍 |
|---|---|---|
| [![MiyoJS](../assets/banners/miyojs.png)](https://github.com/Narazaka/miyojs/blob/master/Readme.ja.md) | **MiyoJS - JavaScript 版 SHIORI 子系统「美代」**<br><https://github.com/Narazaka/miyojs/blob/master/Readme.ja.md> | MiyoJS（以及美代系列）的开发与发布网站。<br>这里还提供示例人格和官方文档。 |

### tkytk

tkytk（ツキヨタケ）是通用语言类 SHIORI 之一，使用脚本语言 Lua 实现。<br>
基本上，不仅词典部分，SHIORI 协议的处理也需要在一定程度上用 Lua 编写（反过来说，也可以自由设计）。<br>
文档方面则需要参考现有的 Lua 相关资料。<br>
不过，有关人格基本功能的部分，可以参考官方网站发布的示例人格，以及实际使用 tkytk 制作的人格「スチームにしき」中的例子。

不仅是 tkytk，所有通用语言类 SHIORI 对没有经验的人来说，上手可能都会遇到不少困难。<br>
但对有相关经验的人来说，它们应该反而有很多容易使用的地方。<br>
也可以借此机会尝试学习一门编程语言（如 tkytk 使用的 Lua），再动手体验。

| バナー | 网站 | 介绍 |
|---|---|---|
| [![无图片](../assets/banners/nobanner.png)](https://kinoko.pw/ukagaka/tkytk.html) | **きのこぱわー**<br><https://kinoko.pw/> | tkytk 的开发与发布网站。<br>这里还提供示例人格。 |

### 蒼空・Pasta・湊・powershiori

除了上面提到的名称，近年来还有一些其他 SHIORI。Ukagaka Tech Team 的网站也介绍了它们。

- **蒼空（aosora）**<br>
  面向伺か (Ukagaka) 人格的 SHIORI。还提供演示人格和适用于 VSCode 的扩展。
- **Pasta**<br>
  将可用日语编写的 Pasta DSL 词典转换为 Lua 后运行的 SHIORI。它也是面向桌面吉祥物和剧情类游戏的对话脚本引擎。
- **湊（Minato）**<br>
  使用 Rust 编写的 SHIORI。可以在 `.mnt` 文件的同一个代码块中编写台词和逻辑。目前为测试版，可能会有重大的规格变更。
- **powershiori**<br>
  完全使用 PowerShell 编写、符合 SHIORI/3.0 的 SHIORI。使用 ps12exe 将其编译为原生 DLL 后运行，词典可以直接用 PowerShell 写在 `.dic.ps1` 中。

| バナー | 网站 | 介绍 |
|---|---|---|
| [![无图片](../assets/banners/nobanner.png)](https://github.com/kanadelab/aosora-shiori/wiki) | **蒼空 Wiki**<br><https://github.com/kanadelab/aosora-shiori/wiki> | 蒼空的文档。代码仓库位于 <https://github.com/kanadelab/aosora-shiori>。 |
| [![无图片](../assets/banners/nobanner.png)](https://ekicyou.github.io/pasta/) | **Pasta 手册**<br><https://ekicyou.github.io/pasta/> | Pasta 的文档。代码仓库位于 <https://github.com/ekicyou/pasta>。 |
| [![无图片](../assets/banners/nobanner.png)](https://mizuki-yura.github.io/minato/) | **湊文档**<br><https://mizuki-yura.github.io/minato/> | 湊的文档。代码仓库位于 <https://github.com/mizuki-yura/minato>。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/ukatech/powershiori) | **powershiori**<br><https://github.com/ukatech/powershiori> | powershiori 的代码仓库。 |

### 美坂

美坂（みさか）是由伺か (Ukagaka) 本家软件 MATERIA 的作者设计的 SHIORI。<br>
它与里々的设计理念相似，无需编写系统代码，即可使用人格通常具备的功能。<br>
它不像里々那样包办一切，而是对功能进行了均衡的取舍，可以说是一个比较容易理解的 SHIORI。

如果现在开始制作人格，与里々等工具相比，它的缺点是已经停止开发，但运行上没有重大障碍。<br>
由于无法连接到发布网站，这里没有提供链接。

## 素材、程序和工具发布网站

| バナー | 网站 | 介绍 |
|---|---|---|
| [![freeshell wiki](../assets/banners/freeshellwiki.png)](https://wikiwiki.jp/feeshell/) | **freeshell wiki**<br><https://wikiwiki.jp/feeshell/> | 汇总免费外壳的维基网站。<br>寻找免费外壳素材的用户可以访问这里。 |
| [![整备班 The Maintenance Shop](../assets/banners/maintenance.png)](https://ukatech.shillest.net/) | **Ukagaka Tech Team**<br><https://ukatech.shillest.net/> | 开发和维护伺か (Ukagaka) baseware 相关 SHIORI 和工具的团队网站。<br>其前身「整备班」（<http://ms.shillest.net/>）发布的资源和信息正逐步迁移至此。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/ukatech/ghostdist) | **GhostDist**<br><https://github.com/ukatech/ghostdist> | 自动生成人格在线更新文件、制作 NAR 包并上传到 FTP 的 Windows 工具。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/ukatech/SSPBundleTool) | **SSPBundleTool**<br><https://github.com/ukatech/SSPBundleTool> | 将 `initial_install.nar` 打包进自解压版 SSP，制作包含人格的 SSP 版本的 Windows 工具。 |
| [![无图片](../assets/banners/nobanner.png)](https://ukatech.shillest.net/jsstp-lib/) | **jsstp-lib**<br><https://ukatech.shillest.net/jsstp-lib/> | 从网页或 Node.js 通过 SSTP 与人格通信的 JavaScript 库。 |
| [![无图片](../assets/banners/nobanner.png)](https://ukatech.shillest.net/metainfo-standard/) | **metainfo-standard**<br><https://ukatech.shillest.net/metainfo-standard/> | 用于描述人格信息（如预览图片和链接）的通用标准。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/ukatech/csaori) | **CSAORI**<br><https://github.com/ukatech/csaori> | 使用 C++ 制作 SAORI 和插件的基础库。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/tama) | **Tama**<br><https://github.com/YAYA-shiori/tama> | YAYA 调试和控制台工具。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/yaya-as-saori) | **YAYA as SAORI**<br><https://github.com/YAYA-shiori/yaya-as-saori> | 将 YAYA 作为 SAORI 调用的模块。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/ukatech/ssp-i18n) | **ssp-i18n**<br><https://github.com/ukatech/ssp-i18n> | SSP 的多语言资源，管理英语、中文（简体/繁体）和韩语语言包。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/ukatech/ukagaka-developer) | **ukagaka-developer**<br><https://github.com/ukatech/ukagaka-developer> | 用于与 AI 一起制作、修复 YAYA 和里々人格，在 SSP 中运行检查并发布的技能。可作为 Claude Code 插件安装。 |

## 其他

| バナー | 网站 | 介绍 |
|---|---|---|
| [![无图片](../assets/banners/nobanner.png)](http://ukadev.shillest.net/) | **伺か开发信息搜索**<br><http://ukadev.shillest.net/> | 可同时搜索多个伺か (Ukagaka) 相关开发信息网站的搜索工具。<br>需要查找资料时，除了使用普通搜索引擎，也可以在这里搜索，或许更容易找到所需信息。 |
| [![无图片](../assets/banners/nobanner.png)](http://ghosttown.mikage.jp/cgi-bin/check/gd_checker.cgi) | **名称重复检查器**<br><http://ghosttown.mikage.jp/cgi-bin/check/gd_checker.cgi> | 人格名称或人格文件夹名称与其他人格重复时，可能会导致问题（如弄错人格之间的通信对象）。<br>此工具会在数据库中搜索输入的字符串，并在发现与现有内容重复时提醒您。<br>但由于数据库的数据源较旧，未收录近期的人格。即使没有在这里查出重复，也不宜掉以轻心。 |
| [![发布人格时](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/index.php?%E7%A5%9E%E5%A4%9C%E3%81%BF%E3%82%85%E3%82%93%2F%E3%82%B4%E3%83%BC%E3%82%B9%E3%83%88%E9%85%8D%E5%B8%83%E3%81%99%E3%82%8B%E3%81%AA%E3%82%89) | **发布人格时（駄でべwiki 内）**<br><https://emily.shillest.net/specwiki/index.php?%E7%A5%9E%E5%A4%9C%E3%81%BF%E3%82%85%E3%82%93%2F%E3%82%B4%E3%83%BC%E3%82%B9%E3%83%88%E9%85%8D%E5%B8%83%E3%81%99%E3%82%8B%E3%81%AA%E3%82%89> | 汇总免费托管空间信息的文章。<br>人格这一创作形式的一个出色特点是在线更新功能。<br>免费托管空间是准备实现该功能所需服务器的重要途径。<br>但有些服务可能不适合发布人格等内容，需要事先调查。<br>这篇文章对此会很有帮助。<br>如果您知道这里没有收录的信息，也欢迎积极提供，帮助更多人。 |
