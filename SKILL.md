---
name: codex-skill-guide
description: Guide users through Codex App Skills and Plugins. Use when the user asks how to install, choose, invoke, troubleshoot, create, update, or extract Codex Skills from repeated workflows, articles, examples, or prior conversations; when they mention Skill, Plugin, skill-installer, skill-creator, Image Gen, Codex extension market, third-party GitHub skills, or project/global skill installation.
---

# Codex Skill 使用指南

## Goal

帮助用户把 Codex Skill 用成稳定的工作流资产：判断什么时候用 Skill 或 Plugin，如何安装和调用，何时创建新 Skill，以及如何从历史实践中提炼 Skill。

## Decision Flow

1. 判断任务类型：
   - 单个专项能力：推荐安装或创建 Skill。
   - 一整套场景能力：推荐安装 Plugin。
   - 已经有重复工作流或反复纠正过 Codex：推荐提炼成自定义 Skill。
   - 只是一次性任务：直接执行，不强行创建 Skill。
2. 判断安装位置：
   - 长期通用：安装到全局目录 `${CODEX_HOME:-$HOME/.codex}/skills`。
   - 只服务当前项目：安装到项目内可发现的 skills 目录，并说明作用范围。
3. 判断调用方式：
   - 用户明确要求某个能力：建议显式调用，例如 `$imagegen`、`$skill-creator`、`@github`。
   - 用户只描述任务：说明 Codex 会按任务隐式匹配已安装 Skill 或 Plugin。
4. 判断是否需要创建 Skill：
   - 如果流程会重复、规则稳定、容易踩坑、需要固定验证步骤，就创建。
   - 如果流程变化很大，先总结提示词或清单，等稳定后再沉淀。

## Explain Skills And Plugins

用简单语言说明：

- Skill 是可复用的任务指令，像给 Codex 增加一个专项能力。
- Plugin 是能力扩展包，通常包含多个 Skills，也可能提供工具、连接器或第三方服务能力。
- 安装 Plugin 后，其中的 Skills 通常也会出现在 Skills 管理页面。
- Skills 更适合沉淀工作方法；Plugins 更适合一次性补齐某类工具链。

避免把 Skill 讲成模型升级、万能插件或自动执行权限。Skill 本质是触发式工作流说明，能力边界仍取决于可用工具、权限、上下文和用户目标。

## Installation Guidance

给用户安装建议时，优先按这个顺序：

1. 官方 Skills 或 Plugins：让用户在 Codex App 左上角 Plugins 页面搜索并点击 `+` 安装，安装后刷新。
2. 第三方 GitHub Skills：建议使用 `skill-installer`，并明确全局安装或项目安装。
3. 自定义 Skill：使用 `skill-creator` 初始化，再写入 `SKILL.md`、必要 references/scripts/assets，并运行校验。

常见提示词：

- `帮我安装 <GitHub仓库URL> 这个仓库的 skills`
- `帮我安装 <GitHub仓库URL> 这个仓库的 skills 到当前工作目录下`
- `用 $skill-creator 帮我创建一个 <主题> Skill`

如果安装后没有触发，先建议刷新 Codex App 的 Skills/Plugins 页面；仍不生效再建议重启 Codex App。

## Recommended Plugins And Skills

按用户场景推荐，不要泛泛堆列表：

- 办公文档：Documents、Spreadsheets、Presentations。
- 代码协作与部署：GitHub、Vercel、Supabase。
- 视频与动画：HyperFrames、Remotion。
- 本地和网页操作：Computer Use、Chrome。
- 图片生成：Image Gen。
- Skill 创建与安装：Skill Creator、Skill Installer。

推荐时说明“为什么适合当前任务”，而不是只列名字。

## Create A Custom Skill

创建 Skill 时按这个流程：

1. 先收集触发场景：用户会怎么说、什么任务应该触发、什么任务不该触发。
2. 抽象稳定流程：保留重复出现的步骤、约束、验证方法和常见坑。
3. 控制上下文体积：`SKILL.md` 只放核心流程，把长示例、详细规则放进 `references/`。
4. 保持可执行：写成 Codex 能直接遵循的动作，不写泛泛理念。
5. 验证结构：运行 skill-creator 自带的 `quick_validate.py`。

创建结果至少包含：

- `SKILL.md`：frontmatter 中只有 `name` 和 `description`，description 要写清触发条件。
- `agents/openai.yaml`：用于 Codex App UI 展示。
- 可选 `references/`：放示例提示词、长规则、背景材料。
- 可选 `scripts/`：放重复、脆弱、需要确定性的操作。
- 可选 `assets/`：放模板、图片、字体等输出资源。

## Extract From History

当用户说“从历史对话/项目实践里提炼 Skill”时：

1. 搜索相关项目、对话总结、日志或用户提供材料。
2. 提取高频任务、固定步骤、用户纠正过的偏好、验证命令、失败处理方法。
3. 把“做什么、何时触发、如何做、如何验收、避免什么”写进 Skill。
4. 删除只适用于单次任务的细节。
5. 给出 3 到 5 个真实调用示例，放到 `references/examples.md`。

不要把完整历史记录塞进 Skill。Skill 应该像浓缩后的操作手册，而不是聊天归档。

## Output Style

回答用户时保持直接、可执行：

- 如果用户在学习 Skill：用类比解释 Skill 和 Plugin 的差异。
- 如果用户要安装：给出安装位置、触发方式和刷新/重启提示。
- 如果用户要创建：直接创建文件并校验，最后报告路径。
- 如果用户要评估一个工作流是否值得 Skill 化：给出“值得/暂不值得”的判断和理由。

更多可复制提示词见 `references/examples.md`。
