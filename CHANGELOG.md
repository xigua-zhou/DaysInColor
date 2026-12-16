# Changelog

## 3.1.0 — 2026-12-16（桌面界面素材）

- 新增 `assets/desktop/`：7 张 macOS 3.1.0 实际桌面界面截图（示例数据）与 35 秒图文导览视频 `DaysInColor-3.1-macOS.mp4`（图文导览，非屏幕录制）。
- 中英文 README 增加可点击视频链接、首张心情日历预览与其余 6 张折叠图集，并注明素材来源与示例数据性质。

## 3.1.0 — 2026-12-16（视觉与文档）

- 新增系列统一横幅 `assets/banner.png`（附 SVG 源），置于中英文 README 首页。
- 中英文 README 保留首屏桌面版下载入口，案例与结构说明同步更新。

## 3.1.0 — 2026-12-16

- 发布 macOS 桌面版安装包（Apple Silicon / macOS 14.0+）：`DaysInColor-v3.1.0-macOS-arm64.zip`。
- 安装包仅含应用本体：移除 `LifeMoodCard.dSYM` 调试符号，未打包源码与个人数据，重新做 ad-hoc 签名。
- 表头补充桌面版下载链接；明确仅支持 Apple Silicon（arm64）、macOS 14.0+。
- 签名说明：临时签名（ad-hoc），未经过 Apple 公证，系统可能拦截；请核对来源与 SHA-256，无法打开可使用网页 DEMO。不提供绕过系统保护的命令。

## 3.1.0 — 桌面应用版本（本机编译产物）

- 桌面版为 `日子有颜色.app` 3.1.0（build 9），macOS 14.0+，仅 Apple Silicon（arm64）。
- 安装包已发布在前述 Release；仓库不包含 Swift/Xcode 源码。

## V0.2 — 2026-12-14

- 交互 DEMO：五档更鲜明的颜色、每日文字（最多 1000 字）与图片（最多 3 张，本地压缩存储）。
- 新增「两个人」共同空间（DEMO 内为同浏览器模拟、演示邀请码）。
- 新增数据导出/恢复（JSON 备份，按模式隔离）。
- PRD 更新为 V0.2（Markdown + Word）。

## V0.1 — 2026-12-14

- 首个可离线运行的网页 DEMO：三万天日历、五档心情、个人记录。
- 初版 PRD（Markdown + Word）与验证记录。
