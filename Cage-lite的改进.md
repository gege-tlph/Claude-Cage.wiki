# Cage lite 的改进

下面这些是 Cage lite 主线自己做的。截图里的出口 IP 都已打码。

## 原生指纹和显卡

在环境浏览器里打开 [ip.net.coffee/claude](https://ip.net.coffee/claude/)，「设备信息」一栏读到的是：

![环境浏览器里的设备信息](https://raw.githubusercontent.com/gege-tlph/Claude-Cage/main/assets/readme/browser-fingerprint-zh.png)

- **时区、语言**：跟随出口（图中出口在马尼拉，所以是 `Asia/Manila`、`en-PH`），站点判定为「时区一致」「语言一致」。
- **系统与浏览器**：环境里真实运行的 Linux 版 Chrome。
- **WebGL 渲染器**：这台电脑显卡的真实厂商和型号，写法和 Linux 驱动一致（NVIDIA 带 `/PCIe/SSE2`），OpenGL 4.5。不是软件渲染的名字，也不是一串驱动层的名字。
- **Canvas / WebGL 指纹**：由真实显卡画出来。
- **DNS、WebRTC**：站点显示「未检测到泄露」。

再用一个检测「Claude 中国用户」的网页扫一次，结果是低风险：

![检测结果：低风险](https://raw.githubusercontent.com/gege-tlph/Claude-Cage/main/assets/wiki/fingerprint-scan-zh.png)

## 显卡加速的画面（0.3.3 起）

浏览器、Claude Desktop 和账号浏览器的画面直接显示在窗口里，不再经画面连接传过来。

- 默认用这台电脑的显卡绘制：先 Vulkan，Intel 核显先 Direct3D 12，都不行就由处理器绘制，画面同样直接显示。
- 帧率跟屏幕刷新率走，没有操作时自动降帧。
- 底栏的闪电表示在用显卡加速，点开能看到显卡、渲染方式和刷新率。
- 开关在「设置 › 通用 › GPU 加速」，重启环境后生效。

![底栏的 GPU 加速弹窗](https://raw.githubusercontent.com/gege-tlph/Claude-Cage/main/assets/wiki/gpu-popup-zh.png)

## 真实的处理器（0.3.3 起）

Windows 上，环境用这台电脑的处理器型号，带 AVX、AVX2、AVX-512 等指令，环境里的软件能直接用上。环境里看到的处理器名称取同款芯片的另一个型号名，随环境保存；首次启动出问题时，自动换兼容型号再试。

## 网络

- **UDP 经出口节点**（0.3.4 起）：HTTP/3、QUIC 可用，数据报只从出口发出；每个账号可以用自己出口的 UDP。见[网络与外网闸门](网络与外网闸门)。
- **更多导入格式**：AmneziaWG（1.5/2/3）和 WireGuard 的 `.conf`、Quantumult X 的 VLESS WebSocket 节点、Shadowrocket 的 `socks://` 分享链接。
- **每个账号自己的浏览器和出口**：见 [Claude 账号](Claude账号)。

## 环境和项目

- **启动更快**：测试环境上从点击到可用，由约 80 秒降到 41–54 秒；0.3.5 从虚拟机启动到浏览器可用，再由 41 秒降到约 35 秒。
- **共享项目里的符号链接和执行权限**（0.3.4 起）：`npm`、`pnpm`、`uv`、`git` 都能建链接，`chmod +x` 重开环境后仍有效。
- **环境自己重启时自动拉起**（0.3.4 起）：10 分钟内最多 3 次，之后留给你手动启动。
- **插件带桌面应用**：Codex、Antigravity、Google Chrome、Firefox 这类应用装进环境，见[插件](插件)。
- **把账号搬到另一台电脑**（0.3.5 起）：见[插件](插件)里的“容器迁移”。
- **项目文件夹可以随时改名、移动、删除**（0.3.5 起）：不用先移除项目，放回原处后点“重新连接项目”。

## 更省内存和处理器

- 环境内存设为自动时，按实际压力回收；0.3.4 起算目标时把内核启动留出的内存也算进去，按 256 MiB 取整。
- 画面连接长时间开着，窗口（WebView2）的内存不再一直涨。
- 终端大量输出时，历史缓冲在一块固定内存里滑动，不再反复分配。
- 单独运行的账号浏览器，最后一个查看者离开 0.5 秒后自动最小化，不再在后台一直绘制（测试环境上一个核从 40–50% 降到 0–6%）。
- 环境空闲、窗口最小化时，占用从一个处理器核心的 32% 降到 20%；窗口最小化满 5 分钟后，浏览器不再继续画有动画的网页（0.3.5 起，测试电脑上的数字）。
- 基础模板压缩保留，从 5.7 GB 降到 3.3 GB；旧安装包自动清理（0.3.5 起）。
- 内存选自动时，电脑可用物理内存低于 3 GiB 也照常启动（0.3.3 起）。
- 「设置 › 环境与恢复」实时显示 CPU、内存、硬盘和本机占用：

![设置 › 环境与恢复](https://raw.githubusercontent.com/gege-tlph/Claude-Cage/main/assets/wiki/settings-env-zh.png)

## 更清爽、更好用的界面

- 页面和设置菜单整体重做（0.3.0 起），设置分成通用、外观、通知、远程连接、网络与代理、时区与语言、环境与恢复、关于等页。
- 点按钮弹出的菜单都浮在按钮下面，一次只开一个，不撑开页面。
- 点开的页面立刻切过去，等待时盖一层遮罩；等待中离开页面，成败都不会把你切回来，侧栏那一行标出处理中或打开失败。
- 收起的侧栏，鼠标停在“展开侧栏”上会浮出来，移开就隐藏，页面大小不变；会话等待确认或已完成时有圆点（0.3.5 起）。
- 状态栏只提醒跨页面的状态；界面上只写名称和状态，不放说明文字。
- 浅色、深色和跟随系统，可以自定义配色并导入导出主题：

![设置 › 外观](https://raw.githubusercontent.com/gege-tlph/Claude-Cage/main/assets/wiki/settings-appearance-zh.png)

## 出错时说清楚在哪一步、看哪个日志

- 安装或更新途中断电、被结束，之后双击图标就能恢复（0.3.5 起）。
- 失败卡片分三部分写：哪一步失败、什么原因、保留了什么，带「重新打开」和「关闭」。
- 原因里指出日志位置：私有目录里的 `control.log`、`cloud-host/setup.log`、hostagent 日志、代理日志。
- 底栏有操作日志；运行中意外退出时，被系统以内存不足关闭写环境内存，崩溃写退出码或信号（137 写作「信号 9」）。
- 「设置 › 关于」可以导出诊断包，路径和邮箱会遮盖；日志等级在同一页调整：

![设置 › 关于](https://raw.githubusercontent.com/gege-tlph/Claude-Cage/main/assets/wiki/settings-about-zh.png)

## 修了很多 bug

每个版本的修复和变更逐条写在 [docs/releases](https://github.com/gege-tlph/Claude-Cage/tree/main/docs/releases)（0.3.2 到 0.3.5 每版一百多条），还没修的单独列在「已知问题」里。
