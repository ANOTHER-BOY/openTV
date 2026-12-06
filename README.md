# 开源视界 · OpenTV

一个为**小米电视 / Android TV** 写的轻量视频应用：遥控器操作，首页分类浏览、关键词搜索、全屏播放，
片源全部来自 **archive.org（Internet Archive）的公有领域 / 开放授权馆藏**（公版老电影、开源动画短片、纪录片、经典卡通）。

另外支持导入你自己的 **M3U / M3U8 播放列表**（本地网络上的自建源、你自己拥有的直播源）。

```
Kotlin + ExoPlayer(Media3) + OkHttp + Glide ｜ minSdk 21 ~ targetSdk 34 ｜ 遥控器优先
```

---

## 一、功能

| 页面 | 说明 |
| --- | --- |
| 首页 | 4 条内置分类行（公版经典电影 / 开源动画·独立短片 / 纪录片·历史影像 / 经典卡通），载入即播目录，卡片带封面与年份、播放量 |
| 搜索 | 输入关键词，直接检索 archive.org 全库影片，结果以 5 列网格展示 |
| 播放 | ExoPlayer 全屏播放，支持 MP4 / WebM / HLS(m3u8) / DASH，缓冲提示、进度条、时长显示 |
| 我的列表 | 填一个 M3U/M3U8 地址，即把频道/影片作为第一行展示，点开直接播放 |

遥控器按键：

- 首页 / 搜索：方向键移动焦点，**确认键** 打开
- 播放中：**确认键** 播放/暂停，**◀ ▶** 快退/快进 10 秒，**▲ ▼** 显示/隐藏信息条，**返回** 退出

---

## 二、怎么拿到 APK（三种方式，选一种）

> 本仓库不附带已编译的 apk，因为 apk 需要 JDK + Android SDK 编译；下面三种方式任选。

### 方式 A：云端自动打包（最省事，推荐）

1. 注册 / 登录 GitHub，新建一个仓库（私有仓库也行）。
2. 把本目录 `OpenTV` 里的**全部内容**上传到仓库根目录（`app/`、`build.gradle.kts`、`settings.gradle.kts`、`.github/` 等要一起传）。
3. 打开仓库的 **Actions** 标签页 → 左侧选 **Build APK** → 点 **Run workflow**。
4. 约 3~5 分钟后，在该次运行页面底部的 **Artifacts** 里下载 `OpenTV-debug-apk.zip`，解压得到 `app-debug.apk`。

流水线文件已写好：`.github/workflows/build-apk.yml`（JDK 17 + Gradle 8.2 + `assembleDebug`）。
之后每次 push 也会自动重新出包。

### 方式 B：Android Studio 本地编译

