# 启动选项一览

启动 ssp.exe 时可以附加以下选项（开关）。

## 什么是启动选项？

启动 Windows 软件时，可以通过启动选项切换设置后运行。<br>
如需了解详情，请搜索“运行时选项”“命令行选项”“启动选项”等关键词。

## 使用方法

使用方法有很多。<br>
例如，也可以通过“命令提示符”或“运行”使用。<br>
这里介绍如何创建一个专用于启动选项的快捷方式。

1. 创建 ssp.exe 的快捷方式。<br>
   例：右键单击 ssp.exe→创建快捷方式
2. 打开所创建快捷方式的属性。<br>
   例：右键单击快捷方式→属性
3. 确认属性的“目标”栏中有 ssp.exe 的路径后，用“""”将整个路径括起来。
4. 在括起来的路径后输入一个半角空格，再在后面填写下列启动选项。<br>
   例："C:/User/Document/略/SSP/ssp.exe" --random
5. 按下确定按钮关闭属性，再给快捷方式起一个容易识别的名称。<br>
   例：SSP-随机启动
6. 运行该快捷方式，即可以应用选项设置的状态启动，与普通启动 ssp.exe 不同。

## 选项一览

建议各选项使用 `--オプション名` 格式。为保持向后兼容，仍可使用 `/x` / `-x` 格式的短选项。

需要值的选项应像 `--オプション名 値` 一样，用半角空格分隔选项名和值。如果值中包含空格，请用“""”括起来。

从 2.8.97 起，也支持 `--オプション名=値` 格式（例：`--sstp-listen=9900`）。本页面以空格分隔的格式为主。请注意，`/x` 格式的短选项不能使用 `=` 格式。

