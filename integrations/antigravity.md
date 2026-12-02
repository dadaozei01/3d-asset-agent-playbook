# Antigravity 接入配置

要让 Antigravity 每次新开会话都能自动遵循本仓库的 3D 资产制作规范，并直接通过 MCP 操作 Blender / Cinema 4D，配齐以下三项即可：

1. 全局 MCP 配置：`~/.gemini/config/mcp_config.json`（按需接入 `blender`、`cinema4d`；UE 见 `enginewire`）
2. 全局常驻规则：`~/.gemini/config/GEMINI.md`
3. 全局技能：`~/.agents/skills/3d-asset-playbook/SKILL.md`

> 如果你是新电脑上的 Antigravity 正在阅读本页：按顺序检查并补齐下面三项，已有文件时只合并或追加，不要覆盖用户原有配置；不要打印或提交任何身份验证令牌。

## 1. 配置全局 MCP（`~/.gemini/config/mcp_config.json`）

将需要使用的 3D 软件服务合并进 `~/.gemini/config/mcp_config.json` 的 `"mcpServers"` 中（保留已有的 `unreal-engine` 等其他服务）：

```json
{
  "mcpServers": {
    "blender": {
      "command": "C:/Users/<用户名>/.local/bin/uvx.exe",
      "args": [
        "--python",
        "3.11",
        "mcp-for-blender==2.2.4"
      ],
      "env": {
        "BLENDER_HOST": "127.0.0.1",
        "BLENDER_PORT": "9876",
        "DISABLE_TELEMETRY": "true"
      }
    },
    "cinema4d": {
      "url": "http://127.0.0.1:5556/mcp",
      "headers": {
        "Authorization": "Bearer <从C4D首选项MCP页复制的身份验证令牌>",
        "X-C4D-MCP-Managed-By": "mcp_adapter"
      }
    }
  }
}
```

- **Blender**：确保本机已安装 `uv` / `uvx`（Mac 上通常为 `uvx` 或 `~/.local/bin/uvx`），并在 Blender 中启动 MCP 插件监听 `127.0.0.1:9876`。
- **Cinema 4D**：在 C4D 首选项 → `MCP` 中勾选 `允许 MCP 服务器`（默认 `127.0.0.1:5556`），点击 `复制令牌` 填入上面的 `Bearer <令牌>`；若本机已配过 Codex，也可直接从 `~/.codex/config.toml` 的 `[mcp_servers.cinema4d.http_headers]` 同步令牌，**切勿打印或提交到 Git**。

## 2. 追加全局常驻规则（`~/.gemini/config/GEMINI.md`）

Antigravity 默认将 `mcp_config.json` 中的服务作为**懒加载（Lazy）MCP** 注入 `<mcp_servers>` 清单。在 `~/.gemini/config/GEMINI.md` 中追加以下章节（文件不存在则新建，按实际系统替换 `~` 路径）：

