<details id="chinese">
<summary><strong>中文说明 / Chinese</strong> — 点击展开</summary>

<p align="center">
  <img src="docs/media/hero-045-cn.jpg" alt="SELACO 安卓原生移植" width="100%">
</p>

<h1 align="center">SELACO 安卓原生移植</h1>

<p align="center">
  把 <strong>SELACO</strong> 原生搬到安卓 arm64：GZDoom / GZSelaco 引擎，加上一套真正为触屏重做的操作层。
</p>

## 这是什么

这不是串流壳，也不是云游戏。引擎、安卓启动器、原生输入通道、触控 HUD、小地图、按键编辑器、更新中心和构建脚本都在这个项目里。APK 在手机上直接跑 `libSelaco.so`，不依赖桌面端渲染。

公开版默认英文，内置完整中文语言包，可在游戏内 HUD 控制里切换，重启后游戏文本生效。这个页面也默认显示英文；完整中文说明收在页面顶部的 **中文说明** 折叠区，点开才显示。

> **你必须自己拥有 SELACO。** 仓库和 APK 都不包含游戏数据、地图、音效、贴图或 `Selaco.ipk3`。

## 0.4.2 更新了什么

- **修复更新漏版本**：CDN 镜像可能还在发上一版清单，现在两路清单都读，取 `versionCode` 较大的那个，镜像滞后也不会漏掉新版本。
- **修复作者确认框一闪而过**：以前点“泽以 · BILIBILI”那一行，弹窗会在同一次抬手时立刻关掉；现在改成抬手才打开，弹窗会一直停住等你点“打开”或“取消”。
- **个人版更新走 CDN**：清单先读 jsDelivr 镜像，GitHub 只作第二路；APK 下载始终是 `aka.doubaocdn.com` 的 CDN 直链，不经 GitHub。
- **模组支持，跟随上游 0.4.0**：把 `.pk3` 模组放进 `内部存储/Selaco/Mods/`，和 `Selaco.ipk3` 同级。游戏第一次发现模组时会问一次是否启用；之后可在 **Options → Mod Options** 里调整。Steam 创意工坊模组也能直接用。
- **游戏内系统界面重做**：作者确认、更新提示、安装权限、下载进度和失败提示，全部改成与 HUD/战术地图同一套石墨玻璃 + 青蓝细线的紧凑画布面板。
- **彻底去掉游戏里的系统白框和灰色 Toast**：状态提示变成顶部小尺寸遥测条；下载进度是细青蓝进度条和实时百分比。
- **作者确认框缩小**：个人版外部链接确认只有 330 dp 宽，只保留“打开/取消”，不再占据屏幕中央一大块。
- **更新中心逻辑不变**：HUD 控制里手动检查；启动后每 24 小时静默检查一次。公开版读 `update/public.json`，从 GitHub Release 下载；个人中文版读自己的清单，从作者镜像下载，下载后校验 SHA-256。
- **发布完整性**：每个公开 APK 都有 SHA-256，更新器下载后先校验再打开安装器。

## 下载

| 版本 | 包名 | 说明 |
|---|---|---|
| **公开英文版** | `com.selaco.game.zeyi.github` | GitHub 公开版，默认英文，可切中文 |
| **个人中文版** | `com.selaco.game.zeyi` | 作者单独分发的纯中文版，走独立更新通道 |

公开版 APK 在 [Releases](../../releases/latest) 页面。个人版不在这个仓库分发，使用自己的清单和镜像。

发布资产：

- `Selaco-Android-0.4.2.apk` — 公开版
- `Selaco-Android-0.4.2-source.zip` — 完整源码
- `SHA256SUMS.txt` — 两个文件的校验值

## 截图

<p align="center">
  <img src="docs/media/feature-touch.jpg" alt="触控 HUD" width="49%">
  <img src="docs/media/feature-wheel.jpg" alt="原生武器轮盘" width="49%">
</p>

