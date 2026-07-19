# Hermes Agent · 中国一键安装包

> 🇨🇳 **为中国用户量身定制** — 无需梯子，无需魔法，`pip install` 超时问题全解决

---

## 🤔 为什么有这个包？

Hermes Agent 是很棒的 AI 智能体框架，但**官方安装脚本在国内基本跑不通**：

| 问题 | 官方安装 | 这个包 |
|------|---------|--------|
| `curl | bash` GitHub 被墙 | ❌ 超时 | ✅ 完全离线 |
| `pip install` 下载依赖 | ❌ 反复超时 | ✅ 193 个 wheel 预打包 |
| Electron 桌面客户端下载 | ❌ ECONNRESET | ✅ 国内镜像自动配置 |
| `npm install` 墙外 registry | ❌ 卡死 | ✅ npmmirror 加速 |
| 小白需要配置 Python/Git/uv | ❌ 自己装 | ✅ 脚本一键搞定 |

**一句话：装 Hermes 遇到的所有网络问题，这个包都帮你解决了。**

---

## 📦 两个版本

### 🟢 Hermes 简易版（`hermes-simple-setup.zip`）

适合**只想快速用起来**的用户。

```
模型：DeepSeek（默认）
流程：解压 → 运行脚本 → 输入 API Key → 开聊
用时：约 5 分钟
```

### 🔵 Hermes 标准版（`hermes-standard.zip`）

适合**想自由选择模型**的用户。

```
模型：OpenRouter（默认，可切换 200+ 模型）
流程：解压 → 运行脚本 → 官方配置向导 → 选模型 → 开聊
用时：约 10 分钟
```

---

## 🚀 快速开始

```powershell
# 1. 下载对应版本的 zip 包并解压

# 2. 右键解压后的文件夹 → 「在终端中打开」

# 3. 解除 PowerShell 脚本限制
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

# 4. 运行安装脚本
.\install.ps1

# 5. 根据提示输入 API Key

# 6. 打开新终端，输入 hermes 开始使用！
```

---

## 📦 包内容

```
├── install.ps1                  ← 一键安装脚本
├── readme.txt                   ← 图文教程
├── Git-2.49.0-64-bit.exe       ← Git（自动安装）
└── packages/
    ├── wheels/                  ← 193 个 Python 依赖（离线）
    ├── hermes-source.tar.gz     ← Hermes 源码
    ├── uv-0.11.25-win64.zip     ← Python 包管理器
    └── ripgrep-...zip           ← 文件搜索工具
```

---

## 💡 适用人群

| 场景 | 说明 |
|------|------|
| 🏢 **公司内网** | 没有外网权限？这个包完全离线安装 |
| 🎓 **校园网** | CERNET/教育网等限制环境 |
| 🌏 **中国用户** | 无法稳定访问 GitHub/PyPI/npm |
| 💻 **Windows 小白** | 不想折腾 Python 环境，想开箱即用 |
| 🔁 **反复重装** | 快速恢复环境，不用每次重新下载 |

---

## 🔧 技术栈

| 组件 | 版本 | 说明 |
|------|------|------|
| Hermes Agent | v0.17.0 | 开源 AI 智能体框架（Nous Research） |
| Python | 3.11 | 虚拟环境隔离运行 |
| uv | 0.11.25 | 高性能 Python 包管理器（Rust 编写） |
| Git | 2.49.0 | 版本控制 |
| ripgrep | 14.1.1 | 文件内容搜索工具 |
| PowerShell | — | Windows 自动化部署脚本 |

---

## 📝 注意事项

- 安装前请关闭杀毒软件实时防护（可能误拦截脚本）
- 安装路径**不要包含中文或空格**
- 如果安装失败，查看 `install.log` 定位问题
- 需要 API Key：DeepSeek 去 [platform.deepseek.com](https://platform.deepseek.com) 获取，OpenRouter 去 [openrouter.ai](https://openrouter.ai) 获取

---

<p align="center">
  <sub>Made with ❤️ for the Chinese Hermes community · 有问题提 Issue</sub>
</p>
