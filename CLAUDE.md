# CLAUDE.md — plane-cli

## 项目概述

`plane` 是一个命令行工具，用于与自托管 Plane (makeplane/plane) 项目管理平台交互。参照 [clig.dev](https://clig.dev/) 的 CLI 设计指南构建。

## 设计目标

为 Plane 提供一个终端原生的工作项管理体验，类似 `gh` (GitHub CLI) 之于 GitHub。

## Plane API 参考

- **API 文档**: https://developers.plane.so/api-reference/introduction
- **认证**: `X-API-Key: <personal-access-token>` 请求头
- **速率限制**: 60 requests/minute，响应头 `X-RateLimit-Remaining` / `X-RateLimit-Reset`
- **Base URL**: `https://<domain>/api/v1/`

### 核心 API 资源
- Workspaces, Projects, States, Labels
- Work Items (Issues): CRUD + 筛选 + 排序
- Cycles, Modules, Pages
- Members, Comments, Activities, Attachments

## CLI 设计原则 (来自 clig.dev)

### 命令结构
- 使用 `plane <noun> <verb>` 模式（如 `plane issue list`, `plane project create`）
- flags 优先于位置参数（清晰、可扩展）
- 支持 `--help` / `-h` 在任何层级
- 常用 flag 提供单字母缩写

### 输出
- 检测 TTY：终端输出人类友好格式，管道输出机器友好格式
- 支持 `--json` 输出 JSON
- 支持 `--no-color` / `NO_COLOR` 环境变量
- 成功操作简要说明状态变化，建议下一步命令
- 错误信息写到 stderr，主要数据写到 stdout

### 配置
- 优先级: flags > 环境变量 > 项目配置 (.plane.yml) > 用户配置 (~/.config/plane/config.yml)
- `PLANE_API_KEY` — API 密钥（也可通过 `plane auth login` 交互式设置）
- `PLANE_HOST` — 实例地址（默认从配置文件读取）
- `PLANE_WORKSPACE` — 默认工作区 slug

### 错误处理
- 捕获预期错误，重写为人类可读信息并建议修复方案
- 退出码: 0 成功, 1 一般错误, 2 用法错误
- Ctrl-C 立即退出

### 交互
- 仅在 stdin 为 TTY 时才提示输入
- 所有交互式输入都有对应 flag 替代
- 危险操作前确认，支持 `--yes` / `-y` 跳过

## 技术选型

- **语言**: Go（单二进制分发，跨平台，CLI 生态成熟）
- **CLI 框架**: cobra + viper（标准 Go CLI 方案）
- **HTTP 客户端**: 标准库 net/http
- **输出格式化**: tablewriter（表格）, color（终端颜色）
- **配置格式**: YAML

## 命令规划

```
plane auth login          # 交互式登录，保存 API key 到配置文件
plane auth status         # 显示当前认证状态

plane workspace list      # 列出工作区
plane workspace switch    # 切换默认工作区

plane project list        # 列出项目
plane project view <id>   # 查看项目详情

plane issue list          # 列出工作项（支持 --project, --state, --assignee, --label 筛选）
plane issue create        # 创建工作项（交互式或 --title --description flags）
plane issue view <id>     # 查看工作项详情
plane issue update <id>   # 更新工作项
plane issue comment <id>  # 添加评论
plane issue close <id>    # 关闭工作项

plane cycle list          # 列出周期
plane cycle view <id>     # 查看周期详情

plane module list         # 列出模块
plane module view <id>    # 查看模块详情

plane label list          # 列出标签
plane state list          # 列出状态

plane config set <key> <value>  # 设置配置项
plane config get <key>          # 查看配置项
plane config list               # 列出所有配置

plane api <method> <path>       # 低层级 API 调用（类似 gh api）
```

## 自托管实例信息

- **实例地址**: https://plane.crhan.com:28124
- **API Base**: https://plane.crhan.com:28124/api/v1/

## 目录结构（建议）

```
plane-cli/
├── cmd/           # cobra 命令定义
│   ├── root.go
│   ├── auth.go
│   ├── issue.go
│   ├── project.go
│   ├── workspace.go
│   ├── cycle.go
│   ├── module.go
│   ├── label.go
│   ├── state.go
│   ├── config.go
│   └── api.go
├── internal/
│   ├── api/       # Plane API 客户端
│   ├── config/    # 配置管理（viper）
│   ├── output/    # 输出格式化（table, json, color）
│   └── auth/      # 认证管理
├── main.go
├── go.mod
├── go.sum
├── CLAUDE.md
└── README.md
```