1. 安装 [Android Studio](https://developer.android.com/studio)（自带 JDK 17）与 Android SDK（SDK Manager 里勾 **Android 14 / API 34** 与 **Build-Tools 34.0.0**）。
2. `File → Open` 选择本 `OpenTV` 目录，等待 Gradle Sync 完成。
3. 若提示 “Gradle wrapper jar 缺失”：终端执行 `gradle wrapper --gradle-version 8.2` 一次即可（或用 `File → Settings → Build Tools → Gradle` 指定本机 Gradle 8.2）。
4. `Build → Build Bundle(s)/APK(s) → Build APK(s)`。
5. 产物：`app/build/outputs/apk/debug/app-debug.apk`。

### 方式 C：纯命令行

```bash
# 需要：JDK 17、Android SDK(API 34, build-tools 34.0.0)、Gradle 8.2
export ANDROID_SDK_ROOT=/path/to/android-sdk

cd OpenTV
gradle :app:assembleDebug        # 首次会下载依赖，国内已配好阿里云镜像
# 产物：app/build/outputs/apk/debug/app-debug.apk
```

---

## 三、装到小米电视上

小米电视/盒子默认禁止第三方 apk，先做两件事：

1. **允许安装未知来源**：`设置 → 账号与安全 → 安装未知来源的应用 → 允许`（部分机型叫「安全 → 未知来源」）。
2. 打开 **开发者选项**（`设置 → 关于 → 连续点击「产品型号/版本号」7 次`），开启 **USB 调试 / 网络调试**（想用 adb 装就开）。

然后任选一种安装：

- **U 盘**：把 `app-debug.apk` 拷到 FAT32 U 盘根目录 → 插电视 → 用电视自带的「媒体中心/文件管理」打开 apk 安装。
- **手机助手**：装「小米电视助手」App，手机和电视同一 WiFi，用它推送本地 apk。
- **ADB（网络）**：
  ```bash
  adb connect 电视IP:5555
  adb install -r app-debug.apk
  adb shell am start -n com.opentv.tv/.MainActivity
  ```
- 装完后图标出现在电视的「应用」列表里（Banner 是那半个橙色播放键）。

---

## 四、目录结构

```
OpenTV/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml          # LEANBACK_LAUNCHER + LAUNCHER 双入口
│       ├── java/com/opentv/tv/
│       │   ├── MainActivity.kt          # 首页：分类行 + M3U 列表入口
│       │   ├── SearchActivity.kt        # 搜索页（5 列网格）
│       │   ├── PlayerActivity.kt        # ExoPlayer 全屏播放 + 遥控器按键
│       │   ├── PlayerLauncher.kt        # 统一播放入口（解析直链）
│       │   ├── data/
│       │   │   ├── ArchiveApi.kt        # archive.org 检索 + 播放地址解析
│       │   │   ├── M3uParser.kt         # M3U/M3U8 解析
│       │   │   └── VideoItem.kt         # 数据模型
│       │   └── ui/
│       │       ├── RowAdapter.kt        # 分类行
│       │       └── CardAdapter.kt       # 影片卡片
│       └── res/                         # 布局、配色、图标、TV banner
├── tools/make_assets.py                 # 重新生成图标/banner（纯 Python）
└── .github/workflows/build-apk.yml      # 云端打包
```

## 五、想换/加片源？

- **改内置分类**：`MainActivity.kt` 里 `shelves` 列表，改 `query` 即可（archive.org 检索语法，例如
  `collection:(silent_films) AND mediatype:(movies)`）。
- **加自己的源**：首页点「我的列表」，填 M3U/M3U8 地址（示例：`http://192.168.1.10:8080/list.m3u`），保存后作为第一行加载。
- **调播放器**：`PlayerActivity.kt` 里 `ExoPlayer.Builder` 可加 `setSeekBackIncrementMs`、自定义 `LoadControl` 缓冲策略等。

---

## 六、常见问题

**1. 首页一直转圈 / 空列表？**
archive.org 在国内网络下偶尔不稳。先在电视浏览器或手机同网络访问 `https://archive.org` 验证；
不通就换网络/代理，或直接用「我的列表」填自己的 M3U 源。若只是慢，多等几秒后按「刷新」。

**2. 点开提示「没有可直接播放的视频文件」？**
archive 部分条目只有 `.ogv` / 图片 / 音频文件，ExoPlayer 不解码 ogv。换同分类下一部即可。

**3. 播放卡顿？**
老电视硬解能力弱，archive 的高清源（>2Mbps）可能吃力；优先选播放量高的条目（通常有 512Kb 的轻量转码版本，程序会自动优先选它）。

**4. 安装时报「应用未安装 / 解析包错误」？**
多为传输损坏或安卓版本过低（本应用要求 **Android 5.0+**）。重新拷贝一次 apk，或用 `adb install` 看具体报错。

**5. 能装手机吗？**
能，清单里同时注册了 LAUNCHER 入口，触摸也能用，只是布局按电视横屏设计。

---

## 七、内容与合规说明

- 内置片源仅来自 archive.org 的**公有领域（Public Domain）与开放授权（CC 等）**馆藏，应用内只做检索与播放，不分发、不缓存影片。
- 「我的播放列表」是用户自行填写的地址，请确保你拥有其合法观看权限；本项目不提供、不内置任何盗版采集接口。
- 本项目仅用于学习 Android TV 开发与自用观影，请遵守当地法律法规与内容平台条款。
