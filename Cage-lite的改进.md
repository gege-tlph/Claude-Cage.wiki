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

## 真实的处理器（0.3.3 起）

Windows 上，环境用这台电脑的处理器型号，带 AVX、AVX2、AVX-512 等指令，环境里的软件能直接用上。环境里看到的处理器名称取同款芯片的另一个型号名，随环境保存；首次启动出问题时，自动换兼容型号再试。

## 网络

- **UDP 经出口节点**（0.3.4 起）：HTTP/3、QUIC 可用，数据报只从出口发出；每个账号可以用自己出口的 UDP。见[网络与外网闸门](网络与外网闸门)。
- **更多导入格式**：AmneziaWG（1.5/2/3）和 WireGuard 的 `.conf`、Quantumult X 的 VLESS WebSocket 节点、Shadowrocket 的 `socks://` 分享链接。
- **每个账号自己的浏览器和出口**：见 [Claude 账号](Claude账号)。

## 环境和项目

- **启动更快**：测试环境上从点击到可用，由约 80 秒降到 41–54 秒。
- **共享项目里的符号链接和执行权限**（0.3.4 起）：`npm`、`pnpm`、`uv`、`git` 都能建链接，`chmod +x` 重开环境后仍有效。
- **环境自己重启时自动拉起**（0.3.4 起）：10 分钟内最多 3 次，之后留给你手动启动。
- **插件带桌面应用**：Codex、Antigravity 这类应用装进环境，见[插件](插件)。
