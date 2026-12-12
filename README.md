# A076 抗裁剪音频水印部分复现

## 1. 项目简介

本项目选择 IEEE Transactions on Information Forensics and Security（TIFS）2023 年论文：

**M-Sequences and Sliding Window Based Audio Watermarking Robust Against Large-Scale Cropping Attacks**

DOI：10.1109/TIFS.2023.3236456

项目目标是实现一个能够在音频遭受一定程度裁剪后，仍然检测并恢复水印信息的音频水印系统，并将算法接入课程算法研究平台。

本项目属于对原论文的**部分复现**。当前实现主要验证无额外干扰的音频裁剪场景，使用原始音频和配套密钥辅助恢复水印。

## 2. 小组分工

本项目由两名成员合作完成。

| 成员 | 主要工作 |
|---|---|
| 成员 A | 音频裁剪实验设计与测试、实验数据整理、结果分析、课程前端接入与联调、项目文档整理 |
| 成员 B | 简化算法实现、音频水印嵌入与提取、裁剪定位与恢复、HTTP API 开发、云端部署及接口验证 |

## 3. 算法实现

### 3.1 主要功能

当前系统支持以下操作：

- **Embed（水印嵌入）**：将二值水印嵌入原始 WAV 音频，生成带水印音频及配套密钥。
- **Extract（水印提取）**：根据原始音频、裁剪后的带水印音频和配套密钥，定位有效片段并恢复水印。
- **结果报告**：返回匹配片段数量、提取比特数、错误比特数及 BER 等信息。

### 3.2 技术方案

当前实现主要采用以下技术：

- 三层 Haar DWT（离散小波变换）。
- 路径图 GBT 与 SVD（奇异值分解）。
- 混沌水印预处理。
- 基于原始波形归一化相关和 FFT 搜索的裁剪定位。
- 使用 M 序列恢复缺失的水印位置。

当前实现与论文中的部分特征匹配和滑动搜索策略存在差异，因此不能视为对原论文算法的完整复现。

## 4. 实验设计与结果

### 4.1 实验环境

| 项目 | 配置 |
|---|---|
| 原始音频时长 | 30 秒 |
| 采样率 | 44,100 Hz |
| 声道 | 单声道 |
| 音频格式 | WAV，PCM 16-bit |
| 水印尺寸 | 64 × 64 |
| 水印总比特数 | 4096 bits |

### 4.2 测试案例

本次实验设计了六种音频裁剪情况：

| 编号 | 裁剪方式 | 保留区间 | 保留时长 |
|---|---|---|---:|
| T01 | 未裁剪 | 0–30 秒 | 30 秒 |
| T02 | 删除开头 | 5–30 秒 | 25 秒 |
| T03 | 删除结尾 | 0–25 秒 | 25 秒 |
| T04 | 仅保留中间 | 10–20 秒 | 10 秒 |
| T05 | 仅保留开头 | 0–10 秒 | 10 秒 |
| T06 | 仅保留结尾 | 20–30 秒 | 10 秒 |

### 4.3 实验结果

| 编号 | 匹配片段数 | 直接提取比特数 | 错误比特数 | BER |
|---|---:|---:|---:|---:|
| T01 | 128 | 4096 | 0 | 0.0 |
| T02 | 106 | 3392 | 0 | 0.0 |
| T03 | 107 | 3424 | 0 | 0.0 |
| T04 | 42 | 1344 | 0 | 0.0 |
| T05 | 43 | 1376 | 0 | 0.0 |
| T06 | 41 | 1312 | 0 | 0.0 |

六种测试情况下，系统均成功恢复水印，最终 BER 均为 0.0。

需要注意，直接提取的比特数不等于最终恢复的水印总比特数。系统利用 M 序列恢复缺失位置，再将恢复结果与参考水印进行比较。

### 4.4 实验分析

实验结果表明，在本次测试的无额外干扰裁剪场景下，即使音频只保留原始时长约三分之一的中间、开头或结尾片段，系统仍能够正确恢复水印。

这说明当前实现对本次测试的裁剪方式具有一定的鲁棒性。

### 4.5 实验局限性

目前实验主要使用合成音频样本，测试范围集中在无额外干扰的裁剪操作。

以下场景尚未完成充分验证：

- 噪声干扰。
- 音频压缩。
- 重采样。
- 播放速度变化。
- 不同真实音频内容下的性能表现。

因此，当前实验结果不能代表系统能够抵抗所有类型的音频攻击。

## 5. 课程平台接入与测试

