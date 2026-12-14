<p align="center">
  <img src="https://raw.githubusercontent.com/CaicoLeung/dragonfly-rime-landing/main/docs/app-icon.png" alt="蜻蜓输入法 App 图标" width="128" height="128">
</p>

<h1 align="center">蜻蜓输入法 · Dragonfly</h1>

<p align="center">为 iPhone 与 iPad 打造的本地离线 Rime 中文输入法。<br>顺手的全拼、双拼与九宫格，装好方案包就能离线打字。</p>

<p align="center">
  <a href="https://caicoleung.github.io/dragonfly-rime-landing/">官网</a> ·
  <a href="#特性">特性</a> ·
  <a href="#隐私">隐私</a> ·
  <a href="#反馈问题">反馈问题</a> ·
  <a href="#许可与致谢">许可与致谢</a>
</p>

<img src="https://raw.githubusercontent.com/CaicoLeung/dragonfly-rime-landing/main/docs/hero.png" alt="蜻蜓输入法主 App 与蜻蜓主题键盘" width="100%">

## 蜻蜓是什么

蜻蜓把开源的 [Rime](https://rime.im) 输入法引擎搬进了 iOS 键盘。librime 引擎直接跑在键盘扩展进程里——没有服务端、没有进程间通信，词库装到设备上之后，打字、选词都在本地完成，断网也能用，也不需要开启「允许完全访问」。

它由两部分组成：

- **键盘**：日常打字的地方。26 键全拼与多种双拼、iPhone 九宫格全拼，以及贴合 iOS 原生手感的按键反馈。
- **主 App**：选方案包、切输入方式、调键盘样式。第一次用跟着引导走完，之后基本不用再打开。

## 特性

**装好就能打，不用碰配置文件。**
雾凇拼音、白霜拼音、万象拼音这些热门方案包，在主 App 里挑一个安装就行。想换输入方式时点一下切换，不用自己折腾 YAML。

**电脑上怎么打，手机上就怎么打。**
26 键支持自然码、小鹤、微软、搜狗、智能 ABC 等多种双拼，组码原样显示；单手时换成 iPhone 九宫格全拼。两种布局各记各的设置，互不干扰。

**离线，而且是认真的。**
词库下载完成后，键盘完全在设备本地运行。基础打字不要求「允许完全访问」——触感反馈、按键音这些可选功能才需要，开不开由你决定。

**像原生键盘一样顺手。**
蜻蜓主题随系统切换浅色与深色，键帽比例、候选高亮和划动符号提示都按 iOS 的手感调过。按下去有回弹，选词有反馈。

**按你的习惯来。**
26 键字母键的上划、下划符号可以整套换：内置微信、搜狗、百度等预设，也内置了给 Markdown 和终端用的方案。想自己写？方案文件就是普通的 YAML。

## 隐私

- 输入内容不出设备：不收集、不上传按键、候选与组码。
- 「允许完全访问」可选，**不开也能完整打字**。开启后目前只用于：按键触感反馈、按键音、跨会话保存学到的词。
- 联网只发生在两件事上：下载方案包与语法模型、检查更新。

## 下载

蜻蜓正在准备上架 App Store，支持 iPhone 与 iPad（iOS 16.0 及以上）。上架后这里和[官网](https://caicoleung.github.io/dragonfly-rime-landing/)会第一时间更新下载链接。

## 反馈问题

使用中遇到问题，或者有想要的功能，欢迎到 [Issues](https://github.com/CaicoLeung/dragonfly-app/issues) 告诉我们——这是让蜻蜓越来越好的重要渠道。

提交前：
- 先看 App 内「设置 › 帮助与自检」与「设置 › 其他 App 的兼容问题」，多数常见情况在那里。
- 报 Bug 时附上 App 内「设置 › 反馈问题 › 复制版本信息」复制到的内容（含版本、设备型号、方案包与安装日志，**不含任何输入内容**）。

## 许可与致谢

| 组件 | 许可 |
|---|---|
| librime / librime-lua / librime-octagram | BSD-3-Clause |
| OpenCC | Apache-2.0 |
| KeyboardKit 7.8.0（Hamster 快照） | MIT |
| 雾凇拼音 rime-ice | GPL-3.0 |
| 万象拼音 rime-wanxiang | CC BY 4.0 |
| 语法模型 rime-wanxiang-data | CC BY 4.0 |

## 关于本仓库

这里是蜻蜓的公开门户：问题反馈与发布说明，源码不在此仓库。
