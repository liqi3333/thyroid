<div align="center">
  <h1>Thyroid TNM Tool</h1>
  <p><strong>更像产品页展示的甲状腺癌 TNM 分期网页工具，含 PC 原版与独立手机版。</strong></p>
  <p><strong>简体中文</strong> | <a href="README.md">English</a></p>

  <p>
    <a href="https://github.com/liqi3333/thyroid/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/liqi3333/thyroid?display_name=tag&label=release" /></a>
    <a href="https://github.com/liqi3333/thyroid/releases"><img alt="下载次数" src="https://img.shields.io/github/downloads/liqi3333/thyroid/total?label=downloads" /></a>
    <a href="https://github.com/liqi3333/thyroid/actions/workflows/build-html.yml"><img alt="构建 HTML" src="https://github.com/liqi3333/thyroid/actions/workflows/build-html.yml/badge.svg" /></a>
    <a href="https://github.com/liqi3333/thyroid/actions/workflows/release.yml"><img alt="发布 HTML" src="https://github.com/liqi3333/thyroid/actions/workflows/release.yml/badge.svg" /></a>
  </p>

  <p>
    <a href="https://liqi3333.github.io/thyroid/"><img alt="打开 PC 网页" src="https://img.shields.io/badge/打开-PC%20网页-0ea5e9?style=for-the-badge" /></a>
    <a href="https://liqi3333.github.io/thyroid/mobile.html"><img alt="打开手机版网页" src="https://img.shields.io/badge/打开-手机版网页-f59e0b?style=for-the-badge" /></a>
    <a href="https://github.com/liqi3333/thyroid/releases/latest"><img alt="下载最新 HTML" src="https://img.shields.io/badge/下载-最新%20HTML-10b981?style=for-the-badge" /></a>
  </p>
</div>

## 项目简介

Thyroid TNM Tool 现在不只是一个单文件 HTML，而是已经整理成一个可公开访问、可自动发布、可在线使用的产品化网页项目。

当前提供两个明确分开的入口：

- **PC 网页版**：保留原始桌面布局与阅读体验
- **手机版网页**：单独的 `mobile.html`，专门为手机浏览器优化

本次最新更新为 **v2.2.0**，同步 **ATA 2025**、**NCCN 2025-2026** 与 **CSCO/CACA 2025**，界面全面重新设计，随访由动态疗效反应驱动。

## v2.2.0 更新亮点

### 界面重构
- 全新视觉系统：设计令牌、精致卡片、徽章与分节样式
- 一键预设演示场景，快速加载常见临床病例
- 输入区一键折叠/展开、Toast 提示、更整洁的导出设置弹窗
- 支持 Word/Excel 导出、复制输出与重置默认

### 2025 指南同步
- 随访内容同步 **ATA 2025 动态疗效反应分层**，并参考 NCCN 2025-2026 与 CSCO/CACA 2025
- DTC 随访与数值目标表：由动态疗效反应驱动（Tg/TgAb、TSH 目标按心骨风险调整）
- ATA 2025 降阶梯：低危 DTC 不常规 RAI；主动监测仅限腺内低危 cT1a（≤1 cm）N0 M0
- 术式严格联动：腺叶切除与全甲状腺切除分别决定 Tg 解读、RAI 适应证与 TSH 抑制目标

### 分病理类型路径
- 自动适配 DTC / MTC / ATC 的 AJCC 第 8 版分期规则，支持 T0 与侵袭性亚型（嗜酸细胞/低分化）
- **MTC**：术前嗜铬细胞瘤/MEN2 排除红线；基线降钙素 + CEA；RET 抑制剂（塞普替尼/普拉替尼）一线，多靶点药物（凡德他尼/卡博替尼/安罗替尼）随后
- **ATC**：当天评估气道/声带/吞咽并启动急症 MDT；快速分子检测；BRAF 突变首选达拉非尼 + 曲美替尼（含新辅助转化窗口）；NTRK 融合用拉罗替尼/恩曲替尼
- **RAIR-DTC**：无结构进展不启动全身药物；一线仑伐替尼（或索拉非尼/多纳非尼），二线卡博替尼；停止无效 RAI