### 5.1 前端接入

本项目已将 A076 方法接入课程算法研究平台的本地 Fork。

主要接入内容包括：

- `public/methods/a076_audio_watermark.json`：A076 方法配置。
- `public/methods/index.json`：方法目录索引。
- `public/samples/a076_audio_watermark/`：原始音频与带水印音频样例。
- `algorithms/a076_audio_watermark/`：算法源代码、接口服务及实验结果。

前端根据方法配置生成输入区域和参数表单，并通过 HTTP API 调用云端算法服务。

### 5.2 云端 API

成员 B 已将算法服务部署至华为云 Ubuntu 22.04 环境。

- 健康检查：`http://119.3.211.76:8000/health`
- 算法接口：`http://119.3.211.76:8000/process`
- Method ID：`a076_audio_watermark`

当前 API 使用 HTTP，尚未配置 HTTPS。

### 5.3 联调结果

截至 2026 年 12 月 6 日，已完成以下测试：

| 测试项目 | 结果 |
|---|---|
| A076 方法列表显示 | 通过 |
| A076 方法详情显示 | 通过 |
| 音频水印嵌入 Embed | 通过 |
| 音频水印提取 Extract | 通过 |
| 提取结果与参考水印比较 | BER = 0 |
| 手机热点网络下访问前端 | 通过 |
| 手机端 Embed / Extract 操作 | 通过 |
| `npm test` | 6/6 通过 |
| `npm run build` | 通过 |

本次网页联调中，系统成功完成水印嵌入、结果下载、再次上传及水印提取流程。

相关测试截图和结果文件保存在：

`results/integration_test_2026-12-06/`

该目录包含方法列表、方法详情、嵌入成功、提取成功的截图，以及提取报告和恢复结果。

## 6. 项目运行方式

### 6.1 前端运行

运行环境：Node.js 22 或更新的 LTS 版本。

在项目根目录打开 PowerShell：

```powershell
npm install
npm run dev
```

在浏览器打开终端显示的本地地址。

构建项目：

```powershell
npm run build
```

运行测试：

```powershell
npm test
```

### 6.2 算法服务运行

算法服务支持 Python 3.10 及以上版本和项目依赖。云端使用 Python 3.10，本次本地复跑使用 Python 3.13。

进入算法目录：

```powershell
cd algorithms\a076_audio_watermark
```

安装依赖并启动服务：

```powershell
py -m pip install -r requirements.txt
py server.py
```

健康检查地址：

`http://127.0.0.1:8000/health`

注意：上述命令用于本地运行算法服务。课程前端当前配置连接的是已部署的云端 API。

### 6.3 从新下载的仓库复跑

在算法目录安装依赖后，运行 py prepare_demo.py，再运行 py verify.py。准备脚本从仓库 public/samples 中的 WAV 和方法配置中的水印生成本地材料和配套密钥，已有文件会保留。verify.py 也会自动完成准备，成功后显示 All checks passed。

服务器通过 systemd 服务 a076 运行，项目目录为 /root/a076。服务状态用 systemctl status a076 检查，更新后用 systemctl restart a076 重启，日志用 journalctl -u a076 -n 50 查看。

## 7. 项目文件说明

```text
public/
├── methods/
│   ├── index.json
│   └── a076_audio_watermark.json
└── samples/
    └── a076_audio_watermark/
        ├── original.wav
        └── marked.wav

algorithms/
└── a076_audio_watermark/
    ├── crop_extract.py
    ├── watermark.py
    ├── server.py
    ├── verify.py
    ├── Dockerfile
    ├── requirements.txt
    ├── README.md
    ├── verification.json
    └── results/
        ├── experiment_report.md
        ├── experiment_results.csv
        └── T01–T06 实验结果文件

results/
└── integration_test_2026-12-06/
    ├── 01_method_list.png
    ├── 02_a076_detail.png
    ├── 03_embed_success.png
    ├── 04_extract_success.png
    ├── extract_report.json
    └── recovered.txt
```

## 8. 总结

本项目完成了 A076 音频水印算法的部分复现，实现了音频水印嵌入、裁剪定位与水印恢复，并通过六种裁剪实验验证了当前实现的基本功能。

同时，项目已接入课程算法研究平台，完成了前端页面、云端 API、音频上传、处理结果下载及手机端访问测试。

后续仍需进一步测试真实音频、噪声、压缩和其他音频处理条件，以更全面地评估系统性能。

项目汇报将如实说明当前实现与原论文的差异，以及已经完成和仍待验证的部分。
