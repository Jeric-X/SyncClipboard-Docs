# 移动端文档截图规范

此文件供维护文档时使用，VitePress 构建和站内搜索均排除它。图片放在 `docs/public/images/mobile/`，只提交最终的 WebP。原始截图和预览文件留在仓库外。

## 设备与取景

| 项目 | 通用功能及 iOS | Android 专属功能 |
| --- | --- | --- |
| 设备 | **iPhone 16 Pro** 模拟器，使用 **iOS 27.2** 系统和对应版本的模拟器 SDK | 优先使用已连接的 Android 真机。涉及个人数据的系统菜单可用已有模拟器和演示数据 |
| 取景 | 竖屏原始全屏 PNG，**1206 × 2622 px**，不加机身边框 | 全宽截取与操作有关的完整设置分组，去掉整个系统状态栏、导航栏、悬浮球和无关配置 |
| 状态栏 | 统一为 09:41、满信号、满电，不显示通知或灵动岛活动 | 不保留时间、网速、运营商、双卡、通知等信息 |
| 语言与外观 | 简体中文、英语各拍浅色和深色，系统与应用语言一致，默认字号和蓝色主题 | 中文和英文分别截图。设置页切换 App 语言，选中文字和快捷磁贴使用对应的系统语言。深浅色可共用同一语言的局部图 |
| 网页宽度 | 单张最大 292 CSS px。两图间距 16 px，窄屏自动换行 | 最大 340 CSS px，按原始比例缩小 |

使用真实界面。关闭键盘和临时弹窗，等过渡动画、字体、图标和图片预览加载完成后再拍。同一场景的四张图保持相同滚动位置、选中项和数据，避免截断要说明的按钮。Android 裁切时保留分组标题、整张设置卡片和上下少量留白，不要露出上一张卡片的边缘。

## 示例内容与隐私

- 使用独立演示数据。服务器名称用「家里的电脑」或 “Home PC”，地址用 `http://192.168.1.20:5033`，用户名用 `demo`。密码保持遮挡。网络示例为「家庭 Wi-Fi」及 `192.168.1.0/24`。
- 首页上方用看展安排，下方用购物清单。历史记录沿用相同文字，首条标题「周末看展」，标签「周末」「出行」，英文对应 “Museum visit”, “Weekend”, “Travel”。
- 自定义分类名称和标签都用「资料」（Reference），勾选「链接」和「文件」，「类型与标签」选「并且」。
- 文档首页配图（`intro`）使用「历史」页，与 `intro-history` 中的桌面截图保持记录内容和顺序一致。首条收藏「发布文档前的检查清单」（Documentation checklist），下方依次是文档链接和品牌色。桌面窗口尺寸为 760 × 518，浅色用白底，深色用黑底，按 2 倍分辨率截取。保留两端的 WebP 原图。
- 首页和对外展示共用的合成图放在 `assets/screenshots/intro/{zh|en}-{light|dark}.png`。`IntroHistory.vue` 根据语言和主题直接引用对应的 PNG。按首页布局导出 1920 × 1440 的透明 PNG，保留阴影。导出时桌面窗口的圆角半径用 38 px（成图尺寸），在浅色和深色背景上检查有无残边。
- 网络规则页滚动到底部，确保同一张图里能看到网段、条件组合、匹配预览和「保存规则」按钮。
- 发布前按原尺寸检查。不要保留真实账号、密钥、局域网名称或地址、个人剪贴板、短信、验证码和通知。隐私内容与目标区域重叠时，用演示数据重拍。
- 复用已有的同机型、同系统版本模拟器。没有匹配实例时先询问用户，避免混用不同版本的系统界面。真机截图前确认目标应用和页面，避免更改用户的授权、同步开关或系统外观。截图后恢复 App 原有的语言设置。完成后恢复模拟器原有外观和状态栏设置。

## 手动同步

- 分享菜单（`share`）在系统「照片」中选中模拟器自带的瀑布照片，展开分享菜单，保留照片预览、选中标记和 SyncClipboard 图标。不要从 SyncClipboard 分享给自己。
- 长按应用图标（`app-menu`）保留应用图标和完整菜单，裁掉键盘。本次从原图左上角向右 332 px、向下 522 px 处截取 860 × 1092 px。图标位置变化时重新取景，并在 `MobileScreenshot` 中传入实际宽高。
- Android 选中文字（`selection`）保留选区和展开的「上传」菜单。快捷磁贴（`tiles`）和桌面快捷方式（`shortcuts`）分别保留一对磁贴和完整的设置分组。

## 采集与转换

先列出现有设备，选定目标后使用完整 UDID 或序列号，避免在多台设备上误操作。下面的命令从文档仓库根目录执行。将 `IOS_ID`、`ANDROID_ID` 设为对应设备标识，`OUT` 指向仓库外的临时目录。

本次使用 Xcode 27.2、运行时构建 `24B8117` 和模拟器「SyncClipboard 文档 iPhone 16 Pro」。同一版本号可能有多个运行时，先用 `xcrun simctl list runtimes -j` 确认目标运行时的 `supportedDeviceTypes` 包含 iPhone 16 Pro。若安装了多个 Xcode，可在当前终端通过 `DEVELOPER_DIR` 指向对应版本的 `Contents/Developer`。

```sh
xcrun --sdk iphonesimulator --show-sdk-version
xcrun simctl list devices available
adb devices -l

xcrun simctl ui "$IOS_ID" appearance
xcrun simctl status_bar "$IOS_ID" list
xcrun simctl status_bar "$IOS_ID" override --time 9:41 --batteryState discharging --batteryLevel 100 --wifiBars 3 --cellularBars 4
xcrun simctl ui "$IOS_ID" appearance light
xcrun simctl io "$IOS_ID" screenshot "$OUT/zh-light-home.png"
cwebp -lossless -m 4 "$OUT/zh-light-home.png" -o docs/public/images/mobile/zh-light-home.webp
```

切换到 `dark` 并重复拍摄，再切换语言拍另一组。若原先没有状态栏覆盖，完成后执行 `xcrun simctl status_bar "$IOS_ID" clear`。若原先已有覆盖，按记录恢复原值。

Android 先确认屏幕只显示目标设置。根据原图测量裁切起点和高度。下面是本次后台任务图的坐标，页面、字号或设备改变后需重新测量。

```sh
adb -s "$ANDROID_ID" exec-out screencap -p > "$OUT/background.png"
cwebp -lossless -crop 0 340 1272 1320 "$OUT/background.png" -o docs/public/images/mobile/android-background.webp
```

## 文件名和引用

- 通用图用 `{zh|en}-{light|dark}-{场景}.webp`。现有场景为 `settings`、`server`、`home`、`sync`、`history`、`record`、`categories`、`category-editor`、`network`、`share`、`app-menu`、`widgets`、`permissions`、`intro`。
- Android 局部图中文用 `android-{场景}.webp`，英文用 `en-android-{场景}.webp`，现有场景为 `background`、`permissions`、`recovery`、`sms`、`selection`、`tiles`、`shortcuts`。以后配齐四套时，用通用命名规则并保留场景名中的 `android-` 前缀。
- 通用图参考 [服务器配置](./servers.md) 和 [英文页](../en/mobile/servers.md) 中的 `MobileScreenshot`。两张图并排时包在 `<div class="mobile-pair">` 内。真机局部图参考 [Android 后台同步](./sync.md#android-background)。
- 用页面的语言写 `alt`，指出按钮位置或开关状态。运行 `npm run docs:build`，并在本地预览检查两种语言、两种主题和约 390 px 宽的手机布局。点开原图复核清晰度与隐私。