### 安全与分期规则
- 关键安全红线与输入冲突警告
- 核心分期规则与权威参考文献板块
- 肿瘤倍增时间计算（<6 个月提示高进展风险）

## 网页版截图

<p align="center">
  <a href="https://liqi3333.github.io/thyroid/">
    <img src="docs/screenshots/thyroid-pc-web.png" alt="甲状腺癌 TNM 工具 PC 网页截图" width="900" />
  </a>
</p>
<p align="center"><em>PC 网页版</em></p>

<p align="center">
  <a href="https://liqi3333.github.io/thyroid/mobile.html">
    <img src="docs/screenshots/thyroid-mobile-web.png" alt="甲状腺癌 TNM 工具手机版网页截图" width="320" />
  </a>
</p>
<p align="center"><em>手机版网页</em></p>

## 这个项目现在有什么价值

- 可快速查看甲状腺癌 AJCC 第 8 版 TNM 分期（DTC/MTC/ATC 自动适配）
- ATA 2025 动态疗效反应驱动的随访，含 Tg/TSH 数值目标
- 在同一页面查看治疗计划与随访建议
- 无需后端，无需安装，网页可直接打开
- 既可在线使用，也可下载独立 HTML 离线打开
- 不强行做成同一套响应式，而是把 PC 和手机体验拆开做

## 访问入口

- GitHub 仓库：<https://github.com/liqi3333/thyroid>
- PC 在线页面：<https://liqi3333.github.io/thyroid/>
- 手机在线页面：<https://liqi3333.github.io/thyroid/mobile.html>
- 最新 Release：<https://github.com/liqi3333/thyroid/releases/latest>
- 全部 Releases：<https://github.com/liqi3333/thyroid/releases>

## 当前交付形态

仓库目前提供以下交付方式：

- `index.html`，PC 原版网页
- `mobile.html`，与最新双语随访版本保持同步的手机入口
- Release 附件：`Thyroid-TNM-Tool-2.2.0.html`
- Release 附件：`Thyroid-TNM-Tool-mobile-2.2.0.html`

## 快速开始

### 直接在线使用

- 打开 PC 网页：<https://liqi3333.github.io/thyroid/>
- 打开手机版网页：<https://liqi3333.github.io/thyroid/mobile.html>

### 下载独立 HTML

从这里下载最新版本：

- <https://github.com/liqi3333/thyroid/releases/latest>

下载后，直接用浏览器打开任意 HTML 文件即可。

### 本地构建

```bash
npm run build:html
```

构建产物：

```text
dist-html/Thyroid-TNM-Tool-2.2.0.html
dist-html/Thyroid-TNM-Tool-mobile-2.2.0.html
```

## 产品亮点

- 甲状腺癌 TNM 分期界面
- 治疗计划与随访建议面板
- 可独立分发的 HTML 版本
- PC 与手机分开的双入口网页
- GitHub Pages 在线部署
- GitHub Actions 自动构建与自动发布
- 中英文双语文档

## 自动发布流程

仓库已内置 GitHub Actions 自动化交付流程。

- 推送到 `main`：执行构建检查，并上传 HTML artifact
- 推送形如 `v2.2.0` 的标签：自动生成 PC + 手机版独立 HTML，并发布到 GitHub Releases
- GitHub Pages 同时托管 `index.html` 与 `mobile.html`

示例：

```bash
git tag v2.2.0
git push origin v2.2.0
```

## 项目结构

```text
.
├── docs/
│   └── RELEASE_TEMPLATE.md
├── scripts/
│   └── build-html-release.js
├── index.html
├── mobile.html
├── package.json
├── README.md
├── README.zh-CN.md
└── .github/workflows/
    ├── build-html.yml
    └── release.yml
```

## 注意事项

- 当前仓库只做网页交付，不含 EXE
- 医学内容仅供信息参考，不替代正式临床决策