```markdown
## 3D 资产制作默认规范
- 以后在任何 3D 软件（Blender、Maya、3ds Max、Houdini、C4D、UE 编辑器等）中生成、建模、制作材质贴图、烘焙、验收或导出 3D 资产，或为 3D 资产生成贴图时，默认加载并遵循 `3d-asset-playbook` 技能（`~/.agents/skills/3d-asset-playbook/SKILL.md`），遵循 https://github.com/dadaozei01/3d-asset-agent-playbook 。
- 先读 `~/3d-asset-agent-playbook` 的 `README.md` 和 `docs/principles.md`，再按所处阶段读 `docs/workflow/`、对应的 `styles/`、`tools/<软件>/` 和 `targets/`；具体技法（如空心外壳、清理内部等）先查 `~/3d-asset-handbook` 的方法目录并优先复用其中的脚本。
- 文档是默认值不是上限：有更好方案时说明理由后按更好的做；用户当次要求优先。UE 内操作同时沿用 `ue-ai-bridge-protocol` 与已挂载的 `unreal-engine` MCP。

## Blender MCP 默认工作流
- 本机 Antigravity 已在全局配置中挂载懒加载 MCP 服务 `blender`（基于 `mcp-for-blender==2.2.4`，默认连接本机 `127.0.0.1:9876`），不要因为不在常驻工具列表里而误判为未挂载。
- 只要用户提到 Blender 场景、建模、材质、贴图、UV、烘焙、渲染或导出：
  1. 自动加载并遵循 `3d-asset-playbook` 技能（`~/.agents/skills/3d-asset-playbook/SKILL.md`）。
  2. 优先通过 `call_mcp_tool` 调用 `ServerName="blender"` 连接当前打开的 Blender 实例。
  3. 动手前先只读检查场景对象、单位、朝向与未保存状态；每次有意义的修改后截图/渲染多角度看图验收。

## Cinema 4D MCP 默认工作流
- 本机 Antigravity 已在全局配置中挂载懒加载 MCP 服务 `cinema4d`（Streamable HTTP `http://127.0.0.1:5556/mcp`，已配置本机认证令牌），不要因为不在常驻工具列表里而误判为未挂载。
- 只要用户提到 C4D / Cinema 4D 场景、建模、材质、动画、渲染或导出：
  1. 自动加载并遵循 `3d-asset-playbook` 技能（`~/.agents/skills/3d-asset-playbook/SKILL.md`）。
  2. 优先通过 `call_mcp_tool` 调用 `ServerName="cinema4d"` 连接当前打开的 Cinema 4D 实例。
  3. 动手前先只读检查场景层级、单位与未保存状态；修改后渲染/截图多角度看图验收；不要打印或提交 C4D 的身份验证令牌。
```

## 3. 安装全局技能（`~/.agents/skills/3d-asset-playbook/SKILL.md`）

可直接使用本仓库 [integrations/claude-skill/SKILL.md](claude-skill/SKILL.md) 复制到 `~/.agents/skills/3d-asset-playbook/SKILL.md`，或写入以下中文精简版：

```markdown
---
name: 3d-asset-playbook
description: Use when creating, modeling, texturing, baking, reviewing or exporting 3D assets in Blender, Maya, 3ds Max, Houdini, C4D or UE, including generating textures for those assets. Follow dadaozei01's 3D asset agent playbook.
---

# 3D 资产制作手册

用户指定的默认规范：
- 远端仓库：https://github.com/dadaozei01/3d-asset-agent-playbook
- 本地仓库：`~/3d-asset-agent-playbook`
- 具体技法手册：https://github.com/dadaozei01/3d-asset-handbook （本地 `~/3d-asset-handbook`，优先查方法目录与可复用脚本）

开始 3D 资产制作前：
1. 读取本地仓库的 `README.md` 与 `docs/principles.md`（若本地缺失，从 GitHub 仓库读取最新内容）。
2. 按当前阶段读取 `docs/workflow/`；按实际需求选择 `styles/`、`tools/<软件>/`、`targets/`，不要混合不同风格。查看最近相关 `cases/` 的已知问题。
3. 涉及具体技法先查 `~/3d-asset-handbook` 的方法目录，优先复用其中的脚本。
4. 先检查当前场景、单位、朝向、文件和未保存状态；保留用户现有内容和可编辑源，破坏性输出在副本上做。
5. 每次有意义的修改后截图或渲染；至少从正面、侧面/45°、背面、近景验收。
6. 文档是默认值不是上限。有更好方案时说明文档建议、实际选择及理由，然后执行；用户当次要求优先。
7. UE 内的连接和操作同时遵循 `ue-ai-bridge-protocol`；手册本身不扩大操作、付费调用或覆盖文件的授权。
8. 诚实区分已完成、已看图验证和未实测的环节。用户确认的新规则、提示词、坑可提议写回仓库，不自动推送。
```

## 4. 生效与只读验证

1. 确认对应的 3D 软件已打开且 MCP 服务处于监听状态（Blender `127.0.0.1:9876`、Cinema 4D `127.0.0.1:5556`）。
2. 新开一个 Antigravity 对话（如刚修改 `mcp_config.json`，必要时重启 Antigravity 让 MCP 重新加载）。
3. 在新会话中通过 `call_mcp_tool` 对对应服务做一次只读场景查询，确认连通即可。
4. 如果同时需要通过 EngineWire MCP 操作 UE，配套配置见 [enginewire/docs/antigravity.md](https://github.com/dadaozei01/enginewire/blob/main/docs/antigravity.md)。
