<p align="center">
  <img src="images/cover.svg" width="100%" alt="云川工坊 · 从一根信号线，到一座电机厂">
</p>

<p align="center">
  <strong>工业互联网解谜游戏</strong><br>
  <sub>2 章故事　·　10 项技术　·　40 批练习　·　10 次交付</sub>
</p>

<p align="center">
  <a href="https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v0.14.0/yunchuan-0.14.0-ios-selfsigned.ipa"><strong>下载 iOS 版 ↓</strong></a>
 　·　<a href="https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v0.11.0/yunchuan-0.11.0.apk"><strong>下载 Android 版 ↓</strong></a>
  <br>
  <sub><a href="#安装与校验">安装与校验</a>
 　·　<a href="https://github.com/ALKYH/yunchuan-workshop-releases/releases">全部版本</a></sub>
</p>

**同一张工单到了两次，绕线机该开几次？**

网络刚恢复，云川电机厂的 A 线又收到了上一张工单。你可以让订阅器记住处理过的单号，也可以在开工器前加一道防重闸门。接好线，再混入几张 B 线的工单试车。看看每张 A 线工单能否恰好触发一次开机。

《云川工坊》把这样的现场问题搬上手机。你从一只张力探头起步，在**同一张蓝图**上逐步接入物料、控制器、质检相机和分厂。今天改过的一条线，明天还要经得起整厂联调。

<p align="center">
  <a href="images/buffer.png"><img src="images/buffer.png" width="31%" alt="峰值进料实验，观察临时仓位对交付量的影响"></a>
  <a href="images/factory.png"><img src="images/factory.png" width="31%" alt="相机并网，查看蓝图上的张力读数、控制指令和订单"></a>
  <a href="images/review.png"><img src="images/review.png" width="31%" alt="全厂复验，用当前蓝图复测十次交付的二十批工况"></a>
  <br>
  <sub>调整仓位　·　相机并网　·　全厂复验</sub>
</p>

## 选择体验版

| 设备 | 安装包 | 安装前须知 |
| --- | --- | --- |
| iOS 15+ | [v0.14.0 IPA](https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v0.14.0/yunchuan-0.14.0-ios-selfsigned.ipa)<br>17.7 MB | **需要重签**<br>[校验文件](https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v0.14.0/SHA256SUMS) |
| Android | [v0.11.0 APK](https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v0.11.0/yunchuan-0.11.0.apk)<br>65.6 MB | 调试签名<br>[校验文件](https://github.com/ALKYH/yunchuan-workshop-releases/releases/download/v0.11.0/SHA256SUMS) |

两个平台都能体验前两章。iOS [v0.14.0](https://github.com/ALKYH/yunchuan-workshop-releases/releases/tag/v0.14.0) 新增蓝图命名存档、换图前自动备份和全厂复验。Android 当前发布到 [v0.11.0](https://github.com/ALKYH/yunchuan-workshop-releases/releases/tag/v0.11.0)，暂不含这三项功能。

## 第一次开工

1. **先读懂探头。** 在「学习」打开「量程换算」，完成入门实验和基础 A「读懂张力」，升到 Lv.2。探头传来的是格数，看板要的是牛顿。
2. **接通第一条线。** 进入「工厂」的 01「换装高精探头」。从上栏拖入设备，把实心输出连到同色空心输入。点设备改参数，看看换了探头后，原来的倍率还合不合适。
3. **核对八次读数。** 打开「任务指引」看目标，试车后在「数据」里点选任意一拍。黄灯项还需检查，绿灯项已经达标。遇到异常，展开「本拍消息」慢放，找出读数从哪一步开始偏离。

画板上，**蓝线**传读数和订单，**绿线**发控制指令，**琥珀线**送物料。**黑线**自动标出探头、执行器与绕线机的物理关联。

<details>
<summary><strong>查看交付路线、消息回放和蓝图存档</strong></summary>

<p align="center">
  <a href="images/map.png"><img src="images/map.png" width="31%" alt="第一章工厂交付路线，现场与分厂可以分头建设"></a>
  <a href="images/replay.png"><img src="images/replay.png" width="31%" alt="第 2 拍丢帧后等待 4 毫秒，随后重发并收到确认"></a>
  <a href="images/save.png"><img src="images/save.png" width="31%" alt="为不同方案命名存档，再读回改造前的画板"></a>
</p>

试着读中间的回放。第 2 拍，探头测到 12 N，发出的第一帧丢失了。通道等了 4 ms 才重传，控制器随即发出调节指令并返回 ACK。整次调节用了 7 ms，距离这一关的 8 ms 上限还剩 1 ms。

</details>

## 一张蓝图，两章改造

**第一章 · 云川电机厂**

校准探头后，你可以先稳住绕线工位，也可以先把数据送到分厂。等两条支线汇合，质检相机要和控制器争用同一条总线。

> **06 · 相机并网**<br>
> 质检员要在 8 拍内收到至少 **28 块图像**。与此同时，每次张力调节都得在 **6 ms** 内完成，张力还要保持在 **9–11 N**。如果把图像拆得更小，控制指令会更早到达吗？

**第二章 · 架构与标准**

沿用出货台的签收票，让每件产品自动入账。随后可以先在车间合并上报记录，也可以先给探头登记身份。最后回到同一座工厂，决定谁能读取这台探头的数据。

> **10 · 跨厂授权交付**<br>
> 质检员能读探头数据，能不能改？如果请求指向旧接口呢？你需要核对接口版本、操作和访问者的角色，做到 **8 次裁决全部正确，误放 0 次**。

## 安装与校验

1. 下载上表中的安装包和同一版本的 `SHA256SUMS`。从[历史版本](https://github.com/ALKYH/yunchuan-workshop-releases/releases)下载时，展开 **Assets**，按文件后缀选择。
2. 在安装或重签前计算原文件的 SHA-256，与校验文件中**同名文件**那一行逐位比对。如果不一致，请丢弃该文件并重新下载。
3. **Android** 在设备上打开 APK，按系统提示安装。**iPhone / iPad** 的 IPA 使用自签名，需先用自己的 Apple 开发身份和匹配设备的描述文件重签，再安装到 arm64 真机。

<details>
<summary>在 Windows 或 macOS 上计算 SHA-256</summary>

在下载目录打开终端，按实际文件名运行命令。

**Windows · PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 .\yunchuan-0.11.0.apk
```

**macOS · 终端**

```sh
shasum -a 256 yunchuan-0.14.0-ios-selfsigned.ipa
```

</details>

---

<sub>云川工坊 · 公开发行仓库　｜　这里只提供体验包、校验文件、版本说明和游戏预览。GitHub 自动生成的 Source code 压缩包仅包含本仓库的说明资料。</sub>
