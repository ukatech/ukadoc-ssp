# Developer FAQ

These are frequently asked questions for developers.<br>
They may provide some hints when you're unsure how to handle a bug report.<br>
However, they don't cover details specific to each ghost's SHIORI, so please refer to the guides for each SHIORI in the [Developer links](links.md).

- [Questions about development basics](#開発の基本についての質問)
- [Questions about bugs](#バグについての質問)

## Questions about development basics

### Q: I want to make a ghost! Where should I start?

**A1:** Once you have a general idea of the ghost you want to make, you'll need to start by preparing two things.

One is a shell, a set of character images. You can either draw it yourself or have someone else draw it for you.<br>
If you're making one yourself, refer to the “Creating a Shell” section of UKADOC in the [Developer links](links.md#仕様書リファレンス).<br>
Otherwise, there are shells available for anyone to use, known as “free shells.”<br>
The “freeshell wiki” in the [Developer links](links.md#素材プログラムツール配布元) is a useful place to look for free shells.

The other thing you'll need is a SHIORI, which forms the core of the ghost.<br>
Your choice of SHIORI completely changes how you create the ghost's brain: the part that determines when and how it talks and moves.<br>
The [Developer links](links.md#shiori) describe some of the most common SHIORI implementations.<br>
Use that information to choose one that suits you and your ghost.

Once you have a shell and a SHIORI, you can finally start creating your ghost, but almost everything from this point on depends on your choice of SHIORI.<br>
It's a good idea to start by reading websites that explain how to use your chosen SHIORI.<br>
We've included as many of these sites as possible in the [Developer links](links.md#shiori).

### Q: How do I publish a ghost?

**A1:** If you don't need to give your ghost a network update feature, the process is simple.<br>
All you need to do is package your ghost's files as a NAR (or ZIP) and make it available for download.<br>
You can create a NAR (or ZIP) in SSP's [Explorer](../functions/explorer/menu.md) by selecting the ghost and choosing “Create NAR.”<br>
You can publish it using an online storage service such as Dropbox, Google Drive, or OneDrive, or an upload service listed in the [Links](../about/links.md#各種追加データを探す). If you attach the NAR to a GitHub release, you can also have it included in the “偽SoSiReMi” listing.<br>
Some settings and files are required; for details, read the “Creating Distribution Files” page in UKADOC, found in the [Developer links](links.md#仕様書リファレンス).

However, if you intend to support network updates, you'll also need to prepare a server, either in addition to or instead of the above.<br>
You can use a hosting service of the kind normally used to publish a personal website.<br>
However, depending on its configuration and terms of service, a server may not be suitable for publishing a ghost.<br>
Look at what servers other ghost authors use, or consult the “ゴースト配布するなら” article in the [Developer links](links.md#その他).

Once you have a server, all that's left is to upload your ghost's files to it.<br>
As with a regular website, files are normally uploaded using FTP.<br>
For details, read the “Supporting Network Updates” page in UKADOC, found in the [Developer links](links.md#仕様書リファレンス).<br>
If you're not sure how to upload files to a server using FTP, try searching for “publish a website.”

In addition to ordinary FTP software, you can use “GhostDist,” found in the [Developer links](links.md#素材プログラムツール配布元), to avoid some of the work and problems involved in uploading a ghost.<br>
GhostDist is a Windows tool that automates the generation of network update files, NAR creation, and FTP uploads. Initial setup takes a little work, but it's worth trying.

### Q: Can I distribute my ghost bundled with SSP?

**A1:** This isn't prohibited, but it's not recommended because of the many technical issues involved.<br>
If you do need to distribute them together, place a NAR file named `initial_install.nar` in the SSP folder, and it will be installed without confirmation when SSP starts. See [Startup options](../functions/option.md) for details.<br>
You can automate the process of bundling `initial_install.nar` with the self-extracting version of SSP using “SSPBundleTool,” found in the [Developer links](links.md#素材プログラムツール配布元).

### Q: How can I promote the content I've created?

**A1:** Consider registering it with “Disc-2,” “ghost-log,” “うかフィード,” or “Ghost Captor Sakura,” all listed in the [Links](../about/links.md). If you have time, try “GHOST TOWN” too.<br>
The “回覧板” also has threads where promotion is allowed. You may get the quickest response using the “#ukagaka” or “#伺か” tags on X or Mastodon.

### Q: Where is the official SSP reference?

**A1:** It's “UKADOC,” at the top of the [Developer links](links.md).

### Q: I've looked into development, but there are things I still don't understand. Is there somewhere I can ask for help?

**A1:** If you ask on “伺かのDiscord,” listed in the [Links](../about/links.md#コミュニティなど), or use the “#ukagaka” or “#伺か” tags on X or Mastodon, someone will likely appear to help (sometimes enthusiastically enough to surround you, but please don't be alarmed).<br>
You can also use “伺か開発情報検索” in the [Developer links](links.md#その他) to search for development information.

## Questions about bugs

### Q: Lots of messages appear in the error log. Can I ignore them?

**A1:** It depends. See the [Script log](scriptlog.md#エラーログ) page for details.

### Q: I'm getting an MD5 mismatch error, and the network update isn't working.

**A1:** Did you change any of the files being updated after creating the update files (updates2.dau/updates.txt)?<br>
Also, did you transfer the update files in ASCII mode when uploading them via FTP?<br>
“GhostDist,” found in the [Developer links](links.md#素材プログラムツール配布元), can help prevent mistakes like these.<br>
You can check the state of the uploaded files using “[Update Full Check](palette.md#開く実行)” in the developer palette.

**A2:** Your server's configuration may be causing uploaded files to be modified.<br>
For example, some free web hosting services may even forcibly insert advertisements into text files.
