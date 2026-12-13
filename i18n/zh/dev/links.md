# 开发者帮助：开发链接集

这里汇集了有助于制作伺か (Ukagaka)/SSP 相关内容的资料、程序、素材和工具等链接。

为避免重复，这里不再列出另一个[链接集](../about/links.md)中的网站。发布作品以及发布后进行宣传时，不妨利用这些网站让更多用户看到你的作品，这样大家都能受益。

- [规格文档与参考资料](#仕様書リファレンス)
- [SHIORI](#shiori)
- [素材、程序和工具的发布网站](#素材プログラムツール配布元)
- [其他](#その他)

## 规格文档与参考资料

| バナー | 网站 | 介绍 |
|---|---|---|
| [![UKAODC](../assets/banners/ukadoc_banner1.png)](https://ukatech.shillest.net/ukadoc-spec/) | **UKADOC**<br><https://ukatech.shillest.net/ukadoc-spec/> | SSP 的官方规格文档集。<br>包含 Sakura Script 和 SHIORI Event 的参考资料。<br>YAYA、里々、華和梨的文档，以及 UKADOC 和 SSP 帮助，也可以通过用于搜索伺か (Ukagaka) 技术文档的 MCP 服务器（<https://ssp.shillest.net/ukadoc/mcp>）查询。使用 AI 智能体时可以试试。 |
| [![SDN on the web.](../assets/banners/sdn.png)](http://www.boreas.dti.ne.jp/~sdn/saori.html) | **SAORI/1.0（SDN on the web 站内）**<br><http://www.boreas.dti.ne.jp/~sdn/saori.html> | SHIORI 功能扩展模块「SAORI」的规格文档。<br>内容面向技术人员和 SAORI 开发者，关于人格如何实际使用 SAORI，请参阅各个 SAORI 的说明。 |
| [![无图片](../assets/banners/nobanner.png)](https://www.ooyashima.net/db/) | **大八洲.NET**<br><https://www.ooyashima.net/db/> | 伺か (Ukagaka) 相关的非官方规格文档集。<br>虽然并非官方文档，但内容相当丰富且通俗易懂，可以结合其他资料阅读。 |
| [![SAKURA SCRIPT WIKI](../assets/banners/sakurascriptwiki.png)](https://w.atwiki.jp/sakurascript/pages/1.html) | **Sakura Script 维基**<br><https://w.atwiki.jp/sakurascript/pages/1.html> | 汇总 Sakura Script 相关资料的维基。<br>其中有不少关于用例等方面比 ukadoc 更深入的说明，建议结合使用。 |
| [![UKATEC](../assets/banners/ukatec.png)](https://wikiwiki.jp/ukatec/) | **UKATEC**<br><https://wikiwiki.jp/ukatec/> | 汇总伺か (Ukagaka) 相关内容制作信息的维基。<br>这里收集了面向制作者的链接和文章，涉及人格、外壳、对话框以及其他各种内容。 |
| [![駄でべ维基](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/) | **駄でべろぱ的小技巧维基**<br><https://emily.shillest.net/specwiki/> | 通称駄でべ，是各类开发者和技术人员自由记录笔记的地方。<br>这里既有正在持续更新的笔记，也有过去的资料和讨论记录（其中一些已被半途放弃），阅读时请注意内容的编写时间。 |
| [![无图片](../assets/banners/nobanner.png)](http://crow.aqrs.jp/reference/all/) | **CROW・SSP 参考资料**<br><http://crow.aqrs.jp/reference/all/> | CROW 和 SSP 的参考资料。 |
| [![伺か (Ukagaka)](../assets/banners/usadasakura.png)](https://usada.sakura.vg/) | **うさださくら**<br><https://usada.sakura.vg/> | 原版伺か (Ukagaka) 的发布网站。<br>虽然已经很久没有更新，但在开发过程中需要查阅旧规格时，可以回到这里看看。 |

## SHIORI

这里凭个人喜好介绍几个 SHIORI（当然也考虑了是否持续开发、用户是否众多等因素）。<br>
除此之外还有各种 SHIORI，尤其是基于通用语言的 SHIORI。如果感兴趣，请自行寻找。

### 里々

里々（さとり）是一款用户众多的 SHIORI。<br>
它采用全角符号设计了便于简单编写谈话内容的字典语法，并能自动处理复杂部分。这些贴心的设计受到没有编程经验的用户，以及尤其想制作以随机谈话为核心的人格的用户的欢迎。<br>
此外，志愿者编写的文档十分完善，还有实用的人格制作工具和模板人格，因此可以说里々拥有良好的开发环境。

另一方面，由于处理是在内部自动完成的，其不透明性可能妨碍用户理解 SHIORI 和 SSP 原本的功能与作用，使新手在进行进阶开发时容易遇到困难。<br>
此外，它也不擅长高速执行复杂处理，而且由于无法区分语法符号和普通字符串，还存在「函数参数分隔符问题」等固有弱点。总的来说，它不太适合处理困难或复杂的事情。

对于没有编程经验的初学者，里々是首选推荐的 SHIORI。不过，根据人格的目标，例如想制作带有小游戏的人格，即使入门门槛稍高，也可以考虑使用 YAYA、華和梨等其他 SHIORI。

| バナー | 网站 | 介绍 |
|---|---|---|
| [![维护组](../assets/banners/maintenance.png)](https://github.com/ukatech/satoriya-shiori/releases/latest) | **里々最新发布版本（GitHub）**<br><https://github.com/ukatech/satoriya-shiori/releases/latest> | 里々的发布页面。原作者停止开发后，由 Ukagaka Tech Team 接手维护。 |
| [![无图片](../assets/banners/nobanner.png)](https://ukatech.shillest.net/satori-docs/) | **里々手册**<br><https://ukatech.shillest.net/satori-docs/> | 里々的语法、内置函数和系统变量等文档。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/ukatech/POST_and_KOMAINU_V2) | **邮筒与狛犬（模板人格）**<br><https://github.com/ukatech/POST_and_KOMAINU_V2> | 帮助用户开始使用里々制作人格的模板人格。 |
| [![里々维基](../assets/banners/satorib.png)](https://soliton.sub.jp/satori/) | **里々维基**<br><https://soliton.sub.jp/satori/> | 介绍里々的说明和技巧的维基。虽然是非官方的，但从用户角度来看，实际上起到了里々手册的作用。<br>与其他 SHIORI 的维基相比，这里的信息也很丰富，是容易向初学者推荐里々的理由之一。 |
| [![さとりすと](../assets/banners/satolist.png)](https://wikiwiki.jp/satolist/) | **さとりすと维基**<br><https://wikiwiki.jp/satolist/> | 里々人格编辑器「さとりすと」的在线手册。<br>它不只是文本编辑器，还内置了各种有助于开发的工具，可以说接近于一个集成开发环境。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/kanadelab/Satolist2) | **さとりすと2**<br><https://github.com/kanadelab/Satolist2> | 里々人格编辑器「さとりすと」的第2版。<br>如果你刚开始用里々制作人格，不妨先安装试试。 |

### 文/YAYA

文（あや）是使用类似 C 语言语法的 SHIORI。<br>
文停止开发后，YAYA（やや）继承了其基本语法和功能，作为非官方版本继续开发。

它具有分支、循环等基本控制结构，与里々相比，对于有编程经验的人来说更加直观易用。<br>
此外，它的内置函数提供文本操作、文件操作、基本数学计算以及使用正则表达式处理字符串等功能，适合用于需要实现较复杂功能的人格。

不过，数组是一维的（虽然有模拟多维数组的方法），也尚未实现关联数组。<br>
由于没有类等机制，无法以面向对象的方式编写，因此不如基于通用语言的 SHIORI 强大和灵活。<br>
另外，虽然它的语法类似 C 语言，但也有各种独特的特点，有些地方需要时间适应。

值得一提的是，文和 YAYA 本身被设计为通用语言 dll。<br>
对 SHIORI 等通信规范的支持以及人格基本功能的提供，全部交由词典负责（包含在模板人格中）。<br>
因此，文和 YAYA 只需替换系统词典，就不仅可以作为 SHIORI 使用，还可以作为 SAORI、PLUGIN 等以 dll 为核心的其他伺か (Ukagaka) 子系统使用。

| バナー | 网站 | 简介 |
|---|---|---|
| [![维护组](../assets/banners/maintenance.png)](https://github.com/YAYA-shiori/yaya-shiori/releases/latest) | **YAYA 最新发行版（GitHub）**<br><https://github.com/YAYA-shiori/yaya-shiori/releases/latest> | 这里提供文的非官方后继版本 YAYA。<br>YAYA 至今仍在维护，并且比文增加了一些功能，因此如果是首次使用，推荐选择 YAYA。 |
| [![文屋](../assets/banners/ayaya.png)](https://yaya-shiori.github.io/yaya-docs/) | **YAYA 手册**<br><https://yaya-shiori.github.io/yaya-docs/> | 有关 YAYA 语法、内置函数和实用技巧的文档。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/konnoyayame) | **紺野ややめ（模板人格）**<br><https://github.com/YAYA-shiori/konnoyayame> | YAYA 的模板人格。<br>其中包含将 YAYA 用作 SHIORI 所必需的系统词典，以及提供额外功能的模板词典。如果要开始用 YAYA 制作人格，请先下载试用。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/ayalilith) | **紺野りりす（模板人格）**<br><https://github.com/YAYA-shiori/ayalilith> | 另一个 YAYA 模板人格。 |
| [![无图片](../assets/banners/nobanner.png)](http://umeici.onjn.jp/) | **umeici.onjn.jp**<br><http://umeici.onjn.jp/> | 文的原版发布网站。<br>这里还提供文的调试器「玉」，似乎也能用于 YAYA。 |

### 華和梨

華和梨（かわり）是一款 SHIORI，其特点是利用可采用层级结构的词典和易于编写的多层条目调用，轻松而强大地生成どこいつ式随机谈话。<br>
它也具备完善的编程和调试功能，能够可靠地实现复杂功能。<br>
它还可以用作 SAORI，弥补里々等工具的不足。

不过，由于它具有很高的通用性，可以从系统核心开始编写处理逻辑，也就意味着必须这样做，因此通常需要通过「中间件」来处理这些工作。

此外，它已移植到多种环境，在 Windows 以外的平台上运行人格基本也没有问题。<br>
可以说它是支撑伺か (Ukagaka) 社区的 SHIORI。

| バナー | 网站 | 简介 |
|---|---|---|
| [![華和梨](../assets/banners/kawari.png)](https://kawari.github.io/) | **可编程准 AI 華和梨**<br><https://kawari.github.io/> | 華和梨的发布网站。<br>这里也提供参考手册等资料。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/ukatech/kawari/releases/latest) | **華和梨最新发行版（GitHub）**<br><https://github.com/ukatech/kawari/releases/latest> | 这里提供由 Ukagaka Tech Team 维护的華和梨。 |
| [![无图片](../assets/banners/nobanner.png)](https://ukatech.shillest.net/kawari-docs/) | **華和梨手册**<br><https://ukatech.shillest.net/kawari-docs/> | 有关词典语法、KIS（内联脚本）命令和 SHIORI/SAORI 接口等内容的文档。 |
| [![駄でべwiki](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/index.php?%E3%82%89%E3%81%8F%E3%81%A0%E5%B1%8B%2F%E9%87%8C%E3%80%85%E3%81%8B%E3%82%89%E8%8F%AF%E5%92%8C%E6%A2%A8%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C%E3%82%AC%E3%82%A4%E3%83%89%E3%83%BB%E3%83%9F%E3%83%89%E3%83%AB%E3%82%A6%E3%82%A7%E3%82%A2%E4%BD%BF%E3%82%8F%E3%81%AA%E3%81%84%E7%B7%A8) | **从里々迁移到華和梨的指南：不使用中间件篇（駄でべwiki 内）**<br><https://emily.shillest.net/specwiki/index.php?%E3%82%89%E3%81%8F%E3%81%A0%E5%B1%8B%2F%E9%87%8C%E3%80%85%E3%81%8B%E3%82%89%E8%8F%AF%E5%92%8C%E6%A2%A8%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C%E3%82%AC%E3%82%A4%E3%83%89%E3%83%BB%E3%83%9F%E3%83%89%E3%83%AB%E3%82%A6%E3%82%A7%E3%82%A2%E4%BD%BF%E3%82%8F%E3%81%AA%E3%81%84%E7%B7%A8> | 这篇文章从中间件是什么、尝试不使用中间件制作華和梨人格会怎样等角度，讲解了華和梨的特色之一「中间件」。<br>如果想深入了解華和梨的设计，或想尝试制作中间件，这篇文章会很有帮助。<br>虽然如标题所示，它是从里々迁移的系列文章之一，但内容基本上可以独立阅读。 |
| [![K.Hmix 1st Edition](../assets/banners/K.Hmix.png)](https://khmix.sakura.ne.jp/ghost.shtml) | **華和梨示例人格「GOA Lilith」（K.Hmix 1st Edition 内）**<br><https://khmix.sakura.ne.jp/ghost.shtml> | 使用華和梨中间件（模板）的示例人格。 |

### 灯

灯（あかり）是一个配备了极具特色的内置函数的 SHIORI。<br>
具体来说，它一开始就具备 FTP 通信、邮件收发、串行通信、使用 SQLite 操作数据库、多线程处理等功能。<br>
与以采用 C 语言风格记法为特色的文和 YAYA 相比，其字典语法更为接近 C 语言的语法。<br>
它还支持关联数组（字典类型）和多维数组，足以实现一定程度的复杂处理和高级功能。

使用示例人格中实现的系统字典，也可以用类似里々的语法编写对话。<br>
不过，它提供的支持并不像里々原版或 YAYA、華和梨的各种中间件那样完善；如果要自行扩展，就必须直接面对 C 语言风格的语法，因此对完全没有编程经验的人来说可能有些困难。<br>
由于这种独特的设计，能够发挥其潜力的人格或许有限，但它是一个具有独特魅力的 SHIORI。

另外，只要准备好用于构建头部的字典，也可以将它作为 SAORI 使用。<br>
它还提供了供后文介绍的通用语言型 SHIORI“tkytk”作为扩展 DLL 调用的机制，让 tkytk 可以使用灯的独特功能。

| バナー | 网站 | 介绍 |
|---|---|---|
| [![无图片](../assets/banners/yaten.png)](http://le.silk.to/?p=dll) | **夜天燈火**<br><http://le.silk.to/?p=dll> | 灯的开发和发布网站。<br>这里除了有官方参考文档，还有示例人格和测试工具等。 |

### MiyoJS

Miyo（美代・みよ）是以“方便程序员使用的 SHIORI”为理念的 SHIORI。MiyoJS 是其 JavaScript 实现。<br>
它通过采用现有语言 JavaScript 和其他通用技术、分离“处理”与“数据”、提供最低限度的 SHIORI 功能并通过插件扩展等方式，支持制作易于维护的人格。<br>
它基本上以字典即数据为中心，处理简单的人格只需编写字典就能轻松完成。<br>
即使想实现更复杂的功能，也可以清晰地进行扩展。

| バナー | 网站 | 介绍 |
|---|---|---|
| [![MiyoJS](../assets/banners/miyojs.png)](https://github.com/Narazaka/miyojs/blob/master/Readme.ja.md) | **MiyoJS - JavaScript 版 SHIORI 子系统“美代”**<br><https://github.com/Narazaka/miyojs/blob/master/Readme.ja.md> | MiyoJS（以及美代整体）的开发和发布网站。<br>这里还有示例人格和官方文档。 |

### tkytk

tkytk（ツキヨタケ）是通用语言型 SHIORI 之一，使用脚本语言 Lua 实现。<br>
基本上，不仅字典部分，SHIORI 协议的处理也需要在一定程度上用 Lua 编写（反过来说，也可以自由设计）。<br>
文档方面，也需要参考现有的 Lua 文档。<br>
不过，关于人格基本功能的部分，可以参考官方发布的示例人格，以及实际使用 tkytk 制作的人格“スチームにしき”中的示例。

不仅是 tkytk，所有通用语言型 SHIORI 都可能让没有经验的人感到困难。<br>
但对有相关经验的人来说，它们应该有许多更容易上手的地方。<br>
或者，也可以借此机会抱着学习编程语言（tkytk 使用 Lua）的心态尝试一下。

| バナー | 网站 | 介绍 |
|---|---|---|
| [![无图片](../assets/banners/nobanner.png)](https://kinoko.pw/ukagaka/tkytk.html) | **きのこぱわー**<br><https://kinoko.pw/> | tkytk 的开发和发布网站。<br>这里也有示例人格。 |

### 蒼空・Pasta・湊・powershiori

除了上面提到的项目，近年来还有其他 SHIORI。Ukagaka Tech Team 的网站也介绍了它们。

- **蒼空（aosora）**<br>
  这是用于伺か (Ukagaka) 人格的 SHIORI。还提供了演示人格和适用于 VSCode 的扩展。
- **Pasta**<br>
  这是将可用日语编写的 Pasta DSL 字典转换为 Lua 后运行的 SHIORI。它也是适用于桌面吉祥物和剧情类游戏的对话脚本引擎。
- **湊（Minato）**<br>
  这是用 Rust 编写的 SHIORI。可以在 `.mnt` 文件的同一个代码块中编写台词和逻辑。它目前处于测试版，规格可能会有重大变更。
- **powershiori**<br>
  这是用纯 PowerShell 编写、支持 SHIORI/3.0 的 SHIORI。使用 ps12exe 将其编译为原生 DLL 后使用，字典可以直接用 PowerShell 编写在 `.dic.ps1` 文件中。

| バナー | 网站 | 介绍 |
|---|---|---|
| [![无图片](../assets/banners/nobanner.png)](https://github.com/kanadelab/aosora-shiori/wiki) | **蒼空 Wiki**<br><https://github.com/kanadelab/aosora-shiori/wiki> | 蒼空的文档。代码仓库位于 <https://github.com/kanadelab/aosora-shiori>。 |
| [![无图片](../assets/banners/nobanner.png)](https://ekicyou.github.io/pasta/) | **Pasta 手册**<br><https://ekicyou.github.io/pasta/> | Pasta 的文档。代码仓库位于 <https://github.com/ekicyou/pasta>。 |
| [![无图片](../assets/banners/nobanner.png)](https://mizuki-yura.github.io/minato/) | **湊文档**<br><https://mizuki-yura.github.io/minato/> | 湊的文档。代码仓库位于 <https://github.com/mizuki-yura/minato>。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/ukatech/powershiori) | **powershiori**<br><https://github.com/ukatech/powershiori> | powershiori 的代码仓库。 |

### 美坂

美坂（みさか）是由原版伺か (MATERIA) 的作者设计的 SHIORI。<br>
它与里々的设计理念相似，无需编写系统代码，即可使用人格通常具备的功能。<br>
它不像里々那样包办一切，而是对功能进行了均衡的取舍，因此结构相对清晰。

如果现在开始制作人格，与里々等相比，它的缺点是开发已结束，但运行上并无重大障碍。

## 素材、程序与工具发布站点

| バナー | 网站 | 介绍 |
|---|---|---|
| [![freeshell wiki](../assets/banners/freeshellwiki.png)](https://wikiwiki.jp/feeshell/) | **freeshell wiki**<br><https://wikiwiki.jp/feeshell/> | 汇集免费外壳的 Wiki。<br>如果您正在寻找可免费使用的外壳素材，可以来这里看看。 |
| [![整备班 The Maintenance Shop](../assets/banners/maintenance.png)](https://ukatech.shillest.net/) | **Ukagaka Tech Team**<br><https://ukatech.shillest.net/> | 开发和维护伺か (Ukagaka) baseware 周边使用的 SHIORI 及工具的团队网站。<br>前身「整备班」（<http://ms.shillest.net/>）发布的文件和信息正逐步迁移至此。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/ukatech/ghostdist) | **GhostDist**<br><https://github.com/ukatech/ghostdist> | 可自动生成人格的在线更新文件、创建 NAR 及通过 FTP 上传的 Windows 工具。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/ukatech/SSPBundleTool) | **SSPBundleTool**<br><https://github.com/ukatech/SSPBundleTool> | 将 `initial_install.nar` 打包进自解压形式的 SSP，制作捆绑人格的 SSP 版本的 Windows 工具。 |
| [![无图片](../assets/banners/nobanner.png)](https://ukatech.shillest.net/jsstp-lib/) | **jsstp-lib**<br><https://ukatech.shillest.net/jsstp-lib/> | 用于从网页或 Node.js 通过 SSTP 与人格通信的 JavaScript 库。 |
| [![无图片](../assets/banners/nobanner.png)](https://ukatech.shillest.net/metainfo-standard/) | **metainfo-standard**<br><https://ukatech.shillest.net/metainfo-standard/> | 用于描述人格信息（预览图片、链接等）的通用规范。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/ukatech/csaori) | **CSAORI**<br><https://github.com/ukatech/csaori> | 用 C++ 制作 SAORI 和插件的基础库。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/tama) | **Tama**<br><https://github.com/YAYA-shiori/tama> | YAYA 的调试及控制台工具。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/yaya-as-saori) | **YAYA as SAORI**<br><https://github.com/YAYA-shiori/yaya-as-saori> | 用于将 YAYA 作为 SAORI 调用的模块。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/ukatech/ssp-i18n) | **ssp-i18n**<br><https://github.com/ukatech/ssp-i18n> | SSP 的多语言资源，用于管理英语、中文（简体/繁体）和韩语语言包。 |
| [![无图片](../assets/banners/nobanner.png)](https://github.com/ukatech/ukagaka-developer) | **ukagaka-developer**<br><https://github.com/ukatech/ukagaka-developer> | 用于与 AI 一起制作、修改 YAYA 和里々人格，在 SSP 中运行验证并发布的技能。在 Claude Code 中可以作为插件安装。 |

## 其他

| バナー | 网站 | 介绍 |
|---|---|---|
| [![无图片](../assets/banners/nobanner.png)](http://ukadev.shillest.net/) | **伺か开发信息搜索**<br><http://ukadev.shillest.net/> | 可同时搜索多个伺か (Ukagaka) 相关开发信息网站的搜索表单。<br>查找资料时，除了使用普通搜索网站，也可以在这里搜索，更容易找到所需内容。 |
| [![无图片](../assets/banners/nobanner.png)](http://ghosttown.mikage.jp/cgi-bin/check/gd_checker.cgi) | **重名检查器**<br><http://ghosttown.mikage.jp/cgi-bin/check/gd_checker.cgi> | 人格名称或人格文件夹名称如果与其他人格重复，可能会导致问题（例如人格的通信对象出错）。<br>此工具会在数据库中搜索输入的字符串，并在与现有内容重复时提醒您。<br>不过，数据库的来源较旧，没有收录近期的人格。即使没有在这里查出重复，也最好不要掉以轻心。 |
| [![发布人格的话](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/index.php?%E7%A5%9E%E5%A4%9C%E3%81%BF%E3%82%85%E3%82%93%2F%E3%82%B4%E3%83%BC%E3%82%B9%E3%83%88%E9%85%8D%E5%B8%83%E3%81%99%E3%82%8B%E3%81%AA%E3%82%89) | **发布人格的话（駄でべwiki 内）**<br><https://emily.shillest.net/specwiki/index.php?%E7%A5%9E%E5%A4%9C%E3%81%BF%E3%82%85%E3%82%93%2F%E3%82%B4%E3%83%BC%E3%82%B9%E3%83%88%E9%85%8D%E5%B8%83%E3%81%99%E3%82%8B%E3%81%AA%E3%82%89> | 汇总免费托管空间信息的文章。<br>人格这一创作形式的优秀特点之一是在线更新功能。<br>免费托管空间是获取实现此功能所必需的服务器的重要途径。<br>但有些服务的内容可能不适合发布人格等作品，因此需要事先调查。<br>这篇文章将为您提供很大帮助。<br>如果您知道这里没有的信息，也欢迎积极提供，帮助更多人。 |
