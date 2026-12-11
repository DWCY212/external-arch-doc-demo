# external-arch-doc-demo

## 用途

用于制作“外挂架构”类产品说明文档，并同步生成与其一一对应的单文件 HTML demo。

核心思想：不改变模型本身，通过可独立维护、演进和适配的外部辅助，扩展 AI 的理解、行动与持续达成目标的能力。外部辅助承载世界知识、目标、行为规则、依赖关系、工具能力、工作状态和变化历史，并以明确、可维护的形式组织。

## 核心约定

- 文档与 demo 一一对应、同源生成、同源更新。
- demo 为单个自包含 HTML，样式与脚本内联，无外部依赖，双击即可运行。
- 文档中与 demo 相关的内容修改时，同步更新 demo 对应锚点。

## 文件结构

- `SKILL.md`：Skill 主体，AI 加载的核心说明。
- `agents/openai.yaml`：界面展示元数据。
- `README.md`：本说明文档。

## 下载

通用方式：克隆仓库后，将 `SKILL.md` 内容提供给对应平台。

```powershell
git clone https://github.com/DWCY212/external-arch-doc-demo.git <目标目录>
```

更新：

```powershell
git -C <目标目录> fetch
git -C <目标目录> pull --ff-only
```

## 下载和更新到 AStudio

将整个 `external-arch-doc-demo` 目录放入 AStudio 的 Skill 目录：

```
$ACODE_HOME\skills\external-arch-doc-demo
```

更新已安装的 Skill：

```powershell
git -C "$env:ACODE_HOME\skills\external-arch-doc-demo" fetch
git -C "$env:ACODE_HOME\skills\external-arch-doc-demo" pull --ff-only
```

触发场景：创建外挂架构 PRD、生成或更新文档与 demo 同源的单文件 HTML 演示、涉及外部辅助层规范说明时。

## 下载和更新到 ChatGPT

ChatGPT 通过自定义指令或 Custom GPT 使用本 Skill：

1. 从仓库获取最新的 `SKILL.md` 内容。
2. 将 `SKILL.md` 正文粘贴到 Custom GPT 的“Instructions”，或作为项目参考文件提供给 ChatGPT。
3. 更新时重新执行上面的 `git fetch` / `git pull`，再覆盖或更新对应指令/参考文件。

## 下载和更新到 Claude Code

Claude Code 的 Skill 位于本地技能目录，将仓库目录放入 Claude Code 的技能目录即可：

```powershell
# 用户级（全局）
git clone https://github.com/DWCY212/external-arch-doc-demo.git "$env:USERPROFILE\.claude\skills\external-arch-doc-demo"

# 项目级（仅当前项目）
git clone https://github.com/DWCY212/external-arch-doc-demo.git "<项目目录>\.claude\skills\external-arch-doc-demo"
```

更新：

```powershell
git -C "$env:USERPROFILE\.claude\skills\external-arch-doc-demo" pull --ff-only
```

说明：路径以 Claude Code 当前版本文档为准，按你的安装方式选择用户级或项目级目录。

## 下载和更新到 Gemini

Gemini 没有与 AStudio 完全一致的 Skill 目录，按“参考文件 + 自定义指令”的方式使用：

1. 克隆仓库，将 `SKILL.md` 作为项目参考文件，或把正文粘贴到 Gemini 的自定义指令中。
2. 更新时重新执行 `git fetch` / `git pull`，再覆盖参考文件或指令内容。

说明：Gemini 各端（Web、CLI、IDE 插件）对自定义指令的支持方式略有差异，以你所用 Gemini 版本的官方文档为准。
