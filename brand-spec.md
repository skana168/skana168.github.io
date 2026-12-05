# Skana · brand spec

核实日期：2026-11-02。只记录能从公开页面、仓库和 App Store 查到的事实；没有出处的数字不写。

## Skana

- 身份：独立开发者，GitHub `skana168`。
- 现有标志：无图形标志，只有文字标志 `Skana.`（句点作为唯一标点）。
- 语言：中文优先，英文并列。
- 站点：`https://skana168.github.io/`（作品集），`https://skana168.github.io/devsweep/`（DevSweep 落地页），`https://skana168.github.io/moment-bloom-site/`（Moment Bloom 隐私与支持）。
- 公开仓库（2026-11-02）：DevSweep、moment-bloom-site、ohmygame、comet、Classical-Modern、Ryujinx（fork）、skana168.github.io。

## DevSweep（主角产品）

- 一句话：找出项目里的构建产物和依赖缓存，看清体积后只清理你勾选的内容。
- 平台：macOS、Windows。
- 技术：100% Rust。许可：MIT。状态：early alpha，落地页标注 v0.4.0。
- 本地优先：无云端、无账号，数据不出本机。删除默认进废纸篓，设置可改为永久删除。
- 覆盖：Flutter、Android、iOS、Java、Node、Python、Rust、.NET、Unity 项目，外加 Gradle、Maven、npm、pnpm、bun、Yarn、pub、CocoaPods、Go module、Playwright、Xcode DerivedData、Cargo registry、pip、Go build 等全局缓存。
- 图标：电光蓝 `#2D81FF` 的 D 字，斜切一道 sweep，墨黑底 `#111216`，圆角方块。
- 真实素材：
  - `design-demos/brand-assets/devsweep-icon.svg`（官方 SVG）
  - `design-demos/brand-assets/devsweep-icon.png`（256×256）
  - `design-demos/brand-assets/devsweep-main.png`（2720×900，浅色主题主窗口）
- 来源：`https://github.com/skana168/DevSweep`、`https://skana168.github.io/devsweep/`。

## Moment Bloom / 时刻烟花

- 一句话：一个倒计时应用，最后一秒变成一场烟花。
- 平台：iOS 15.0+、Android（应用内购买支持 Apple App Store / Google Play）。
- 版本：1.0.2，2026-10-29 更新；App Store ID `6815054376`。
- 三种倒计时：时长、指定时间段、指定结束时间。倒计时期间屏幕保持常亮。
- 免费内容：三种倒计时模式、经典烟花、生日烟花。
- Lifetime Pro：一次性非消耗型购买，解锁自定义多行文字烟花和全部文字烟花样式；不是订阅。
- 图标与界面气质：深夜黑底上的发光渐变环（粉、青、黄）与烟花；界面用薄荷 `#A8E6CF`、薰衣草 `#CDB4DB`、天蓝、蜜桃 `#FFB7A5` 的柔和大色块；倒计时是大号白色数字；文字烟花用衬线斜体。
- 真实素材：
  - `design-demos/brand-assets/mb-icon.png`（1024×1024）
  - `design-demos/brand-assets/mb-shot-1.jpg` … `mb-shot-6.jpg`（App Store 官方截图，1287×2796）
- 来源：`https://apps.apple.com/us/app/moment-bloom/id6815054376`、`https://skana168.github.io/moment-bloom-site/`。

## lessons-mode

- 一句话：面向 AI 编程 Agent 的 `LESSONS.md` 自我演进技能套件，让同一个坑只踩一次。
- 形态：Agent 无关的 `SKILL.md` 技能套件，四个技能——`lessons-mode`（路由）、`lessons-init`（初始化）、`lessons-review`（复盘计数）、`lessons-promote`（满 3 次晋升）。
- 安装：`npx skills add skana168/lessons-mode`；兼容 Claude Code、Cursor、Windsurf、OpenCode。
- 许可：MIT。状态：公开仓库（2026-12-03 创建），无版本号、无独立站点、无界面截图。
- 真实素材：
  - `assets/banner.svg`（1600×400）与 `assets/banner.png`（3200×800），来自仓库 `assets/`。
- 来源：`https://github.com/skana168/lessons-mode`。

## 色彩事实

| 来源 | 色值 | 用途 |
|---|---|---|
| DevSweep 图标 | `#2D81FF` | 主品牌蓝 |
| DevSweep 图标底 | `#111216` | 墨黑 |
| DevSweep 落地页 | `#1F5FD0` / `#8CBEFF` | 深蓝 / 反白蓝 |
| Moment Bloom 站点 | `#0D0D12` | 夜空底 |
| Moment Bloom 站点 | `#A8E6CF` / `#FFB7A5` / `#CDB4DB` | 薄荷 / 蜜桃 / 薰衣草 |
| Moment Bloom 站点 | `#F8F3EA` | 星光白 |

## 不能写的东西

- 下载量、用户数、评分、评价、媒体报道、奖项：没有公开出处，不编造。
- 不存在截图的界面：不画假 UI。产品图只用官方图标、官方截图和它们的裁切。
- DevSweep 的版本号只写 v0.4.0（落地页当前标注），不推断更新版本。