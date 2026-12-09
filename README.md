# external-arch-doc-demo

## 用途

用于制作“外挂架构”类产品说明文档，并同步生成与其一一对应的单文件 HTML demo。

核心思想：不改变模型本身，通过可独立维护、演进和适配的外部辅助，扩展 AI 的理解、行动与持续达成目标的能力。外部辅助承载世界知识、目标、行为规则、依赖关系、工具能力、工作状态和变化历史，并以明确、可维护的形式组织。

## 核心约定

- 文档与 demo 一一对应、同源生成、同源更新。
- demo 为单个自包含 HTML，样式与脚本内联，无外部依赖，双击即可运行。
- 文档中与 demo 相关的内容修改时，同步更新 demo 对应锚点。

## 在 AStudio 中使用

将整个 `external-arch-doc-demo` 目录放入 AStudio 的 Skill 目录：

```
$ACODE_HOME\skills\external-arch-doc-demo
```

触发场景：创建外挂架构 PRD、生成或更新文档与 demo 同源的单文件 HTML 演示、涉及外部辅助层规范说明时。

## 从 GitHub 下载

```powershell
git clone https://github.com/DWCY212/external-arch-doc-demo.git <目标目录>
```

将克隆出的目录放入 `$ACODE_HOME\skills` 即可。

## 更新 AStudio 中已安装的 Skill

```powershell
git -C "$env:ACODE_HOME\skills\external-arch-doc-demo" fetch
git -C "$env:ACODE_HOME\skills\external-arch-doc-demo" pull --ff-only
```

## 文件结构

- `SKILL.md`：Skill 主体，AI 加载的核心说明。
- `agents/openai.yaml`：界面展示元数据。
- `README.md`：本说明文档。