<p align="center">
  <img src="docs/media/feature-map.jpg" alt="全屏战术地图" width="49%">
  <img src="docs/media/feature-icons.jpg" alt="图标系统" width="49%">
</p>

<p align="center">
  <img src="docs/media/feature-editor.jpg" alt="按键编辑器" width="49%">
  <img src="docs/media/feature-bilingual.jpg" alt="中文界面" width="49%">
</p>

## 功能详解

### 01 · 原生引擎

引擎按 Android **arm64-v8a** 交叉编译，带 SDL2、OpenAL、ZMusic 和 Vulkan 支持。手机端直接运行 `libSelaco.so`，不是远程画面串流；输入走原生 JNI 通道，不是普通屏幕键盘模拟。

### 02 · 为 FPS 重做的触控 HUD

- 左半屏拖动移动，右半屏拖动视角。
- 右半屏轻点开火；独立按键覆盖开镜、换弹、跳跃、蹲下、冲刺、冲刺跳、使用、手电、医疗包、投掷、标记、地图、目标、PDA、武器槽和近战。
- 多指直通：按住按键的手指在明显拖动后可以转成视角手指，移动中不会突然丢失瞄准。
- 屏幕四边内滑返回/关闭菜单，不用在画面里常驻一个返回键。
- 每个按键都能在编辑器里移动、缩放、改色、调透明度、删除。

### 03 · 原生武器轮盘

轮盘调用游戏自己的武器选择逻辑：按住轮盘、滑到槽位、松开切换。它不是伪造菜单再补一个延迟按键；菜单关闭时也会正确释放按住的键，不会让 ALT / 开镜卡住。

### 04 · 战术地图与小地图

- 原生方形小地图，保留游戏的墙体、隐藏区域、补给和敌人雷达。
- 全屏地图支持拖动平移、两指缩放、居中和点按标记。
- 图例覆盖目标、数据板、门禁卡、刷卡门、门禁键盘和用户标记。
- 地图上点一下就能放用户标记，世界里和小地图上都能看到。

### 05 · 图标系统

内置八套预设：字体、早期燃魂、早期描线、像素白、SELACO 原版、极简白、琥珀金、青绿全息。可以整套套用，也可以只给某一个按键导入图片；图标管理器有实时预览，清除自定义不会破坏其他按键。

### 06 · 按键编辑器与工具栏

编辑器提供移动、缩放、颜色、透明度、删除。右侧工具栏本身可以收起、可以拖动；瞄准时把它挪开，不挡视野。布局按设备保存，改按键不会改写游戏自己的键位绑定。

### 07 · 陀螺仪瞄准

陀螺仪默认关闭。每次会话校准一次，然后调增益、反转上下/左右，在 HUD 里快速开关。它适合在右拇指控制视角时做小幅修正，不是替代触屏瞄准。

### 08 · 性能预设

v6 预设使用 **0.65 渲染比例**，关闭 SSAO、动态阴影、Bloom 和动态模糊，面向骁龙 8 Gen 2 级别设备，优先稳定帧时间而不是把特效拉满。游戏自己的画面菜单仍然可用。

### 09 · 中英双语

公开版启动是英文。打开 `HUD 控制`，点一下 `Language: English`，变成 `语言：中文`，重启。HUD 文字立刻切换，游戏文本和内置翻译包在下一次启动加载。切回英文会在下一次启动时移除中文附带文件。

### 10 · 更新中心

- **自动**：启动后每 24 小时检查一次；离线或已是最新版时保持安静。
- **手动**：`HUD 控制 → 检查更新`。
- **公开通道**：`update/public.json` → GitHub Release APK。
- **个人通道**：`update/personal.json` → 作者镜像。
- **完整性**：下载后先对清单里的 SHA-256 校验，通过才打开系统安装器。
- **不静默安装**：安卓始终会弹自己的安装确认。Android 8 以上第一次需要给 SELACO 打开“允许安装未知应用”，然后重新检查更新。

