# A心如止水

RootHide 隐根插件源 · `iphoneos-arm64e`

**软件源：[https://xrzs666.github.io/](https://xrzs666.github.io/)**

用 iPhone 打开上面的链接，点「添加到 Sileo」，或在 Sileo → 软件源 →「＋」中粘贴上面的完整地址。

| 插件 | 版本 | 包内系统要求 |
| --- | --- | --- |
| [苹果音乐桌面歌词](debs/com.xrzs.lyricshome_2.5-1_iphoneos-arm64e.deb) | 2.5-1 | iOS 15–17 |
| [ControlCenterOffset · 控制中心偏移](debs/com.xrzs.controlcenteroffset_2.5-1_iphoneos-arm64e.deb) | 2.5-1 | iOS 15–17 |
| [屏幕朝下自动锁屏](debs/com.xrzs.facedownlock_1.1-1_iphoneos-arm64e.deb) | 1.1-1 | iOS 15–17 |
| [横屏游戏防误触](debs/com.xrzs.gameswipeguard_1.2-1_iphoneos-arm64e.deb) | 1.2-1 | iOS 15–17 |
| [音量增强](debs/com.xrzs.volumeboost_1.1-1_iphoneos-arm64e.deb) | 1.1-1 | iOS 15–17 |

## 历史版本

在 Sileo 刷新本源后，打开插件详情，使用「降级」或「选择版本」安装旧版。也可以在这里下载旧版 DEB。

- 苹果音乐桌面歌词：[2.4-2](debs/com.xrzs.lyricshome_2.4-2_iphoneos-arm64e.deb)、[2.3-1](debs/com.xrzs.lyricshome_2.3-1_iphoneos-arm64e.deb)、[2.1-1](debs/com.xrzs.lyricshome_2.1-1_iphoneos-arm64e.deb)、[2.0-1](debs/com.xrzs.lyricshome_2.0-1_iphoneos-arm64e.deb)、[1.5-1](debs/com.xrzs.lyricshome_1.5-1_iphoneos-arm64e.deb)
- ControlCenterOffset：[2.4-1](debs/com.xrzs.controlcenteroffset_2.4-1_iphoneos-arm64e.deb)、[2.1-3](debs/com.xrzs.controlcenteroffset_2.1-3_iphoneos-arm64e.deb)
- 屏幕朝下自动锁屏：[1.0-2](debs/com.xrzs.facedownlock_1.0-2_iphoneos-arm64e.deb)、[1.0-1](debs/com.xrzs.facedownlock_1.0-1_iphoneos-arm64e.deb)
- 横屏游戏防误触：[1.1-1](debs/com.xrzs.gameswipeguard_1.1-1_iphoneos-arm64e.deb)、[1.0-2](debs/com.xrzs.gameswipeguard_1.0-2_iphoneos-arm64e.deb)

每次发布请保留所有此前已上架的 DEB 和原下载路径，并将新旧版本一起写入 `Packages`（生成时启用多版本模式，例如 `dpkg-scanpackages --multiversion`）。同步更新首页历史列表、各压缩索引和 `Release` 校验值。

更新软件源时请同步 `main` 和 `gh-pages` 的软件包、索引和 Release 校验值，实际站点由 `gh-pages` 发布。当前源独立维护，不自动合并上游包。
