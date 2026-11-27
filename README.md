# NuxtMR

新版 MIUI 官方 ROM 仓库网站，基于 Nuxt 4 构建。

The new version of MIUI Official ROM Repository website, built with Nuxt 4.

## 项目简介 | Project Overview

NuxtMR 是一个 MIUI ROM 下载网站，提供小米/红米/POCO 等设备的官方 ROM 下载服务，包括稳定版、开发版等多个版本的卡刷包和线刷包。

NuxtMR is a MIUI ROM download website that provides official ROM download services for Xiaomi/Redmi/POCO devices, including recovery and fastboot ROMs for stable and weekly versions.

## 技术栈 | Tech Stack

- **框架**: Nuxt 4 + Vue 3
- **UI 框架**: MDUI
- **国际化**: @nuxtjs/i18n (中文/English)
- **样式**: CSS
- **包管理器**: pnpm
- **数据源**: [miroms](https://github.com/HegeKen/miroms) 导出的 JSON API (`https://api.miuier.com/api/v1`)
- **爬虫**: Python 脚本（miroms 仓库 `scripts/`）

## 主要功能 | Features

- 📱 **设备 ROM 查询** - 按设备代号查看所有可用 ROM
- 📅 **开发版追踪** - 每周更新开发版 ROM 信息
- 🛠️ **工具页面** - 提供刷机工具和相关资源
- 🌙 **暗黑模式** - 支持明暗主题切换
- 🌐 **双语支持** - 中文/English 界面
- 📱 **响应式设计** - 适配桌面端和移动端

## 项目结构 | Project Structure

```
NuxtMR/
├── app/
│   ├── assets/          # 静态资源 (CSS)
│   ├── components/      # Vue 组件
│   ├── composables/     # 组合式函数
│   ├── config/          # 配置文件
│   ├── pages/           # 页面路由
│   │   ├── devices/     # 设备 ROM 页面
│   │   ├── mobile/      # 移动端页面
│   │   └── weekly/      # 开发版页面
│   ├── plugins/         # 插件
│   └── utils/           # 工具函数
├── i18n/                # 国际化配置
├── public/
│   ├── MRData/          # Git Submodule - 旧数据与资源（已迁移，见「数据更新」）
│   │   ├── assets/      # MDUI 组件和 JS 库（旧版静态站点）
│   │   ├── data/        # 旧 JSON 数据源（已迁至 miroms，仅作对照）
│   │   └── scripts/     # Python 爬虫脚本（历史版本）
│   └── images/          # 图片资源
├── nuxt.config.ts       # Nuxt 配置
├── package.json         # 项目依赖
└── tsconfig.json        # TypeScript 配置
```

## 快速开始 | Quick Start

### 环境要求 | Requirements

- Node.js >= 20
- pnpm >= 8

### 安装步骤 | Installation

1. **克隆项目（包含子模块）**

```bash
git clone --recurse-submodules https://github.com/HegeKen/NuxtMR.git
cd NuxtMR
```

如果已克隆但未初始化子模块：

```bash
git submodule update --init --recursive
```

2. **安装依赖**

```bash
pnpm install
```

3. **开发模式运行**

```bash
pnpm run dev
```

访问 http://localhost:3000 查看网站。

### 构建生产版本 | Build for Production

```bash
pnpm run build
```

构建产物将生成在 `.output/public` 目录。

### 预览生产版本 | Preview Production Build

```bash
pnpm run preview
```

## 数据更新 | Data Update

> **数据源已迁移**：站点数据现由 [miroms](https://github.com/HegeKen/miroms) 数据仓库（MySQL → `api/v1`）提供，前端通过 `https://api.miuier.com/api/v1` 读取（见 `app/config/api.ts` 的 `BASE_URL`）。`public/MRData` 子模块里的 `data/` 已迁移并冻结，仅作迁移对照；`assets/`、`scripts/` 也转为历史保留，迁移路径对照见 [MRData README](https://github.com/HegeKen/MRData/blob/Nuxt3/README.md)。
>
> **Data source has been migrated**: the site data is now served by the [miroms](https://github.com/HegeKen/miroms) repository (MySQL → `api/v1`) and consumed from `https://api.miuier.com/api/v1` (see `BASE_URL` in `app/config/api.ts`). The `data/` folder in the `public/MRData` submodule has been migrated and frozen; `assets/` and `scripts/` there are kept for history. See the [MRData README](https://github.com/HegeKen/MRData/blob/Nuxt3/README.md) for the path mapping.

更新数据的正确流程：

1. 在 miroms 仓库更新数据库 → `python3 scripts/exporter.py` 导出 → 部署 `api.miuier.com`（详见该仓库 README 与 `scripts/push.py`）。
2. 本站无需改动数据文件；如需切换数据源，只改 `app/config/api.ts` 的 `BASE_URL`。

How to update data:

1. Update the database in the miroms repository → export with `python3 scripts/exporter.py` → deploy `api.miuier.com` (see its README and `scripts/push.py`).
2. Nothing to change in this repo; to point at another data source, only `BASE_URL` in `app/config/api.ts` needs editing.

子模块仍用于保留历史数据与资源，同步其最新提交：

The submodule is kept for legacy data and assets; to sync its latest commits:

```bash
cd public/MRData
git pull origin Nuxt3
cd ../..
git add public/MRData
git commit -m "Update MRData"
```

### Python 爬虫脚本 | Python Crawler Scripts

爬虫与导出脚本已统一到 [miroms](https://github.com/HegeKen/miroms) 仓库的 `scripts/` 目录，`public/MRData/scripts/` 为历史版本（与本仓库共用同一个 `miroms` 数据库）。

Crawler and exporter scripts now live in `scripts/` of the [miroms](https://github.com/HegeKen/miroms) repository; `public/MRData/scripts/` is the historical version (sharing the same `miroms` database).

如需继续使用旧脚本，依赖安装方式不变：

The legacy scripts still install their dependencies the same way:

```bash
cd public/MRData/scripts
pip install -r requirement.txt
```

## 部署 | Deployment

项目使用 GitHub Actions 自动部署到 GitHub Pages。

The project is automatically deployed to GitHub Pages using GitHub Actions.

触发条件：
- 推送代码到 `Nuxt3` 分支
- 手动触发 `workflow_dispatch`

## 贡献 | Contributing

欢迎提交 Issue 和 Pull Request！

Contributions are welcome via Issues and Pull Requests!

## 链接 | Links

- **网站**: https://roms.miuier.com
- **数据 API**: https://api.miuier.com/api/v1
- **数据仓库**: https://github.com/HegeKen/miroms
- **旧数据仓库（已迁移）**: https://github.com/HegeKen/MRData
