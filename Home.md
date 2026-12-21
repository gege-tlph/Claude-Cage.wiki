# Cage lite 使用教程

Cage lite 是 [Claude Cage](https://github.com/Lee-xeo/Claude-Cage) 的独立分支，只发布 Windows 版。它在你的电脑上用 QEMU 运行一台 Debian 13 虚拟机（下称“环境”）：Claude Code、Claude Desktop 和浏览器都在环境里运行，网络经你自己的代理出去，项目只共享你打开的文件夹。

![工作台](https://raw.githubusercontent.com/gege-tlph/Claude-Cage/main/assets/readme/workbench-zh.png)

## 按顺序看

1. [安装](安装)
2. [首次启动与代理](首次启动与代理)
3. [项目与终端](项目与终端)
4. [Claude 账号](Claude账号)
5. [浏览器与 Claude Desktop](浏览器与Desktop)
6. [网络与外网闸门](网络与外网闸门)
7. [插件](插件)
8. [设置、更新与卸载](设置更新与卸载)
9. [常见问题](常见问题)
10. [Cage lite 的改进](Cage-lite的改进)
11. [企业定制功能：Ferry（内部，暂不开放）](企业定制功能-Ferry)

## 先知道这几件事

- Cage lite 不提供代理，也不提供 Claude 账号，要自备。
- 环境里的所有对外连接都经你导入的代理出去，没有直连回退；外网要等联网检查全部通过才放行。
- 共享的项目文件夹就是 Windows 上的原文件：在环境里改、删，Windows 上同步变化，Git 操作也一样。
- 界面只有简体中文和英文。

下载、各版本的改动和已知问题：[Releases](https://github.com/gege-tlph/Claude-Cage/releases) 和仓库里的 [docs/releases](https://github.com/gege-tlph/Claude-Cage/tree/main/docs/releases)。
