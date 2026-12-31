# GES2953 COCKPIT

[English](README.en.md) · [安装与升级](INSTALL.md)

《星际公民》Windows x64 座舱仪表盘。把飞船仪表放到第二块屏幕、手机或平板上，也可以离线试排布局。

**稳定版 6.2.4**　[国内下载 · CNB](https://cnb.cool/GESLEE9933/GES2953-COCKPIT/-/releases) · [GitHub 下载安装包](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/download/windows-stable-v6.2.4/GES2953-COCKPIT-6.2.4-Setup-x64.exe) · [本版日志与校验值](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v6.2.4)

已安装的用户可在启动器或仪表盘打开「在线更新」，保存编辑后选择「立即更新并重启」。

## 6.2.4 更新要点

- 快速停止再启动时，新连接不再被上一次断开操作关闭。仪表盘打开失败后可直接重试。
- 在星图未覆盖的星系，完整记录起跳后，电脑和副屏都能显示进度，油耗读数可靠时可估算到站余油。
- 减少历史曲线的内存占用和隐藏面板的重绘。断线时不再把缺失读数显示成零。
- 换座或更换同型号舰船后，配船小窗会清除旧试算。修复切换档案或资料库后仍能沿用旧选站的问题。
- 货单替换后会重新核对采购。修复切服后漏记游戏事件、撤销采购和保存航次记录时的异常。
- 手机配对页按需加载仪表，减少首次下载量。切换模式或撤销授权后，延迟返回的 USB 状态不会覆盖当前页面。
- 换档或切换语音输入时取消旧请求，打断朗读时清除悬浮字幕。问答时减少重复解析货单，桌宠隐藏后释放部分绘图内存。
- 改善断点续传，磁盘空间不足时保留已验证的安装包。6.2.x 可增量更新，无法复用时自动下载整包。6.1.1 及更早版本需完整下载。

**历次稳定版日志**　[6.2.4](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v6.2.4) · [6.2.3](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v6.2.3) · [6.2.2](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v6.2.2) · [6.2.1](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v6.2.1) · [6.2.0](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v6.2.0) · [6.1.1](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v6.1.1) · [6.1.0](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v6.1.0) · [6.0.2](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v6.0.2) · [6.0.1](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v6.0.1) · [6.0.0](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v6.0.0) · [5.0.8](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.8) · [5.0.7](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.7) · [5.0.6](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.6) · [5.0.5](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.5) · [5.0.4](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.4) · [5.0.1](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.1) · [5.0.0](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.0) · [3.1.1](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v3.1.1) · [3.1.0](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v3.1.0) · [3.0.0](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v3.0.0) · [2.2.0](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v2.2.0) · [2.0.2](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.2) · [2.0.1](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.1) · [2.0.0](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.0) · [1.8.0](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v1.8.0) · [1.7.1](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v1.7.1) · [1.6.0](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v1.6.0) · [1.4.2](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.2) · [1.4.1](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.1) · [1.4.0](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.0) · [1.3.0](https://github.com/LEEziming2953/GES2953-COCKPIT/releases/tag/windows-stable-v1.3.0)

## 快速上手

- **多屏画布**　把仪表拖到目标屏幕，在编辑器按 F1 查看图文教程。
- **离线预览**　无需启动游戏即可预览正常飞行、战斗受损、量子航行和紧急报警。预览不会发送指令。
- **移动副屏**　用手机或平板扫码，在浏览器打开，无需安装应用。在电脑上确认只读或完整船控，之后可调整或撤销授权。
- **语音与外设**　可选艾希的卡通、经典声线或自定义语音，支持妙联宝 MiraBox 和 Elgato Stream Deck 配套插件。

请下载以 Setup-x64.exe 结尾的安装包。平台自动生成的「Source code」压缩包只包含本发行仓库的说明和更新清单，不含客户端源码。请勿在公开页面提交口令、日志或个人配置。

本项目是银河探索协会制作的非官方免费工具，与 Cloud Imperium Games 或 Roberts Space Industries 无隶属关系。仅限非商业使用。许可及第三方声明随安装包提供。遥测用于仪表显示，开启副屏后可发送到配对设备。设置保存在本机，卸载时可选择清除。游戏连接需要本地遥测服务，模拟数据仅供预览。

## 隐私与统计

正式联网版对新装和旧版升级用户分别默认开启一次使用统计和错误与崩溃报告。可在「全局设置 → 隐私与统计」分别开关，关闭任一项后，后续升级不会自动重新开启该项。开启后，启动器将所选数据发送到第三方 PostHog Cloud 美国服务器（us.i.posthog.com），供 GES2953 团队分析。

- 使用统计包含运行与页面停留时长、功能和组件使用情况、配装操作请求、显示端类型、配对结果、语音包起播次数、更新结果与复用量。其他语音包合并计数，不发送自定义名称、搜索词或配对码。
- 错误与崩溃报告帮助定位故障，包括模块、事件类型、错误码和次数。上次未正常退出和程序异常标记分开计数，不含日志原文或堆栈。

每项使用独立随机 ID，附软件版本、运行环境和统计时间。每次启动后，使用统计在开启 15 分钟后首次发送，此后每 24 小时一次。错误报告每 15 分钟检查一次，有数据才发送。正常退出或关机时也会尝试发送，不等待网络。待发数据只在内存中汇总，发送失败即丢弃。可预览或一键清除全部待发数据，清除后已开启的项目重新累计。最近一次尝试的时间和结果保存在本机，关闭对应开关时清除。接收方可见连接 IP，项目设置为不将 IP 存入事件。关闭后立即停止该项上报，清除待发数据和 ID，已送达的数据无法撤回。可在同一页展开「数据如何发送」查看流程和示例。

诊断页的手动反馈独立于以上两个开关。只有点击“提交反馈”才将填写的文字、版本号和一次性随机标识发往 PostHog 美国服务器。请勿填写个人信息。离线版只支持复制。

支持和隐私联络入口为 https://github.com/LEEziming2953/GES2953-COCKPIT/issues 。公开留言仅请求联系，勿提交个人资料、设备序列号、配对码、游戏口令或日志。
