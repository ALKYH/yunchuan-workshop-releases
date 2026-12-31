<p align="center">
  <a href="https://fastly.jsdelivr.net/gh/ALKYH/yunchuan-workshop-releases@f189be9c2a5c04792620acbd1afbe66aed170073/images/cover.png"><img src="https://cdn.jsdelivr.net/gh/ALKYH/yunchuan-workshop-releases@f189be9c2a5c04792620acbd1afbe66aed170073/images/cover.png" width="100%" alt="云川工坊 · 从一根信号线，到一座电机厂"></a>
</p>

<p align="center">
  <strong>一款在手机和浏览器里接线、试车、改造电机厂的解谜游戏</strong>
</p>

<p align="center">
  <a href="docs/quickstart.pdf"><strong>新手上岗手册 · 9 页图解</strong></a>　·　<a href="https://raw.githubusercontent.com/ALKYH/yunchuan-workshop-releases/main/docs/quickstart.pdf">打开 PDF</a>
  <br>
  <a href="https://yunchuan-workshop.vercel.app/"><strong>▶ 直接开工 · Vercel 网页版</strong></a>　·　<a href="https://yunchuan-workshop.vercel.app/versions/"><strong>选择历史版本</strong></a>
  <br>
  <a href="https://github.com/ALKYH/yunchuan-workshop-releases/releases/tag/v2.4.0"><strong>v2.4.0</strong></a>　·　<a href="https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v2.4.0/yunchuan-2.4.0-ios-selfsigned.ipa"><strong>下载 iOS 版 ↓</strong></a>
 　·　<a href="https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v2.4.0/yunchuan-2.4.0.apk"><strong>下载 Android 版 ↓</strong></a>
  <br>
  <sub><a href="#备用下载">大陆备用下载</a>　·　<a href="#安装与校验">安装与校验</a>
 　·　<a href="https://github.com/ALKYH/yunchuan-workshop-releases/releases">全部版本</a></sub>
</p>

## 今早，渡船停了

往常这时候，你已经在江心了。今天，渡口挂出一块检修牌。等你绕道赶到云川电机厂，老周正站在车间门口等你。

「船上的电机，等着咱这六只线圈。」

小林递给你一只绕松的线圈。翻过昨夜的工票，机号 W1，时间 23:10。再往下一行，张力那一格，空着。

