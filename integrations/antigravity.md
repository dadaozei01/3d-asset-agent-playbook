# Antigravity 接入配置

要让 Antigravity 每次新开会话都能自动遵循本仓库的 3D 资产制作规范，配齐以下两项即可：

1. 全局常驻规则：`~/.gemini/config/GEMINI.md`
2. 全局技能：`~/.agents/skills/3d-asset-playbook/SKILL.md`

> 如果你是新电脑上的 Antigravity 正在阅读本页：按顺序检查并补齐下面两项，已有文件时只追加，不要覆盖用户原有规则。

## 1. 追加全局常驻规则（`~/.gemini/config/GEMINI.md`）

在 `~/.gemini/config/GEMINI.md` 中追加以下章节（文件不存在则新建）：

```markdown
## 3D 资产制作默认规范
- 以后在任何 3D 软件（Blender、Maya、3ds Max、Houdini、C4D、UE 编辑器等）中生成、建模、制作材质贴图、烘焙、验收或导出 3D 资产，或为 3D 资产生成贴图时，默认加载并遵循 `3d-asset-playbook` 技能（`~/.agents/skills/3d-asset-playbook/SKILL.md`），遵循 https://github.com/dadaozei01/3d-asset-agent-playbook 。
- 先读 `~/3d-asset-agent-playbook` 的 `README.md` 和 `docs/principles.md`，再按所处阶段读 `docs/workflow/`、对应的 `styles/`、`tools/<软件>/` 和 `targets/`；具体技法（如空心外壳、清理内部等）先查 `~/3d-asset-handbook` 的方法目录并优先复用其中的脚本。
- 文档是默认值不是上限：有更好方案时说明理由后按更好的做；用户当次要求优先。UE 内操作同时沿用 `ue-ai-bridge-protocol` 与已挂载的 `unreal-engine` MCP。
```

## 2. 安装全局技能（`~/.agents/skills/3d-asset-playbook/SKILL.md`）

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

## 3. 生效方式

新开一个 Antigravity 对话即可生效。如果同时需要通过 EngineWire MCP 操作 UE，配套配置见 [enginewire/docs/antigravity.md](https://github.com/dadaozei01/enginewire/blob/main/docs/antigravity.md)。
