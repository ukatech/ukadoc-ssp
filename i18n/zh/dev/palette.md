# 开发者帮助：开发用面板

这是一个汇集了有助于开发的设置开关和各类工具启动按钮的对话框。<br>
除了人格开发，它对对话框和外壳开发也很有用。

![开发用面板示意图](../assets/screenshots/dev/palette/palette.svg){ width="320" }

## 打开方法

在首选项的“[一般](../config/ippan.md)”中启用“启用开发者功能”时，可以从右键菜单的“[实用工具](../functions/index.md)→开发用面板”打开。快捷键是 Ctrl - Shift - D。<br>
临时启动的人格无法选择此功能。

面板按人格分别打开。窗口标题中会显示人格的名称。<br>
如果在面板打开时退出 SSP，下次启动该人格时面板也会打开。

此面板的大多数设置按人格分别保存。“[表面测试](#サーフィステスト)”的勾选和排列设置，以及“[虚拟修改当前时间](#現在時刻の仮想的変更)”是 SSP 的全局设置。

## 复选框

### 显示碰撞判定区域

复选框可在三种状态之间切换。

- **勾选**<br>
  显示碰撞判定区域及判定名称。
- **半选**<br>
  隐藏判定名称，只显示区域。当区域线条与判定名称重叠而难以看清时可以使用。
- **未勾选**<br>
  不显示。

通过观察线条的重叠关系，也可以在一定程度上了解判定区域的上下顺序（处于下方的区域无法触碰）。<br>
除了矩形，还支持多边形、圆形等判定区域。

### 对话框测试模式

启用后，会打开用于检查对话框显示效果的专用面板“对话框测试”。面板打开期间即为测试期间。<br>
取消勾选、按下面板上的“结束测试”或关闭面板，即可结束测试。

![对话框测试面板](../assets/screenshots/dev/palette/balloontest.svg){ width="320" }

面板上方的两个“测试项目”可以同时使用。所选内容会被保存，供下次打开时使用。初始时只有“显示测试”处于启用状态。

- **显示测试（模拟显示和示例文本）**<br>
  在所选角色的对话框中显示以下内容，可用于调整显示位置和大小。
  - 示例文本：字符数标尺（半角80字符、全角40字符）和行号、两个选项、锚点以及禁用颜色的文字。选择选项或锚点时，SHIORI 会收到与普通选择相同的事件。
  - 更新进度显示：显示模拟数值（128/256，消息“Test”）。
  - 在线标记的循环动画（由 `online*.png` 提供）
  - 滚动箭头（`arrow0.png`、`arrow1.png`）：上下箭头始终显示。
  - SSTP 标记：消息栏显示“BalloonTestMode”。
- **显示矩形（显示文字边框）**<br>
  以红色虚线叠加显示对话框中文字绘制范围的边框。可用于在实际脚本中检查文字是否超出范围。

面板中央是可作为对话框显示对象的角色列表。

- 列表中的每一行显示角色编号和名称（`0:`为 Sakura 侧、`1:`为 Unyuu 侧、…），以及该角色使用的对话框编号。即使 Sakura 侧和 Unyuu 侧尚未有窗口，也会列出。
- 勾选角色的对话框将作为显示测试的对象。初始时，Sakura 侧、Unyuu 侧以及当时可见的角色均被勾选。勾选状态也会被保存。
- 选择一行后，可以在下方的“所选角色的对话框编号”中选择该角色可用的对话框编号（`\b[n]` 中的 n，为偶数）。编号从对话框定义中查找并列出。选择后，会使用该对话框重新显示。

按下“重新显示示例文本”可再次显示示例文本。<br>
关闭显示测试期间，列表、对话框编号和“重新显示示例文本”均不可用。<br>
切换或重新载入外壳或对话框时，列表会重新生成，示例文本也会重新显示。

### SERIKO 等待时间调整

启用后会打开输入框，可以按百分比修改外壳动画的等待时间。<br>
设为100%时，按设置的等待时间逐帧播放。可指定的范围为1〜5000，超出范围的值会被修正为最接近的有效值。<br>
关闭后会恢复为100%。等待时间不是100%时，复选框会保持勾选。<br>
可用于检查播放速度快、帧数多的动画中是否存在错误帧等问题。

### 仅检查更新

启用后进行在线更新时，会触发更新事件，但不会实际覆盖文件。每次更新时，都会显示通知对话框告知此情况。<br>
除了防止因误操作更新而覆盖开发中的文件，也可用于测试更新事件的运行情况。

### 更改 SHIORI 的 Sender

开启后会打开输入框，可以更改 SSP 向 SHIORI 表明的发送者名称（SHIORI 请求的 `Sender` 标头值）。<br>
输入框的提示中列出了原版伺か (Ukagaka)（Materia）的 `embryo`、CROW 的 `crow` 和标准的留空示例。输入 `ssp` 或留空并确认，即可恢复为不更改的状态。<br>
关闭后，此设置将失效。

### 启用 SHIORI 调用日志

开启后，SSP 与 SHIORI 之间的交互会被记录，并以 `ssp_shiori_log.txt` 的名称输出到 SHIORI 所在的文件夹（通常是人格的 `ghost\master` 文件夹）。<br>
每次交互都会追加日期时间、发送给 SHIORI 的请求、SHIORI 的响应和调用所需时间（`***CallTime`，毫秒）。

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

每次在面板中开启此功能时，都会清除之前的日志，然后开始记录。保持开启状态重新启动人格时，日志不会被清除，而是继续追加。<br>
请注意不要将日志包含在更新文件中。<br>
另外，如果一直保持记录而不加理会，日志文件可能会在不知不觉中变得相当大，请注意。

### 启用 SHIORI 内部日志功能

开启或关闭的状态会通过 SHIORI 事件「[`enable_log`](https://ukatech.shillest.net/ukadoc-spec/list_shiori_event.html#enable_log)」通知。<br>
此功能用于让 SHIORI 根据该状态控制自身日志功能的开启或关闭。<br>
只有开启下方的「启用 SHIORI 调试功能」时，才能选择此复选框。<br>
SHIORI 自身写入的日志文件可以从「[打开/运行](#開く実行)」的「SHIORI LOG」打开。

### 启用 SHIORI 调试功能

开启后，SHIORI 将收到调试用事件。开启或关闭的状态会通过 SHIORI 事件「[`enable_debug`](https://ukatech.shillest.net/ukadoc-spec/list_shiori_event.html#enable_debug)」通知。<br>
关闭时，由于存在安全风险，SSP 不会向 SHIORI 发送 `enable_log`、`log_file` 等调试用事件。<br>
请注意，有些 SHIORI 调试功能只有开启此选项才能使用。

### 禁用自动切换

开启后，SSP 的[自动切换功能](../config/ghost.md#ゴースト自動切換)对该人格无效。其作用与首选项「[文件夹](../config/folder.md#フォルダ個別設定)」中的「不自动切换」相同，但只针对该人格生效。<br>
开发时往往会让人格一直运行，此选项可以防止人格在这种情况下被自动切换。

### 禁用自动检查

开启后，该人格运行期间，无论设置如何，都不会自动进行 RSS/在线新闻和邮件检查。其作用与「文件夹单独设置」中的「不自动检查在线新闻、邮件等」相同。

### 禁用自动更新

开启后，该人格将不会进行[启动时自动更新](../config/ghost.md#ネットワーク更新)。其作用与「文件夹单独设置」中的「启动时不自动更新」相同。<br>
这有助于防止开发中的人格数据被更新覆盖等意外情况。

### 不因 `\-` 标签而结束

开启后，该人格在执行中的脚本出现 `\-`（结束人格的命令）时会将其忽略。忽略时会显示通知对话框告知此事。<br>
除了避免开发中的人格意外结束，也可以用来测试包含 `\-` 的谈话。<br>
此设置不会保存。重新启动人格后，它会恢复为关闭状态。

## 按钮

### 输入脚本

打开 SEND 输入框，输入 Sakura Script 即可直接执行。<br>
请注意，此处不能输入各 SHIORI 字典的记法。<br>
快捷键为 Ctrl - S。

### 表面测试

打开用于对外壳的运行进行各种测试的对话框。快捷键为 Ctrl - T。<br>
窗口标题为当前使用的外壳名称和人格名称。

![表面测试示意图](../assets/screenshots/dev/palette/surfacetest.svg){ width="420" }

对话框中央有4个列表。

- **WND**<br>
  用于选择要操作的作用域（`\0`、`\1`、`\p[2]`...）。列表中有 `0(h)`、`1(u)`、`2`～`15`。
- **Surface**<br>
  已识别的表面列表。在此选择表面后，WND 中所选作用域的显示会切换到该表面。<br>
  列表上方 Surface 旁的数字表示（surfaces.txt 中有定义的表面数量/包含未定义、仅有图片的表面在内的总数）。<br>
  未在 `surfaces.txt` 中定义、只有图片的表面，其末尾会带有 `*`。<br>
  如果外壳中有 `surfacetable.txt`（用于记录表面名称和分类的开发辅助文件），也会一并显示其中记录的名称。如果 `surfacetable.txt` 中有 `option,DisableNoDefineSurfaces`，则不会列出 `surfaces.txt` 和 `surfacetable.txt` 中均未定义的表面。详情请参阅 UKADOC 的「[surfacetable.txt](https://ukatech.shillest.net/ukadoc-spec/descript_shell_surfacetable.html)」。<br>
  开启「Script」时，表面的别名也会以 `別名 [ALIAS->番号,…]` 的形式列出。
- **ID**<br>
  所选表面中定义的动画 ID。选择后，显示该表面时会执行对应 ID 的动画。显示形式为 `ID:別名(種類)`。种类有 `ONCE` `ALWY` `BIND` `TALK` `STARTTALK` `ENDTALK` `YENE` `RAND` `PRDC`，有多个时以逗号分隔首字母。<br>
  列表上方 ID 旁的数字表示总数和排序顺序（asc/desc）。
- **COL**<br>
  所选表面中定义的碰撞判定区域的 ID 和名称。在动画中定义的判定区域，其 ID 前会带有 `A`。<br>
  列表上方 COL 旁的数字表示总数和排序顺序（asc/desc/none）。

按左下角的「▼」可打开包含以下项目的菜单。

- **Copy Surface List**<br>
  将所有已识别表面中以编号表示的表面，以「`surface**`」的形式逐行复制到剪贴板。
- **ID Multi Select**<br>
  允许在 ID 列表中选择多个项目。此时会出现「GO」按钮，可以同时执行所选 ID 的动画。
- **Sort by Name**<br>
  将表面按名称排序。
- **Reverse Sort**<br>
  将表面倒序排列。

旁边显示已载入图片的总大小和文件数（`〇 KB/〇 Files.`）。

再旁边有3个复选框。

- **Sort**<br>
  开启时，Surface 列表按编号顺序（升序）排列。关闭时，按 `surfaces.txt` 中的记述顺序排列。默认开启。
- **Copy**<br>
  开启时，每次选择表面或动画，都会将切换到该项目的脚本复制到剪贴板（例如，将 `\0` 切换到 surface1 时为 `\0\s[1]`，同时选择 ID 时为 `\0\s[1]\i[0]`）。
- **Script**<br>
  开启时，将所选内容作为脚本（`\0\s[1]\i[0]\e` 的形式）执行。关闭时，不经过脚本，直接切换外壳显示。默认开启。

这些复选框和排序设置会在 SSP 全局保存。

### 显示错误日志

显示已通知的错误历史列表。<br>
详情请参阅「[脚本日志](scriptlog.md#エラーログ)」页面。

### 虚拟更改当前时间

设置时间后，SSP 识别的当前日期和时间会被虚拟替换为设定的日期和时间。<br>
这样，即使不实际修改操作系统的时间，也可以测试人格随日期和时间变化的行为。

![虚拟更改当前时间](../assets/screenshots/dev/palette/timemachine.svg){ width="340" }

- **目标时间**<br>
  输入要替换成的日期和时间。
- **当前时间**<br>
  SSP 内部的日期和时间，每秒更新一次。替换期间，如果时间被调至过去，末尾会显示 `<<`；如果被调至未来，则显示 `>>`。
- **系统时间**<br>
  操作系统的实际日期和时间。
- **应用**<br>
  将「目标时间」的日期和时间设为 SSP 的当前日期和时间。时钟不会停止，而是从该日期和时间继续运行。
- **重置**<br>
  停止替换，将 SSP 的日期和时间恢复为操作系统的时间。未替换时无法点击。

此设置不仅对打开面板的人格生效，还会对整个 SSP 生效。<br>
替换状态会被保存，因此退出 SSP 后再次启动时仍会保持替换。如果退出时此窗口仍处于打开状态，下次启动时也会重新打开。<br>
如果启动 SSP 时仍处于替换状态，会出现通知对话框，提示如需恢复正常时间，请在开发面板中解除替换。

也可以通过 SSP 的启动选项 `--time-shift` 指定启动时的时间差。请参阅「[启动选项](../functions/option.md)」。

### SERIKO Inspector

以树状视图显示外壳的定义。<br>
每个 surfaceID 下分为 element、collision、animation 节点（分支），各节点下又分为各自 ID 的节点，再往下是其组成部分……这样便于直观地理解外壳定义的结构。

通过右下角的 **Dump** 按钮，可以打开文件保存对话框，导出以制表符缩进表示结构的文本文件（默认文件名为 `SERIKO.txt`）。<br>
通过左下角的「[+]Expand」和「[-]Collapse」，可以展开或折叠整个树状视图。

### 重新载入

重新载入从菜单中选择的内容。<br>
开发过程中修改、添加或删除文件后，请使用此功能。

- **BALLOON**<br>
  重新载入对话框。
- **SHIORI**<br>
  重新载入 SHIORI。仅在 SHIORI 已载入时可选。
- **MAKOTO**<br>
  重新载入 MAKOTO。仅在人格或外壳中有 MAKOTO 时可选。
- **GHOST**<br>
  重新载入人格。
- **SHELL**<br>
  重新载入外壳。
- **ICON**<br>
  重新载入系统托盘图标。

### 打开/执行

打开或执行从菜单中选择的项目。

- **BALLOON**<br>
  **GHOST**<br>
  **SHELL**<br>
  分别打开当前使用的对话框、人格（`ghost\master` 文件夹）和外壳的文件夹。<br>
  开发过程中经常需要打开这些文件夹，此功能可用于此类情况。
- **SHIORI LOG**<br>
  打开 SHIORI 自行写入的日志文件。文件位置由 SHIORI 通过资源「[`log_path`](https://ukatech.shillest.net/ukadoc-spec/list_shiori_resource.html#log_path)」返回。如果没有返回值，则无法选择。<br>
  SSP 记录的 `ssp_shiori_log.txt` 由前述「[启用 SHIORI 调用日志](#shiori呼出ログ有効)」功能记录，不能从这里打开。
- **Git Update**<br>
  **Git Commit**<br>
  **Git Log**<br>
  **Git Revert**<br>
  **Git Export**<br>
  可以从这里操作在首选项的「[外部应用程序](../config/extprog.md)」中设置的版本管理工具。人格文件夹由 Git 管理时显示「Git」，由 Subversion 管理时显示「SVN」。对于未受管理的文件夹，会以灰色显示「(VCS Update)」等内容。未设置版本管理工具时，这些项目不会显示。
- **Test Update Event:Normal**<br>
  **Test Update Event:None**<br>
  **Test Update Event:Error**<br>
  **Test Update Event:Normal w/balloon**<br>
  即使没有实际更新，也可以使用虚构的更新内容测试更新事件的行为。选择后，系统会询问虚构的更新文件数量。<br>
  **Normal** 会模拟发现更新文件并正常完成更新时的行为。<br>
  **None** 会模拟未发现更新文件时的行为。<br>
  **Error** 会模拟更新因错误而中断（md5 不匹配）时的行为。<br>
  **Normal w/balloon** 会模拟人格和对话框同时正常完成更新时的行为。[根据首选项的设置](../config/ghost.md)，更新人格时也可能同时更新对话框。
- **delete.txt Check**<br>
  根据人格文件夹中的 `delete.txt` 检查哪些文件会被删除，不会实际删除任何内容。结果会显示在更新日志中。<br>
  `delete.txt` 的写法请参阅 UKADOC 的「[delete.txt](https://ukatech.shillest.net/ukadoc-spec/descript_install.html#delete.txt)」。
- **Update Full Check**<br>
  在不应用文件的情况下完整尝试在线更新。获取所有更新文件并检查 md5，然后将结果输出到更新日志。人格文件不会被更新。可用于在发布更新文件前确认其运行情况。
- **Dump Surface**<br>
  打开用于将 surface 图像导出为文件的对话框。

  - **目标角色 ID**<br>
    通过编号选择要导出的角色（`\0` = 0、`\1` = 1、`\p[2]` = 2、…）。
  - **导出 surface 列表**<br>
    指定要导出的 surface 编号，使用逗号和连字符分隔。「0-10,12,15」表示 0 到 10、12 和 15 号。点击「获取当前 surface」可填入目标角色当前显示的 surface。
  - **文件名前缀**<br>
    添加到输出图像文件名开头的字符串。省略时使用 `surface`，文件名如 `surface0.png`。
  - **输出文件夹**<br>
    通过「选择文件夹」选择。点击「在资源管理器中打开」可以打开该文件夹。
  - **丢弃左上角 0,0 的图像数据**<br>
    此设置与 Sakura Script `\![execute,dumpsurface]` 的「零位置裁切」相同。

  导出的内容及各项设置的含义与 `\![execute,dumpsurface]` 相同。请参阅 UKADOC 的「[`\![execute,dumpsurface,ディレクトリ,スコープID,サーフェスリスト]`](https://ukatech.shillest.net/ukadoc-spec/list_sakura_script.html#bang-execute-dumpsurface-ID-prefix-ID-ID)」。
- **Send Shiori Request**<br>
  打开可直接向 SHIORI 发送完整请求的窗口「Send SHIORI Request...」。

  - 在上方输入框中填写 `GET SHIORI/3.0` 等请求，包括请求头。
  - **选择字符编码（左下）**<br>
    指定向 SHIORI 发送输入框中的文字时使用的字符编码。所选编码会被保存。如果保持自动检测，则使用该 SHIORI 所用的字符编码发送。
  - **Parse Response**<br>
    开启时，会解析 SHIORI 的响应，并将响应中的 `Value` 作为脚本执行。关闭时，仅发送请求，不使用响应。
  - **Send**<br>
    发送请求。
  - **Close**<br>
    关闭窗口。

  可用于不受 SSP 状态影响，以任意内容调用和测试 SHIORI 事件。如果退出 SSP 时窗口仍处于打开状态，下次启动该人格时也会打开。
