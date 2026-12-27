# GES2953 COCKPIT

[English](README.en.md) · [安装与升级](INSTALL.md)

《星际公民》Windows x64 座舱仪表盘。把飞船仪表放到第二块屏幕、手机或平板上，也可以离线试排布局。

**稳定版 6.1.1**　[国内下载 · CNB](https://cnb.cool/GESLEE9933/GES2953-COCKPIT/-/releases) · [GitHub 下载安装包](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/download/windows-stable-v6.1.1/GES2953-COCKPIT-6.1.1-Setup-x64.exe) · [本版日志与校验值](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v6.1.1)

已安装的用户可在启动器或仪表盘打开「在线更新」，保存编辑后选择「立即更新并重启」。

## 6.1.1 更新要点

- 飞行仪表、护盾等 91 个电脑组件均可单独覆盖在游戏上方。右击组件打开「游戏覆盖设置」。默认关闭，开启后默认鼠标穿透、不透明度 90%。按 Ctrl+Alt+F5 显示或隐藏。旧仪表板仍只覆盖燃料、降落辅助和火力分析，关闭再开启整板覆盖即可扩展到全部组件。
- 组件库按九类整理，可用「油量」「航向」等常用名称搜索。选中已放置的组件可直接定位。固定选择窗会给画布留出空间，组件的外观和告警可以分别设置。
- 配船工作台将挂点和已装装备放在一起，顶部集中显示性能读数和冷却警告。快速换装表对齐 DPS 小数点、变化箭头、单价和安装按钮，可单独更换一个挂点或同步换装。
- 星图可查看下一站、目标偏离和跨星系跳点。往返同一地点时可指定第几次停靠，星图选择不会登记到站或装卸。修复换座后航段中断、副屏量子导航读数缺失和部分航段预计到达时间不显示的问题。
- 本站作业与航次明细可切换查看。点击货名直接定位对应记录，多项停靠可按站展开。精炼工单转为货单后，切到提货站即可登记装货，工单到期仍需手动核实产量。
- 采矿抗性档位改为双列。已有精炼工单时先显示列表，返回时保留录入草稿和筛选。任务页优先展示接取信息和可能奖励，蓝图页优先展示材料和来源。
- 站点商店补充 298 个中文显示名，支持按七类商店筛选。买入、卖出和租赁可分别按价格排序。开启「本站优先」可将作业助手中手选站点的商店置顶。历史价格仅供参考，库存仍需在游戏内确认。
- N4 和 N4 Pro 保留原有十个自动场景，可手动翻到任务追踪、本站作业、站点商店、破岩试算、货舱作业和舰长日志。使用厂商插件的玩家请重新导入随附的 0.1.3 版妙联宝插件。USB 直连无需导入。
- 启动器、Windows 任务栏、窗口和系统托盘统一使用扁平星环标志，最小化后更容易辨认。

**历次稳定版日志**　[6.1.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v6.1.1) · [6.1.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v6.1.0) · [6.0.2](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v6.0.2) · [6.0.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v6.0.1) · [6.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v6.0.0) · [5.0.8](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.8) · [5.0.7](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.7) · [5.0.6](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.6) · [5.0.5](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.5) · [5.0.4](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.4) · [5.0.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.1) · [5.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v5.0.0) · [3.1.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v3.1.1) · [3.1.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v3.1.0) · [3.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v3.0.0) · [2.2.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.2.0) · [2.0.2](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.2) · [2.0.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.1) · [2.0.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v2.0.0) · [1.8.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.8.0) · [1.7.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.7.1) · [1.6.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.6.0) · [1.4.2](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.2) · [1.4.1](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.1) · [1.4.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.4.0) · [1.3.0](https://github.com/liq60072-cmd/GES2953-COCKPIT/releases/tag/windows-stable-v1.3.0)

## 快速上手

- **多屏画布**　把仪表拖到目标屏幕，在编辑器按 F1 查看图文教程。
- **离线预览**　无需启动游戏即可预览正常飞行、战斗受损、量子航行和紧急报警。预览不会发送指令。
- **移动副屏**　用手机或平板扫码，在浏览器打开，无需安装应用。在电脑上确认只读或完整船控，之后可调整或撤销授权。
- **语音与外设**　可选艾希的卡通、经典声线或自定义语音，支持妙联宝 MiraBox 和 Elgato Stream Deck 配套插件。

本仓库仅分发软件和签名更新清单。请勿在公开页面提交口令、日志或个人配置。

本项目是银河探索协会制作的非官方免费工具，与 Cloud Imperium Games 或 Roberts Space Industries 无隶属关系。仅限非商业使用。许可及第三方声明随安装包提供。遥测用于仪表显示，开启副屏后可发送到配对设备。设置保存在本机，卸载时可选择清除。游戏连接需要本地遥测服务，模拟数据仅供预览。

## 隐私与统计

正式联网版对新装和旧版升级用户分别默认开启一次使用统计和错误与崩溃报告。可在「全局设置 → 隐私与统计」分别开关，关闭任一项后，后续升级不会自动重新开启该项。开启后，启动器将所选数据发送到第三方 PostHog Cloud 美国服务器（us.i.posthog.com），供 GES2953 团队分析。

- 使用统计帮助改进常用功能，包括运行时长、功能和组件使用情况、显示端类型及更新结果。
- 错误与崩溃报告帮助定位故障，包括模块、事件类型、错误码和次数。上次未正常退出和程序异常标记分开计数，不含日志原文或堆栈。

每项使用独立随机 ID，附软件版本、运行环境和统计时间。每次启动后，使用统计在开启 15 分钟后首次发送，此后每 24 小时一次。错误报告每 15 分钟检查一次，有数据才发送。正常退出或关机时也会尝试发送，不等待网络。待发数据只在内存中汇总，发送失败即丢弃。可预览或一键清除全部待发数据，清除后已开启的项目重新累计。最近一次尝试的时间和结果保存在本机，关闭对应开关时清除。接收方可见连接 IP，项目设置为不将 IP 存入事件。关闭后立即停止该项上报，清除待发数据和 ID，已送达的数据无法撤回。可在同一页展开「数据如何发送」查看流程和示例。

支持和隐私联络入口为 https://github.com/liq60072-cmd/GES2953-COCKPIT/issues 。公开留言仅请求联系，勿提交个人资料、设备序列号、配对码、游戏口令或日志。
