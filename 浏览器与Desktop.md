# 浏览器与 Claude Desktop

## 环境浏览器

侧栏“浏览器”是环境里的 Chromium。网页的地址栏里 `localhost` 指环境自己，可以预览在终端里启动的开发服务。

- 出口、时区和语言都跟着当前出口走，网页看到的是出口的 IP 和地区。时区与语言在“设置 › 时区与语言”里调整。
- 提交登录表单后，工具区会提示保存密码；确认网站登录成功后再保存。已保存的在“设置 › 密码保险箱”里管理，查看或复制密码需要再次输入 Cage 密码。验证码、PIN 和卡号字段不会当作密码。
- 下载在侧栏“下载”里，可以打开文件、在资源管理器里显示或另存为。

![环境浏览器里的设备信息](https://raw.githubusercontent.com/gege-tlph/Claude-Cage/main/assets/readme/browser-fingerprint-zh.png)

*0.3.4 测试版：时区、语言跟随出口，WebGL 渲染器是真实显卡。更多见[Cage lite 的改进](Cage-lite的改进)。*

## Claude Desktop

![Claude Desktop](https://raw.githubusercontent.com/gege-tlph/Claude-Cage/main/assets/readme/claude-desktop-zh.png)

*0.3.4 测试版，出口在马尼拉、环境语言是 en-PH，所以 Desktop 显示英文。*

没启动时侧栏的 Desktop 页是这样，写着有无新版本，点“打开”启动、“管理”进入修复和数据管理：

![Claude Desktop 启动页](https://raw.githubusercontent.com/gege-tlph/Claude-Cage/main/assets/wiki/desktop-launch-zh.png)

侧栏的“Claude Desktop”第一次点“下载并安装”，从 Anthropic 官方源装进环境。装好后：

- “打开”启动它；“管理”里有“修复”“检查更新”“数据管理”“卸载”。
- 鼠标移到侧栏的 Desktop 行点关闭按钮可以释放它占的资源，登录数据保留。
- 可以为不同账号建多个 Desktop，在标题栏用“向右拆分”左右并排。

## 画面与 GPU 加速

Windows 上，浏览器、Claude Desktop 和插件桌面应用的画面直接显示在 Cage lite 窗口里。

- “设置 › 通用 › GPU 加速”默认打开，重启环境后生效。用到时底栏显示白色闪电，点开能看到显卡、渲染方式和刷新率。没有可用硬件显卡时这项置灰。

![底栏的 GPU 加速弹窗](https://raw.githubusercontent.com/gege-tlph/Claude-Cage/main/assets/wiki/gpu-popup-zh.png)

- 画面帧率跟着屏幕刷新率走，一段时间没有操作会降帧省电。
- “设置 › 通用”里的“优先流畅”在 GPU 加速开着时关闭且不可改；关掉 GPU 加速后才能更改。
- 文字大小用 `Ctrl` + `+`、`-`、`0` 缩放，不用重启。

## 打不开时

账号浏览器、Desktop 和插件应用打不开，页面里会出现一张失败卡片，写明哪一步失败、原因，带“重新打开”和“关闭”。环境运行中被系统因内存不足关掉，也会写在这张卡片上。

下一步：[网络与外网闸门](网络与外网闸门)
