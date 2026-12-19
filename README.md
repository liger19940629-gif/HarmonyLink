# 鸿蒙/安卓多屏协同 · HarmonyLink

在 Windows 电脑上同时查看、操作最多三台手机或平板。想反过来让平板显示电脑桌面？选扩展屏版。

**[百度网盘下载](https://pan.baidu.com/s/1Pox8N7j4uK3cxpjfhChAag?pwd=1994)（提取码 1994）　｜　[夸克网盘下载](https://pan.quark.cn/s/cd01d6ff6b92)**

**免费下载，前 10 个自然日免费试用，第 11 天起需付费激活。** 一单最多 3 台电脑，普通版和扩展屏版永久授权通用。这里发布 Windows 安装包的下载入口与教程，不是软件源码仓库。

[查看图文教程](docs/guide.md)　·　[核对 SHA-256](SHA256SUMS.txt)　·　[常见问题](docs/guide.md#faq)

![笔记本上处理销售表格，旁边平板作为第二块 Windows 屏幕单独显示项目进度报告，场景为 AI 生成](images/office.png)

**电脑做表格，平板看文档。** [4.4.3 扩展屏版](docs/guide.md#display)可以把一个 Windows 窗口送到平板，主屏继续做别的事。独立桌面需兼容的虚拟显示驱动。上图为 AI 生成的办公场景示意，并非实拍。

## 我该下哪个？

| 你的需求 | 选一个版本 | GitHub 下载 |
| --- | --- | --- |
| 手机 → 电脑。投屏、鼠标键盘控制、相册和文件互传 | **[3.8.3 普通版](docs/3.8.3.md)** · 65.6 MiB | [3.8.3 安装包](https://github.com/liger19940629-gif/HarmonyLink/releases/download/v3.8.3/HarmonyLink-3.8.3-Standard-Win64.exe) |
| 包含普通版功能，另支持电脑 → 平板，扩展桌面或镜像主屏 | **[4.4.3 扩展屏版](docs/4.4.3.md)** · 121.1 MiB | [4.4.3 安装包](https://github.com/liger19940629-gif/HarmonyLink/releases/download/v4.4.3/HarmonyLink-4.4.3-Extended-Win64.exe) |

作者通常最先更新上面的两个网盘。也可以选下表中的 GitHub 附件，和对应的中文名安装包内容一致。 百度提取码只用于下载，不是软件激活码。夸克分享口令：`/~38ce3d0XLR~:/`。

- **安装环境：** 64 位 Windows 10 / 11、.NET Framework 4.8 或更高版本、WebView2。两版装在同一位置，装其中一个即可。升级前先停止扩展屏，等待文件传完并完全退出旧版。不要下载 Code ZIP 来安装。
- **校验：** 安装包未做 Windows 数字签名。请先[按教程核验文件](docs/guide.md#install)。SHA-256 只证明文件一致，不代替签名；有警告先停下核实来源，不要关闭安全防护。
- **适用范围：** 个人开发的第三方工具，非华为或小米官方产品。功能视系统、授权、网络及驱动而定。配图取自当前版本的程序界面，设备及屏幕内容为教学示例。

## 第一次连接

![4.4.3 同屏示例：手机桌面、音乐播放器和平板上的旅行页面，可分别选择操作](images/overview.jpg)

1. 用能传数据的 USB 线连接已解锁的手机，打开 USB 调试，只向可信电脑授权。先看手机上的操作能否同步显示到电脑。
2. [想加第二台？](docs/guide.md#more) 进右上角「设置 → 热点直连」或「路由器中转连接」，点 **IP:端口旁的「＋」**，按编号确认另一台手机，选「同屏添加」。
3. 点设备名或画面切换右侧快捷操作。点一台的「极简」可把它单独拖走；[退出极简](docs/guide.md#windows)回到原主窗口。

| 想做的事 | 对应教程 |
| --- | --- |
| 打中文、复制文字、用电脑听手机声音 | [逐台设置输入和声音](docs/guide.md#input) |
| 把 A 手机的照片直接传给 B | [选择来源和接收设备](docs/guide.md#files) |
| 把一个 Windows 窗口放到平板上 | [扩展桌面、送到此屏与送回](docs/guide.md#display) |
| 无线断线、拖不动、找不到侧栏 | [连接与界面排查表](docs/guide.md#faq) |

## 这次更新了什么

- 多台手机同时在线时，合并同时发生的重复设备查询，减少空闲轮询。一台手机探测较慢时，其余窗口仍可读取已有状态。
- 切设备、断开或关闭窗口后，丢弃旧连接迟到的结果。亮屏操作和鸿蒙来电提醒跟随当前设备。
- 兼容带 UTF-8 BOM 的偏好文件。遇到损坏的配置时尝试保留备份，改善安装检查和启动错误提示。

## 试用与激活

从第一次启动当天算第 1 天，前 10 个自然日可试用。请先确认功能适合你，再从应用内「提前激活」或到期页查看购买入口和当前价格。收到软件、试用正常并确认收货后，在原订单私聊发送这台电脑的申请码。可以提前激活，不用等到第 11 天。

同一电脑、同一 Windows 账户正常卸载重装可保留授权，不按手机数量收费。更换电脑、重装系统等情况请先看[授权说明](docs/guide.md#license)。**不要在公开讨论区提交订单、申请码、激活码、配对码、手机号或未脱敏的日志。**

## 组件说明

普通投屏涉及 [scrcpy](https://github.com/Genymobile/scrcpy)、[ADB](https://developer.android.com/tools/adb)、[OpenHarmony HDC](https://github.com/openharmony/developtools_hdc) 等组件。包内保留相应说明、运行库许可和 NOTICE 文件。

4.4.3 的扩展屏另涉及 [Parsec 虚拟显示驱动](https://support.parsec.app/hc/en-us/articles/32381178803604-VDD-Overview-Prerequisites-and-Installation)、[Sunshine v2026.914.233613 发布与源码](https://github.com/SunshineStream/Sunshine/releases/tag/v2026.914.233613) 和 [Moonlight V+ 12.16 发布与源码](https://github.com/qiin2333/moonlight-vplus/releases/tag/v12.16)。安卓和鸿蒙接收端安装方式不同，按应用提示选择。

这是作者维护的 Windows 软件下载与使用说明页，不是源码仓库。第三方组件按各自许可提供。
