# 启动选项列表

启动 ssp.exe 时可以附加以下选项（开关）。

## 什么是启动选项？

启动 Windows 软件时，可以通过启动选项切换设置。<br>
有关详情，请搜索运行时选项、命令行选项、启动选项等词语。

## 使用方法

有多种使用方法。<br>
例如，也可以通过“命令提示符”或“运行”使用。<br>
这里介绍如何创建专用于启动选项的快捷方式。

1. 创建 ssp.exe 的快捷方式。<br>
   例：右键单击 ssp.exe→创建快捷方式
2. 打开创建的快捷方式的属性。<br>
   例：右键单击快捷方式→属性
3. 确认属性的“目标”栏中有 ssp.exe 的路径，然后用“""”将整个路径括起来。
4. 在括起来的路径后输入一个半角空格，然后输入下列启动选项。<br>
   例："C:/User/Document/略/SSP/ssp.exe" --random
5. 点击“确定”按钮关闭属性，然后给快捷方式起一个易于识别的名称。<br>
   例：SSP-随机启动
6. 运行该快捷方式，即可以不同于普通启动 ssp.exe 的方式，应用选项设置后启动。

## 选项列表

建议各选项使用 `--オプション名` 格式。为保持向后兼容，仍可使用 `/x` / `-x` 格式的短选项。

需要指定值的选项应如 `--オプション名 値` 所示，用半角空格分隔选项名和值。如果值中包含空格，请用“""”将其括起来。

2.8.97 及以后的版本也支持 `--オプション名=値` 格式（例：`--sstp-listen=9900`）。本页以空格分隔的写法为主。请注意，`/x` 格式的短选项不能使用 `=` 格式。

