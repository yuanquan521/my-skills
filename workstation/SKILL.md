---
name: workstation
description: 读写个人工作台（Workstation）的机器台账、自部署服务库、工具库、个人待办任务与想法速记。当用户要求把刚部署的服务、机器、开源软件/工具、待办事项或临时想法登记/更新/查询到“工作台 / Workstation / 服务库 / 工具库 / 机器管理 / 想法栏”时使用。
---

# Workstation CLI Skill

通过零依赖单文件 CLI `workstation` 操作个人工作台后端 API。

## 定位与调用入口

1. 优先直接运行全局命令 `workstation`（软链位于 `~/.local/bin/workstation`）。
2. 若新环境尚未建立全局软链，直接执行本 Skill 目录下的脚本：`<本SKILL所在目录>/scripts/workstation`（可运行 `<本SKILL所在目录>/scripts/workstation install-bin` 自动挂入 `~/.local/bin/workstation`）。
3. Agent 解析返回结果时，可在任意子命令末尾附带 `--json` 获取结构化 JSON。

## 配置与连通性自检

配置文件默认位于 `~/.config/workstation/config.json`（权限 `0600`，绝不写入任何 Git 仓库），也可由环境变量 `WORKSTATION_URL`、`WORKSTATION_API_KEY`、`WORKSTATION_CONFIG` 覆盖。

```bash
# 查看当前配置（密钥自动脱敏）
workstation config show

# 写入或更新配置（密钥在工作台「系统设置 → Agent 访问密钥」创建，以 ws_pat_ 开头）
workstation config set --url http://192.168.2.234:11201 --api-key ws_pat_xxx

# 验证连通性、所属账号与已授权 Scopes
workstation config check
```

若 `config check` 提示未配置或 `401/403`，告知用户在工作台网页端「系统设置 → Agent 访问密钥」生成包含对应权限范围（`resources:read/write`、`tasks:read/write`）的密钥后配置，不要索取用户的登录密码。

## 常用操作速查

### 1. 服务库（部署完新容器/服务后登记）

支持用 `--machine` 直接传入机器名称或 IP 片段（例如 `234` 会自动匹配 `192.168.2.234` 对应的机器 ID）。优先使用 `service upsert` 避免重复创建同名服务：

```bash
# 查询服务（可按机器、分类或关键词过滤）
workstation service ls
workstation service ls --machine 234

# 新增或更新服务（推荐）
workstation service upsert "WeKnora" \
  --machine 234 \
  --port 9001 \
  --service-url http://192.168.2.234:9001 \
  --category 知识 \
  --desc "私有文档索引与知识检索入口"

# 按名称或 ID 修改部分字段 / 删除
workstation service update "WeKnora" --port 9002 --service-url http://192.168.2.234:9002
workstation service rm "WeKnora"
```

### 2. 工具库（收录常用工具或关注清单）

- `--list`：`watchlist`（关注清单，默认）或 `using`（正在使用）。
- `--os`：`跨平台`（默认）/ `Mac` / `Windows` / `Web`。
- `--group`：传入集合名称或 ID；加 `--create-group` 可在集合不存在时自动创建。

```bash
# 查询工具与工具集合
workstation tool ls --list using
workstation tool group ls

# 新增或更新工具（按名称或 URL 去重更新，推荐）
workstation tool upsert "Ghostty" \
  --list watchlist \
  --os Mac \
  --category 终端 \
  --tool-url https://ghostty.org \
  --group "终端工具" \
  --create-group

# 状态流转：留用（移入正在使用）/ 弃用 / 恢复 / 删除
workstation tool retain "Ghostty"
workstation tool discard "Ghostty"
workstation tool restore "Ghostty"
workstation tool rm "Ghostty"
```

### 3. 机器台账

```bash
# 列出机器
workstation machine ls
workstation machine ls --network public

# 登记或更新机器
workstation machine add "234 应用主机" --ip 192.168.2.234 --os Linux --network internal --notes "主力 Docker 节点"
workstation machine update 234 --notes "主力 Docker 与 PostgreSQL 节点"
```

### 4. 个人想法与待办任务

日期统一采用北京时间 `YYYY-MM-DD`（不传 `--date` 时默认为北京当天）。注意：**想法（`idea`）不能直接标记完成，须先 `promote` 转为待办（`todo`）**。

```bash
# 速记一条想法 / 查看想法 / 转为待办
workstation idea add "排查 OpenResty 静态资源缓存策略" --notes "避免发版后旧页面缓存"
workstation idea ls
workstation idea promote "排查 OpenResty 静态资源缓存策略" --priority 高

# 查询待办 / 新建待办 / 完成 / 归档
workstation task ls
workstation task add "核对月度数据库备份恢复" --priority 高 --due 2026-12-15
workstation task done "核对月度数据库备份恢复"
workstation task archive "核对月度数据库备份恢复"
```

## 执行准则

- 写入服务前，若不确定机器名称或现有服务是否已登记，先运行 `workstation machine ls --json` 或 `workstation service ls --machine <关键词> --json` 核实，优先用 `upsert` 幂等更新。
- 删除操作（`machine rm`、`service rm`、`tool rm`）不可恢复；除非用户明确要求删除，否则不要主动删除已有台账。