**[v2.4.0 · 接通第一条蓝线](https://yunchuan-workshop.vercel.app/v2.4.0/)**

七幕早班故事约 26 秒。可以暂停、前后翻看，或随时接手试车。已经进过厂？点主页右上角「…」，选「回看早班故事」，不用重开存档。

### 第七拍，谁在报警？

机旁表空了一格，值班室却收到一条「02 号过紧」。小林指着表问老周，刚才连数都没测到，怎么知道线绕紧了？

老周翻出第 2 拍的工票。02 号当时测得 13 N，调节后还有 12 N。现在，沿着那根蓝线追一追。它在哪儿等了这么久？

**听见整座工厂**

- **听一听**　验收时每拍通过会轻响一下，失败时音调下滑，整批达标会有收尾音。想安静试车，点主页右上角的扬声器。
- **查一查**　试车时打开「数据」，选已运行的拍号。在「全厂同拍」点设备，可以从第六章的告警一路查回第一章接好的探头。
- **试一试**　到自由模式打开第 21 单「断网也能值班」，换到 B 批，看看第 7 拍哪些设备还在忙。

### 夜班的烘箱

想试试工业烘箱 PID 温控？在 [v2.2.0 网页版](https://yunchuan-workshop.vercel.app/v2.2.0/) 打开「… → 课程更新」，检查后点「下载并应用」。完成第一章或选择「显示完整界面」后，从学习页进入实验。2.3.0 和 2.4.0 使用新的课程基版，旧在线扩展仅在兼容版本中生效。

### 游玩数据

[2.4.0 网页版](https://yunchuan-workshop.vercel.app/v2.4.0/) 会在开场前询问是否发送遥测数据。开关预先打开，点「同意发送并开始」才会启用。也可以直接点「不发送并开始」。浏览器会记住你的选择。

当前 Android 和 iOS 安装包默认关闭分享。各端都可以点右上角头像，随时调整「分享游客游玩数据」。登录后的「分享游玩数据」单独设置。关闭分享不影响游玩和存档。

游客用本机随机代号统计，和账号分开。统计范围包括近 30 天的关卡、设备与字段编号、端口、批次、失败拍次、用时和验收结果。不会把调参输入值、存档名称或蓝图正文作为分析数据上传。关闭游客分享会清空本机待发记录，下次开启使用新代号。

### 接着上次的工单

昨晚，线圈还卡在第二个工位。小林调好拨叉，把没接完的蓝线留给了早班。

在内测环境里，点开右上角的头像，工厂图、自由模式的草稿和手动存档都可以跟着账号走。两台设备都动过同一张图时，先看看各自的进度，再决定从哪一份接着干。替换前，本机还会留一份备份。

<p align="center">
  <a href="images/account-200.png"><img src="images/account-200.png" width="285" alt="右上角个人入口与账号内测面板"></a>
</p>

**云端存档已开放隔离内测。** 仅指定测试邮箱可登录，外部邮箱不会收到验证码。游客可继续离线游玩，进度保存在本机。免费测试服务在空闲后首次连接可能较慢，测试数据不会长期保留，请保留本机存档。

### 手轮收到，表针没动

「再收紧 1 N。」你按下按钮，执行器马上回了一句「已收到」。

小林正要在工票上填 9 N，老周把铅笔按住了。绕线机旁，张力表的指针还停在 8 N。

**这一格，你会填多少？**

点开设备，试试换个读数来源。让手轮顺畅地转一次，再看它卡住的那一拍。两次回信一模一样，探头送回的数字却不同。

<p align="center">
  <a href="images/scene-control-150.png"><img src="images/scene-control-150.png" width="100%" alt="参数试演的十二个瞬间，从手轮卡住、探头复测到拨叉分拣"></a>
</p>

**设备试演默认以 1× 播放。** 改量程，看表针偏到哪里。换分拣条件，跟着线圈看看它落进哪只筐。遇到没看清的动作，暂停后拖动分段条，就能反复看这一拍。

### 从第一根蓝线开始

第一次进车间？翻开[新手上岗手册](docs/quickstart.pdf)，第 2 页带你接好探头，第 4 页讲下一单需要的两项技术。试车突然停了，翻到第 7 页，看看机旁表到底收到了谁的数。

几天前，你刚到云川电机厂。试车台上只有一支探头和一块表。用手指把两个接口连起来，拉紧铜线。表针第一次动起来的时候，你就接下了这座工厂。

接下来，你给老柜的读数标上单位，让线坯一件一件进绕线机。等第一筐线圈装满，值班室又来了电话。

<p align="center">
  <a href="images/floor-wire-140.png"><img src="images/floor-wire-140.png" width="31%" alt="接上第一根信号线"></a>
  <a href="images/floor-learning-140.png"><img src="images/floor-learning-140.png" width="31%" alt="练习测点与量程"></a>
  <a href="images/floor-factory-140.png"><img src="images/floor-factory-140.png" width="31%" alt="两站之间的工厂改造路线"></a>
</p>

### 夜班少了一张工票

「六只。」小林蹲下身，又数了一遍筐里的线圈。值班室的屏幕上却只有五张工票。偏偏少的那张，和上一只线圈的张力一模一样。**车间漏收了一张，还是把两只线圈当成了一只？**

第五章，把老柜接进车间。蓝线送工票，绿线送许可。你可以先追查丢失的消息，也可以先让急件赶上发送窗口。等两路信号汇合，试试让每一份许可都对上自己的工件。

第六章，夜班的外线突然断了。机旁有人等着看告警，车间还在等这一批的摘要。**现在就要亮的灯、可以稍后补的账，都由你来安排。** 等网络恢复，别忘了查查还有几张收条没回来。

<p align="center">
  <a href="images/cell-network-140.png"><img src="images/cell-network-140.png" width="31%" alt="第五章车间互联的两条支线"></a>
  <a href="images/cell-handoff-140.png"><img src="images/cell-handoff-140.png" width="31%" alt="交接台将工票送到边缘设备"></a>
  <a href="images/cell-edge-140.png"><img src="images/cell-edge-140.png" width="31%" alt="第六章断网与恢复交班"></a>
</p>

### 从哪张蓝图开工

**普通模式**　六章、60 项技术、21 张工单。你从一根蓝线起步，在同一座工厂里逐步添设备、改接线。每次交付都要用同一张图跑过两批试车。

**自由模式**　每张工单都配好了一份成品蓝图。选一单直接试车，也可以先拔掉一根线，看看哪台设备最先出问题。改动按工单分别保存，已有画板优先。想恢复原样，点画板右上角的文件夹，选「载入成品蓝图」，替换前会自动备份。

**[现在玩 v2.4.0](https://yunchuan-workshop.vercel.app/v2.4.0/)**　·　[打开 Vercel 版本库](https://yunchuan-workshop.vercel.app/versions/)

网页版免安装，各版本进度分别保存在当前浏览器，和手机安装版独立。清除网站数据会清掉网页存档。

<details>
<summary><strong>按版本直接进入车间</strong></summary>

[v2.4.0](https://yunchuan-workshop.vercel.app/v2.4.0/)　·　[v2.3.0](https://yunchuan-workshop.vercel.app/v2.3.0/)　·　[v2.2.0](https://yunchuan-workshop.vercel.app/v2.2.0/)　·　[v2.1.0](https://yunchuan-workshop.vercel.app/v2.1.0/)　·　[v2.0.0](https://yunchuan-workshop.vercel.app/v2.0.0/)　·　[v1.5.0](https://yunchuan-workshop.vercel.app/v1.5.0/)　·　[v1.4.0](https://yunchuan-workshop.vercel.app/v1.4.0/)　·　[v1.3.0](https://yunchuan-workshop.vercel.app/v1.3.0/)　·　[v1.2.0](https://yunchuan-workshop.vercel.app/v1.2.0/)　·　[v1.1.0](https://yunchuan-workshop.vercel.app/v1.1.0/)　·　[v1.0.0](https://yunchuan-workshop.vercel.app/v1.0.0/)

[v0.14.0](https://yunchuan-workshop.vercel.app/v0.14.0/)　·　[v0.13.0](https://yunchuan-workshop.vercel.app/v0.13.0/)　·　[v0.12.0](https://yunchuan-workshop.vercel.app/v0.12.0/)　·　[v0.11.0](https://yunchuan-workshop.vercel.app/v0.11.0/)　·　[v0.10.3](https://yunchuan-workshop.vercel.app/v0.10.3/)

[v0.10.2](https://yunchuan-workshop.vercel.app/v0.10.2/)　·　[v0.10.1](https://yunchuan-workshop.vercel.app/v0.10.1/)　·　[v0.10.0](https://yunchuan-workshop.vercel.app/v0.10.0/)　·　[v0.9.1](https://yunchuan-workshop.vercel.app/v0.9.1/)　·　[v0.9.0](https://yunchuan-workshop.vercel.app/v0.9.0/)

[v0.8.0](https://yunchuan-workshop.vercel.app/v0.8.0/)　·　[v0.7.0](https://yunchuan-workshop.vercel.app/v0.7.0/)　·　[v0.6.1](https://yunchuan-workshop.vercel.app/v0.6.1/)　·　[v0.6.0](https://yunchuan-workshop.vercel.app/v0.6.0/)　·　[v0.5.0](https://yunchuan-workshop.vercel.app/v0.5.0/)

[v0.4.0](https://yunchuan-workshop.vercel.app/v0.4.0/)　·　[v0.3.1](https://yunchuan-workshop.vercel.app/v0.3.1/)　·　[v0.3.0](https://yunchuan-workshop.vercel.app/v0.3.0/)　·　[v0.2.1](https://yunchuan-workshop.vercel.app/v0.2.1/)　·　[v0.2.0](https://yunchuan-workshop.vercel.app/v0.2.0/)　·　[v0.1.0](https://yunchuan-workshop.vercel.app/v0.1.0/)

</details>

## 选择体验版

| 设备 | 安装包 | 安装前须知 |
| --- | --- | --- |
| iOS 15+ | [v2.4.0 IPA](https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v2.4.0/yunchuan-2.4.0-ios-selfsigned.ipa)<br>26.1 MB | **需要重签**<br>[校验文件](https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v2.4.0/SHA256SUMS) |
| Android 7.0+ | [v2.4.0 APK](https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v2.4.0/yunchuan-2.4.0.apk)<br>85.9 MB | 同签名可覆盖安装<br>[校验文件](https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v2.4.0/SHA256SUMS) |

**两个平台均为 [v2.4.0（构建 43）](https://github.com/ALKYH/yunchuan-workshop-releases/releases/tag/v2.4.0)**，包含 6 章、60 项技术、66 步概念实验、240 批固定练习和 21 次工厂交付。

**从 2.3.0 升级**　手机安装版请沿用原签名，保留应用数据，可继续原来的现场课程和工厂蓝图。网页玩家可回到 [2.3.0](https://yunchuan-workshop.vercel.app/v2.3.0/) 继续旧进度。1.3.0 及更早的课程存档独立保留。

## 备用下载

GitHub 下载慢时，在对应设备这一行任选一条线路。前两条共用 GH-Proxy 服务，若都打不开，可以试第三条。

| 体验版 | 镜像 1 | 镜像 2 | 镜像 3 |
| --- | --- | --- | --- |
| iOS v2.4.0 | [线路一](https://gh-proxy.com/https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v2.4.0/yunchuan-2.4.0-ios-selfsigned.ipa) | [线路二](https://gh-proxy.org/https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v2.4.0/yunchuan-2.4.0-ios-selfsigned.ipa) | [线路三](https://ghproxy.monkeyray.net/https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v2.4.0/yunchuan-2.4.0-ios-selfsigned.ipa) |
| Android v2.4.0 | [线路一](https://gh-proxy.com/https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v2.4.0/yunchuan-2.4.0.apk) | [线路二](https://gh-proxy.org/https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v2.4.0/yunchuan-2.4.0.apk) | [线路三](https://ghfile.geekertao.top/https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v2.4.0/yunchuan-2.4.0.apk) |

[通过 GH-Proxy 查找历史版本](https://gh-proxy.com/#https://github.com/ALKYH/yunchuan-workshop-releases) · [GitHub 原站](https://github.com/ALKYH/yunchuan-workshop-releases/releases)

第三方镜像可能有缓存延迟，可用性随地区和网络变化。下载公开安装包无需登录。安装或重签前，请按下方说明核对文件。

<details>
<summary>查看这两个安装包的 SHA-256 校验值</summary>

```text
yunchuan-2.4.0-ios-selfsigned.ipa
0f97829b2ce5d4621af14121183c8c68e72739ef3994eeae8bdf1728f3f00740

yunchuan-2.4.0.apk
920bc4195ce1617188f7d54d931ccd84d60fee1e375607ba80c4c2e1ed21a71f
```

</details>

## 安装与校验

1. 在「选择体验版」中下载安装包和同一版本的 `SHA256SUMS`，或用上方镜像下载并展开校验值。从[历史版本](https://github.com/ALKYH/yunchuan-workshop-releases/releases)下载时，展开 **Assets**，按文件后缀选择。
2. 在安装或重签前计算原文件的 SHA-256，与校验文件中**同名文件**那一行逐位比对。如果不一致，请丢弃该文件并重新下载。
3. **Android** 在设备上打开 APK，按系统提示安装。同签名旧版可直接覆盖，保留原应用数据。**iPhone / iPad** 的 IPA 使用自签名，需先用自己的 Apple 开发身份和匹配设备的描述文件重签，再安装到 arm64 真机。升级时请沿用原签名身份和应用标识。

<details>
<summary>在 Windows 或 macOS 上计算 SHA-256</summary>

在下载目录打开终端，按实际文件名运行命令。

**Windows · PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 .\yunchuan-2.4.0.apk
```

**macOS · 终端**

```sh
shasum -a 256 yunchuan-2.4.0-ios-selfsigned.ipa
```

</details>

---

<sub>云川工坊 · 公开发行仓库　｜　这里只提供体验包、校验文件、版本说明、新手手册和游戏预览。GitHub 自动生成的 Source code 压缩包仅包含本仓库的说明资料。</sub>
