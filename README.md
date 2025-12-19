# 🎮 Unreal Engine AI 开发工具集合

这是一个包含多个 AI 辅助开发工具的仓库，主要用于 Unreal Engine 游戏开发和代码质量管理。

---

## 📦 工具列表

| 序号 | 工具名称 | 功能描述 | 状态 |
|------|----------|----------|------|
| 01 | [Blueprint-AI](#01-blueprint-ai-代码质量管理工具) | AI 驱动的代码质量和架构管理系统 | ✅ 可用 |
| 02 | [UE5-AI插件](#02-ue5-ai插件-支持gpt-claude-deepseek) | 虚幻引擎 AI API 集成插件 (GPT/Claude/DeepSeek) | ✅ 可用 |
| 03 | [UE5-MCP插件](#03-ue5-mcp插件-ai控制虚幻引擎) | MCP 协议插件，让 AI 控制虚幻引擎 | ✅ 可用 |
| 04 | [Windows-MCP](#04-windows-mcp-系统控制工具) | Windows 系统 MCP 控制工具 | ✅ 可用 |

---

## 01-Blueprint-AI-代码质量管理工具

### 简介
Blueprint AI 是一个 AI 驱动的代码质量和架构管理系统，帮助团队维护高质量代码标准。

### 主要功能
- 🎯 系统化的 Bug 和功能追踪
- 📋 架构合规性检查
- 🤖 AI 驱动的代码分析和迁移规划
- 📚 自动生成文档
- 🔌 可扩展的插件系统

### 快速开始
```bash
# 在你的项目中初始化
cd your-project
../01-Blueprint-AI-代码质量管理工具/scripts/blueprint_init.sh
```

### 详细文档
查看 [01-Blueprint-AI-代码质量管理工具/README.md](01-Blueprint-AI-代码质量管理工具/README.md)

---

## 02-UE5-AI插件-支持GPT-Claude-DeepSeek

### 简介
Unreal Engine 生成式 AI 支持插件，集成多种主流 AI 模型 API。

### 支持的 AI 模型
- **OpenAI**: GPT-4o, GPT-4.1, o3, o4-mini 等
- **Anthropic Claude**: Claude 4, Claude 3.7 Sonnet, Claude 3.5 等
- **DeepSeek**: DeepSeek-V3.1, DeepSeek R1 推理模型
- **XAI Grok**: Grok 3, Grok 3 Mini
- **Google Gemini**: Gemini 2.0 Flash (Pro 版)

### 主要功能
- 💬 Chat API 支持 (C++ 和蓝图)
- 🎯 结构化输出 (Structured Outputs)
- 🤖 MCP 协议支持 (Claude Desktop / Cursor IDE)
- 🎮 蓝图自动生成
- 🌍 场景控制

### 安装方法
```bash
# 作为 Git 子模块添加到你的 UE 项目
git submodule add https://github.com/CR8803/1231dsa 02-UE5-AI插件-支持GPT-Claude-DeepSeek
```

### 设置 API Key
```cmd
# Windows
setx PS_OPENAIAPIKEY "your-openai-api-key"
setx PS_ANTHROPICAPIKEY "your-claude-api-key"
setx PS_DEEPSEEKAPIKEY "your-deepseek-api-key"
```

### 详细文档
查看 [02-UE5-AI插件-支持GPT-Claude-DeepSeek/README.md](02-UE5-AI插件-支持GPT-Claude-DeepSeek/README.md)

---

## 03-UE5-MCP插件-AI控制虚幻引擎

### 简介
UnrealMCP 是一个让 AI 工具直接控制 Unreal Engine 的插件，实现 MCP (Model Control Protocol) 协议。

### 主要功能
- 🎮 场景对象控制 (创建、移动、旋转、缩放)
- 🎨 材质和颜色修改
- 📜 执行 Python 脚本
- 🔧 执行控制台命令
- 🏗️ 蓝图生成 (开发中)

### 支持的客户端
- Claude Desktop App
- Cursor IDE

### 安装步骤
1. 克隆到项目的 Plugins 目录
2. 重新生成项目文件
3. 启用插件
4. 配置 Claude Desktop 的 `claude_desktop_config.json`

### Claude Desktop 配置示例
```json
{
    "mcpServers": {
        "unreal": {
            "command": "C:\\YourProject\\Plugins\\UnrealMCP\\MCP\\run_unreal_mcp.bat",
            "args": []
        }
    }
}
```

### 详细文档
查看 [03-UE5-MCP插件-AI控制虚幻引擎/README.md](03-UE5-MCP插件-AI控制虚幻引擎/README.md)

---

## 04-Windows-MCP-系统控制工具

### 简介
Windows MCP 工具，用于通过 MCP 协议控制 Windows 系统。

### 详细文档
查看 [04-Windows-MCP-系统控制工具](04-Windows-MCP-系统控制工具/) 目录

---

## 🔧 环境要求

| 工具 | 要求 |
|------|------|
| Unreal Engine | 5.1+ (推荐 5.5) |
| Python | 3.7+ |
| Git | 最新版本 |
| Claude Desktop | 最新版本 (用于 MCP) |

---

## 📝 许可证

各工具使用各自的开源许可证，详见各目录下的 LICENSE 文件。

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

## 📞 联系方式

- GitHub: [@CR8803](https://github.com/CR8803)
