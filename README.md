# OrCAD / Allegro PCB AI 工作流

面向 **OrCAD Capture + Allegro PCB Editor** 的人机协作工作流。它把工程基线、原理图连接、封装同步、布局布线、原生检查、制造候选和人工放行拆成可复核关卡，避免把“AI 看过”“脚本退出 0”误写成工程通过。

本仓库由 `Daiwei191413` 从零编写，不包含其他 PCB Skill 的源码或文档。AI 负责整理证据、发现矛盾和生成检查记录；Cadence 原生结果、工程师确认、实物验证和投产批准分别记录。

## 能做什么

- 为新板、改板、只读审查、只做 PCB 建立明确范围。
- 将 `.dsn`、网表、`.brd`、约束、库和制造输出绑定到同一输入摘要。
- 按 G0–G6 管理证据、暂停原因、例外和失效结论。
- 用 `scripts/gate_audit.py` 检查关卡状态文件是否完整、顺序是否成立、已通过结论是否仍绑定当前输入。

## 安装

将仓库克隆到 Codex 的 Skills 目录，目录名保持不变；也可以把下面这句话交给支持本地 Skills 的 AI Agent：

> 请安装这个 Skill：`https://github.com/Daiwei191413/orcad-allegro-pcb-ai-workflow`。先阅读 README.md 和 SKILL.md，检查安装目录及 Python 版本，再运行测试验证。

## 快速使用

1. 复制 `assets/project-state.example.json`，填入工程路径、当前输入摘要和真实证据路径。
2. 在项目副本上执行 Capture/Allegro 原生检查，将报告、日志、截图或提取结果放入 D 盘证据目录。
3. 更新关卡状态后运行：

```powershell
python scripts/gate_audit.py D:/项目/证据/project-state.json
python -m unittest discover -s tests -v
```

返回码：`0` 为状态结构与依赖检查通过，`1` 为发现关卡问题，`2` 为文件或参数错误。检查通过不等于 PCB 已获制造放行。

## 最小调用示例

> 使用 `$orcad-allegro-pcb-ai-workflow`。工程路径是【填写】，范围是【新板/改板/只读审查/制造候选】，只操作 D 盘工程副本。先建立 G0 基线，再按实际 Cadence 原生证据推进；事实、推断和工程师决策分开记录。

详细关卡见 [references/gates.md](references/gates.md)。交付时可填写 [工程交接记录](assets/engineering-handoff.md)，同时保留版本、原生检查、CAM、实物和签核各自的证据。

