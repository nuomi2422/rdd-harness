# RDD Harness 指针入口

> 核心入口：AGENTS.md 只放用途和少量路标，详细内容按任务展开。稳定指纹标识主题，不把正文复制成第二份；来源 SHA-256 用于复核变化。目录已登记，不证明宿主已经动态卸载工具 schema。

## 本体入口（2026-12-05 主人明确）

- 运行时本体入口是 **DSH 的默认 AGENTS.md**（宪法六条、项目指针、压缩指针、规则分层、岗位卡与案例）；本仓是它延伸出来的工程脚手架与公开工具目录，只登记、编排、验收，不重造 DSH 已有的工具。
- 架构 MCP（公开版 `rdd-architecture-public`，图谱在 rdd-docs-public/图谱）可以作为项目介绍与导航入口；本仓不另写一份项目简介。
- 本文件与 skills/、registry.json、standards.md 一起构成 Harness 的公开本体；其余旧脚本、实验与工作台文件不是入口。

## 四个工作模块

| 稳定指纹 | 什么时候用 | 先展开哪里 |
|---|---|---|
| `rdd-harness.write.v1` | 写码、改接口、构建或部署 | [写代码规范](file:/D:/rdd/docs/rdd-docs/知识库/架构意图/039-写代码规范指针.md) → 对应模块契约与 `standards.md` |
| `rdd-harness.verify.v1` | 判断实际效果、进场观察或拍摄 | [进游戏验证](file:/D:/rdd/docs/rdd-docs/知识库/架构意图/038-进游戏验证指针.md) → 对应判据与核心工具 |
| `rdd-harness.record.v1` | 记录、交接、更新架构或准备上传 | [记录](file:/D:/rdd/docs/rdd-docs/知识库/架构意图/040-记录指针.md) → 原主题和原证 |
| `rdd-harness.collaborate.v1` | 多 AI 拆工、跨窗交接、独立复核或集成 | [多 AI 合作](file:/D:/rdd/docs/rdd-docs/知识库/架构意图/041-多AI合作指针.md) → 责任范围和交付契约 |

按当前任务选一个或多个模块，只展开相关小节；默认不把四份正文、全工具表和整库规范一起加载。模块正文与消费方仍在各自项目，不把路径写死当作跨项目通用事实。

## 命令分工（2026-11-21 主人明确）

- `/align`：核心意图对齐命令。先查、提问、确认目的与范围；写完可选择补充或施工。**不是压缩指针菜单。**
- `/team-execute`：核心工程开工命令。直接说要做哪些事或哪几份施工文档，指挥官自己找现有正文并报计划；交接时只建一条 20 分钟职责校准闹钟，不建指挥官持久目标。确认时只发 `/team-execute 开工`。**不是压缩指针菜单。**
- `/actions`：非核心指针菜单。按编号或短名读取相应指针后执行；新增、删除菜单项另走 `add/remove`。**压缩指针入口固定放这里。**
- 菜单内 `compress`：压缩指针。按项目和现场选择 `write / verify / record / collaborate` 及少量必要子文件，避免整库注入；本菜单项不负责开工或上传。
- 菜单内 `docs`：整理文档，先读项目写作与归档规则。
- 菜单内 `upload`：按[上传纪律](file:/D:/rdd/harness/rdd-harness/skills/rdd-upload/SKILL.md)核对可见性、精确提交、上传和远端回执。

## 工具与生命周期

- 工具先按用途从四个模块发现，再取实际注册入口；`registry.json` 是工程工具目录，不是把全部工具注入模型的命令。
- 核心标记只由主人在[进游戏核心工具](file:/D:/rdd/docs/rdd-docs/知识库/进游戏验证/001-进游戏核心工具.md)维护，AI 不自行升级。
- AI 扩展在同页第 6 节自己的登记栏维护：待验 → 样例已验 → 有用（限场景）；待复验、无效、失效及替代入口保留原证。
- 脚本、技能和 MCP 分别在自己的注册处挂载。目录登记不增加权限，也不证明已安装、已加载、模型实际收到或有效；`tool-layers.json` 只是按需发现视图。

## 项目地图

本项目在架构 MCP 的项目 ID 是 `rdd-harness`；RDD 主项目是 `rdd`，其他项目各有自己的 AGENTS.md 与地图。RDD 主项目的入口是 [RDD 项目入口](file:/D:/rdd/workspace/AGENTS.md)（2026-11-22 拉进来：讲 RDD 做什么、当前施工到哪，先看那份，别在本仓里另找一份正文）。架构正文和维护原因见[Harness 架构](file:/D:/rdd/docs/rdd-docs/知识库/架构意图/006-Harness模块.md)。公开介绍见[OSS README](file:/D:/rdd/harness/rdd-harness/OSS-README.md)，上传纪律见[rdd-upload](file:/D:/rdd/harness/rdd-harness/skills/rdd-upload/SKILL.md)。
