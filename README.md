# Codex Skill 使用指南

一个帮助 Codex 用户理解、安装、调用和创建 Skills / Plugins 的中文指南型 Skill。

它适合用在这些场景：

- 判断一个任务应该直接执行、调用已有 Skill、安装 Plugin，还是创建新 Skill
- 解释 Codex App 里 Skill 和 Plugin 的区别
- 给出官方 Skill / Plugin、第三方 GitHub Skill 的安装建议
- 从重复工作流、历史实践或文章内容中提炼自定义 Skill
- 帮助用户写出更稳定的 Skill 创建提示词

## 安装

在 Codex App 中输入：

```text
帮我安装 https://github.com/jasmin0828/codex-skill-guide 这个仓库的 skills
```

安装后，刷新 Codex App 的 Skills / Plugins 页面；如果暂时没有生效，重启 Codex App。

## 使用

显式调用：

```text
用 $codex-skill-guide 帮我判断这个任务适合安装 Plugin、调用已有 Skill，还是创建新 Skill。
```

```text
用 $codex-skill-guide 教我怎么安装一个 GitHub 上的第三方 Skill。
```

```text
用 $codex-skill-guide 帮我把这套重复工作流提炼成 Skill。
```

也可以隐式调用：

```text
我经常重复这个工作流，帮我看看值不值得做成 Codex Skill。
```

```text
我想给 Codex 增加一个自动生成选题的能力，应该怎么做？
```

## 文件结构

```text
codex-skill-guide/
  SKILL.md
  agents/
    openai.yaml
  references/
    examples.md
  README.md
  LICENSE
```

## 隐私说明

这个仓库不包含私人路径、API key、账号密码、历史对话原文或个人项目数据。

## License

MIT
