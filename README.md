# Hermes AI Agent Windows 离线部署包

> 🚀 **无需联网 · 一键部署 · 10分钟搞定**

## ✨ 亮点

| 特性 | 说明 |
|------|------|
| 🔌 **完全离线安装** | Python、Git、uv、所有 Python 依赖包全部打包在内，安装全程**不联网** |
| ⚡ **一键自动化** | 只需运行一个脚本 `install.ps1`，自动完成所有安装配置 |
| 🌐 **无网络超时** | 告别 pip timeout、下载失败、依赖冲突，断网都能装 |
| 🎯 **即装即用** | 装完输入 API Key 即可开始使用 |

## 📦 版本说明

本仓库提供两个版本：

### 1️⃣ Hermes配置简易版 (`hermes-simple-setup.zip`)
- **默认模型：DeepSeek**
- 安装完成后仅需输入 DeepSeek API Key
- 开箱即用，无需额外配置

### 2️⃣ Hermes部署 (`hermes-standard.zip`)
- **默认模型：OpenRouter**
- 安装完成后弹出 Hermes 官方配置引导界面
- 可选择多种模型和服务商

## 🚀 快速开始

```
1. 下载对应版本的 zip 包
2. 解压到桌面
3. 右键文件夹 → 「在终端中打开」
4. 执行以下命令解除脚本限制：
   
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

5. 运行安装脚本：
   
   .\install.ps1

6. 根据提示输入 API Key
7. 打开新终端，输入 hermes 开始使用！
```

## 📂 压缩包内容

```
├── install.ps1              ← 安装脚本（管理员运行）
├── readme.txt               ← 使用教程
├── Git-2.49.0-64-bit.exe    ← Git（脚本自动安装）
└── packages/
    ├── wheels/              ← 193 个 Python 依赖包（离线）
    ├── hermes-source.tar.gz ← Hermes 源码
    ├── uv-0.11.25-win64.zip ← Python 包管理器
    └── ripgrep-...zip       ← 文件搜索工具
```

## 💡 适用场景

- 🏢 **公司内网**：没有外网权限？这个包就是为你准备的
- 🎓 **校园网**：CERNET、教育网等限制网络环境
- 🌏 **网络受限地区**：无法稳定访问 PyPI/GitHub 的用户
- 💻 **Windows 用户**：不想折腾 Python 环境的小白

## 🔧 技术栈

- **Hermes Agent** - 开源 AI 智能体框架
- **Python 3.11** - 虚拟环境隔离
- **uv** - 高性能 Python 包管理器
- **PowerShell** - Windows 自动化部署脚本