- [--option 选项](#--option-オプション)
- [常规选项](#一般オプション)
- [离线表面转储](#オフラインサーフェスダンプ)
- [离线工具](#オフラインツール)
- [SSP 更新](#本体更新)
- [其他](#その他)

### --option 选项

--option 选项可以用逗号分隔，指定多个值（例：`--option bootunlock,standalone`）。

| 开关 | 功能 |
|---|---|
| --option nobootcheck<br>（旧：/o nobootcheck） | 禁用异常退出检查 |
| --option layered<br>（旧：/o layered） | 启用半透明窗口 |
| --option region<br>（旧：/o region） | 禁用半透明窗口（区域模式） |
| --option bootunlock<br>（旧：/o bootunlock） | 跳过重复启动检查 |
| --option standalone<br>（旧：/o standalone） | 当 SSP.exe 已经运行时，禁用向运行中的 SSP.exe 委托安装或启动人格等操作的机制，始终由当前实例自行启动人格或执行安装。<br>如 --option bootunlock,standalone 一样与跳过重复启动检查的选项同时指定，即可完全不显示警告地启动多个 SSP.exe。 |
| --option kiosk<br>（旧：/o kiosk） | 启用 KIOSK 模式。其行为如下。 \[2.6.54～\]<br>启用 --option bootunlock,standalone<br>alignmenttodesktop 始终设为 free<br>不接受鼠标和键盘输入<br>完全不干预重复启动检查<br>不显示通知区域图标和任务栏图标<br>不保存由 SSP 管理的人格和外壳设置<br>不显示表示正在启动的窗口<br>不通知错误 |
| --option readonly<br>（旧：/o readonly） | 启用只读模式。 \[2.8.96 及以后\]<br>启动时不对用户环境进行任何持久更改。可用于不影响设置地试用，或在他人的电脑上临时运行 SSP 等情况。<br>屏幕上的行为和与人格的交互均与平常相同，不会像 KIOSK 模式那样阻止输入或限制显示。此模式独立于 KIOSK 模式，也可以像 --option kiosk,readonly 一样同时使用。<br><br>其行为如下。<br>启用 --option bootunlock,standalone（因为如果将操作委托给运行中的 SSP，后者可能会写入设置）<br>完全不干预重复启动检查<br>不保存首选项、人格、外壳、对话框和插件的任何设置<br>不保存启动历史、使用统计、缓存、Cookie、vanish 记录、SSTP 设置、POP 设置、伺か (Ukagaka) 即时通讯的信息和日志<br>不保存日历中的日程（schedule.ics）<br>不共享存档（既不导出到云端，也不从云端恢复到本地）<br>不写入注册表。不关联文件、创建快捷方式、注册跳转列表或添加到“最近使用的项目”<br>不更改桌面壁纸和背景色<br>不清空回收站<br>即使发生 vanish 也不删除人格文件夹<br>不自动更新 SSP、人格、对话框、插件和语言资源。也不手动执行在线更新或安装 NAR<br>不安装 `initial_install.nar`<br>不通过 SNTP 执行 NTP 时间同步<br><br>仍可正常更改设置值，但退出时不会写回文件，因此下次启动时不会保留。<br>运行所需的临时文件（临时文件夹）仍会照常创建，并在退出时删除。2.9.50 及以后的版本会使用此 SSP 实例专用的文件夹（`temp\ssptmp_プロセスID`），以避免触碰其他运行中的 SSP 的临时文件。<br>2.9.50 及以后的版本在异常退出时，会输出 `STACKTRC.TXT`，然后直接退出，不显示提示报告的对话框（以免在故意触发崩溃的测试或自动化运行中停住）。 |
| --option dontloadmodule<br>（旧：/o dontloadmodule） | 不加载 SHIORI/MAKOTO/PLUGIN/HEADLINE/CALENDAR 类模块 |
| --option dpiaware<br>（旧：/o dpiaware） | 将 DPI 感知模式设为 Per-Monitor V2 后启动 |
| --option callghost<br>（旧：/o callghost） | 与 --install 同时使用时，安装完成后会自动调用人格。 |
| --option deletesource<br>（旧：/o deletesource） | 与 --install 同时使用时，成功安装 NAR 后会删除该 NAR。 |

### 常规选项

| 开关 | 功能 |
|---|---|
| --fmo-name FMO名称<br>（旧: /f FMO名称） | 强制将写入的 FMO 名称改为指定名称。 |
| --random<br>（旧: /r） | 无论设置如何，随机启动人格。 |
| --boot-background \[2.9.41及以后\] | 将 SSP 启动时启动的人格显示在其他应用程序窗口的后面。此选项用于避免 Windows 启动后立即通过开机启动项启动 SSP 时，人格出现在其他正在使用的窗口前面。<br>启动多个人格时（例如通过 `--ghost` 指定多个，或上次退出时启动了多个），所有人格都会显示在后面。<br>即使启用了“说话时显示在前面”设置，启动后的第一次说话也不会显示在前面。从第二次说话起，会按照设置显示在前面。<br>仅在本次启动时覆盖首选项“人格(1)”中的“[启动时将人格显示在其他窗口后面](../config/ghost.md)”设置。此选项优先于设置，且不会保存到设置中。<br>`--boot-background` 和 `--boot-background=on` 表示启用，`--boot-background=off` 表示禁用（即使设置为 ON 也会显示在前面）。如果在 `--boot-background` 后以空格分隔一个不是其他选项的词，该词会被读取为值，因此建议使用 `=` 连接。<br>始终显示在最前面的人格不受影响。重新载入、切换或呼叫人格时不会生效。<br>在窗口模式下，承载人格的窗口（人格独立窗口或所有人格共用的窗口）会显示在后面。<br><br>示例：`ssp.exe --boot-background --ghost "ゴースト名"` |
| --ghost 文件夹名称/人格名称<br>（旧: /g 文件夹名称/人格名称） | 启动指定的人格。以空格分隔可启动多个。2.9.35及以后，也可以指定人格的 UUID（属性系统中的 `uuid`，格式如 `R5dVNluBvKjtQqjP0dAuoA==`），代替文件夹名称/人格名称。SSP 启动时指定的情况下，指定人格中的第一个会作为第1组人格启动。<br>2.8.99及以后，如果 SSP 启动时指定了人格文件夹的绝对路径（例如：`ssp.exe --ghost "C:\Users\user\Desktop\myGhost"`），而该人格不在读取文件夹中，则会仅在本次运行期间将其父文件夹（此例中为 `C:\Users\user\Desktop\`）临时添加到人格读取文件夹后启动。仅适用于存在 `ghost\master\descript.txt` 的文件夹。<br>临时添加的文件夹不会保存到设置中，在文件夹设置画面中显示为“(temporary)”，无法编辑或删除等，也不会作为人格安装位置的候选项。如果通过文件夹设置画面明确添加同一文件夹，则会作为普通读取文件夹保存。<br>如果 SSP 已经启动（即指定内容被传递给运行中的 SSP），则不会执行此处理。 |
| --help<br>（旧: /?） | 在浏览器中打开启动选项的帮助页面。 |
| --help 文件名<br>（旧: /? 文件名） | 在浏览器中打开指定文件名的帮助页面。 |
| --ukagaka-link x-ukagaka-link:URL<br>（旧: /m x-ukagaka-link:URL） | 执行与打开 x-ukagaka-link:URL 时相同的操作。SSP 启动时指定的情况下，会等待第1组人格启动后再执行。<br>2.9.41及以后，如果 SSP 启动时指定了包含 `type=event&ghost=ゴースト名` 的 URL，则会启动该人格（如果指定了 `--ghost`，则优先使用后者）。如果没有对应的人格，则启动通常的启动人格。如果 SSP 已经启动，则不会额外启动人格。 |
| --install NAR文件名<br>（旧: /i NAR文件名） | 安装 NAR。如果已有运行中的 SSP，则将安装处理交给它；否则自行完成安装后继续启动。<br>以空格分隔指定多个时，会依次安装多个 NAR。<br>即使接收处理的 SSP 正在显示未安装人格的警告对话框（“请想想办法”对话框），也可以处理。<br>此外，在这种情况下如果还指定了 --option callghost，则会自动按下警告对话框中的继续启动按钮，继续启动。 |
| --ssf SSF文件名<br>（旧: /s SSF文件名） | 执行 [SSF 文件](https://emily.shillest.net/specwiki/?SSP/%E4%BB%95%E6%A7%98%E6%9B%B8/SSF%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)。SSP 启动时指定的情况下，会等待第1组人格启动后再执行。 |
| --windowmode 模式 \[可省略\] | 2.8.78～ 以实验性功能“[窗口模式](windowmode.md)”启动。将窗口内部视为一个虚拟屏幕来启动人格，以便于进行捕获等操作，或避免影响整个桌面。<br>2.8.86～ 可以指定模式。可指定的值如下。省略时遵循上次的设置（初始值为 shared）。<br>shared：将所有运行中的人格集中在一个窗口中。<br>perghost：为每个人格分别准备一个窗口。<br>2.8.86及以后，窗口模式的状态会保存为设置，因此即使不使用此选项，也会以上次的状态启动。要关闭时，可从右键菜单的“选项”或首选项的“直播”中切换。 |
| --sstp-listen 监听地址 | 临时指定 SSTP 服务器的监听地址并启动。 \[2.8.97及以后\]<br>不会读取已保存的 SSTP 服务器监听设置，仅监听指定的地址。<br>本次运行期间的监听设置不会保存。首选项中的 SSTP 服务器列表仅供查看，无法添加、删除或编辑（只能使用重新监听的“Retry Listen”）。<br>此选项旨在与 --option readonly 结合使用，启动不干扰其他运行中 SSP 的测试用 SSP。<br><br>可以用逗号分隔指定多个监听地址。格式如下。<br>端口号：在 IPv4 和 IPv6 的环回地址（127.0.0.1 和 ::1）上监听。例如：9801<br>localhost:端口号：与仅指定端口号相同。<br>IPv4地址:端口号：仅在指定地址上监听。指定 0.0.0.0 时，在所有 IPv4 接口上监听。例如：192.168.0.5:9801<br>\[IPv6地址\]:端口号：IPv6 地址用 \[\] 括起。指定 \[::\] 时，在所有 IPv6 接口上监听。例如：\[::1\]:9801<br>none：完全不监听。省略监听地址时也相同。<br><br>地址须以数字指定（除 localhost 外，不能使用主机名）。<br>格式不正确或监听失败的地址会被忽略，并记录在错误日志中。此时也不会恢复已保存的设置。<br>请注意，指定环回地址以外的地址后，将接受来自其他电脑的 SSTP。<br><br>示例：`ssp.exe --option readonly --sstp-listen 9900,[::1]:9901` |
| --guifont 字体名称 \[2.8.75及以后\] | 指定 GUI 使用的字体。并非所有字体都会被替换，目前部分菜单和标题栏等不会改变。 |
| --time-shift 值 \[2.9.39及以后\] | 在启动时指定“虚拟更改当前时间”（时间机器）的时间差。用于测试依赖日期或时间的人格。<br>使用 `--time-shift=+3600` 这样以 `=` 连接的格式指定（因为以 `-` 开头的值在用空格分隔时无法与选项名称区分）。<br>此指定仅在本次运行期间有效，不会保存到设置中。即使设置中保存了时间差，也优先使用此指定。<br><br>值为以下任意一种。<br>+秒 或 -秒：时间差本身（秒数）。必须带符号。例如：+86400（1天后）、-3600（1小时前）<br>0：将时间差设为0（保持实际时间）。<br>ISO8601格式的日期时间：计算与实际时间的差值，使时间变为指定日期时间。如果未指定时区，则视为本地时间。时钟不会停止，而是从该日期时间继续前进。例如：2026-12-31T23:59:50<br><br>时间差的绝对值最大约为200年，不足一秒的部分会被舍去。无法解析的值会被忽略（时间差保持为0），并记录在错误日志中。<br>使用此选项启动时，不会显示有关设置中保留的时间差的提醒（面向开发者的对话框）。<br><br>示例：`ssp.exe --option readonly --time-shift=2026-12-31T23:59:50` |
| --allow-timemachine-control \[2.9.39及以后\] | 允许运行期间通过 Sakura Script `\![timemachine,set,値]` / `\![timemachine,reset]` 和 SSTP 的 EXECUTE `SetTimeShift` 执行“虚拟更改当前时间”。用于测试。<br>启动时未指定此选项的情况下，这些操作不会执行任何更改，并会在错误日志中记录警告（以防人格脚本或外部程序更改全局时钟）。<br>时间差的值的格式与 --time-shift 相同。 |

### 离线表面图导出

| 开关 | 功能 |
|---|---|
| --offline-dump 文件夹路径 | 以离线导出模式启动。无需实际启动人格，读取指定人格文件夹中的 surfaces.txt，导出表面图后立即退出。不会加载 SHIORI/MAKOTO/PIRO，也不会创建窗口或消息循环。<br>参数指定人格的文件夹路径（末尾的\\可省略）。<br>2.8.98及以后，如果离线导出相关选项（此选项、--dump-output-dir、--dump-error-log）指定了相对路径，则以启动 SSP 时的当前目录为基准解析。<br><br>示例：`ssp.exe --offline-dump "C:\SSP\ghost\myGhost" --dump-surface-list "0,1" --dump-output-dir "C:\dump"` |
| --dump-shell 文件夹名或名称 \[可省略\] | 与 --offline-dump 一起使用。通过文件夹名（即 shell 下的相对路径）或名称指定要导出的外壳。省略时使用 descript.txt 中指定的默认外壳（通常为 master）。<br>2.8.98及以后，如果找不到指定的外壳，不会使用默认外壳导出，而是在错误日志中记录 Error，不输出任何内容。 |
| --dump-scope (作用域 ID) \[可省略\] | 与 --offline-dump 一起使用。指定导出图片的作用域 ID。省略时为0。 |
| --dump-surface-list 列表 \[可省略\] | 与 --offline-dump 一起使用。指定要导出的表面图，以逗号分隔。surface 编号的前缀（surface）可以省略。也可以使用 [surfaces.txt 中指定表面图 ID 的扩展格式](https://ssp.shillest.net/ukadoc/manual/descript_shell_surfaces.html#caption_surfacebraceID)。<br>示例：`--dump-surface-list "0,1,10"`<br>省略此选项时不会导出表面图（可以与 --dump-error-log 组合，仅输出解析错误）。<br>2.8.98及以后，不仅第一个元素，各个元素都可以省略前缀（如 `"0,surface1"`）。此外，如果以单个编号而非范围指定的表面图不存在，会在错误日志中记录 Warning（不会记录指定范围内缺失的编号）。 |
| --dump-output-dir 目录 \[可省略\] | 与 --offline-dump 一起使用。指定导出图片的输出目录。省略时使用当前目录（2.8.97及以前省略时不会执行导出）。 |
| --dump-output-prefix 前缀 \[可省略\] | 与 --offline-dump 一起使用。指定输出文件名中表面图编号之前的部分。默认的「surface」会被替换为此字符串（不是在其前面追加）。省略时为「surface」。<br>示例：使用 `--dump-output-prefix "x_"` 时，表面图0的文件名为 `x_0.png`（不是 `x_surface0.png`）。 |
| --dump-error-log 文件路径 \[可省略\] | 与 --offline-dump 一起使用。将加载外壳时的错误日志（如 surfaces.txt 的解析错误）写入指定路径。<br>省略 --dump-surface-list，只指定此选项，即可不导出图片，仅执行错误检查。<br>示例：`ssp.exe --offline-dump "C:\SSP\ghost\myGhost" --dump-error-log "C:\dump\error.csv"`<br><br>输出格式：带 BOM 的 UTF-8 编码 CSV（换行符为 CRLF）。每行一条记录，各列用"包围，列中的"转义为""。<br>`"時刻","ゴースト名","レベル","内容"`<br>时间：HH:MM:SS 格式。<br>级别：Info / Notice / Warning / Error / Critical / System 之一。<br>内容：日志正文。2.8.94及以后，SERIKO 相关日志会像 `[SERIKO] shell\master\surfaces.txt:Line=12:Surface=10 ...` 一样附带定义所在的文件（相对于人格文件夹的路径）和行号。重复定义的日志还会以 `(ファイル名:Line=n)` 的形式附带先前定义的位置。<br>2.8.94及以后，指定此选项时，最多保留10000条日志，也不会将内容相似的日志合并为摘要行（级别为 System），因此不会遗漏日志。<br>如果没有任何日志，则不会创建文件（即使相同路径下已有文件，也不会覆盖或删除）。<br><br>退出代码：2.8.94及以后，进程会根据记录的日志中最高的严重级别返回相应的退出代码。<br>0：无日志，或仅有 Info/Notice<br>1：有 Warning（无 Error/Critical）<br>2：有 Error（无 Critical）<br>3：有 Critical<br>如果人格本身加载失败（如无法读取指定文件夹中的 descript.txt），则不会输出日志，退出代码也为0。 |
| --dump-surface-option 选项 \[可省略\] \[2.8.57及以后\] | 指定离线导出功能的选项。可指定的选项如下。<br>backlog：裁剪与对话记录功能相同的区域（脸部周围）。但不会缩放，而是直接输出合成图片。<br>collision：绘制碰撞判定（collision）的形状和名称后输出。与开发用面板中的碰撞判定显示相同，但名称始终显示，且不会绘制表面图外框、有效范围、重叠判定范围等外接矩形。\[2.8.98及以后\]<br>2.8.98及以后，可以用逗号分隔指定多个选项（例如：`--dump-surface-option backlog,collision`）。<br>如果此选项未指定 collision，则无论用户如何设置（开发用面板中的碰撞判定显示），都不会绘制碰撞判定。 |
| --dump-bind 换装指定 \[可省略\] \[2.9.05及以后\] | 与 --offline-dump 一起使用。指定导出时的换装状态。<br>可以用分号分隔，指定多个「类别名,部件名,ON/OFF」。其含义与[`\![bind]`](https://ssp.shillest.net/ukadoc/manual/list_sakura_script.html#_!_bind,カテゴリ名,パーツ名,数値_)相同：在互斥类别中将某个部件设为 ON 时，同一类别中的其他部件会变为 OFF。<br>将部件名留空或设为 `__ALL__` 时，类别中的所有部件均为操作对象。<br>ON/OFF 使用 1 或 true 表示 ON，使用 0 或 false 表示 OFF。省略时视为 ON（`\![bind]` 省略时会反转状态，但此处不会）。<br>示例：`--dump-bind "頭,帽子;服,制服;アクセサリ,__ALL__,0"`<br><br>基准状态为外壳的 descript.txt 中指定的各部件默认状态（`sakura.bindgroup*.default`），不会使用用户上次换装的状态（`shell\profile`内保存的值）。只有指定的部件会在此基础上更改。<br>换装应用于 --dump-scope 指定的作用域。<br>如果指定了不存在的类别或部件，会记录 Warning 日志（--dump-error-log 的退出代码为1），仅忽略该项指定并继续导出。<br>类别名和部件名前后的空格不会被删除，因此请勿在逗号后输入空格。 |
| --dump-animation 动画 ID \[可省略\] \[2.9.05及以后\] | 与 --offline-dump 一起使用。与 `\i[ID]` 一样播放指定动画，并按连续编号输出每一帧的图片。只能指定一个 ID（除了数值，也可以像 `\i[ID]` 一样使用 surfaces.txt 中为动画设置的名称）。<br>对于每个表面图，首先将与普通导出相同的图片（runonce 动画播放一轮后的状态）输出为 `surface0.png`，随后每当指定动画进入下一个模式时，就以 `surface0_0000.png`、`surface0_0001.png`……的形式输出图片，编号从0开始，固定为4位。--dump-output-prefix 和 --dump-surface-option 的设置也适用于连续编号的图片。<br>示例：`ssp.exe --offline-dump "C:\SSP\ghost\myGhost" --dump-surface-list "0" --dump-animation 10 --dump-output-dir "C:\dump"`<br><br>runonce、always 等动画与普通导出时一样运行，指定的动画会叠加在其上。只有指定动画自身的模式会产生连续编号的图片，always 动画推进不会增加图片数量。<br>指定动画进行到最后一个模式时结束（always 动画则在播放一轮后结束）。因其他动画的 stop 或互斥而停止时，也会在该处结束。<br>通过 start、alternativestart、parallelstart 启动的其他动画不会产生连续编号的图片。如果指定动画包含这些模式，会记录 Warning 日志（输出会继续）。<br>start、stop 类模式不会改变图片，因此不计为连续编号中的一帧。<br>如果指定的 ID 在该表面图中不存在，或因换装被禁用、互斥等原因无法播放，则会记录 Warning 日志，该表面图只输出一张普通图片。<br>连续编号的图片最多为10000张（到 `_9999` 为止），达到上限时会记录 Warning 日志并停止输出。 |

### 离线工具

| 开关 | 功能 |
|---|---|
| --offline-tool 类型 \[2.9.01及以后\] | 以离线工具模式启动。不启动人格，从 --target-dir 指定的文件夹创建 NAR、更新定义文件或压缩包后立即退出。不会触发任何人格事件，也不会创建窗口或消息循环。<br>处理过程与 Sakura Script 的 `\![execute,createnar]` / `\![execute,createupdatedata]` / `\![execute,compressarchive]` 相同，但可以自由指定输出位置，不受限于 SSP 管理的文件夹等。<br>类型指定为以下任一值（不区分大小写）。<br><br>nar：创建 NAR 文件。`developer_options.txt` 中的 nonar 指定和 .narignore 等排除规则与普通 NAR 创建过程一样生效。如果文件夹根目录下没有 install.txt，则根据 descript.txt（或 `ghost\master\descript.txt`）判断类型和名称，在目标文件夹中创建 install.txt 后将其打包。如果无法判断类型和名称，则操作失败。<br>updatedata：创建更新定义文件。如果 --output 的文件名以 .dau 结尾，则使用与 updates2.dau 相同的格式，否则使用 updates.txt 格式，只创建指定的一个文件。不会创建或删除目标文件夹根目录及 `ghost\master` 中的 updates2.dau / updates.txt。`developer_options.txt` 中的 noupdate 指定和 .updateignore 等排除规则与平时一样生效。<br>archive：直接压缩目标文件夹。不读取 .narignore 等排除规则（不收录隐藏文件和隐藏文件夹）。格式由 --output 的扩展名决定：.7z 使用 7z 格式，其他扩展名使用 zip 格式。<br><br>无论哪种类型，如果输出文件已存在，都会将其覆盖。如果输出位置在目标文件夹内，则不会收录输出文件本身。输出文件夹必须事先存在。<br>如果为 --target-dir 或 --output 指定相对路径，则以启动 SSP 时的当前目录为基准解析。<br><br>退出代码：<br>0：成功<br>1：参数无效（类型未知、未指定 --target-dir 或 --output、--target-dir 不存在或不是文件夹）<br>2：创建失败（无法写入输出位置、无法判断 NAR 的类型和名称、updatedata 处理时存在无法读取的文件或过深的目录层级（超过32层）等）。失败时也可能留下已部分创建的文件<br><br>示例：`ssp.exe --offline-tool nar --target-dir "C:\src\myGhost" --output "C:\out\myGhost.nar"`<br>示例：`ssp.exe --offline-tool updatedata --target-dir "C:\src\myGhost" --output "C:\out\updates2.dau"`<br>示例：`ssp.exe --offline-tool archive --target-dir "C:\src\data" --output "C:\out\data.7z" --password "pass"` |
| --target-dir 文件夹路径 \[2.9.01及以后\] | 与 --offline-tool 一起使用（必填）。指定要处理的文件夹（末尾的\\可省略）。创建 NAR 或更新定义文件时，请指定人格等的根文件夹（包含 descript.txt、install.txt 或 ghost 文件夹的文件夹）。 |
| --output 文件路径 \[2.9.01及以后\] | 与 --offline-tool 一起使用（必填）。指定要创建的文件的路径。<br>2.9.50及以后也可用于指定 --self-update 的结果文件（参见[SSP 本体更新](#本体更新)）。 |
| --password 密码 \[可省略\] \[2.9.01及以后\] | 与 --offline-tool 的 nar 或 archive 一起使用。使用指定密码创建 AES 加密 ZIP（7z 格式则使用 7z 加密）。在 updatedata 中会被忽略。<br>密码会以明文形式保留在命令行中，请注意妥善处理。 |

### SSP 本体更新

| 开关 | 功能 |
|---|---|
| --self-update 操作 \[2.9.50及以后\] | 不启动人格，检查并执行 SSP 本体更新后立即退出。用于从脚本、任务计划程序、AI 代理等自动化程序中显式更新 SSP 本体。不会显示确认对话框。<br>操作指定为以下任一值（不区分大小写；省略时为 check）。<br><br>check：仅检查是否有新版本，不做任何更改。<br>apply：如果有新版本，则下载并检查更新文件，然后开始更新。如果没有新版本，则不执行任何操作。<br><br>apply 使用与菜单中的本体更新相同的机制。ssp.exe 准备好更新文件后，将解压工作交给 `data\SSPH2.exe` 并先行退出，SSPH2.exe 等待 ssp.exe 退出后再解压。因此，ssp.exe 退出时更新尚未完成。如需等待更新完成，请等待 --output 结果文件中 `helper_pid` 对应的进程退出，然后重新读取结果文件。<br>如果有从同一个 ssp.exe 启动的 SSP 正在运行，apply 不执行任何操作并返回失败（参见 --force）。其他文件夹中的 SSP 不受影响。<br>不会向 SSP 设置写入任何内容（运行方式与 --option readonly 相同）。执行 apply 时会丢弃待处理的自动更新（已在后台下载的更新文件）。<br>由于 ssp.exe 是窗口应用程序，直接从命令提示符或 PowerShell 运行时不会等待其退出。如需获取退出代码，请使用 `start /wait` 或 PowerShell 的 `Start-Process -Wait -PassThru` 启动。<br><br>退出代码：<br>0：成功（check：没有新版本。apply：没有新版本，或已将更新交给 SSPH2.exe。SSPH2.exe：已解压）<br>1：参数无效<br>2：无法获取或读取版本信息<br>3：下载或检查更新文件失败<br>4：有从同一个 ssp.exe 启动的 SSP 正在运行（未指定 --force），或使用 --force 无法使其退出<br>5：无法准备或启动 SSPH2.exe<br>6：解压失败（SSPH2.exe 的退出代码）<br>10：有新版本（check）<br><br>示例：`ssp.exe --self-update check --output "C:\work\update.json"`<br>示例：`ssp.exe --self-update apply --force --restart --output "C:\work\update.json"`<br><br>使用 PowerShell 等待更新完成的示例：<br>`$p = Start-Process "C:\SSP\ssp.exe" -ArgumentList '--self-update','apply','--output','"C:\work\update.json"' -Wait -PassThru`<br>`$r = Get-Content "C:\work\update.json" -Raw -Encoding utf8 \| ConvertFrom-Json`<br>`if ($r.status -eq 'launched') { Wait-Process -Id $r.helper_pid -ErrorAction SilentlyContinue; $r = Get-Content "C:\work\update.json" -Raw -Encoding utf8 \| ConvertFrom-Json }` |
| --channel 类型 \[可省略\] \[2.9.50及以后\] | 与 --self-update 一起使用。指定要获取的版本类型。<br>stable：稳定版<br>test：测试版。如果没有公开的测试版，则使用稳定版。<br>省略时，遵循首选项「[开发/其他](../config/dev.md)」中的「自动更新时也包含测试版」设置。 |
| --force \[可省略\] \[2.9.50及以后\] | 与 --self-update apply 一起使用。如果有从同一个 ssp.exe 启动的 SSP 正在运行，则使用与菜单中的本体更新相同的方法使其退出后再更新。退出操作在更新文件下载和检查完成后进行。<br>最多等待120秒；如果仍未退出，则以退出代码4返回失败。 |
| --restart \[可省略\] \[2.9.50及以后\] | 与 --self-update apply 一起使用。更新后启动 SSP。不指定时则不启动。<br>即使解压失败，也会启动保留下来的 SSP 版本。 |
| --output 文件路径 \[可省略\] \[2.9.50及以后\] | 与 --self-update 一起使用。以 JSON（UTF-8）格式输出结果。相对路径以启动 SSP 时的当前目录为基准解析。<br>apply 将更新交给 SSPH2.exe 后，SSPH2.exe 会在解压后重写同一文件（重写后只包含 mode、restart、status、exit_code）。<br><br>主要项目：<br>status：结果。为以下值之一：latest（没有新版本）、available（有新版本；check）、launched（已将更新交给 SSPH2.exe）、updated（已解压；SSPH2.exe）、running（有正在运行的 SSP）、error_network、error_download、error_launch、error_extract、bad_argument。<br>exit_code：退出代码（参见上面的 --self-update）<br>mode：check 或 apply<br>current_version：执行的 ssp.exe 的版本<br>latest_version、latest_type：获取的最新版本的版本号和类型（Diff、Full、Test）<br>update_available：是否有新版本（true / false）<br>running_ssp：从同一个 ssp.exe 启动的 SSP 数量（apply）<br>helper_pid：接手解压工作的 SSPH2.exe 的进程 ID（状态为 launched 时）<br>restart：更新后是否启动 SSP（apply） |

### 其他

| 开关 | 功能 |
|---|---|
| `initial_install.nar` | 虽然不是启动选项，但如果在与 ssp.exe 相同的文件夹中放置名为<strong>`initial_install.nar`</strong>的 NAR 文件，SSP 启动时会静默覆盖安装（不显示确认对话框）。安装完成后，`initial_install.nar`会自动删除。可用于将人格等与 SSP 一起打包分发等场景。 \[2.7.52～\] |
