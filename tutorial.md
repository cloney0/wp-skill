# Warp Parse Skill 使用指南

本指南将帮助您安装和配置 Warp Parse Skill，用于解析各种格式的日志文件。

## 什么是 Warp Parse Skill？

Warp Parse Skill 是一个基于 Claude Code 的技能，可以生成 WPL（Warp Parse Language）解析规则和 OML（Object Mapping Language）转换规则，将原始日志转换为结构化的 JSON 格式。

支持的日志格式包括：
- Apache 日志
- Nginx 日志
- Syslog
- JSON 日志
- KV（Key-Value）格式日志
- 自定义格式日志

---

## 安装步骤

### 第一步：安装 Claude Code

1. **通过 Homebrew 安装（推荐）**

   ```bash
   brew install anthropic/claude/claude-code
   ```

2. **或者通过 npm 安装**

   ```bash
   npm install -g @anthropic-ai/claude-code
   ```

3. **验证安装**

   ```bash
   claude --version
   ```

4. **初始化配置**

   首次运行时会引导您完成初始化：
   ```bash
   claude
   ```

### 第二步：安装 CC Switch 并配置大模型

**[CC Switch](https://github.com/farion1231/cc-switch)** 是 Claude Code 的模型切换工具，用于配置和管理不同的大模型提供商。

1. **安装 CC Switch**

   ```bash
   brew tap farion1231/ccswitch
   brew install --cask cc-switch
   # 或
   npm install -g cc-switch
   ```

2. **初始化 CC Switch**

   ```bash
   cc-switch init
   ```

3. **配置大模型提供商**

   使用 **CC Switch** 配置您的大模型提供商：

   ```bash
   cc-switch config set provider anthropic
   cc-switch config set api-key YOUR_API_KEY
   ```

4. **编辑 Claude Code 配置文件**

   配置文件位置：
   - macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - Linux: `~/.config/Claude/claude_desktop_config.json`

2. **配置模型提供商**

   ```json
   {
     "models": [
       {
         "id": "your-model-id",
         "name": "Your Model Name",
         "provider": "your-provider"
       }
     ]
   }
   ```

3. **或者使用环境变量配置**

   ```bash
   export ANTHROPIC_API_KEY="your-api-key"
   # 或者其他提供商的 API key
   ```

### 第三步：安装 wp-skill

1. **克隆 wp-skill 仓库**

   ```bash
   git clone https://github.com/cloney0/wp-skill.git
   cd wp-skill
   ```

2. **安装 skill**

   在 Claude Code 中运行：
   ```bash
   /skill install ./wp-skill
   ```

3. **验证安装**

   查看已安装的 skills：
   ```bash
   /skill list
   ```

   应该能看到 `warp-parse` 或 `wp-skill` 在列表中。

---

## 使用 Warp Parse 解析日志

### 基本用法

在 Claude Code 中直接调用 warp-parse skill：

```
请使用 warp-parse skill 解析以下日志：
```

然后粘贴您的日志样本。

### 使用场景示例

#### 1. 解析 Apache 访问日志

```
使用 warp-parse 为以下 Apache 日志生成 WPL 解析规则：

127.0.0.1 - - [10/Oct/2023:13:55:36 +0000] "GET /api/v1/users HTTP/1.1" 200 1234
127.0.0.1 - - [10/Oct/2023:13:55:37 +0000] "POST /api/v1/login HTTP/1.1" 401 567
```

#### 2. 解析 Nginx 日志

```
使用 warp-parse 解析这个 Nginx 日志格式：

192.168.1.100 - user1 [10/Oct/2023:14:00:00 +0000] "GET /index.html HTTP/1.1" 200 612 "-" "Mozilla/5.0"
```

#### 3. 解析自定义 Key-Value 日志

```
使用 warp-parse 将以下 KV 格式日志转换为 JSON：

timestamp=2023-10-10T14:00:00Z level=INFO service=auth message="User logged in" user_id=12345
```

#### 4. 解析 Syslog 格式

```
使用 warp-parse 解析标准 syslog：

Oct 10 14:00:00 server1 sshd[1234]: Failed password for root from 192.168.1.50 port 22 ssh2
```

### 调用方式

您可以通过以下几种方式调用 warp-parse：

**方式 1：直接描述任务**
```
使用 warp-parse 解析以下日志并生成 WPL 规则
```

**方式 2：使用斜杠命令（如果已配置）**
```
/warp-parse
```

**方式 3：明确指定需求**
```
我需要创建一个 WPL 解析规则来处理这种日志格式，请使用 warp-parse skill 帮我实现
```

---

## 输出说明

Warp Parse 会生成：

1. **WPL（Warp Parse Language）规则** - 定义如何解析原始日志
2. **OML（Object Mapping Language）转换** - 定义如何将解析结果映射为 JSON
3. **示例输出** - 展示解析后的 JSON 结构

---

## 常见问题

### Q: skill 安装后找不到？

A: 确保在正确的目录下运行，并使用 `/skill list` 验证安装状态。

### Q: 解析复杂日志时效果不理想？

A: 提供更多样化的日志样本，包括边界情况，这样生成的规则会更准确。

### Q: 如何调试 WPL 规则？

A: 您可以让 warp-parse skill "调试或优化现有的 WPL/OML 代码"，它会帮您分析问题。

### Q: 支持哪些输出格式？

A: Warp Parse 主要输出结构化 JSON，您可以通过 OML 自定义字段映射。

---

## 参考资源

- [Warp Parse GitHub](https://github.com/cloney0/wp-skill)
- [Claude Code 文档](https://github.com/anthropics/claude-code)
- [WPL 语法文档](https://warp.dev/docs)

---

**祝您使用愉快！** 如有问题，请参考各项目的官方文档。
