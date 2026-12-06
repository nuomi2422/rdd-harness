# RDD Harness · 外部 AI 工程工具

**你在工具仓，不在游戏源码仓。公开阅读分支为 main。** 本地工作分支不等于对外发布分支。RDD 基于他人的 Numen 底座继续开发，来源与各自许可证见源码仓；本仓工具许可见[LICENSE](LICENSE)。

## 从哪里读

| 仓库 | 用途 | 阅读分支 |
|---|---|---|
| [restart-developmental-doer](https://github.com/nuomi2422/restart-developmental-doer/tree/master) | 唯一项目门面 | master |
| [minecraft-numen](https://github.com/nuomi2422/minecraft-numen/tree/main) | 基于 Dwinovo/Numen 的游戏源码 fork | main |
| [rdd-harness](https://github.com/nuomi2422/rdd-harness/tree/main) | 外部工程工具与协作 | main |
| [rdd-docs-public](https://github.com/nuomi2422/rdd-docs-public/tree/main) | 审查后的公开文档投影 | main |
| [rdd-docs](https://github.com/nuomi2422/rdd-docs/tree/master) | 私有维护主库，需权限 | master |

公开阅读先从本页仓库地图和[公开文档](https://github.com/nuomi2422/rdd-docs-public/tree/main)开始，再按用途查实际工具；本地维护者从 [AGENTS.md](AGENTS.md) 进入：它只放模块指纹与路标，按当前任务展开写码/验证/记录/合作正文（文件中的 `（内部路径已省略）/...` 为本机工作区实际路径，不是公开可访问地址）。[OSS-README.md](OSS-README.md)保留旧工具发布背景，[registry.json](registry.json)查实际注册入口，[上传纪律](skills/rdd-upload/SKILL.md)规定目的仓、四仓同批发布和精确 SHA。公开读者先看公开文档，不以取得私有知识库权限为入门前提。公开文档是筛选投影，未公开的内部原证不冒完整可复算证据。

AI 专用通道从[门面 AI-ENTRY](https://github.com/nuomi2422/restart-developmental-doer/blob/master/AI-ENTRY.md)进入，以架构 MCP 为主，源码、Harness、门面三个实现仓与 rdd-docs-public 独立知识层都可读。主人是 Harness 工程师与架构师；Harness 负责工程、验证与协作，不替代游戏领域实现。

## 怎么验证游戏

AI 和开发者都从 [VERIFICATION.md](VERIFICATION.md) 进入：五步取证、工具地图、时间线怎么组装、相机怎么并进证据、怎么排除竞争解释、方法论清单，以及 AI 自己登记新工具和用哪些命令自检。

一句话边界：源码 → 测试 → 构建 → 安装 → 实际调用 → 世界后态；前五级都只是必要条件，工具返回成功 ≠ 游戏目标完成。实际入口和本机注册情况以 [registry.json](registry.json) 为准；目录登记不证明工具已加载或有效。

## 许可、贡献与免费边界

现有发布代码的[MIT许可](LICENSE)不追溯撤回。新增原创核心的前瞻AGPL-3.0-only接收规则、逐路径审查和当前空覆盖清单见[许可范围](LICENSING.md)；**本次没有把现有核心整仓变成AGPL**。新贡献阅读[CONTRIBUTING](CONTRIBUTING.md)并按[DCO](DCO)自行知情签署。开源软件不收许可费，不承诺免费无限模型Token或算力；上游代码/API/资源各保许可。

## 本仓负责与不负责

负责写码、验证、记录和多 AI 协作的工程入口；不拥有游戏世界事实或同伴身体，不取代任务/AC/学习领域模块。目录登记、工具可见、实际调用和有效性要分开核。旧示例数字、旧工作台、归档脚本只代表原版本，不作为当前安装/运行成功的声明。构建不等于部署，上传不等于游戏效果。

本次仅统一公开入口和上传路由，不把其他会话的框架改动混作已发布。命令或脚本使用前核当前版本、适用环境及真实注册；不要照历史手册恢复已废弃流程。
