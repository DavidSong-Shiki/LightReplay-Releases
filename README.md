<p align="center">
  <img src="docs/images/hero.png" alt="LightReplay：后台缓存最近一段画面和声音，按 Ctrl + Alt + F10 保存回放" width="880">
</p>

<p align="center">
  <a href="https://github.com/DavidSong-Shiki/LightReplay-Releases/releases/latest"><b>⬇ 下载最新版</b></a>
  &nbsp;·&nbsp; Windows 10 / 11 x64 &nbsp;·&nbsp; NVIDIA 显卡 &nbsp;·&nbsp; 免费、离线、不上传
</p>

---

LightReplay 是 Windows 上的即时重放工具。它在后台一直保留最近一段屏幕画面和声音，精彩时刻发生之后再按快捷键，就能把刚才那段存成视频，不用提前开始录制。

<p align="center">
  <img src="docs/images/how.png" alt="工作方式：后台缓存最近 N 秒，按快捷键保存成 MP4 或 MKV" width="880">
</p>

## 快速开始

1. 到 [最新版本](https://github.com/DavidSong-Shiki/LightReplay-Releases/releases/latest) 下载 `LightReplay-<版本>-Setup.exe`，运行安装。只为当前用户安装，不需要管理员权限。
2. 从开始菜单打开 LightReplay。它会自动开始捕获，然后最小化到托盘也会继续工作。
3. 玩游戏时，按 **Ctrl + Alt + F10** 保存最近一段。听到“叮咚”一声就存好了。

| 快捷键 | 作用 |
|---|---|
| **Ctrl + Alt + F10** | 保存最近一段回放 |
| **Ctrl + Alt + F9** | 开始 / 停止捕获 |

两个快捷键都可以在“偏好 → 按键”里改。

## 界面

<p align="center">
  <img src="docs/images/screens.png" alt="首页、偏好·录制、偏好·声音（深色）三张截图" width="880">
</p>

- **首页**：显示已缓存多久、录制规格、系统声音和麦克风的电平。橙色大按钮就是保存。
- **偏好**：分成录制、声音、按键、系统四组。录制参数要先停止捕获才能改。
- 支持浅色、深色和跟随系统。

默认是 1080p、60 FPS、20 Mbps，保留最近 60 秒。

| 选项 | 可选范围 |
|---|---|
| 分辨率 | 720p / 1080p / 原始 |
| 帧率 | 30 / 60 FPS |
| 保留时长 | 10 秒 – 60 分钟；时间较长或码率较高时自动改用磁盘缓存 |
| 画质 | 12 / 20 / 35 Mbps，或自定义 2–150 Mbps（每分钟约 码率 × 7.5 MB） |

想更省资源，可以改用 720p / 30 FPS。

## 声音与分轨

<p align="center">
  <img src="docs/images/tracks.png" alt="一段回放里的音轨：混合、麦克风、游戏、Discord" width="880">
</p>

- 系统声音和麦克风可以分别开关、选设备，录制音量 0–200%。设备拔掉再插回会自动重连。
- 开启“分轨保存应用声音和麦克风”后，正在发声的程序会被自动识别，各存一条带名字的音轨，方便后期单独调音量。
- “排除应用”可以让某个程序不单独成轨，或者完全不录（例如不想录进队友语音）。
- 分轨和排除需要 Windows build 20348 或更新版本。

### 导出格式

| 格式 | 内容 | 适合 |
|---|---|---|
| **MP4**（默认） | H.264 + AAC | 直接分享，绝大多数播放器都能打开 |
| **MKV** | H.264 + 无损 PCM | 后期剪辑；每条立体声音轨约 11.5 MB / 分钟 |

保存时会按当时前台的游戏自动建子文件夹，例如 `视频\LightReplay\Counter-Strike 2`。桌面和认不出的程序放进 `desktop`。

## 托盘

<p align="center">
  <img src="docs/images/tray.png" alt="托盘图标：已停止、正在捕获、正在恢复" width="880">
</p>

关闭或最小化窗口后，LightReplay 会继续在托盘录制。单击图标打开窗口，右键可以保存、开始/停止、打开文件夹、安装更新，或退出。

游戏切换全屏、改分辨率，甚至显卡驱动重置之后，它都会自动重新接上，不用手动重开。

## 更新

每次启动都会检查新版本。有更新时点通知、托盘菜单或“偏好 → 系统”里的按钮，软件会自动下载，校验签名和 SHA-256，然后安装并重启。

> [!IMPORTANT]
> 更新和从托盘退出都会丢掉还没保存的回放。想留下的片段，请先保存。

## 系统要求

- Windows 10 / 11 x64
- NVIDIA 显卡，驱动支持 NVENC API 12.1；要录的显示器必须接在这块显卡上
- 只支持 SDR：开着 Windows HDR 时无法开始捕获

## 需要知道的限制

- 录的是**整块显示器**，不是单个窗口。桌面、通知、切出去的窗口都会录进去。
- 不录鼠标光标；游戏自己画的准星会录到。
- 暂不支持 HDR、旋转屏幕和混合显卡跨 GPU 捕获。
- 只在 RTX 5090 上测试过。独占全屏、受保护内容和反作弊环境没有逐个验证，不保证所有游戏都兼容。

## 安装包校验

安装包没有代码签名，SmartScreen 可能提示“未知发布者”。可以先核对校验值：

```powershell
Get-FileHash .\LightReplay-<版本>-Setup.exe -Algorithm SHA256
```

结果应与同一版本的 `LightReplay-v<版本>-SHA256SUMS.txt` 一致。

每个版本附带的文件：

| 文件 | 用途 |
|---|---|
| `LightReplay-<版本>-Setup.exe` | 安装包，下载这个 |
| `LightReplay-v<版本>-SHA256SUMS.txt` | 安装包的 SHA-256 校验值 |
| `update.txt`、`update.sig` | 软件内更新用，不用手动下载 |

升级会沿用原来的安装目录，录像和设置都保留。卸载时可以选是否删除设置，已保存的录像不会被删。

## 数据与隐私

| 内容 | 位置 |
|---|---|
| 设置 | `%LOCALAPPDATA%\LightReplay\settings.ini` |
| 日志 | `%LOCALAPPDATA%\LightReplay\LightReplay.log` |
| 磁盘缓存 | `%LOCALAPPDATA%\LightReplay\ReplayCache` |

录像和日志只存在你的电脑上。软件只在检查更新时连接 GitHub，不上传任何录像或日志，不读取游戏内存，也不修改游戏文件。开机自启动默认关闭。

遇到问题时，可以在“偏好 → 系统”里点“导出诊断日志”。它会在下载文件夹生成一个 ZIP，里面有日志、崩溃记录和显卡驱动信息，发不发给开发者由你决定。
