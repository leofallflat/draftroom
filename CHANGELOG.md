# 更新日志

<b>简体中文</b> · <a href="CHANGELOG.en.md">English</a>

## 1.1.0 · 2026-12-31

**新功能**

- 自动更新。有新版本时，一沓会在后台下载，下次打开就是新版本。不想自动更新，可以在「一沓」（Mac）或「帮助」（Windows）菜单里取消勾选「自动更新」。
- Windows 版改成了安装程序，双击就能装。装好以后，双击 `.draftroom` 项目包就能打开。
- 连线可以设颜色。点一下线，在弹出的工具条里选。
- 小地图会标出窗口里正在看的部分。选中文字时，状态栏会显示选中的字数。

**保存**

- 项目文件夹被移走，或者文件损坏时，写过的内容也能找回来。
- 正文会保留以前的版本，放在项目文件夹的 `backups` 里。

**修复**

- 界面出错时，窗口会变成空白。
- 换到小一点的屏幕上打开时，窗口有一部分会在屏幕外面。
- Windows：文件正被同步或杀毒软件占用时，会提示保存失败。
- 另外修复了一些 bug，优化了使用体验。

1.0.1 和 1.0.0 还不能自动更新，这次需要自己下载安装。之前的设置会自动沿用。

下载：[Mac](https://github.com/leofallflat/draftroom/releases/download/v1.1.0/Draftroom-1.1.0.dmg) · [Windows](https://github.com/leofallflat/draftroom/releases/download/v1.1.0/Draftroom-1.1.0-win-x64.exe)

## 1.0.1 · 2026-12-29

强烈建议大家下载 1.0.1 版。从这一版起，有新版本时一沓会提醒你。1.0.0 没有这个功能。

**编辑窗格**

一位 Windows 用户建议，整理画布上的方块时，能不能让编辑窗格别总是弹出来。

现在收起窗格后，单击方块只会选中它。下次打开一沓，窗格仍然是收起的。

- 双击标题或摘要，可以直接在方块上修改。
- 双击方块的其他地方，可以打开窗格写正文。再双击一次就能收起窗格。
- 打开和收起窗格也可以用快捷键 `⌘J`（Windows 是 `Ctrl+J`）。

<p align="center">
  <img src="https://leofallflat.github.io/draftroom/assets/news/1.0.1-pane-zh.png?v=2" alt="1.0.1：编辑窗格可以保持收起" width="100%">
</p>

**新版本提醒**

直接下载的 Mac 和 Windows 版会在启动时到 GitHub 检查更新，每天最多一次。点状态栏里的提醒可以打开下载页。软件不会自动下载或安装更新。

一沓只查版本号，不上传你的任何信息。如果完全不想联网，在「一沓」（Mac）或「帮助」（Windows）菜单里取消勾选「自动检查更新」。需要时可以点同一个菜单里的「检查更新…」。

以后上架的 Mac App Store 版由 App Store 负责更新。

**修复**

- 双击方块有时会多出一个空方块，或打开旁边的方块。
- 在方块上改标题或摘要时，点击文字会弹出窗格。
- 窗格收起时，选了另一个方块，大纲里高亮的还是原来那个。
- 英文界面下，窗口底部的提示换行时会截断单词。

下载：[Mac](https://github.com/leofallflat/draftroom/releases/download/v1.0.1/Draftroom-1.0.1.dmg) · [Windows（预览）](https://github.com/leofallflat/draftroom/releases/download/v1.0.1/Draftroom-1.0.1-win-x64.zip)

## 1.0.0 · 2026-12-28

第一个版本：画布、编辑窗格、顺读、大纲、导出、自动保存，浅色、护眼、深色三种外观，简体中文和英文界面。

下载：[Mac](https://github.com/leofallflat/draftroom/releases/download/v1.0.0/Draftroom-1.0.0.dmg) · [Windows（预览）](https://github.com/leofallflat/draftroom/releases/download/v1.0.0/Draftroom-1.0.0-win-x64.zip)
