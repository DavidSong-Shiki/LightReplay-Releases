<p align="center">
  <img src="docs/images/hero.png" alt="LightReplay：几乎不占性能的游戏即时回放" width="880">
</p>

<p align="center">
  <a href="https://github.com/DavidSong-Shiki/LightReplay-Releases/releases/latest"><b>⬇ 下载最新版</b></a>
  &nbsp;·&nbsp; <a href="https://gitee.com/zhengliang-song/LightReplay-Releases/releases">国内镜像（Gitee）</a>
  &nbsp;·&nbsp; 安装包 2.4 MB &nbsp;·&nbsp; Windows 10 / 11 x64 &nbsp;·&nbsp; NVIDIA 显卡 &nbsp;·&nbsp; 免费、离线、不上传
</p>

---

LightReplay 是 Windows 上的即时重放工具。它在后台一直保留最近一段屏幕画面和声音，精彩时刻发生之后再按快捷键，就能把刚才那段存成视频，不用提前开始录制。

<p align="center">
  <img src="docs/images/how.png" alt="工作方式：后台缓存最近 N 秒，按快捷键保存成 MP4 或 MKV" width="880">
</p>

## 为什么用 LightReplay

### 1. 占用极低，开着玩游戏也感觉不到

<p align="center">
  <img src="docs/images/perf.png" alt="实测占用：CPU 总占用 0.25%，显卡 3D 0.05%，NVENC 约 2.5%，内存工作集约 108 MB" width="880">
</p>

- **画面不经过 CPU**：抓屏、缩放、转色、编码全在显卡里完成，CPU 只负责打包数据。
- **不和游戏抢显卡**：编码用 NVIDIA 独立的 NVENC 硬件单元，游戏用的 3D 核心几乎不碰。
- **原生小程序**：C++ 直接调用 Windows 和 NVIDIA 接口，安装包 2.4 MB，没有浏览器内核、运行库或常驻服务。
- **保存也不卡**：保存在低优先级线程里进行，不影响正在进行的录制和游戏。
- 窗口关到托盘后不再绘制界面；资源曲线可以在偏好里关掉。

> 上图是在 Ryzen 7 9800X3D + RTX 5090 上实测（1080p 60 FPS、35 Mbps、缓存 3 分钟、系统声音 + 麦克风 + 自动分轨，30 秒平均）。不同硬件和设置结果会不同，游戏帧率的影响还没有系统测量。

### 2. 自动识别正在出声的程序，自动分轨

<p align="center">
  <img src="docs/images/tracks.png" alt="自动分轨：cs2 和 Discord 各成一条音轨，已排除的 Spotify 不录" width="880">
</p>

- **不用提前选程序**：LightReplay 持续查看系统里正在播放的音频会话，游戏、语音、浏览器一出声，就各自开始单独录。
- **只留有声音的轨道**：保存时只把这段回放里真的出过声的程序写成音轨，并用程序名命名，剪辑软件里一眼就能分清。
- **混合轨照样有**：第一条是完整的系统声音，第二条是麦克风，后面才是各个程序，直接播放也正常。
- **想不录谁就不录谁**：“排除应用”可以让某个程序不单独成轨，或者连混合轨里也去掉（例如不想录进队友语音或音乐）。
- MKV 可以选无损 PCM 音频，后期调音不损失音质。

### 3. 其他好用的地方

| | |
|---|---|
| **不用提前开录** | 一直缓存最近 10 秒到 60 分钟；时间长或码率高时自动改用磁盘缓存，不占满内存 |
| **按游戏自动归档** | 保存时按前台游戏建子文件夹，例如 `LightReplay\Counter-Strike 2` |
| **自己恢复** | 切全屏、改分辨率、显卡驱动重置、耳机拔插后自动重新接上，不用重开软件 |
| **安静的反馈** | 保存成功响一声“叮咚”，托盘图标显示正在捕获 / 已停止 / 正在恢复 |
| **安全的自动更新** | 下载后校验签名和 SHA-256 才安装 |
| **完全本地** | 不需要账号，不上传录像或日志；只在检查更新时连接 GitHub（连不上时改连 Gitee 镜像） |

## 快速开始

1. 到 [最新版本](https://github.com/DavidSong-Shiki/LightReplay-Releases/releases/latest) 下载 `LightReplay-<版本>-Setup.exe`，运行安装。GitHub 打不开的话用 [Gitee 镜像](https://gitee.com/zhengliang-song/LightReplay-Releases/releases)，安装包相同。只为当前用户安装，不需要管理员权限。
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

## 声音设置

- 系统声音和麦克风可以分别开关、选设备，录制音量 0–200%。
- 分轨和排除需要 Windows build 20348 或更新版本；更早的系统只录混合声音和麦克风。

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

每次启动都会检查新版本，连不上 GitHub 时自动改用 Gitee 镜像。有更新时点通知、托盘菜单或“偏好 → 系统”里的按钮，软件会自动下载，校验签名和 SHA-256，然后安装并重启。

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

录像和日志只存在你的电脑上。软件只在检查更新时连接 GitHub（连不上时改连 Gitee 镜像），不上传任何录像或日志，不读取游戏内存，也不修改游戏文件。开机自启动默认关闭。

遇到问题时，可以在“偏好 → 系统”里点“导出诊断日志”。它会在下载文件夹生成一个 ZIP，里面有日志、崩溃记录和显卡驱动信息，发不发给开发者由你决定。
