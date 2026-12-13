# Developer help: Development links

This is a collection of links to information, programs, assets, tools, and other resources useful for creating Ukagaka/SSP content.

To avoid duplication, sites useful for publishing and promoting your content are listed in the other [link collection](../about/links.md). Using them to help users discover your work benefits everyone.

- [Specifications and references](#仕様書リファレンス)
- [SHIORI](#shiori)
- [Asset, program, and tool sources](#素材プログラムツール配布元)
- [Other](#その他)

## Specifications and references

| バナー | Site | Description |
|---|---|---|
| [![UKAODC](../assets/banners/ukadoc_banner1.png)](https://ukatech.shillest.net/ukadoc-spec/) | **UKADOC**<br><https://ukatech.shillest.net/ukadoc-spec/> | The official collection of SSP specifications.<br>Includes references for Sakura Script and SHIORI Events.<br>The YAYA, Satori, and Kawari documentation, UKADOC, and SSP help are also available through an MCP server for searching Ukagaka technical documentation (<https://ssp.shillest.net/ukadoc/mcp>). Use it with AI agents and similar tools. |
| [![SDN on the web.](../assets/banners/sdn.png)](http://www.boreas.dti.ne.jp/~sdn/saori.html) | **SAORI/1.0 (on SDN on the web)**<br><http://www.boreas.dti.ne.jp/~sdn/saori.html> | The specification for SAORI, an extension module for SHIORI.<br>It is intended for programmers and SAORI developers, so refer to each SAORI's documentation for how to use it from a ghost. |
| [![No image](../assets/banners/nobanner.png)](https://www.ooyashima.net/db/) | **Oyashima.NET**<br><https://www.ooyashima.net/db/> | An unofficial collection of Ukagaka specifications.<br>Despite being unofficial, it offers extensive, easy-to-understand information that you may find useful alongside other resources. |
| [![SAKURA SCRIPT WIKI](../assets/banners/sakurascriptwiki.png)](https://w.atwiki.jp/sakurascript/pages/1.html) | **Sakura Script wiki**<br><https://w.atwiki.jp/sakurascript/pages/1.html> | A wiki about Sakura Script.<br>It often goes into more detail than UKADOC, particularly with usage examples, so consider using both. |
| [![UKATEC](../assets/banners/ukatec.png)](https://wikiwiki.jp/ukatec/) | **UKATEC**<br><https://wikiwiki.jp/ukatec/> | A wiki collecting information on creating Ukagaka content.<br>It contains articles and links for creators covering not only ghosts, but also shells, balloons, and many other things. |
| [![Dadeve wiki](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/) | **Dadevelopers' tips wiki**<br><https://emily.shillest.net/specwiki/> | Commonly known as Dadeve, this is a place where developers and technical contributors can freely post notes.<br>It contains a mix of current notes, older materials that are partly abandoned, and traces of past discussions, so pay attention to when each item was written. |
| [![No image](../assets/banners/nobanner.png)](http://crow.aqrs.jp/reference/all/) | **CROW and SSP reference**<br><http://crow.aqrs.jp/reference/all/> | A reference for CROW and SSP. |
| [![Ukagaka](../assets/banners/usadasakura.png)](https://usada.sakura.vg/) | **Usada Sakura**<br><https://usada.sakura.vg/> | The distribution site for the original Ukagaka.<br>It has not been updated for a long time, but it is worth consulting if you need to look up older specifications during development. |

## SHIORI

This section presents a subjective selection of SHIORIs, though factors such as continued development and popularity were also considered.<br>
There are many others, especially those based on general-purpose languages, so look around if you are interested.

### Satori

Satori is a widely used SHIORI.<br>
Its dictionary notation uses full-width symbols and is designed to make writing talk straightforward. Its thoughtful design also handles complicated processing automatically. These features make it popular with people who have no programming experience and, above all, those who want to create ghosts centered on random talk.<br>
It also has well-developed community documentation, useful ghost creation tools, and template ghosts, making it a SHIORI with a strong supporting ecosystem.

On the other hand, because processing happens internally and automatically, it can be difficult to see what is happening. This can make it harder to understand the actual functions and roles of SHIORI and SSP, and beginners may stumble when attempting more advanced development.<br>
It also has several inherent weaknesses: it struggles to perform complex processing quickly, and its inability to distinguish syntax symbols from ordinary text causes issues such as the "function argument delimiter problem." Overall, it is not always suited to difficult or complicated tasks.

Satori is the first SHIORI to recommend to beginners without programming experience. Depending on your goals, however—for example, if you want to create a ghost with minigames—you may also want to consider another SHIORI, such as YAYA or Kawari, even if it is somewhat harder to get started.

| バナー | Site | Description |
|---|---|---|
| [![Maintenance team](../assets/banners/maintenance.png)](https://github.com/ukatech/satoriya-shiori/releases/latest) | **Latest Satori release (GitHub)**<br><https://github.com/ukatech/satoriya-shiori/releases/latest> | The distribution site for Satori. After development by the original author ended, the Ukagaka Tech Team took over maintenance. |
| [![No image](../assets/banners/nobanner.png)](https://ukatech.shillest.net/satori-docs/) | **Satori manual**<br><https://ukatech.shillest.net/satori-docs/> | Documentation for Satori's syntax, built-in functions, system variables, and more. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/ukatech/POST_and_KOMAINU_V2) | **Post and Komainu (template ghost)**<br><https://github.com/ukatech/POST_and_KOMAINU_V2> | A template ghost for getting started with ghost creation in Satori. |
| [![Satori wiki](../assets/banners/satorib.png)](https://soliton.sub.jp/satori/) | **Satori wiki**<br><https://soliton.sub.jp/satori/> | A wiki with explanations and tips about Satori. Although unofficial, it effectively serves as a user-oriented Satori manual.<br>It offers a wealth of information even compared with wikis for other SHIORIs, making it one reason Satori is easy to recommend to beginners. |
| [![Satolist](../assets/banners/satolist.png)](https://wikiwiki.jp/satolist/) | **Satolist wiki**<br><https://wikiwiki.jp/satolist/> | The online manual for Satolist, a Satori ghost editor.<br>More than just a text editor, it includes various development tools, making it much like an integrated development environment. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/kanadelab/Satolist2) | **Satolist 2**<br><https://github.com/kanadelab/Satolist2> | The second version of Satolist, the Satori ghost editor.<br>If you are starting to create a ghost with Satori, consider trying it out. |

### Aya/YAYA

Aya is a SHIORI with C-like syntax.<br>
After Aya's development ended, YAYA was developed unofficially as its successor, retaining its basic syntax and features.

It has basic control structures for branching and loops, and compared with Satori, may be more intuitive for people with programming experience.<br>
Its built-in functions include text and file operations, basic mathematical calculations, and string processing using regular expressions, making it suitable for ghosts that need moderately complex features.

However, arrays are one-dimensional (although there are ways to simulate other structures), and associative arrays are not implemented.<br>
There are no classes or similar mechanisms, so object-oriented programming is not possible, and it is not as powerful or flexible as SHIORI based on general-purpose languages.<br>
Also, although its syntax resembles C, it has various quirks that may take some getting used to.

One notable feature is that Aya and YAYA themselves are designed simply as general-purpose language DLLs.<br>
Support for communication protocols such as SHIORI and the provision of basic ghost functionality are left entirely to the dictionaries (included with the template ghosts).<br>
By replacing the system dictionary, Aya and YAYA can therefore serve not only as SHIORI, but also as other DLL-based Ukagaka subsystems, such as SAORI and PLUGIN.

| バナー | Site | Description |
|---|---|---|
| [![Maintenance Team](../assets/banners/maintenance.png)](https://github.com/YAYA-shiori/yaya-shiori/releases/latest) | **Latest YAYA release (GitHub)**<br><https://github.com/YAYA-shiori/yaya-shiori/releases/latest> | Download YAYA, the unofficial successor to Aya, here.<br>It is still supported and adds some features to Aya, so we recommend using it if you are starting from scratch. |
| [![Ayaya](../assets/banners/ayaya.png)](https://yaya-shiori.github.io/yaya-docs/) | **YAYA Manual**<br><https://yaya-shiori.github.io/yaya-docs/> | Documentation on YAYA syntax, built-in functions, and practical tips. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/konnoyayame) | **Yayame Konno (template ghost)**<br><https://github.com/YAYA-shiori/konnoyayame> | A template ghost for YAYA.<br>It includes the system dictionary required to use YAYA as a SHIORI, as well as template dictionaries that provide additional features, so download it first if you want to start making a ghost with YAYA. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/ayalilith) | **Lilith Konno (template ghost)**<br><https://github.com/YAYA-shiori/ayalilith> | Another template ghost for YAYA. |
| [![No image](../assets/banners/nobanner.png)](http://umeici.onjn.jp/) | **umeici.onjn.jp**<br><http://umeici.onjn.jp/> | The download site for the original Aya.<br>It also offers Tama, a debugger for Aya that appears to work with YAYA as well. |

### Kawari

Kawari is a SHIORI that makes it easy to generate powerful Dokoitsu-style random talk using hierarchical dictionaries and easy-to-write multilevel entry calls.<br>
It also has ample programming and debugging features and can handle complex tasks.<br>
It can also be used as a SAORI to supplement features missing from Satori and other SHIORI.

Because of its versatility, however, you can—and must—write processing from the core of the system, so it is normally used with "middleware" that handles this for you.

It has also been ported to many environments, so ghosts generally run without problems outside Windows.<br>
It is a SHIORI that helps support the Ukagaka community.

| バナー | Site | Description |
|---|---|---|
| [![Kawari](../assets/banners/kawari.png)](https://kawari.github.io/) | **Programmable Quasi-AI Kawari**<br><https://kawari.github.io/> | The official Kawari site.<br>It also hosts the reference manual and other resources. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/ukatech/kawari/releases/latest) | **Latest Kawari release (GitHub)**<br><https://github.com/ukatech/kawari/releases/latest> | Download the version of Kawari maintained by the Ukagaka Tech Team here. |
| [![No image](../assets/banners/nobanner.png)](https://ukatech.shillest.net/kawari-docs/) | **Kawari Manual**<br><https://ukatech.shillest.net/kawari-docs/> | Documentation on dictionary syntax, KIS (inline script) commands, SHIORI/SAORI interfaces, and more. |
| [![Dadebe Wiki](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/index.php?%E3%82%89%E3%81%8F%E3%81%A0%E5%B1%8B%2F%E9%87%8C%E3%80%85%E3%81%8B%E3%82%89%E8%8F%AF%E5%92%8C%E6%A2%A8%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C%E3%82%AC%E3%82%A4%E3%83%89%E3%83%BB%E3%83%9F%E3%83%89%E3%83%AB%E3%82%A6%E3%82%A7%E3%82%A2%E4%BD%BF%E3%82%8F%E3%81%AA%E3%81%84%E7%B7%A8) | **Guide to Migrating from Satori to Kawari: Without Middleware (on Dadebe Wiki)**<br><https://emily.shillest.net/specwiki/index.php?%E3%82%89%E3%81%8F%E3%81%A0%E5%B1%8B%2F%E9%87%8C%E3%80%85%E3%81%8B%E3%82%89%E8%8F%AF%E5%92%8C%E6%A2%A8%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C%E3%82%AC%E3%82%A4%E3%83%89%E3%83%BB%E3%83%9F%E3%83%89%E3%83%AB%E3%82%A6%E3%82%A7%E3%82%A2%E4%BD%BF%E3%82%8F%E3%81%AA%E3%81%84%E7%B7%A8> | This article explains the "middleware" associated with Kawari, including what it is and what happens when you try to make a Kawari ghost without it.<br>It is very useful if you want to deepen your understanding of Kawari's design or try making middleware yourself.<br>Although, as the title suggests, it is part of a guide to migrating from Satori, it can be read largely on its own. |
| [![K.Hmix 1st Edition](../assets/banners/K.Hmix.png)](https://khmix.sakura.ne.jp/ghost.shtml) | **Kawari sample ghost "GOA Lilith" (on K.Hmix 1st Edition)**<br><https://khmix.sakura.ne.jp/ghost.shtml> | A sample ghost that uses Kawari middleware (a template). |

### Akari

Akari is a SHIORI with a distinctive set of built-in functions.<br>
These include FTP communication, sending and receiving email, serial communication, database operations using SQLite, and multithreading, all available out of the box.<br>
Its dictionary syntax is even more clearly based on C syntax than that of Aya and YAYA, which also describe their syntax as C-like.<br>
It also supports associative arrays (dictionaries) and multidimensional arrays, making it suitable for implementing moderately complex processing and advanced features.

Using the system dictionary implemented in the sample ghost, you can also write dialogue using Satori-style syntax.<br>
However, its support is not as extensive as that of Satori itself or the various middleware for YAYA and Kawari. If you want to extend it yourself, you will need to tackle its C-like syntax directly, which may be somewhat difficult for complete programming beginners.<br>
This specialized design may limit the number of ghosts that can take full advantage of it, but it is a SHIORI with unique strengths.

You can also use it as a SAORI if you provide a dictionary to construct the header.<br>
It also includes a mechanism for being called as an extension DLL by tkytk, a general-purpose language-based SHIORI described below, allowing tkytk to use Akari's distinctive features.

| バナー | Site | Description |
|---|---|---|
| [![No image](../assets/banners/yaten.png)](http://le.silk.to/?p=dll) | **Yaten Touka**<br><http://le.silk.to/?p=dll> | The development and distribution site for Akari.<br>It also provides the official reference, a sample ghost, and a tester. |

### MiyoJS

Miyo is a SHIORI designed around the concept of being easy for programmers to use. MiyoJS is its JavaScript implementation.<br>
It helps authors create maintainable ghosts by adopting JavaScript and other general-purpose technologies, separating processing from data, and providing minimal SHIORI functionality that can be extended with plugins.<br>
It is primarily dictionary- and data-oriented, so ghosts with simple processing can easily be created just by writing dictionaries.<br>
If you want to do more complex things, you can extend it while keeping the structure clear.

| バナー | Site | Description |
|---|---|---|
| [![MiyoJS](../assets/banners/miyojs.png)](https://github.com/Narazaka/miyojs/blob/master/Readme.ja.md) | **MiyoJS - Miyo SHIORI Subsystem for JavaScript**<br><https://github.com/Narazaka/miyojs/blob/master/Readme.ja.md> | The development and distribution site for MiyoJS and Miyo in general.<br>It also provides a sample ghost and the official documentation. |

### tkytk

tkytk (Tsukiyotake) is a general-purpose language-based SHIORI implemented in the Lua scripting language.<br>
You generally need to write not only the dictionaries but also some of the SHIORI protocol handling in Lua (which also means you are free to design it as you like).<br>
For documentation, you will need to refer to the available Lua resources.<br>
However, examples of basic ghost functionality can be found in the sample ghost provided by the developer and in Steam Nishiki, a ghost actually made with tkytk.

This applies to all general-purpose language-based SHIORI, not just tkytk, but they may present many difficulties for beginners.<br>
For those with relevant experience, however, they should have many aspects that make them easier to use.<br>
Alternatively, you could use this as an opportunity to learn a programming language (Lua in the case of tkytk) and give it a try.

| バナー | Site | Description |
|---|---|---|
| [![No image](../assets/banners/nobanner.png)](https://kinoko.pw/ukagaka/tkytk.html) | **Kinoko Power**<br><https://kinoko.pw/> | The development and distribution site for tkytk.<br>A sample ghost is also available here. |

### aosora, Pasta, Minato, and powershiori

In addition to the names mentioned above, there are also more recent SHIORI. They are introduced on the Ukagaka Tech Team website as well.

- **aosora**<br>
  A SHIORI for Ukagaka ghosts. A demo ghost and a VSCode extension are also available.
- **Pasta**<br>
  A SHIORI that converts dictionaries written in the Japanese-language Pasta DSL into Lua and runs them. It is also a dialogue scripting engine for desktop mascots and scenario-based games.
- **Minato**<br>
  A SHIORI written in Rust. Dialogue and logic can be written in the same block in `.mnt` files. It is in beta, and major specification changes may occur.
- **powershiori**<br>
  A SHIORI/3.0 SHIORI written entirely in PowerShell. It is compiled into a native DLL with ps12exe, and dictionaries can be written directly in PowerShell in `.dic.ps1` files.

| バナー | Site | Description |
|---|---|---|
| [![No image](../assets/banners/nobanner.png)](https://github.com/kanadelab/aosora-shiori/wiki) | **aosora Wiki**<br><https://github.com/kanadelab/aosora-shiori/wiki> | Documentation for aosora. The repository is at <https://github.com/kanadelab/aosora-shiori>. |
| [![No image](../assets/banners/nobanner.png)](https://ekicyou.github.io/pasta/) | **Pasta Manual**<br><https://ekicyou.github.io/pasta/> | Documentation for Pasta. The repository is at <https://github.com/ekicyou/pasta>. |
| [![No image](../assets/banners/nobanner.png)](https://mizuki-yura.github.io/minato/) | **Minato Documentation**<br><https://mizuki-yura.github.io/minato/> | Documentation for Minato. The repository is at <https://github.com/mizuki-yura/minato>. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/ukatech/powershiori) | **powershiori**<br><https://github.com/ukatech/powershiori> | The powershiori repository. |

### Misaka

Misaka is a SHIORI designed by the creator of the original Ukagaka (MATERIA).<br>
It shares a design philosophy with Satori: it provides common ghost features out of the box, without requiring you to implement them yourself.<br>
It does not do quite as much for you as Satori, but its balanced selection of features makes it relatively easy to understand.

If you are starting ghost development now, a drawback compared with Satori and others is that Misaka is no longer in development, but it still works without major issues.

## Resources, programs, and tools

| バナー | Site | Description |
|---|---|---|
| [![freeshell wiki](../assets/banners/freeshellwiki.png)](https://wikiwiki.jp/feeshell/) | **freeshell wiki**<br><https://wikiwiki.jp/feeshell/> | A wiki collecting free shells.<br>Visit here if you are looking for shell resources you can use for free. |
| [![Maintenance Team: The Maintenance Shop](../assets/banners/maintenance.png)](https://ukatech.shillest.net/) | **Ukagaka Tech Team**<br><https://ukatech.shillest.net/> | The site of a team that develops and maintains SHIORI and tools used with Ukagaka baseware.<br>Downloads and information from its predecessor, the Maintenance Team (<http://ms.shillest.net/>), are being moved here over time. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/ukatech/ghostdist) | **GhostDist**<br><https://github.com/ukatech/ghostdist> | A Windows tool that automates the generation of ghost network update files, NAR creation, and FTP uploads. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/ukatech/SSPBundleTool) | **SSPBundleTool**<br><https://github.com/ukatech/SSPBundleTool> | A Windows tool that bundles `initial_install.nar` with the self-extracting version of SSP to create a version of SSP bundled with a ghost. |
| [![No image](../assets/banners/nobanner.png)](https://ukatech.shillest.net/jsstp-lib/) | **jsstp-lib**<br><https://ukatech.shillest.net/jsstp-lib/> | A JavaScript library for communicating with ghosts via SSTP from web pages or Node.js. |
| [![No image](../assets/banners/nobanner.png)](https://ukatech.shillest.net/metainfo-standard/) | **metainfo-standard**<br><https://ukatech.shillest.net/metainfo-standard/> | A common standard for describing ghost information, such as preview images and links. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/ukatech/csaori) | **CSAORI**<br><https://github.com/ukatech/csaori> | A base library for creating SAORI and plugins in C++. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/tama) | **Tama**<br><https://github.com/YAYA-shiori/tama> | A debugging and console tool for YAYA. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/YAYA-shiori/yaya-as-saori) | **YAYA as SAORI**<br><https://github.com/YAYA-shiori/yaya-as-saori> | A module for calling YAYA as a SAORI. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/ukatech/ssp-i18n) | **ssp-i18n**<br><https://github.com/ukatech/ssp-i18n> | Multilingual resources for SSP. This project maintains language packs for English, Chinese (simplified and traditional), and Korean. |
| [![No image](../assets/banners/nobanner.png)](https://github.com/ukatech/ukagaka-developer) | **ukagaka-developer**<br><https://github.com/ukatech/ukagaka-developer> | A skill for creating and fixing YAYA and Satori ghosts with AI, testing them in SSP, and distributing them. It can be installed as a plugin in Claude Code. |

## Other

| バナー | Site | Description |
|---|---|---|
| [![No image](../assets/banners/nobanner.png)](http://ukadev.shillest.net/) | **Ukagaka Development Information Search**<br><http://ukadev.shillest.net/> | A search form that searches multiple sites containing Ukagaka development information at once.<br>When looking for something, try searching here as well as using a regular search engine to improve your chances of finding it. |
| [![No image](../assets/banners/nobanner.png)](http://ghosttown.mikage.jp/cgi-bin/check/gd_checker.cgi) | **Name Collision Checker**<br><http://ghosttown.mikage.jp/cgi-bin/check/gd_checker.cgi> | If a ghost's name or folder name duplicates another ghost's, it can cause problems, such as sending communication to the wrong ghost.<br>This tool searches a database for the text you enter and tells you if it matches an existing entry.<br>However, the database sources are old and do not include recent ghosts. Even if no match is found here, you should still be careful. |
| [![If you distribute a ghost](../assets/banners/specwiki.png)](https://emily.shillest.net/specwiki/index.php?%E7%A5%9E%E5%A4%9C%E3%81%BF%E3%82%85%E3%82%93%2F%E3%82%B4%E3%83%BC%E3%82%B9%E3%83%88%E9%85%8D%E5%B8%83%E3%81%99%E3%82%8B%E3%81%AA%E3%82%89) | **If You Distribute a Ghost (on Dadabe Wiki)**<br><https://emily.shillest.net/specwiki/index.php?%E7%A5%9E%E5%A4%9C%E3%81%BF%E3%82%85%E3%82%93%2F%E3%82%B4%E3%83%BC%E3%82%B9%E3%83%88%E9%85%8D%E5%B8%83%E3%81%99%E3%82%8B%E3%81%AA%E3%82%89> | An article collecting information about free web hosting.<br>One of the great features of ghosts is their network update capability.<br>Free hosting is a valuable way to obtain the server needed to provide it.<br>However, some services may not be suitable for distributing content such as ghosts, so you will need to investigate your options.<br>This article can be a great help.<br>If you know of information not included here, contributing it could help many people. |