- [--option 选项](#--option-オプション)
- [常规选项](#一般オプション)
- [离线 Surface 转储](#オフラインサーフェスダンプ)
- [离线工具](#オフラインツール)
- [其他](#その他)

### --option 选项

--option 选项可用逗号分隔，指定多个选项（例：`--option bootunlock,standalone`）。

| 开关 | 功能 |
|---|---|
| --option nobootcheck<br>（旧: /o nobootcheck） | 禁用异常退出检查 |
| --option layered<br>（旧: /o layered） | 启用半透明窗口 |
| --option region<br>（旧: /o region） | 禁用半透明窗口（区域模式） |
| --option bootunlock<br>（旧: /o bootunlock） | 跳过重复启动检查 |
| --option standalone<br>（旧: /o standalone） | 当 SSP.exe 已经运行时，禁用将安装、启动人格等操作交给运行中的 SSP.exe 处理的机制，始终由自身启动人格或执行安装。<br>与跳过重复启动检查的选项一起指定，如 --option bootunlock,standalone，即可在完全不显示警告的情况下启动多个 SSP.exe。 |
| --option kiosk<br>（旧: /o kiosk） | 启用 KIOSK 模式。行为如下。 \[2.6.54～\]<br>启用 --option bootunlock,standalone<br>alignmenttodesktop 始终为 free<br>不接受鼠标和键盘输入<br>完全不干预重复启动检查<br>不显示通知区域图标和任务栏图标<br>不保存由 SSP 管理的人格和外壳设置<br>不显示启动中的窗口<br>不通知错误 |
| --option readonly<br>（旧: /o readonly） | 启用只读模式。 \[2.8.96以后\]<br>启动时不对用户环境进行任何持久更改。适用于想在不影响设置的情况下测试运行，或在他人的电脑上临时运行 SSP 等情况。<br>屏幕上的行为和与人格的交互均与平时相同，不会像 KIOSK 模式那样屏蔽输入或限制显示。此模式与 KIOSK 模式相互独立，也可以像 --option kiosk,readonly 一样同时使用。<br><br>行为如下。<br>启用 --option bootunlock,standalone（因为如果将处理交给运行中的 SSP，后者会写入设置）<br>完全不干预重复启动检查<br>不保存首选项、人格、外壳、对话框和插件的任何设置<br>不保存启动历史、使用统计、缓存、Cookie、vanish 记录、SSTP 设置、POP 设置以及伺か (Ukagaka) 即时通讯的信息和日志<br>不保存日历中的日程（schedule.ics）<br>不共享存档数据（既不导出到云端，也不从云端恢复到本地）<br>不写入注册表。不执行文件关联、创建快捷方式、注册跳转列表或添加到“最近使用的项目”<br>不更改桌面壁纸和背景色<br>不清空回收站<br>即使发生 vanish，也不删除人格文件夹<br>不自动更新本体、人格、对话框、插件和语言资源。也不执行手动在线更新或安装 NAR<br>不安装 `initial_install.nar`<br>不通过 SNTP 执行 NTP 时间同步<br><br>设置值本身仍可正常更改，但由于退出时不会写回文件，下次启动时不会保留。<br>运行所需的临时文件（临时文件夹）仍会照常创建，并在退出时销毁。 |
| --option dontloadmodule<br>（旧: /o dontloadmodule） | 不加载 SHIORI/MAKOTO/PLUGIN/HEADLINE/CALENDAR 相关模块 |
| --option dpiaware<br>（旧: /o dpiaware） | 将 DPI 感知模式设为 Per-Monitor V2 后启动 |
| --option callghost<br>（旧: /o callghost） | 与 --install 同时使用时，安装完成后自动调用人格。 |
| --option deletesource<br>（旧: /o deletesource） | 与 --install 同时使用时，NAR 安装成功后删除 NAR。 |

### 一般选项

| 开关 | 功能 |
|---|---|
| --fmo-name FMO名<br>（旧版: /f FMO名） | 强制将写入的 FMO 名称改为指定名称。 |
| --random<br>（旧版: /r） | 无论设置如何，都随机启动人格。 |
| --boot-background \[2.9.41及以后\] | SSP 启动时，将启动的人格显示在其他应用程序的窗口后方。此选项用于避免 Windows 刚启动时，通过开机启动项运行 SSP 导致人格出现在其他工作窗口前方。<br>启动多个人格时（例如通过 `--ghost` 指定多个，或上次退出时启动了多个），所有人格都会显示在后方。<br>即使启用了“说话时显示在前方”设置，启动后的第一次说话也不会显示在前方。第二次及以后的说话则会按设置显示在前方。<br>仅在本次启动时覆盖首选项中“人格(1)”的“[启动时将人格显示在其他窗口后方](../config/ghost.md)”设置。此选项优先于设置，且不会保存到设置中。<br>`--boot-background` 和 `--boot-background=on` 为启用，`--boot-background=off` 为禁用（即使设置为 ON 也会显示在前方）。如果在 `--boot-background` 后用空格分隔放置一个并非其他选项的词，该词会被读取为值，因此建议使用 `=` 连接。<br>始终显示在最前方的人格不受影响。重新载入人格、切换人格或呼出人格时，此选项不生效。<br>在窗口模式下，承载人格的窗口（单独窗口模式下为该人格的窗口，共享模式下为所有人格共用的窗口）会显示在后方。<br><br>例：`ssp.exe --boot-background --ghost "ゴースト名"` |
| --ghost 文件夹名/人格名<br>（旧版: /g 文件夹名/人格名） | 启动指定的人格。用空格分隔可启动多个。2.9.35及以后，也可以指定人格的 UUID（属性系统中的 `uuid`，格式如 `R5dVNluBvKjtQqjP0dAuoA==`），代替文件夹名/人格名。如果在 SSP 启动时指定，会将指定人格中的第一个作为第一组人格启动。<br>2.8.99及以后，如果在 SSP 启动时指定人格文件夹的绝对路径（例：`ssp.exe --ghost "C:\Users\user\Desktop\myGhost"`），而该人格不在人格加载文件夹中，则会仅在本次运行期间将其父文件夹（此例中为 `C:\Users\user\Desktop\`）临时添加到人格加载文件夹后启动。仅适用于存在 `ghost\master\descript.txt` 的文件夹。<br>临时添加的文件夹不会保存到设置中，在文件夹设置界面中显示为“(temporary)”，无法编辑或删除等，也不会成为人格安装位置的候选文件夹。如果通过文件夹设置界面明确添加同一文件夹，则会将其保存为普通加载文件夹。<br>如果 SSP 已经启动（即指定内容被传递给运行中的 SSP），则不会执行此处理。 |
| --help<br>（旧版: /?） | 在浏览器中打开启动选项的帮助页面。 |
| --help 文件名<br>（旧版: /? 文件名） | 在浏览器中打开指定文件名的帮助页面。 |
| --ukagaka-link x-ukagaka-link:URL<br>（旧版: /m x-ukagaka-link:URL） | 执行与打开 x-ukagaka-link:URL 时相同的操作。如果在 SSP 启动时指定，会等待第一组人格启动后再执行。<br>2.9.41及以后，如果在 SSP 启动时指定了 `type=event&ghost=ゴースト名` 格式的 URL，则会启动该人格（如果指定了 `--ghost`，则优先使用后者）。如果没有匹配的人格，则启动通常使用的启动人格。如果 SSP 已经启动，则不会额外启动人格。 |
| --install NAR文件名<br>（旧版: /i NAR文件名） | 安装 NAR。如果已有运行中的 SSP，则将安装处理交给它；否则自行完成安装处理后继续启动。<br>用空格分隔指定多个时，会按顺序安装多个 NAR。<br>即使接收安装任务的 SSP 正显示未安装人格的警告对话框（“请想想办法”对话框），也可以处理。<br>此外，在这种情况下如果还指定了 --option callghost，则会自动按下警告对话框中的继续启动按钮，继续启动。 |
| --ssf SSF文件名<br>（旧版: /s SSF文件名） | 执行 [SSF 文件](https://emily.shillest.net/specwiki/?SSP/%E4%BB%95%E6%A7%98%E6%9B%B8/SSF%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)。如果在 SSP 启动时指定，会等待第一组人格启动后再执行。 |
| --windowmode 模式 \[可省略\] | 2.8.78起，以实验性功能“[窗口模式](windowmode.md)”启动。将窗口内部视为一个虚拟屏幕来启动人格，便于进行截图等操作，也可避免影响整个桌面。<br>2.8.86起，可以指定模式。可指定的模式如下。省略时遵循上次的设置（初始值为 shared）。<br>shared：将所有运行中的人格集中到一个窗口中。<br>perghost：为每个人格各设置一个窗口。<br>2.8.86及以后，窗口模式的状态会作为设置保存，因此即使不添加此选项，也会以上次的状态启动。如需关闭，可通过右键菜单中的“设置”或首选项中的“直播”进行切换。 |
| --sstp-listen 监听地址 | 临时指定 SSTP 服务器的监听地址并启动。 \[2.8.97及以后\]<br>不会读取已保存的 SSTP 服务器监听设置，仅在指定地址上监听。<br>本次运行期间的监听设置不会保存。首选项中的 SSTP 服务器列表仅供查看，无法添加、删除或编辑（只能使用重新监听的“Retry Listen”）。<br>此选项旨在与 --option readonly 组合使用，启动不会干扰其他运行中 SSP 的测试用 SSP。<br><br>可以用逗号分隔指定多个监听地址。格式如下。<br>端口号：在 IPv4 和 IPv6 的回环地址（127.0.0.1 和 ::1）上监听。例：9801<br>localhost:端口号：与仅指定端口号时相同。<br>IPv4地址:端口号：仅在指定地址上监听。指定 0.0.0.0 时，在所有 IPv4 接口上监听。例：192.168.0.5:9801<br>\[IPv6地址\]:端口号：IPv6 地址用 \[\] 括起来。指定 \[::\] 时，在所有 IPv6 接口上监听。例：\[::1\]:9801<br>none：不进行任何监听。省略监听地址时也相同。<br><br>地址须以数字形式指定（除 localhost 外，不能使用主机名）。<br>格式不正确或监听失败的地址会被忽略，并记录到错误日志中。即使如此，也不会恢复使用已保存的设置。<br>请注意，指定回环地址以外的地址后，将会接受来自其他电脑的 SSTP。<br><br>例：`ssp.exe --option readonly --sstp-listen 9900,[::1]:9901` |
| --guifont 字体名 \[2.8.75及以后\] | 指定 GUI 使用的字体。并非所有字体都会被替换，菜单的部分内容和标题栏等目前不会改变。 |
| --time-shift 值 \[2.9.39及以后\] | 在启动时指定“虚拟更改当前时间”（时间机器）的偏移量。用于测试依赖日期或时间的人格。<br>请使用 `--time-shift=+3600` 这样以 `=` 连接的格式指定（因为以 `-` 开头的值用空格分隔时无法与选项名区分）。<br>此指定仅在本次运行期间有效，不会保存到设置中。即使设置中保存了偏移量，也会优先使用此指定值。<br><br>值可以是以下任一种。<br>+秒 或 -秒：偏移量本身（秒数）。必须带符号。例：+86400（1天后）、-3600（1小时前）<br>0：将偏移量设为0（保持实际时间）。<br>ISO8601格式的日期和时间：计算该日期时间与实际时间的差值作为偏移量。如果未指定时区，则视为本地时间。时钟不会停止，而是从该日期时间继续向前运行。例：2026-12-31T23:59:50<br><br>偏移量的范围最大约为200年，不足一秒的部分会被舍去。无法解析的值会被忽略（偏移量保持为0），并记录到错误日志中。<br>使用此指定启动时，不会显示针对设置中残留偏移量的提醒（面向开发者的对话框）。<br><br>例：`ssp.exe --option readonly --time-shift=2026-12-31T23:59:50` |
| --allow-timemachine-control \[2.9.39及以后\] | 允许运行期间通过 Sakura Script `\![timemachine,set,値]` / `\![timemachine,reset]` 以及 SSTP 的 EXECUTE `SetTimeShift` 执行“虚拟更改当前时间”。用于测试。<br>启动时未指定此选项，则这些操作不会产生任何效果，并会在错误日志中记录警告（以防人格脚本或外部程序改动全局时钟）。<br>偏移量的值的格式与 --time-shift 相同。 |

### 离线表面转储

| 开关 | 功能 |
|---|---|
| --offline-dump 文件夹路径 | 以离线转储模式启动。无需实际启动人格，即可读取指定人格文件夹中的surfaces.txt，转储表面图像并立即退出。不会加载SHIORI/MAKOTO/PIRO，也不会创建窗口或消息循环。<br>参数指定人格的文件夹路径（末尾的\\可省略）。<br>2.8.98起，如果离线转储相关选项（此选项、--dump-output-dir、--dump-error-log）指定了相对路径，则以启动SSP时的当前目录为基准解析。<br><br>示例：`ssp.exe --offline-dump "C:\SSP\ghost\myGhost" --dump-surface-list "0,1" --dump-output-dir "C:\dump"` |
| --dump-shell 文件夹名或名称 \[可省略\] | 与 --offline-dump 组合使用。通过文件夹名（即shell下的相对路径）或名称指定要转储的外壳。省略时使用descript.txt中指定的默认外壳（通常为master）。<br>2.8.98起，如果找不到指定的外壳，不会使用默认外壳进行转储，而是在错误日志中记录Error，不输出任何内容。 |
| --dump-scope (作用域ID) \[可省略\] | 与 --offline-dump 组合使用。指定转储图像的作用域ID。省略时为0。 |
| --dump-surface-list 列表 \[可省略\] | 与 --offline-dump 组合使用。以逗号分隔指定要转储的表面。surface编号的前缀（surface）可以省略。也可以使用[surfaces.txt中表面ID指定的扩展格式](https://ssp.shillest.net/ukadoc/manual/descript_shell_surfaces.html#caption_surfacebraceID)。<br>示例：`--dump-surface-list "0,1,10"`<br>省略此选项时不会转储表面（可以与 --dump-error-log 组合，仅输出解析错误）。<br>2.8.98起，不仅首个元素，每个元素都可以省略前缀（如 `"0,surface1"`）。此外，如果以单个编号而非范围指定的表面不存在，会在错误日志中记录Warning（范围指定中缺失的编号不会记录）。 |
| --dump-output-dir 目录 \[可省略\] | 与 --offline-dump 组合使用。指定转储图像的输出目录。省略时使用当前目录（2.8.97及以前的版本中，省略时不会进行转储）。 |
| --dump-output-prefix 前缀 \[可省略\] | 与 --offline-dump 组合使用。指定输出文件名中表面编号前面的部分。默认的「surface」会被替换为此字符串（不是在其前面添加）。省略时为「surface」。<br>示例：使用 `--dump-output-prefix "x_"` 时，表面0的文件名为 `x_0.png`（不是 `x_surface0.png`）。 |
| --dump-error-log 文件路径 \[可省略\] | 与 --offline-dump 组合使用。将加载外壳时的错误日志（如surfaces.txt的解析错误）写入指定路径。<br>省略 --dump-surface-list 并仅指定此选项，即可不进行转储，只执行错误检查。<br>示例：`ssp.exe --offline-dump "C:\SSP\ghost\myGhost" --dump-error-log "C:\dump\error.csv"`<br><br>输出格式：带BOM的UTF-8 CSV（换行符为CRLF）。每行一条记录，各列以"包围，列中的"转义为""。<br>`"時刻","ゴースト名","レベル","内容"`<br>时间：HH:MM:SS格式。<br>级别：Info / Notice / Warning / Error / Critical / System 中的一种。<br>内容：日志正文。2.8.94起，SERIKO相关日志会附带定义来源的文件（相对于人格文件夹的路径）和行号，如 `[SERIKO] shell\master\surfaces.txt:Line=12:Surface=10 ...`。重复定义的日志还会同时列出先前定义的位置，格式为 `(ファイル名:Line=n)`。<br>2.8.94起，指定此选项时最多保留10000条日志，且不会将内容相似的日志合并为摘要行（级别为System），因此不会遗漏日志。<br>如果没有任何日志，则不会创建文件（即使相同路径下已有文件，也不会覆盖或删除）。<br><br>退出代码：2.8.94起，进程根据已记录日志中的最高严重级别返回退出代码。<br>0：没有日志，或只有Info/Notice<br>1：存在Warning（没有Error/Critical）<br>2：存在Error（没有Critical）<br>3：存在Critical<br>如果人格本身加载失败（如无法读取指定文件夹中的descript.txt），则不会输出日志，退出代码也为0。 |
| --dump-surface-option 选项 \[可省略\] \[2.8.57起\] | 指定离线转储功能的选项。可指定的选项如下。<br>backlog：裁剪与历史记录功能相同的区域（面部周围）。但不会缩放，而是直接输出合成后的图像。<br>collision：在输出图像上绘制碰撞判定（collision）的形状和名称。与开发用面板中的碰撞判定显示相同，但始终显示名称，且不绘制表面外框、有效范围、重叠判定范围等外接矩形。\[2.8.98起\]<br>2.8.98起，可以用逗号分隔指定多个选项（例：`--dump-surface-option backlog,collision`）。<br>如果此选项未指定collision，则无论用户设置（开发用面板中的碰撞判定显示）如何，都不会绘制碰撞判定。 |
| --dump-bind 换装指定 \[可省略\] \[2.9.05起\] | 与 --offline-dump 组合使用。指定转储时的换装状态。<br>可以用分号分隔指定多个「类别名,部件名,ON/OFF」。含义与[`\![bind]`](https://ssp.shillest.net/ukadoc/manual/list_sakura_script.html#_!_bind,カテゴリ名,パーツ名,数値_)相同，在互斥指定的类别中将某个部件设为ON时，同一类别中的其他部件会变为OFF。<br>部件名留空或设为 `__ALL__` 时，以该类别中的所有部件为对象。<br>ON/OFF使用 1 或 true 表示ON，0 或 false 表示OFF。省略时视为ON（`\![bind]` 省略时会反转，此处则不会反转）。<br>示例：`--dump-bind "頭,帽子;服,制服;アクセサリ,__ALL__,0"`<br><br>基准状态是外壳的descript.txt中指定的各部件默认值（`sakura.bindgroup*.default`），不会使用用户最后一次换装的状态（`shell\profile`中的保存值）。只有指定的部件会在基准状态上发生变化。<br>换装应用于 --dump-scope 指定的作用域。<br>如果指定了不存在的类别或部件，会记录Warning日志（--dump-error-log 的退出代码为1），仅忽略该项指定并继续转储。<br>类别名和部件名前后的空格不会被移除，因此请勿在逗号后面输入空格。 |
| --dump-animation 动画ID \[可省略\] \[2.9.05起\] | 与 --offline-dump 组合使用。以与 `\i[ID]` 相同的方式播放指定动画，并按顺序编号输出每一帧的图像。只能指定一个ID（除了数字，也可以像 `\i[ID]` 一样使用surfaces.txt中赋予动画的名称）。<br>对于每个表面，首先将与普通转储相同的图像（runonce动画播放一轮后的状态）输出为 `surface0.png`，然后每当指定动画的模式向前推进时，依次输出为 `surface0_0000.png`、`surface0_0001.png`……编号从0开始，共4位。--dump-output-prefix 和 --dump-surface-option 的设置也适用于顺序编号的图像。<br>示例：`ssp.exe --offline-dump "C:\SSP\ghost\myGhost" --dump-surface-list "0" --dump-animation 10 --dump-output-dir "C:\dump"`<br><br>runonce、always 等动画与普通转储时一样运行，指定动画叠加在其上。只有指定动画自身的模式会生成顺序编号图像，always 动画推进时不会增加图像数量。<br>指定动画推进到最后一个模式时结束（always动画则在播放一轮后结束）。如果因其他动画的stop或互斥而停止，也会在该处结束。<br>由 start、alternativestart、parallelstart 启动的其他动画不会生成顺序编号图像。如果指定动画包含这些模式，会记录Warning日志（输出会继续）。<br>由于 start、stop 类模式不会改变图像，因此不计为顺序编号中的一帧。<br>如果指定的ID在该表面中不存在，或因换装使其无效、处于互斥状态等原因无法播放，则会记录Warning日志，该表面仅输出普通的一张图像。<br>顺序编号图像最多输出10000张（到 `_9999` 为止），达到上限时会记录Warning日志并停止。 |

### 离线工具

| 开关 | 功能 |
|---|---|
| --offline-tool 类型 \[2.9.01及以后版本\] | 以离线工具模式启动。无需启动人格，从 --target-dir 指定的文件夹创建 NAR、更新定义文件或压缩包，然后立即退出。不会触发任何人格事件，也不会创建窗口或消息循环。<br>处理方式与 Sakura Script 的 `\![execute,createnar]` / `\![execute,createupdatedata]` / `\![execute,compressarchive]` 相同，但没有输出位置限制（例如仅限 SSP 管理的文件夹），可以自由指定。<br>类型须指定为以下之一（不区分大小写）。<br><br>nar：创建 NAR 文件。与通常创建 NAR 时一样，`developer_options.txt` 中的 nonar 指定及 .narignore 等排除规则仍然生效。如果文件夹根目录下没有 install.txt，则根据 descript.txt（或 `ghost\master\descript.txt`）判断类型和名称，在目标文件夹中创建 install.txt 后将其打包。如果无法判断类型和名称，则创建失败。<br>updatedata：创建更新定义文件。如果 --output 的文件名以 .dau 结尾，则使用与 updates2.dau 相同的格式；否则使用 updates.txt 格式，且只创建指定的一个文件。不会在目标文件夹根目录或 `ghost\master` 中创建或删除 updates2.dau / updates.txt。与通常情况一样，`developer_options.txt` 中的 noupdate 指定及 .updateignore 等排除规则仍然生效。<br>archive：直接压缩目标文件夹。不读取 .narignore 等排除规则（不收录隐藏文件和隐藏文件夹）。格式由 --output 的扩展名决定：.7z 为 7z 格式，其他扩展名为 zip 格式。<br><br>无论选择哪种类型，如果输出文件已存在，都会将其覆盖。如果输出位置位于目标文件夹内，则不会将该输出文件本身打包。输出文件夹必须事先存在。<br>如果为 --target-dir 或 --output 指定相对路径，则以启动 SSP 时的当前目录为基准解析。<br><br>退出代码：<br>0：成功<br>1：参数无效（类型未知、省略了 --target-dir 或 --output、--target-dir 不存在或不是文件夹）<br>2：创建失败（无法写入输出位置、无法判断 NAR 的类型和名称、updatedata 遇到无法读取的文件或层级过深（超过32层）等）。失败时也可能留下创建了一部分的文件<br><br>示例：`ssp.exe --offline-tool nar --target-dir "C:\src\myGhost" --output "C:\out\myGhost.nar"`<br>示例：`ssp.exe --offline-tool updatedata --target-dir "C:\src\myGhost" --output "C:\out\updates2.dau"`<br>示例：`ssp.exe --offline-tool archive --target-dir "C:\src\data" --output "C:\out\data.7z" --password "pass"` |
| --target-dir 文件夹路径 \[2.9.01及以后版本\] | 与 --offline-tool 配合使用（必需）。指定要处理的文件夹（末尾的\\可省略）。创建 NAR 或更新定义文件时，请指定人格等的根文件夹（包含 descript.txt、install.txt 或 ghost 文件夹的文件夹）。 |
| --output 文件路径 \[2.9.01及以后版本\] | 与 --offline-tool 配合使用（必需）。指定要创建的文件的路径。 |
| --password 密码 \[可省略\] \[2.9.01及以后版本\] | 与 --offline-tool 的 nar 或 archive 配合使用。使用指定密码创建 AES 加密的 ZIP 文件（7z 格式则使用 7z 加密）。用于 updatedata 时会被忽略。<br>密码会原样保留在命令行中，请注意妥善处理。 |

### 其他

| 开关 | 功能 |
|---|---|
| `initial_install.nar` | 虽然这不是启动选项，但如果在与 ssp.exe 相同的文件夹中放置名为<strong>`initial_install.nar`</strong>的 NAR 文件，SSP 启动时就会静默覆盖安装（不显示确认对话框）。安装完成后，`initial_install.nar` 会自动删除。可用于将人格等与 SSP 打包发布的场景。 \[2.7.52～\] |
