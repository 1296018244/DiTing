<div align="center">

# 谛听 DiTing

**你的私人视频知识库 — 本地 ASR · AI 分析 · 沉浸式阅读**

[![GitHub Release](https://img.shields.io/github/v/release/Yamico/DiTing?style=flat-square&logo=github)](https://github.com/Yamico/DiTing/releases)
[![Docker Image](https://img.shields.io/badge/Docker-ghcr.io%2Fyamico%2Fditing-2496ED?style=flat-square&logo=docker&logoColor=white)](https://ghcr.io/yamico/diting)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

</div>

> **谛听**，佛教神话中地藏菩萨的坐骑，相传"谛听善辨万物之声，伏地而听，可知天下事"。
> 取此名，寓意本项目对音视频内容的精准识别与深度理解。

<div align="center">
  <img src="doc/assets/demo.png" alt="DiTing Demo" width="90%">
  <img src="doc/assets/demo02.png" alt="DiTing Detail" width="90%">
  <img src="doc/assets/demo03.png" alt="DiTing Mindmap" width="90%">
  <img src="doc/assets/demo04.png" alt="DiTing Browser" width="90%">
</div>

---

## 项目简介

DiTing 是一个**自托管的本地优先**视频知识库系统。它能将 B站、YouTube、抖音等平台的视频（以及本地音视频文件）转化为可搜索、可分析、可标注的结构化文本资产。

核心理念：**收藏 → 转写 → 分析 → 沉淀**，把碎片化的视频信息变成你的私人知识库。

### 最近更新（2026-04-23）

- **问答支持图片输入**：Windows 截图后可直接 `Ctrl+V` 粘贴到问答框，单次最多支持 4 张图片，并会在发送前显示预览。
- **回答不再局限于转写原文**：当视频材料没有说清时，问答会结合图片内容、常识和通用知识补充回答，并明确区分哪些来自视频内容、哪些属于补充说明。
- **模型选择会记住**：问答、AI 笔记、AI 总结共用同一份模型选择记忆，选过一次后无需反复重新选择。
- **Windows 启动更省事**：推荐直接双击 `scripts/StartSilent.vbs`；如果要看启动过程和报错，使用 `scripts/Start.bat`。
- 完整变更记录见 [CHANGELOG.md](CHANGELOG.md)。

### 它能做什么？

| 功能 | 说明 |
|------|------|
| 🎙️ **多引擎 ASR** | SenseVoice · Whisper · Qwen3-ASR · 阿里百炼云端，一键切换 |
| 📺 **平台集成** | Bilibili / YouTube / 抖音 URL 直接粘贴，自动下载，优先获取原视频官方字幕，无字幕则自动触发 ASR 转录 |
| 🧠 **AI 深度洞察** | 接入任意 OpenAI 兼容 LLM，支持自由追问、全文总结与结构化分析 |
| 🖼️ **多模态问答** | Q&A 支持文本 + 图片联合提问，Windows 截图后可直接 `Ctrl+V` 粘贴，单次最多 4 张图 |
| 🎛️ **模型选择记忆** | 问答、AI 笔记、AI 总结共用同一份模型选择，选过一次后无需反复重选 |
| 📝 **AI 沉浸笔记** | 生成带有 TOC 目录的结构化笔记，自动提取关键帧截图，并支持手动插入截图 |
| 🗺️ **多维联动跳转** | 一键生成动态思维导图，实现导图节点、AI 笔记章节与视频播放进度三者间的双向联动跳转 |
| 📌 **浏览器伴侣** | 油猴脚本将转录面板嵌入 B站/抖音播放页，歌词式同步阅读 |
| 🏷️ **知识管理** | 标签体系、全文搜索，构建私有视频内容资产 |
| 🔌 **MCP 协议** | 配套独立的 Model Context Protocol (MCP) Server 脚本，支持外部 AI 助手无缝检索和交互你的视频知识库 |
| 💾 **智能缓存** | 多画质缓存、自动过期清理 (GC)、按视频可单独设保留策略 |

---

## 系统架构

DiTing 采用 **Server + Worker** 分离架构，主服务不加载 AI 模型，ASR 推理由独立 Worker 进程完成。

```
┌─────────────┐     HTTP      ┌──────────────────┐     HTTP     ┌─────────────────┐
│  React SPA  │ ◄──────────►  │   Main Server    │ ◄──────────► │   ASR Workers   │
│  :5023/app  │               │   FastAPI :5023   │              │  :8001 / :8002  │
└─────────────┘               │   SQLite · GC     │              │  :8003 / Cloud  │
                              └──────────────────┘              └─────────────────┘
┌─────────────┐                       ▲
│ Userscript  │ ──── localhost ────────┘
│ (Bilibili)  │
└─────────────┘
```

- **单机部署**：Server 和 Worker 在同一台机器，通过 `scripts/run_tray.py` 统一管理
- **跨机部署**：Worker 跑在 GPU 服务器上，Server 通过配置 `ASR_WORKERS` 字典远程调用
- **Docker 部署**：提供 `docker-compose.yml`，适合内网微服务挂载

### 目录结构

```
DiTing/
├── app/                    # 后端主服务 (FastAPI)
│   ├── api/v1/endpoints/   #   REST API 路由 (system, system_cache, library, segments, videos, ...)
│   ├── services/           #   业务逻辑层 (video_service, media_cache, llm, ...)
│   ├── asr/client.py       #   ASR Worker 客户端
│   └── core/config.py      #   服务配置 (pydantic-settings, 读 .env)
├── frontend/               # React 前端 (Vite + TypeScript)
├── data/                   # 运行时数据 (数据库、问答附件、缓存、截图等)
├── logs/                   # 运行日志
├── asr_worker/             # ASR 推理 Worker (独立进程)
│   ├── engines/            #   各引擎实现 (sensevoice/whisper/qwen3asr)
│   ├── config.py           #   Worker 配置加载器 (读 worker_config.yaml)
│   ├── worker_config.yaml.example  # 配置模板 (→ cp 为 worker_config.yaml)
│   └── run_worker_tray.py  #   Worker 独立托盘 (远端 GPU 部署用)
├── scripts/                # PC 桌面部署工具
│   ├── run_tray.py         #   系统托盘 (管理 Server + Worker 进程)
│   ├── start_desktop.py    #   桌面启动入口 (缺依赖时自动补装)
│   ├── run_worker.py       #   Worker CLI 启动器
│   ├── diting_cli.py       #   命令行转写工具
│   ├── Start.bat           #   带窗口启动 (便于看报错)
│   └── StartSilent.vbs     #   静默启动 (双击运行)
├── .env.example            # Docker 部署配置模板
├── docker-compose.yml      # Docker 编排
├── userscripts/            # 浏览器油猴脚本
└── doc/                    # 项目文档
```

---

## 快速开始

### 环境要求

- **Python 3.10+**
- **FFmpeg** (须在系统 PATH 中，或放入 `bin/` 目录)
- **Node.js 18+** (仅修改前端时需要)
- **CUDA GPU** (本地 ASR 推理需要；纯云端模式不需要)

### 安装

```bash
git clone https://github.com/Yamico/DiTing.git
cd DiTing
cp .env.example .env         # 按需修改环境变量配置
```

根据你的使用场景选择安装方式：

```bash
# PC 桌面 — 全量安装 (Web 服务 + 全部 ASR 引擎)
uv sync --extra all

# PC 桌面 — 按需安装 (例如只用 SenseVoice)
uv sync --extra worker --extra sensevoice

# 纯 Web 服务 (ASR 由远程 Worker 或云端提供)
uv sync
```

### 启动

**Windows 推荐启动：**

- 直接双击 `scripts/StartSilent.vbs`
- 如果想看到依赖安装过程、启动日志或报错，改用 `scripts/Start.bat`

```bash
# 方式一：命令行启动桌面托盘（会自动检查并补装 desktop 依赖）
uv run python scripts/start_desktop.py

# 方式二：分别启动
uv run python app/server.py                                # 主服务 (:5023)
uv run python scripts/run_worker.py --engine sensevoice   # ASR Worker (:8001)
```

启动后访问 **http://localhost:5023/app/** 即可进入 Dashboard。

运行数据默认保存在项目根目录的 `data/`，日志保存在 `logs/`。

> [!TIP]
> 首次桌面启动如果本地缺少 `pystray`，启动脚本会自动执行 `uv sync --extra desktop` 补齐托盘依赖。
>
> ASR 引擎首次运行时会自动下载模型。
>
> SenseVoice 模型较小（~500MB），适合快速体验；
> Whisper Large V3 Turbo 精度更高但需要更多显存；
> Qwen3-ASR 暂未优化，对10min以上音频极容易OOM，请谨慎使用。

---

## 浏览器伴侣 (Userscript)

配套油猴脚本可将 DiTing 的能力嵌入到 B站/抖音的原生播放页面中。

### 安装
1. 安装 [Tampermonkey](https://www.tampermonkey.net/) 浏览器扩展
2. 将 `userscripts/userscript.js` 的内容复制到一个新建的 Tampermonkey 脚本中
3. 首次使用时允许脚本访问 `localhost:5023`

### 主要功能
- **📌 嵌入模式**：面板自动嵌入 B站右侧栏，高度与播放器同步
- **🎵 歌词同步**：当前播放位置自动高亮对应文字，点击可精准跳转
- **🤖 即时 AI**：在侧边栏直接对视频内容进行 AI 提问

---

## Docker 部署

Docker 镜像仅包含 Web 服务（不含 ASR 引擎），ASR 由远程 Worker 或云端提供。

### 快速启动（推荐）

镜像已发布至 GitHub Container Registry，无需本地构建：

```bash
docker pull ghcr.io/yamico/diting:latest
```

1. 创建项目目录并准备配置：

```bash
mkdir diting && cd diting

# 下载示例配置
curl -O https://raw.githubusercontent.com/Yamico/DiTing/main/docker-compose.yml
curl -O https://raw.githubusercontent.com/Yamico/DiTing/main/.env.example
cp .env.example .env
```

2. 下载并准备 FFmpeg（Docker 镜像不含 FFmpeg，需自行挂载 Linux AMD64 版本）：

```bash
mkdir -p bin/linux
cd bin/linux
# 下载静态编译版的 FFmpeg
wget https://johnvansickle.com/ffmpeg/releases/ffmpeg-release-amd64-static.tar.xz
# 解压
tar -xvf ffmpeg-release-amd64-static.tar.xz --strip-components=1
cd ../..
```

3. 编辑 `.env`，配置 ASR Worker 地址，然后启动：

```bash
docker compose up -d
```

启动后访问 **http://localhost:5023/app/** 即可。

### 环境变量说明

在 `.env` 中通过 `ASR_WORKERS` 指向 GPU 节点：

```env
ASR_WORKERS={"sensevoice":"http://gpu-server:8001","whisper":"http://gpu-server:8002"}
```

> [!TIP]
> 如果只使用阿里百炼等云端 ASR，可以不配置 Worker 地址。

### 远程 Worker 部署

在 GPU 服务器上只需部署 `asr_worker/` 目录：

```bash
cd asr_worker
pip install -r requirements-sensevoice.txt   # 按引擎选择
python main.py                                # 默认 :8001
```

Worker 配置见 `asr_worker/worker_config.yaml.example`（首次使用需 `cp` 为 `worker_config.yaml`）。

---

## 常见问题

<details>
<summary><b>浏览器脚本面板位置异常</b></summary>

B站会频繁更新前端 DOM 结构，导致脚本的挂载容器偶尔偏移。
解决方法：点击面板的最小化按钮 `−`，再重新展开，即可触发高度重算。

</details>

<details>
<summary><b>双击启动后闪一下，什么都没发生</b></summary>

优先改用 `scripts/Start.bat` 启动，这样可以直接看到实际报错。

首次桌面启动会自动检查并安装托盘依赖 `pystray`；如果网络较慢或依赖安装失败，重新运行一次 `Start.bat` 往往就能看到具体原因。

如果你需要本地 ASR，请确认已经按需安装 `worker` / `all` 相关依赖；如果只使用云端 ASR 或远程 Worker，`uv sync` + 桌面启动即可先跑起来。

</details>

<details>
<summary><b>粘贴了图片，但问答里看不到 / 不确定模型有没有收到</b></summary>

粘贴成功后，发送前应该能在问答输入框上方看到图片缩略图预览。

如果没有出现预览，说明本轮图片还没有进入附件列表；如果出现预览但发送失败，请检查是否超过单次 4 张图片上限。

更新到 2026-04-23 之后的版本后，问答后端会正确识别 `multipart/form-data` 中的图片上传。

</details>

<details>
<summary><b>转写时显存不足 (OOM)</b></summary>

检查是否同时启动了多个 ASR Worker。建议一次只运行一个 GPU Worker。
也可在 Worker 配置中调小 `batch_size` 参数。

</details>

<details>
<summary><b>缓存文件越来越多</b></summary>

进入 Dashboard → 设置 → 系统 → 管理中心，配置自动清理策略（如"保留 7 天"），
或在清理标签页中手动审查并删除过期文件。

</details>

---

## 技术栈

| 层 | 技术 |
|----|------|
| **后端** | Python · FastAPI · Uvicorn · SQLite |
| **前端** | React 18 · TypeScript · TailwindCSS · React Query |
| **ASR** | FunASR (SenseVoice) · OpenAI Whisper · Qwen3-ASR · 阿里百炼 |
| **工具** | yt-dlp · FFmpeg · pystray · uv |

---

## License

[MIT](LICENSE)
