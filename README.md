# jiexiang-tv

杰翔电视 IPTV 频道源自动更新（`channels.json`），并发布 **杰翔电视 语音版** APK 下载。

## 下载语音版

| 版本 | 说明 | 下载 |
| --- | --- | --- |
| **v1.0.1（最新）** | 语音版，新增切到后台自动停播、返回自动恢复，修复切到影视仓等应用后直播仍在后台出声的问题 | [Releases 下载](https://github.com/haonanren118/jiexiang-tv/releases/tag/v1.0.1) / [仓库直链](apk/jiexiang-tv-voice-v1.0.1.apk) |
| v0.1.9-voice | 语音版首个版本，在原版 v0.1.9 基础上对接夏杰语音 TV 版 | [Releases 下载](https://github.com/haonanren118/jiexiang-tv/releases/tag/v0.1.9-voice) / [仓库直链](apk/jiexiang-tv-voice-v0.1.9.apk) |

- 包名：`com.jiexiang.tv`，版本 v1.0.1（versionCode 20），最低 Android 5.0
- APK 大小 70169 字节，SHA-256：`5e85d50854f2b064cc6b2a8db8eeb58dd71220b46d93e9492350664de9d1ceac`

## v1.0.1 更新

- 切到后台（按主页键、打开影视仓或其他应用）时自动释放播放器，不再在后台继续出声；回到杰翔电视时自动恢复播放当前频道。
- 后台期间延迟触发的重试不会起播；切回时语音指令（如「湖南卫视」「下一台」）仍正常换台。
- 签名与 v0.1.9-voice 相同，已装 v0.1.9-voice 的盒子可以直接覆盖安装（无需卸载、设置保留）；原版（签名不同）仍需先卸载。

## 语音版能做什么

装好夏杰语音 TV 版后，按住遥控器语音键说话即可：

- 「我想看湖南卫视」「中央一台」「CCTV5+」「浙江卫视」——直接换到对应频道
- 「下一台」「上一台」——切换频道
- 找不到的频道会提示「未找到频道：xxx」

频道列表以仓库根目录的 `channels.json` 为准，应用内会自动拉取更新，无需随版本重装。

## 群友安装步骤

1. 安装 **夏杰语音 TV 版**（4.0.6.0 及以上，官方最新版）。
2. 打开夏杰语音，按引导完成：
   - 开启「无障碍服务」；
   - 把夏杰语音设为系统默认输入法；
   - 进入 夏杰语音 → **个性设置** → 自定义语音按键 → 按一下遥控器上的语音键完成绑定。
3. **卸载盒子里原来的杰翔电视原版**。语音版使用独立签名，与原版签名不一致，直接覆盖会提示安装失败；卸载会清除原版里保存的设置。已装 v0.1.9-voice 的可直接覆盖安装 v1.0.1（签名相同）。
4. 安装本语音版 APK，并**打开一次**（启动时会自动向夏杰语音注册为电视直播应用）。
5. 回到夏杰语音 → **个性设置** → 「电视直播」下拉，选择 **杰翔电视**，之后即可语音换台。

> 如果夏杰语音清过数据或重装过，请重新打开一次杰翔电视，让它重新注册。

## 注意事项

- 语音版只负责“接收换台指令”，录音由夏杰语音完成。遥控器需要是夏杰支持的语音遥控器：标准 USB 音频（UAC）型，或使用夏杰的「手机互动」用手机当麦克风。
- 纯 HID 透传型语音遥控器（如部分讯飞方案遥控器）盒子系统不认其音频通道，夏杰录不到声音，换任何 App 都无法语音。
- 语音版与原版杰翔电视签名不同，不能共存。

## 技术说明（对接方式）

语音版在原版 APK 上以 smali 补丁方式增加三个类，未改动原有播放逻辑：

- `VoiceBridge`：向夏杰语音注册，发送 `com.peasun.aispeech.action.app.register`（`package_name=com.jiexiang.tv`、`category=4` 语义直播）到 `com.peasun.aispeech`，并声明权限 `com.peasun.aispeech.aiopen.control`。
- `VoiceOpenService` / `VoiceOpenReceiver`：接收 `com.peasun.aispeech.action.live` 指令（`common`、`keyword`），也监听 `...app.register.require` 广播重新注册。
- `MainActivity`：新增 `handleVoiceIntent` 等，把频道名归一化后（央视/中央→CCTV、一套→1、去掉高清/HD/频道等后缀）在 `channels.json` 中匹配并切台；「下一台/上一台」触发上下换台。
- `MainActivity` 生命周期补丁（v1.0.1）：`onStop` 释放播放器并记录当前频道，`onStart` / `surfaceCreated` 回到前台时自动恢复播放；后台状态下跳过起播逻辑，阻止延迟重试在后台拉起播放器。

## 频道源

- `channels.json` 由自动任务更新，应用内更新地址：
  - `https://raw.githubusercontent.com/haonanren118/jiexiang-tv/main/channels.json`
  - `https://cdn.jsdelivr.net/gh/haonanren118/jiexiang-tv@main/channels.json`