### 11 · 隐私

没有统计、没有遥测、没有账号系统。网络权限只给更新检查用。应用申请所有文件访问权限，是因为 Android 12 以上引擎需要自己找到 `/sdcard/Selaco/Selaco.ipk3`。

## 更新中心怎么走

```text
HUD 控制 → 检查更新
        │
        ├── 公开版  → update/public.json  → GitHub Release 资产
        └── 个人版  → update/personal.json → 作者镜像
                          │
                          ├── 下载 APK
                          ├── SHA-256 校验
                          └── 安卓系统安装器
```

`update/public.json` 只放必要字段：versionCode、versionName、APK 地址、SHA-256 和更新说明。应用先比 `versionCode`，再比点分版本号；版本相同就忽略。哈希不对就删除 APK、拒绝安装。GitHub 连不上时，公开版会退到 GitHub Releases API 并读取 `SHA256SUMS.txt`；个人版只认自己的清单。

## 上游同步

这个移植基于 [danillogical/GZSelaco-android](https://github.com/danillogical/GZSelaco-android)。当前上游基线是 **0.4.0**（`a9998db` / tag `v0.4.0`）：在 0.3.1 的 Android 17 启动修复之上，新增了从 `/sdcard/Selaco/Mods/` 读取 `.pk3` 模组的能力。

维护规则：

1. 每 **4 天**检查上游 commit 和 tag。
2. 上游有新 tag 或与安卓相关的改动，就合到移植分支上。
3. 重新编译引擎和两个 APK，公开版与个人版保持独立包名。
4. 版本号递增，更新两份清单，跑 DEX/zip 检查和签名校验，再发新的 GitHub Release。
5. 构建失败就保留旧版本，报告失败，不发坏包。

上游改动不会无脑覆盖：触控层、JNI 通道和 HUD 都在这个分支里，每一段上游 diff 都要和这些文件对照后再合。

## 安装

1. 从 [Releases](../../releases/latest) 下载 `Selaco-Android-0.4.2.apk`。
2. 把自己的 `Selaco.ipk3` 放到 `内部存储/Selaco/`，文件夹必须正好叫 `Selaco`。
3. 安装 APK 并打开。
4. 弹出时授予 **所有文件访问权限**，否则引擎在 Android 12 以上找不到 `Selaco.ipk3`。
5. 如果提示缺少 IWAD，确认文件在 `/sdcard/Selaco/Selaco.ipk3`。

公开版包名是 `com.selaco.game.zeyi.github`，可以和官方 SELACO 共存，不会动官方版的数据。

## 模组

安卓版现在支持模组，包括 Steam 创意工坊的模组（0.4.0 起）。

1. 把模组的 `.pk3` 放进 `内部存储/Selaco/Mods/`，和 `Selaco.ipk3` 放在一起；没有 `Mods` 文件夹就自己建一个。
2. 启动游戏。第一次检测到模组时，游戏会问要不要启用模组；选“是”，下一次启动就会加载。
3. 模组设置在同一条路径的 **Options → Mod Options**，也可以在那里开关模组。

**Steam 创意工坊模组**本质上也是普通 `.pk3`。在 Steam 订阅并下载后，从电脑的 `steamapps/workshop/content/1592280/<项目编号>/` 里把文件复制过来。

**加了模组后游戏起不来**，通常是模组损坏或只适配旧版 SELACO。把对应的文件从 `Selaco/Mods/` 移走，游戏就能恢复启动。

## 操作

| 输入 | 动作 |
|---|---|
| 左半屏拖动 | 移动 / 平移 |
| 右半屏拖动 | 视角 |
| 右半屏轻点 | 开火 |
| 屏幕按键 | 开火、开镜、换弹、跳跃、蹲下、冲刺、冲刺跳、使用、手电、医疗包、投掷、标记、地图、目标、PDA、武器槽、近战 |
| 任意边缘内滑 | 返回 / 关闭菜单 |
| HUD 控制 | 陀螺仪、灵敏度、布局编辑、图标管理、更新记录、检查更新、语言 |

每个按键都能改：**HUD 控制 → 编辑按键布局**。拖动移动，用尺寸控件缩放，长按改颜色/透明度/删除。

## 从源码构建

每个 Release 都附带 `Selaco-Android-0.4.2-source.zip`，包含引擎源码、Android Java 层、SDL Java 胶水、Gradle 工程和平时被 git 忽略的自定义 UI 资源。

需要：

- Linux 或 macOS 构建机
- JDK 17
- Android SDK 35
- Android NDK `28.2.13676358`
- CMake 和 Ninja
- 不在 macOS 时，需要 Linux/arm64 交叉工具链

```bash
# 1. 编译安卓依赖前缀（SDL2、OpenAL、ZMusic 等）
./android/deps/build-deps.sh

# 2. 交叉编译引擎，产出 libSelaco.so
./android/build-android.sh

# 3. 复制 native 库、引擎 pk3 和 SDL Java 胶水
./android/package-apk.sh --stage

# 4. 打包 APK
cd android
./gradlew :app:assembleRelease
```

签名可选。设置 `SELACO_KEYSTORE`、`SELACO_STORE_PASSWORD`、`SELACO_KEY_ALIAS`、`SELACO_KEY_PASSWORD` 使用自己的 keystore；否则 Gradle 产出未签名 APK。快速测试可以用 `./gradlew :app:assembleDebug`。

游戏数据不打进构建。启动前自己把 `Selaco.ipk3` 放到 `内部存储/Selaco/`。

## 项目结构

```text
android/
  app/src/main/java/      安卓启动器、触控 HUD、陀螺仪、图标管理器、更新器
  app/src/main/java-sdl/  SDLActivity 胶水（平时被 git 忽略）
  app/src/main/assets/    启动配置、UI 图标、可选语言包
  app/src/main/res/       启动图标和安卓资源
  deps/                   依赖构建脚本
  build-android.sh        引擎交叉编译
src/                      GZDoom / GZSelaco 引擎源码
update/                   公开版和个人版更新清单
docs/                     截图、许可证和说明
```

## 0.4.2 发布内容

- **模组**：启动时扫描 `/sdcard/Selaco/Mods/` 里的 `.pk3`；首次启用模组的门控和 **Options → Mod Options** 与桌面版一致，支持 Steam 创意工坊文件。
- 应用内 **更新中心**：24 小时自动检查、手动检查、下载进度、SHA-256 校验、交给系统安装器。
- 双更新通道：公开版走 GitHub Release，个人中文版走作者镜像。
- 修复更新检查在 CDN 镜像滞后时漏掉新版本：两路清单都读，取版本号较大者。
- 修复作者确认弹窗被同一次抬手关闭的问题。
- 个人版检查更新优先使用 CDN 镜像清单，APK 固定走 CDN 直链。
- 合入上游 **0.3.1** 的 Android 17 / SELinux 启动修复，以及上游 **0.4.0** 的公共目录模组加载。
- 公开版保持 **默认英文**，内置中文切换。
- HUD 面板显示动态版本号。
- README 默认显示英文，中文说明折叠，点击后才展开。
- 新的科幻头图、功能卡片和更多实机截图。
- 新增 `INTERNET` 和 `REQUEST_INSTALL_PACKAGES` 权限；没有添加遥测。

校验值在 Release 页面的 `SHA256SUMS.txt`。安装前先验证：

```bash
sha256sum -c SHA256SUMS.txt
```

## 致谢

- **SELACO** — Altered Orbit Studios。
- **GZDoom** — GZDoom 贡献者。
- **GZSelaco / 安卓基础** — [danillogical/GZSelaco-android](https://github.com/danillogical/GZSelaco-android)。
- **安卓移植、触控 HUD、更新器与构建工具** — [ZEYI0](https://github.com/ZEYI0)。

SELACO 是商业游戏。本项目与 Altered Orbit Studios 无隶属关系，也未获其背书；不重新分发任何游戏资产。引擎和移植代码使用 **GPL-3.0**，见 [LICENSE](LICENSE)。

</details>

---

<p align="center">
  <img src="docs/media/hero-045.jpg" alt="SELACO // Android — native arm64 port with a purpose-built touch interface" width="100%">
</p>

<h1 align="center">SELACO // ANDROID</h1>

<p align="center">
  Native Android port of <strong>SELACO</strong> — GZDoom / GZSelaco on arm64, rebuilt around a real touch interface.
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/ZEYI0/Selaco-Android?label=release&color=38d8ff"></a>
  <img alt="Android 12+" src="https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=white">
  <img alt="arm64-v8a" src="https://img.shields.io/badge/ABI-arm64--v8a-38d8ff">
  <img alt="License GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-blue">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-8b949e">
</p>

<p align="center">
  <a href="../../releases/latest"><strong>Download the latest APK</strong></a>
  ·
  <a href="../../releases/latest">Source archive</a>
  ·
  <a href="../../issues">Report an issue</a>
</p>

---

## What this is

A native **arm64-v8a** Android build of SELACO for phones and handhelds. It is not a streaming wrapper and it does not ship the commercial game. The engine, Android launcher, native input transport, touch HUD, minimap, button editor, updater and build tooling are all in this project.

The public build is **English by default**. Chinese is included as a built-in language pack and can be enabled from the in-game HUD settings; the game text switches after a restart. This page is English by default too — the full Chinese notes are in the collapsed **中文说明** section at the top.

> **You must own SELACO.** No game data, maps, sounds, textures or `Selaco.ipk3` are included in this repository or in the APK.

<p align="center">
  <img src="docs/media/gameplay-045.jpg" alt="SELACO running on Android" width="100%">
</p>

## What's new in 0.4.2

- **A stale mirror can no longer hide a release.** Both the CDN mirror and GitHub are read and the higher `versionCode` wins, so a lagging CDN edge no longer reports “up to date”.
- **Author sheet no longer flickers.** Tapping the author row opens the confirmation and it stays put; the sheet used to be dismissed by the same finger lift.
- **Personal updater runs on the CDN.** The manifest is read from a jsDelivr mirror first with GitHub as the second source; the APK itself always downloads from the `aka.doubaocdn.com` CDN.
- **Mod support, tracked from upstream 0.4.0.** Put `.pk3` mods in `Internal storage/Selaco/Mods/` next to your `Selaco.ipk3`. On the next launch the game asks once whether to enable mods; after that, mod settings live under **Options → Mod Options**. Steam Workshop files are ordinary `.pk3` files and work the same way.
- **Interface pass: no Android system sheets in game.** Author confirmation, update prompt, install permission, transfer progress and errors are now compact canvas-drawn panels using the same graphite/cyan language as the HUD and tactical map.
- **The white `AlertDialog` and grey `Toast` are gone.** Status messages are a small telemetry strip; update progress uses a thin cyan bar with a live percentage.
- **Smaller, calmer author confirmation.** The personal build's external-link sheet is 330 dp wide and carries only the two actions that matter: open, or cancel.
- **Update Centre unchanged underneath.** Manual check in `HUD CONTROLS`, plus a once-per-24-hours background check; public reads `update/public.json` → GitHub Release, personal reads its own manifest → author mirror, then SHA-256 before install.
- **Release integrity.** Every public APK has a SHA-256 in `SHA256SUMS.txt`; the updater verifies the hash before opening the installer.

## Download

| Build | Package | Use it if |
|---|---|---|
| **Public English** | `com.selaco.game.zeyi.github` | You want the public GitHub build, English by default with Chinese switch |
| **Personal Chinese** | `com.selaco.game.zeyi` | You received the author's personal build; it updates from a separate channel |

The public APK is attached to [Releases](../../releases/latest). The personal build is not distributed from this repository; it has its own manifest and mirror.

Release assets:

- `Selaco-Android-0.4.2.apk` — public build
- `Selaco-Android-0.4.2-source.zip` — complete source snapshot
- `SHA256SUMS.txt` — checksums for both

## Screenshots

<p align="center">
  <img src="docs/media/feature-touch.jpg" alt="Touch HUD" width="49%">
  <img src="docs/media/feature-wheel.jpg" alt="Native weapon wheel" width="49%">
</p>

<p align="center">
  <img src="docs/media/feature-map.jpg" alt="Full-screen tactical map" width="49%">
  <img src="docs/media/feature-icons.jpg" alt="Icon system" width="49%">
</p>

<p align="center">
  <img src="docs/media/feature-editor.jpg" alt="Button editor" width="49%">
  <img src="docs/media/feature-update.jpg" alt="Update Centre" width="49%">
</p>

## Feature detail

### 01 · Native engine, not a stream

The engine is cross-compiled for Android **arm64-v8a** with SDL2, OpenAL, ZMusic and Vulkan support. The APK runs `libSelaco.so` on the device; it does not remote-render a desktop session. Input goes through a native JNI transport, not a generic on-screen keyboard overlay.

### 02 · Touch HUD built for an FPS

- Left half drags movement; right half drags the camera.
- Tap the right half to fire; dedicated buttons cover ADS, reload, jump, crouch, sprint, dash-jump, use, flashlight, medkit, throw, marker, map, objectives, PDA, weapon slots and melee.
- Multi-touch passthrough lets a button finger become a look finger after a deliberate drag, so you do not lose aim while moving.
- Swipe inward from any screen edge to go back or close a menu — no permanent back button covering the game.
- Every control can be moved, resized, recoloured, faded or deleted in the button editor.

### 03 · Native weapon wheel

The wheel is driven by the game's own weapon selection. Hold the wheel, slide to a slot, release to switch. It is not a fake menu that sends a delayed key tap. The wheel also releases the held key correctly when the menu closes, so ALT / ADS do not stick.

### 04 · Tactical map and minimap

- Native square minimap with the game's own walls, secrets, supplies and enemy radar.
- Full-screen map with drag-to-pan, two-finger pinch zoom, recenter and tap-to-mark.
- Legend for goals, datapads, keycards, keycard doors, keypads and user markers.
- Tap a point on the map to drop a user marker; the marker is visible in the world and on the minimap.

### 05 · Icon system

Eight presets are built in: font, early ember, early outline, pixel white, SELACO original, minimal white, amber gold and mint hologram. You can apply a whole pack, or import one image for one key. The icon manager shows a live preview and can clear per-key overrides without touching the rest of the layout.

### 06 · Button editor and toolbar

The editor exposes move, resize, colour, alpha and delete. The toolbar itself is collapsible and draggable, so the right rail can be parked out of the way when you are aiming. Layouts are stored per device; changing a button never rewrites the game's own bindings.

### 07 · Gyro aim

Gyro is opt-in. Calibrate once per session, then tune gain, invert Y / X and toggle it from the HUD. It is designed for small corrections while the right thumb stays on the look area, not as a replacement for touch aiming.

### 08 · Performance preset

The v6 preset renders at **0.65 scale** and disables SSAO, dynamic shadows, bloom and motion blur. It targets Snapdragon 8 Gen 2-class devices and prioritises a stable frame time over maximum effects. You can still use the game's own graphics menu.

### 09 · Bilingual UI

The public APK starts in English. Open `HUD CONTROLS`, tap `Language: English`; it becomes `语言：中文`, then restart. The HUD text switches immediately; the game text and bundled translation load on the next launch. Switching back removes the Chinese companion files on the following launch.

### 10 · Update Centre

- **Automatic:** one check per 24 hours after the first frame. It stays silent when offline or up to date.
- **Manual:** `HUD CONTROLS → CHECK UPDATE`.
- **Public route:** `update/public.json` → latest GitHub Release APK.
- **Personal route:** `update/personal.json` → author mirror.
- **Integrity:** the downloaded APK is checked against the manifest SHA-256 before the system installer is opened.
- **No silent install:** Android always shows its own install confirmation. On Android 8+, allow "install unknown apps" for SELACO once, then check again.

### 11 · Privacy

No analytics, no telemetry, no account system. Network access is used only by the update checker. The app asks for all-files access because the engine must find `Selaco.ipk3` on Android 12+; the file is read from `/sdcard/Selaco/`.

## Update Centre in practice

The updater is a small, dependency-free part of the Android layer:

```text
HUD CONTROLS → CHECK UPDATE
        │
        ├── public build  → update/public.json  → GitHub Release asset
        └── personal build → update/personal.json → author mirror
                          │
                          ├── download APK
                          ├── SHA-256 check
                          └── Android package installer
```

`update/public.json` is intentionally boring: version code, version name, APK URL, SHA-256 and release notes. The app compares `versionCode` first, then the dotted version. A manifest with the same version is ignored.

If the hash does not match, the APK is deleted and the install is refused. If GitHub is unreachable, the public build falls back to the GitHub Releases API and reads `SHA256SUMS.txt`; the personal build only trusts its own manifest.

## Upstream sync

This port is based on [danillogical/GZSelaco-android](https://github.com/danillogical/GZSelaco-android). The current upstream base is **0.4.0** (`a9998db` / tag `v0.4.0`): it adds loading of `.pk3` mods from `/sdcard/Selaco/Mods/` on Android, on top of the 0.3.1 Android 17 startup fix.

Maintenance policy:

1. Check upstream commits and tags every **4 days**.
2. If upstream has a new tag or Android-relevant commit, apply it on top of the port branch.
3. Rebuild the engine and both APKs; keep the public and personal packages separate.
4. Bump the version, update both manifests, run the DEX/zip checks, then publish a new GitHub Release.
5. If the build fails, keep the old release online and report the failure instead of shipping a broken APK.

Upstream changes are not blindly copied: the touch layer, JNI transport and HUD live in this fork, so every upstream diff is reviewed against those files before it is merged.

## Install

1. Download `Selaco-Android-0.4.2.apk` from [Releases](../../releases/latest).
2. Copy your own `Selaco.ipk3` to `Internal storage/Selaco/` (the folder must be named exactly `Selaco`).
3. Install the APK and open it.
4. Grant **All files access** when prompted. This is how the engine finds `Selaco.ipk3` on Android 12+.
5. If the engine reports a missing IWAD, confirm the file is at `/sdcard/Selaco/Selaco.ipk3`.

Public package id: `com.selaco.game.zeyi.github`. It installs beside the official SELACO app and does not touch its data.

## Mods

Mods work on Android, including Steam Workshop mods (0.4.0 and later).

1. Copy the mod's `.pk3` into `Internal storage/Selaco/Mods/`, next to your `Selaco.ipk3`. Make the `Mods` folder if it doesn't exist.
2. Launch the game. The first time it finds a mod, it asks whether to enable mods. Say yes, and mods load from the next launch.
3. Mod settings are under **Options → Mod Options**. You can also switch mods on or off there.

**Steam Workshop mods** are ordinary `.pk3` files. Subscribe on Steam, then copy the file from `steamapps/workshop/content/1592280/<item number>/` on your PC.

**If the game won't start after adding a mod,** the mod is probably broken or was made for an older version of SELACO. Remove it from `Selaco/Mods/` and the game will start again.

## Controls

| Input | Action |
|---|---|
| Left half drag | Move / strafe |
| Right half drag | Look |
| Right half tap | Fire |
| On-screen buttons | Fire, ADS, reload, jump, crouch, sprint, dash jump, use, flashlight, medkit, throw, marker, map, objectives, PDA, weapon slots, melee |
| Swipe inward from any edge | Back / close menu |
| HUD CONTROLS | Gyro, sensitivity, layout editor, icon manager, changelog, update check, language |

Every button is editable: **HUD CONTROLS → Edit button layout**. Drag to move, use the size controls, long-press for colour/alpha/delete.

## Build from source

The complete source snapshot is attached to every release as `Selaco-Android-0.4.2-source.zip`. It includes the engine source, Android Java layer, SDL Java glue, Gradle project and the custom UI assets that are normally git-ignored.

Requirements:

- Linux or macOS build host
- JDK 17
- Android SDK 35
- Android NDK `28.2.13676358`
- CMake and Ninja
- A Linux/arm64 cross-toolchain if you are not on macOS

```bash
# 1. Build the Android dependency prefix (SDL2, OpenAL, ZMusic, ...)
./android/deps/build-deps.sh

# 2. Cross-compile the engine and stage libSelaco.so
./android/build-android.sh

# 3. Stage native libs, engine pk3s and SDL Java glue
./android/package-apk.sh --stage

# 4. Package the APK
cd android
./gradlew :app:assembleRelease
```

Release signing is optional. Set `SELACO_KEYSTORE`, `SELACO_STORE_PASSWORD`, `SELACO_KEY_ALIAS` and `SELACO_KEY_PASSWORD` if you have your own keystore; otherwise Gradle produces an unsigned APK. For a quick installable test build, use `./gradlew :app:assembleDebug`.

The game data is **not** part of the build. Put your own `Selaco.ipk3` in `Internal storage/Selaco/` before launching.

## Project layout

```text
android/
  app/src/main/java/      Android launcher, touch HUD, gyro, icon manager, updater
  app/src/main/java-sdl/  SDLActivity glue (normally ignored by git)
  app/src/main/assets/    launcher config, UI icons, optional language packs
  app/src/main/res/       launcher icon and Android resources
  deps/                   dependency build scripts
  build-android.sh        engine cross-compile
src/                      GZDoom / GZSelaco engine source
update/                   public and personal update manifests
docs/                     screenshots, licences and notes
```

## Release 0.4.2

- **Mods:** `.pk3` files in `/sdcard/Selaco/Mods/` are detected on startup; the first-run enable-mods gate and **Options → Mod Options** then work as on desktop. Steam Workshop files are supported.
- In-app **Update Centre** with automatic 24-hour checks, manual check, download progress, SHA-256 verification and system installer handoff.
- Separate update channels: GitHub Release for the public build, author mirror for the personal Chinese build.
- Fixed update checks missing a release while the CDN mirror was stale: both manifests are read and the higher build wins.
- Fixed the author confirmation sheet closing on the tap that opened it.
- Personal update check prefers the CDN manifest mirror and always downloads the APK from the CDN.
- Upstream **0.3.1** startup fix for Android 17 / SELinux, plus upstream **0.4.0** public-folder mod loading.
- Public build remains **English by default** with a built-in Chinese language switch.
- Dynamic version string in the HUD panel.
- README is English by default; the Chinese notes are hidden in a collapsed section until clicked.
- New sci-fi hero, feature cards and more real screenshots.
- `INTERNET` and `REQUEST_INSTALL_PACKAGES` permissions are now declared; no telemetry was added.

Checksums are in `SHA256SUMS.txt` on the release page. Verify before installing:

```bash
sha256sum -c SHA256SUMS.txt
```

## Credits

- **SELACO** — Altered Orbit Studios.
- **GZDoom** — the GZDoom contributors.
- **GZSelaco / Android base** — [danillogical/GZSelaco-android](https://github.com/danillogical/GZSelaco-android).
- **Android port, touch HUD, updater and build tooling** — [ZEYI0](https://github.com/ZEYI0).

SELACO is a commercial game. This project is not affiliated with or endorsed by Altered Orbit Studios. No game assets are redistributed. Engine and port code are licensed under **GPL-3.0**; see [LICENSE](LICENSE).
