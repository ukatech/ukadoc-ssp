# Developer Help: Development Links

This is a collection of links to information, programs, assets, tools, and other resources useful for creating Ukagaka/SSP content.

To avoid duplication, the sites in the other [link collection](../about/links.md) are not listed here again. When publishing and promoting your content, consider using those sites to help users discover it—everyone benefits.

- [Specifications and references](#仕様書リファレンス)
- [SHIORI](#shiori)
- [Parts, programs, and tools](#素材プログラムツール配布元)
- [Other resources](#その他)

## Specifications and references

| バナー | Site | Description |
|---|---|---|
| [![UKAODC](../assets/banners/ukadoc_banner1.png)](https://ukatech.shillest.net/ukadoc-spec/) | **UKADOC**<br><https://ukatech.shillest.net/ukadoc-spec/> | SSP's official collection of specifications.<br>It includes references for Sakura Script and SHIORI events.<br>The YAYA, Satori, and Kawari documentation, as well as UKADOC and SSP Help, are also available through an MCP server for searching Ukagaka technical documentation (<https://ssp.shillest.net/ukadoc/mcp>). You can use it with AI agents, for example. |
| [![SDN on the web.](../assets/banners/sdn.png)](http://www.boreas.dti.ne.jp/~sdn/saori.html) | **SAORI/1.0 (on SDN on the web)**<br><http://www.boreas.dti.ne.jp/~sdn/saori.html> | The specification for SAORI, an extension module for SHIORI.<br>It is intended for engineers and SAORI developers, so refer to each SAORI's documentation for details on using it from a ghost. |
| [![No image](../assets/banners/nobanner.png)](https://www.ooyashima.net/db/) | **Ooyashima.NET**<br><https://www.ooyashima.net/db/> | An unofficial collection of Ukagaka specifications.<br>Although unofficial, it offers extensive, easy-to-understand information that can be useful alongside other resources. |
| [![SAKURA SCRIPT WIKI](../assets/banners/sakurascriptwiki.png)](https://w.atwiki.jp/sakurascript/pages/1.html) | **Sakura Script Wiki**<br><https://w.atwiki.jp/sakurascript/pages/1.html> | A wiki covering Sakura Script.<br>It includes many explanations that go beyond UKADOC, including usage examples, so use both resources together. |
| [![UKATEC](../assets/banners/ukatec.png)](https://wikiwiki.jp/ukatec/) | **UKATEC**<br><https://wikiwiki.jp/ukatec/> | A wiki collecting information on creating Ukagaka content.<br>It brings together articles and links to resources for creators of ghosts, shells, balloons, and many other things. |
| [![Dadeve Wiki](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/) | **Dadeveloper's Tips Wiki**<br><https://emily.shillest.net/specwiki/> | Commonly known as Dadeve, this is a place where developers and engineers can freely share notes.<br>It contains a mixture of current notes and older, partly abandoned materials and discussions, so pay attention to when each item was written. |
| [![No image](../assets/banners/nobanner.png)](http://crow.aqrs.jp/reference/all/) | **CROW and SSP Reference**<br><http://crow.aqrs.jp/reference/all/> | A reference for CROW and SSP. |
| [![Ukagaka](../assets/banners/usadasakura.png)](https://usada.sakura.vg/) | **Usada Sakura**<br><https://usada.sakura.vg/> | The distribution site for the original Ukagaka.<br>It has not been updated in a long time, but you can refer to it if you need to look up older specifications during development. |

## SHIORI

This section presents a subjective selection of SHIORI implementations, although factors such as ongoing development and popularity have been considered.<br>
There are many others, especially those based on general-purpose languages, so look around if you are interested.

### Satori

Satori is a widely used SHIORI.<br>
Its dictionary notation uses full-width symbols and is designed to make writing talk easy, while its thoughtful design automatically handles difficult processing. This makes it popular with people who have no programming experience and, above all, those who want to create ghosts centered on random talk.<br>
It also benefits from community-written documentation, useful ghost creation tools, and template ghosts, making it a well-supported SHIORI.

On the other hand, because processing happens internally and automatically, it can be difficult to see what is happening. This can hinder understanding of the native features and roles of SHIORI and SSP, making more advanced development challenging for beginners.<br>
It is also not well suited to performing complex processing quickly, and it has inherent weaknesses such as the "function argument delimiter problem," caused by its inability to distinguish syntax symbols from ordinary text. Overall, it can be a poor fit for difficult or complicated tasks.

Satori is often the first SHIORI recommended to beginners without programming experience. However, depending on your goals—for example, if you want to make a ghost with minigames—it is worth considering other SHIORI implementations such as YAYA or Kawari, even if they have a somewhat steeper initial learning curve.

| バナー | Site | Description |
|---|---|---|
| [![Maintenance team](../assets/banners/maintenance.png)](https://github.com/ukatech/satoriya-shiori/releases/latest) | **Latest Satori release (GitHub)**<br><https://github.com/ukatech/satoriya-shiori/releases/latest> | The distribution site for Satori. After development by the original author ended, the Ukagaka Tech Team took over maintenance. |
| [![No image](../assets/banners/nobanner.png)](https://ukatech.shillest.net/satori-docs/) | **Satori Manual**<br><https://ukatech.shillest.net/satori-docs/> | Documentation for Satori's syntax, built-in functions, system variables, and more. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/ukatech/POST_and_KOMAINU_V2) | **Post and Komainu (template ghost)**<br><https://github.com/ukatech/POST_and_KOMAINU_V2> | A template ghost for getting started with creating ghosts in Satori. |
| [![Satori Wiki](../assets/banners/satorib.png)](https://soliton.sub.jp/satori/) | **Satori Wiki**<br><https://soliton.sub.jp/satori/> | A wiki with explanations and tips about Satori. Although unofficial, it effectively serves as a user-oriented manual for Satori.<br>It offers a wealth of information compared with wikis for other SHIORI implementations, and is one reason Satori is easy to recommend to beginners. |
| [![Satolist](../assets/banners/satolist.png)](https://wikiwiki.jp/satolist/) | **Satolist Wiki**<br><https://wikiwiki.jp/satolist/> | The online manual for Satolist, a Satori ghost editor.<br>More than a text editor, it includes various tools useful for development, making it closer to an integrated development environment. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/kanadelab/Satolist2) | **Satolist2**<br><https://github.com/kanadelab/Satolist2> | The second edition of Satolist, a Satori ghost editor.<br>If you are starting to create a ghost with Satori, consider giving it a try. |

### Aya/YAYA

Aya is a SHIORI with C-like syntax.<br>
After development of Aya ended, YAYA was developed unofficially as a continuation, inheriting its basic syntax and features.

With basic control structures for branching and loops, it is a SHIORI that people with programming experience may find more intuitive to use than Satori.<br>
It also has built-in functions for text and file operations, basic mathematical calculations, and string processing with regular expressions, making it suitable for ghosts that need moderately complex features.

However, arrays are one-dimensional (although there are ways to simulate multidimensional arrays), and associative arrays are not implemented.<br>
There are no classes or similar mechanisms, so object-oriented programming is not possible, and it lacks the power and flexibility of SHIORI based on general-purpose languages.<br>
Despite its C-like syntax, it also has various quirks that may take some getting used to.

One notable feature is that Aya and YAYA themselves are designed as general-purpose language DLLs.<br>
Support for communication protocols such as SHIORI and the provision of basic ghost functionality are left entirely to the dictionaries (included with template ghosts).<br>
By replacing the system dictionary, Aya and YAYA can serve not only as SHIORI but also as other DLL-based Ukagaka subsystems, such as SAORI and PLUGIN.

| バナー | Site | Description |
|---|---|---|
| [![Maintenance Team](../assets/banners/maintenance.png)](https://github.com/YAYA-shiori/yaya-shiori/releases/latest) | **Latest YAYA release (GitHub)**<br><https://github.com/YAYA-shiori/yaya-shiori/releases/latest> | Download YAYA, the unofficial successor to Aya.<br>It is still supported and has some additional features over Aya, so we recommend using it if you are starting out. |
| [![Ayaya](../assets/banners/ayaya.png)](https://yaya-shiori.github.io/yaya-docs/) | **YAYA manual**<br><https://yaya-shiori.github.io/yaya-docs/> | Documentation for YAYA's syntax, built-in functions, and practical tips. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/konnoyayame) | **Konno Yayame (template ghost)**<br><https://github.com/YAYA-shiori/konnoyayame> | A template ghost for YAYA.<br>It includes the system dictionary required to use YAYA as a SHIORI, as well as template dictionaries that provide additional features. If you are starting to create a ghost with YAYA, try downloading it first. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/ayalilith) | **Konno Lilith (template ghost)**<br><https://github.com/YAYA-shiori/ayalilith> | Another template ghost for YAYA. |
| [![No image](../assets/banners/nobanner.png)](http://umeici.onjn.jp/) | **umeici.onjn.jp**<br><http://umeici.onjn.jp/> | The distribution site for the original Aya.<br>It also distributes Tama, a debugger for Aya that appears to work with YAYA as well. |

### Kawari

Kawari is a SHIORI designed to generate Dokodemo Issyo-style random talk easily and effectively, using dictionaries that can have a hierarchical structure and multistage entry calls that are easy to write.<br>
It also has ample programming and debugging features, allowing it to handle complex tasks.<br>
It can also be used as a SAORI to supplement features missing from Satori and other SHIORI.

However, its high versatility means that you can—and must—write the processing from the core of the system, so it is normally used with "middleware" that handles this for you.

Kawari has been ported to many environments, so ghosts generally run without problems on platforms other than Windows.<br>
It can be considered a SHIORI that helps support the Ukagaka ecosystem.

| バナー | Site | Description |
|---|---|---|
| [![Kawari](../assets/banners/kawari.png)](https://kawari.github.io/) | **Programmable quasi-AI Kawari**<br><https://kawari.github.io/> | The official Kawari site.<br>The reference manual and other resources are also available here. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/ukatech/kawari/releases/latest) | **Latest Kawari release (GitHub)**<br><https://github.com/ukatech/kawari/releases/latest> | Download the version of Kawari maintained by the Ukagaka Tech Team. |
| [![No image](../assets/banners/nobanner.png)](https://ukatech.shillest.net/kawari-docs/) | **Kawari manual**<br><https://ukatech.shillest.net/kawari-docs/> | Documentation for dictionary syntax, KIS (inline script) commands, the SHIORI/SAORI interfaces, and more. |
| [![Dadabe Wiki](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/index.php?%E3%82%89%E3%81%8F%E3%81%A0%E5%B1%8B%2F%E9%87%8C%E3%80%85%E3%81%8B%E3%82%89%E8%8F%AF%E5%92%8C%E6%A2%A8%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C%E3%82%AC%E3%82%A4%E3%83%89%E3%83%BB%E3%83%9F%E3%83%89%E3%83%AB%E3%82%A6%E3%82%A7%E3%82%A2%E4%BD%BF%E3%82%8F%E3%81%AA%E3%81%84%E7%B7%A8) | **Guide to migrating from Satori to Kawari: without middleware (on Dadabe Wiki)**<br><https://emily.shillest.net/specwiki/index.php?%E3%82%89%E3%81%8F%E3%81%A0%E5%B1%8B%2F%E9%87%8C%E3%80%85%E3%81%8B%E3%82%89%E8%8F%AF%E5%92%8C%E6%A2%A8%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C%E3%82%AC%E3%82%A4%E3%83%89%E3%83%BB%E3%83%9F%E3%83%89%E3%83%AB%E3%82%A6%E3%82%A7%E3%82%A2%E4%BD%BF%E3%82%8F%E3%81%AA%E3%81%84%E7%B7%A8> | This article explains the middleware associated with Kawari, including what it is and what happens when you try to create a Kawari ghost without it.<br>It is very useful if you want to understand Kawari's design better or try creating middleware.<br>As the title suggests, it is part of a migration guide from Satori, but it can mostly be read on its own. |
| [![K.Hmix 1st Edition](../assets/banners/K.Hmix.png)](https://khmix.sakura.ne.jp/ghost.shtml) | **Kawari sample ghost "GOA Lilith" (on K.Hmix 1st Edition)**<br><https://khmix.sakura.ne.jp/ghost.shtml> | A sample ghost that uses Kawari middleware (a template). |

### Akari

Akari is a SHIORI with a distinctive set of built-in functions.<br>
Out of the box, it supports FTP communication, sending and receiving email, serial communication, SQLite database operations, multithreading, and more.<br>
Its dictionary syntax is even closer to C syntax than that of Aya and YAYA, which describe their syntax as C-like.<br>
It also supports associative arrays (dictionaries) and multidimensional arrays, making it suitable for implementing fairly complex processing and advanced features.

Using the system dictionary included in the sample ghost, you can also write talk using a syntax similar to Satori's.<br>
However, its support is not as extensive as that of Satori itself or the various YAYA and Kawari middleware packages. If you want to extend it yourself, you will need to tackle its C-like syntax directly, which may be somewhat difficult for complete programming beginners.<br>
This specialized design may limit the number of ghosts that can make full use of its potential, but Akari is a SHIORI with unique strengths.

You can also use it as a SAORI if you provide a dictionary to construct the headers.<br>
It also has a mechanism that allows it to be called as an extension DLL from tkytk, the general-purpose-language-based SHIORI described below, so that tkytk can use Akari's distinctive features.

| バナー | Site | Description |
|---|---|---|
| [![No image](../assets/banners/yaten.png)](http://le.silk.to/?p=dll) | **Yaten Touka**<br><http://le.silk.to/?p=dll> | The developer and distributor of Akari.<br>The official reference, a sample ghost, and a tester are also available here. |

### MiyoJS

Miyo is a SHIORI designed around the concept of being easy for programmers to use. MiyoJS is its JavaScript implementation.<br>
It supports the creation of maintainable ghosts by using JavaScript and other general-purpose technologies, separating processing from data, and providing minimal core SHIORI functionality with plugin-based extensions.<br>
It is primarily dictionary- and data-oriented, so ghosts with simple behavior can be made easily using only dictionary entries.<br>
You can also extend it in a clear and manageable way when you want to do more complex things.

| バナー | Site | Description |
|---|---|---|
| [![MiyoJS](../assets/banners/miyojs.png)](https://github.com/Narazaka/miyojs/blob/master/Readme.ja.md) | **MiyoJS - Miyo SHIORI subsystem for JavaScript**<br><https://github.com/Narazaka/miyojs/blob/master/Readme.ja.md> | The developer and distributor of MiyoJS and Miyo in general.<br>Sample ghosts and official documentation are also available here. |

### tkytk

tkytk is a general-purpose-language-based SHIORI implemented in the Lua scripting language.<br>
You generally need to write not only the dictionaries but also some of the SHIORI protocol handling in Lua. This also means you are free to design them as you like.<br>
For documentation, you will need to refer to available Lua resources.<br>
However, for basic ghost functionality, you can refer to examples in the sample ghost published by the developer and in the ghost "Steam Nishiki," which was made with tkytk.

This applies not only to tkytk but to all general-purpose-language-based SHIORI: they may present many difficulties for beginners.<br>
However, people with relevant experience will likely find them easier to work with in many ways.<br>
You could also take this opportunity to try one out while learning a programming language, such as Lua for tkytk.

| バナー | Site | Description |
|---|---|---|
| [![No image](../assets/banners/nobanner.png)](https://kinoko.pw/ukagaka/tkytk.html) | **Kinoko Power**<br><https://kinoko.pw/> | The developer and distributor of tkytk.<br>A sample ghost is also available here. |

### aosora, Pasta, Minato, and powershiori

In addition to those listed above, there are other, more recent SHIORI. They are also introduced on the Ukagaka Tech Team website.

- **aosora**<br>
  A SHIORI for Ukagaka ghosts. A demo ghost and a VSCode extension are also available.
- **Pasta**<br>
  A SHIORI that converts dictionaries written in the Japanese-language Pasta DSL to Lua and runs them. It is also a dialogue scripting engine for desktop mascots and scenario-based games.
- **Minato**<br>
  A SHIORI written in Rust. You can write dialogue and logic in the same block in `.mnt` files. It is in beta, and major specification changes may occur.
- **powershiori**<br>
  A SHIORI/3.0 SHIORI written in pure PowerShell. It is compiled into a native DLL using ps12exe, and dictionaries can be written directly in PowerShell in `.dic.ps1` files.

| バナー | Site | Description |
|---|---|---|
| [![No image](../assets/banners/nobanner.png)](https://github.com/kanadelab/aosora-shiori/wiki) | **aosora Wiki**<br><https://github.com/kanadelab/aosora-shiori/wiki> | Documentation for aosora. The repository is at <https://github.com/kanadelab/aosora-shiori>. |
| [![No image](../assets/banners/nobanner.png)](https://ekicyou.github.io/pasta/) | **pasta Manual**<br><https://ekicyou.github.io/pasta/> | Documentation for Pasta. The repository is at <https://github.com/ekicyou/pasta>. |
| [![No image](../assets/banners/nobanner.png)](https://mizuki-yura.github.io/minato/) | **Minato Documentation**<br><https://mizuki-yura.github.io/minato/> | Documentation for Minato. The repository is at <https://github.com/mizuki-yura/minato>. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/ukatech/powershiori) | **powershiori**<br><https://github.com/ukatech/powershiori> | The powershiori repository. |

### Misaka

Misaka is a SHIORI designed by the author of the original Ukagaka (MATERIA).<br>
Its design philosophy is similar to Satori's: it provides common ghost features without requiring you to implement the underlying system yourself.<br>
It does not do quite as much for you as Satori, but its balanced selection of features makes it relatively easy to understand.

For someone starting ghost development today, the fact that development has ended is a disadvantage compared with Satori and others, but it still works without major problems.<br>
The distribution site could not be reached, so no link is provided.

## Resources, Programs, and Tools

| バナー | Site | Description |
|---|---|---|
| [![freeshell wiki](../assets/banners/freeshellwiki.png)](https://wikiwiki.jp/feeshell/) | **freeshell wiki**<br><https://wikiwiki.jp/feeshell/> | A wiki listing free shells.<br>Visit this site if you are looking for shell assets you can use for free. |
| [![The Maintenance Shop](../assets/banners/maintenance.png)](https://ukatech.shillest.net/) | **Ukagaka Tech Team**<br><https://ukatech.shillest.net/> | The site of a team that develops and maintains SHIORI and tools used with Ukagaka baseware.<br>Downloads and information from its predecessor, "The Maintenance Shop" (<http://ms.shillest.net/>), are being moved here gradually. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/ukatech/ghostdist) | **GhostDist**<br><https://github.com/ukatech/ghostdist> | A Windows tool that automates generating network update files for ghosts, creating NAR archives, and uploading them via FTP. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/ukatech/SSPBundleTool) | **SSPBundleTool**<br><https://github.com/ukatech/SSPBundleTool> | A Windows tool that bundles `initial_install.nar` with the self-extracting version of SSP to create an SSP package that includes a ghost. |
| [![No image](../assets/banners/nobanner.png)](https://ukatech.shillest.net/jsstp-lib/) | **jsstp-lib**<br><https://ukatech.shillest.net/jsstp-lib/> | A JavaScript library for communicating with ghosts via SSTP from web pages or Node.js. |
| [![No image](../assets/banners/nobanner.png)](https://ukatech.shillest.net/metainfo-standard/) | **metainfo-standard**<br><https://ukatech.shillest.net/metainfo-standard/> | A common standard for describing ghost information, such as preview images and links. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/ukatech/csaori) | **CSAORI**<br><https://github.com/ukatech/csaori> | A basic library for creating SAORI and plugins in C++. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/tama) | **Tama**<br><https://github.com/YAYA-shiori/tama> | A debugging and console tool for YAYA. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/yaya-as-saori) | **YAYA as SAORI**<br><https://github.com/YAYA-shiori/yaya-as-saori> | A module for calling YAYA as a SAORI. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/ukatech/ssp-i18n) | **ssp-i18n**<br><https://github.com/ukatech/ssp-i18n> | Multilingual resources for SSP. It manages language packs for English, Chinese (Simplified/Traditional), and Korean. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/ukatech/ukagaka-developer) | **ukagaka-developer**<br><https://github.com/ukatech/ukagaka-developer> | A skill for creating and fixing YAYA and Satori ghosts with AI, testing them in SSP, and distributing them. It can be installed as a plugin in Claude Code. |

## Other

| バナー | Site | Description |
|---|---|---|
| [![No image](../assets/banners/nobanner.png)](http://ukadev.shillest.net/) | **Ukagaka Development Information Search**<br><http://ukadev.shillest.net/> | A search form that searches multiple sites containing Ukagaka development information at once.<br>When looking something up, try searching here in addition to using a regular search engine to make it easier to find. |
| [![No image](../assets/banners/nobanner.png)](http://ghosttown.mikage.jp/cgi-bin/check/gd_checker.cgi) | **Duplicate Name Checker**<br><http://ghosttown.mikage.jp/cgi-bin/check/gd_checker.cgi> | If a ghost's name or folder name duplicates another ghost's, it can cause problems, such as sending ghost-to-ghost communication to the wrong ghost.<br>This tool searches a database for the text you enter and tells you if it matches an existing entry.<br>However, the database is based on old sources and does not include recent ghosts. Even if no match is found here, you should still check carefully. |
| [![If You Are Distributing a Ghost](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/index.php?%E7%A5%9E%E5%A4%9C%E3%81%BF%E3%82%85%E3%82%93%2F%E3%82%B4%E3%83%BC%E3%82%B9%E3%83%88%E9%85%8D%E5%B8%83%E3%81%99%E3%82%8B%E3%81%AA%E3%82%89) | **If You Are Distributing a Ghost (on Dadave Wiki)**<br><https://emily.shillest.net/specwiki/index.php?%E7%A5%9E%E5%A4%9C%E3%81%BF%E3%82%85%E3%82%93%2F%E3%82%B4%E3%83%BC%E3%82%B9%E3%83%88%E9%85%8D%E5%B8%83%E3%81%99%E3%82%8B%E3%81%AA%E3%82%89> | An article summarizing free web hosting services.<br>One of the great features of ghosts is network update.<br>Free web hosting is an important way to obtain the server needed to provide this feature.<br>However, some services may not be suitable for distributing content such as ghosts, so you need to investigate their terms and features.<br>This article can be a great help with that.<br>If you know of information not included here, sharing it will also help many people. |
