# 日子有颜色 · 三万天心情日历

把人生设为 30,000 个日格，每天只选一次心情，为当天留下一个颜色。

项目包含可离线运行的交互 DEMO、V0.1 / V0.2 产品需求文档（Markdown + Word）以及界面预览图。当前版本为网页 DEMO（非安卓 APK），双人共同空间为同一浏览器内的模拟。

## 快速体验

双击 `demo/DEMO.html`，用 Chrome 或 Edge 打开即可，单文件、无需安装依赖。

也可以起本地静态服务：

```bash
cd demo
python3 -m http.server 8765
# 打开 http://localhost:8765/DEMO.html
```

手机与电脑在同一 Wi-Fi 时，可用电脑局域网 IP 访问。

## 核心功能

- **五档心情**：很低落 / 有点低落 / 平平静静 / 心情不错 / 开心，对应五档高区分度颜色
- **每天记录**：文字（最多 1000 字）+ 图片（最多 3 张，浏览器本地压缩存储，不上传）
- **三万天地图**：人生总览、年份与月份视图，支持补填历史日期
- **两个人**：创建共同空间，分享当天心情、文字与图片，查看共同时间线（DEMO 内为模拟）
- **数据与备份**：示例模式 / 个人模式分离，支持 JSON 导出与恢复

## 下载 macOS 桌面版（3.1.0）

- **安装包**：[DaysInColor-v3.1.0-macOS-arm64.zip](https://github.com/xigua-zhou/DaysInColor/releases/download/v3.1.0/DaysInColor-v3.1.0-macOS-arm64.zip)（见 [Releases](https://github.com/xigua-zhou/DaysInColor/releases/tag/v3.1.0)）
- **系统要求**：macOS 14.0 及以上，Apple Silicon（arm64）；本包为通用 Mach-O 单架构 arm64，不支持 Intel。
- **SHA-256**：`7c16266406dd1e6c57e02e731e8a7bca5d26915bd519e15daf49b20f05487fec`
- **安装**：解压得到 `日子有颜色.app`，拖入「应用程序」。
- **未公证说明**：应用仅做 ad-hoc 签名，**未经过 Apple 公证（notarized）**，直接双击会被 Gatekeeper 拦截。首次请右键选择「打开」；如提示已损坏，可在终端执行：

```bash
xattr -dr com.apple.quarantine /Applications/日子有颜色.app
```

> 放行来自互联网的未公证应用前请自行确认来源。安装包只含应用本体（已移除 dSYM 调试符号，重做 ad-hoc 签名），不含源码、个人数据或本地构建路径；Swift 源码不在本仓库公开。

### 桌面版功能（3.1.0）

- **今日**：五档心情、每日图文、人生进度
- **心情日历**：一月 / 一年 / 三万天三种时间尺度
- **人生轨迹**：生命树、人生节点、指标曲线
- **地球 Online**：愿望、成就、第一次与人生体验
- **回忆录**：图文时间轴、照片墙、历史检索
- **桌面卡片**：轻量化记录入口

> 当前仓库公开内容为网页 DEMO、PRD、产品文档与桌面版安装包；桌面版 Swift 源码未公开。

## 目录结构

```
.
├── demo/
│   ├── DEMO.html        # 单文件可运行 DEMO
│   ├── index.html       # 多文件版入口
│   ├── app.js           # 交互逻辑
│   └── style.css        # 样式
├── docs/
│   ├── PRD_V0.2.md      # 最新需求文档
│   ├── PRD_V0.1.md      # 初版需求文档
│   ├── 日子有颜色_PRD_V0.2.docx
│   ├── 日子有颜色_PRD_V0.1.docx
│   ├── 使用说明.md
│   └── 验证记录_V0.2.md
└── screenshots/
    ├── 界面预览_V0.2.png
    └── 界面预览.png
```

## 界面预览

![界面预览 V0.2](screenshots/界面预览_V0.2.png)

## 版本说明

- **V0.2**：五档更鲜明的颜色、文字与图片记录、两个人的共同空间（DEMO 模拟）
- **V0.1**：三万天心情地图基础 DEMO 与初版 PRD

正式规划：先落地安卓 MVP（桌面心情小组件 + 本地数据库 + 备份恢复），再实现联网版双人账号、邀请、权限与云端同步。
