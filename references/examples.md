# Codex Skill 使用指南示例

## 显式调用

```text
用 $imagegen 帮我生成一张 Tesla 科技感海报，作为视频封面。
```

```text
用 $skill-creator 帮我创建一个 X 选题 Skill。激活后，结合我的内容定位与近期热点，推荐 5 个选题方向，并说明差异化切入角度。
```

```text
用 @github 帮我查看这个 PR 的 review comments，并把可执行的问题修掉。
```

## 隐式调用

```text
帮我做一个 Tesla 的宣传片：先生成封面图，再用动感图表和转场展示续航、自动驾驶等核心参数，最后以 Logo 收尾。
```

适合回答：如果 Image Gen 和 HyperFrames 已安装，Codex 可以自动匹配图片生成和视频制作相关能力。

## 第三方 Skill 安装

```text
帮我安装 https://github.com/example/codex-skills 这个仓库的 skills。
```

```text
帮我安装 https://github.com/example/codex-skills 这个仓库的 skills 到当前工作目录下。
```

适合回答：前者偏全局通用，后者偏项目内使用；安装后刷新 Skills 页面，必要时重启 Codex App。

## 从工作流提炼 Skill

```text
我们在这个项目里做了很多 HyperFrames 视频动画，帮我把其中可复用的通用流程提炼成一个 Skill，包括动画制作、常见报错处理和验收方法。
```

处理重点：

- 找出重复出现的制作步骤。
- 固化用户偏好和避免事项。
- 把具体项目细节降级为示例，不要污染通用流程。
- 加入验证方法，例如预览、渲染、截图或日志检查。

## 判断是否值得创建 Skill

值得创建：

- 任务会反复出现。
- 用户有明确偏好或固定约束。
- 流程里有容易漏掉的验证步骤。
- 失败处理方式已经被验证过。

暂不创建：

- 只做一次。
- 目标还在探索。
- 规则高度依赖每次输入。
- 用一句提示词就能稳定完成。
