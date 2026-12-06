# Apple Design Skill for DeepSeekHarness (DSH)

将 [Apple Design Skill](https://github.com/dickwu/apple-design-skill) 适配到 DeepSeekHarness（DSH）Desktop，支持通过 DSH Skill Center 导入和使用 Apple Human Interface Guidelines（HIG）设计规范。

本项目旨在让 DSH 用户能够直接使用 Apple Design Skill，对 iOS、macOS 以及跨平台应用进行 UI/UX 设计审查、代码规范检查和设计改进。

## 1. 项目介绍

### 1.1 项目来源

本项目基于以下开源项目进行适配：

- 上游项目：[dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill)
- 目标平台：[DeepSeekHarness](https://github.com/deepseek-ai/deepseek-harness)
- 技能管理工具：DSH Skill Center

原项目提供了基于 Apple Human Interface Guidelines（HIG）的 AI 设计审查能力。本项目主要解决原始仓库无法直接通过 DSH Skill Center 导入的问题，对 Skill 文件组织和导入方式进行适配。

### 1.2 项目目标

- 让 Apple Design Skill 能够被 DSH Desktop 的 Skill Center 正确识别。
- 保留原项目的主要设计规范、审查流程和参考资料。
- 避免多个 `SKILL.md` 导致导入失败。
- 提供简单、可重复的安装和更新方法。
- 方便 DSH 用户将 Apple 设计规范能力集成到自己的 AI 工作流中。

### 1.3 项目定位

本项目是一个 **DSH Skill 适配与分发项目**，不是 Apple 官方产品，也不是独立的 Cordis 插件。

Skill 的实际执行依赖 DeepSeekHarness 的 Agent、Skill 管理模块和模型服务。

## 2. 核心功能

本项目继承上游 Apple Design Skill 的主要能力，包括：

| 功能               | 说明                                    |
| ------------------ | --------------------------------------- |
| Apple HIG 设计审查 | 检查界面是否符合 Apple 人机交互设计规范 |
| 视觉设计审查       | 检查布局、色彩、字体、间距和视觉一致性  |
| 交互设计审查       | 检查导航、按钮、手势和交互反馈          |
| Accessibility      | 检查无障碍设计                          |
| Dark Mode          | 检查深色模式适配                        |
| Liquid Glass       | 检查 Liquid Glass 的使用方式            |
| App Icon           | 检查应用图标设计                        |
| Navigation         | 检查页面导航结构                        |
| Code Audit         | 结合项目代码进行设计规范审查            |
| Design Improvement | 根据产品目标提出界面改进建议            |

具体支持的审查模式和技术栈，以当前上游版本的 `SKILL.md` 及其参考文件为准。

## 3. 项目结构

适配后的 Skill 目录采用单入口结构：

```
apple-design/
│
├── SKILL.md
│
├── references/
│   ├── hig/
│   ├── cross-platform.md
│   ├── code-audit.md
│   └── ...
│
├── scripts/
│   └── ...
│
├── LICENSE
└── README.md
```

主要文件说明：

| 文件或目录        | 作用                                 |
| ----------------- | ------------------------------------ |
| `SKILL.md`        | Skill 主入口，包含专业指令和执行流程 |
| `references/`     | Apple HIG 规范和专项审查参考资料     |
| `references/hig/` | HIG 相关知识文档                     |
| `scripts/`        | 上游提供的辅助脚本                   |
| `LICENSE`         | 上游项目许可证文件                   |

**重要：**

DSH Skill Center 对导入内容有文件结构要求。压缩包中不能存在多个 `SKILL.md`，否则可能出现：

```
压缩包包含多个 SKILL.md
```

因此，本项目以根目录唯一的 `SKILL.md` 作为技能入口，并保留其依赖的参考资料。

## 4. 安装方法

### 4.1 环境要求

- 已安装 DeepSeekHarness Desktop（DSH）。
- DSH Desktop 能够正常启动并使用模型服务。
- 已安装或启用 DSH Skill Center。
- 下载本项目的 ZIP 压缩包，或者克隆 GitHub 仓库。

### 4.2 下载项目

通过 GitHub 下载：

点击仓库页面的：

```
Code → Download ZIP
```

也可以使用 Git：

```
git clone https://github.com/YOUR_USERNAME/apple-design-skill-for-dsh.git
```

将 `YOUR_USERNAME` 替换为实际 GitHub 用户名。

### 4.3 通过 Skill Center 导入

1. 打开 DeepSeekHarness Desktop。

2. 进入 Skill Center（技能中心）。

3. 点击「上传技能」。

4. 选择「选择文件」，上传项目提供的 Skill ZIP 文件。

   或者选择「选择文件夹」，直接选择包含 `SKILL.md` 的 Skill 根目录。

5. 检查是否出现导入错误。

6. 点击「导入」。

7. 在技能列表中确认 Apple Design Skill 已成功添加。

### 4.4 导入注意事项

DSH Skill Center 的上传界面会检查技能包结构。

需要注意：

- 一个技能包只保留一个 `SKILL.md`。
- `SKILL.md` 必须包含 YAML Frontmatter。
- Frontmatter 至少应包含 `name` 和 `description`。
- `references/` 必须完整保留。
- 不要只上传 `SKILL.md`，否则可能丢失规范资料。
- ZIP 压缩包内应直接包含 Skill 根目录，而不是重复嵌套多个仓库目录。

## 5. 使用方法

成功导入后，可以在 DSH 对话中调用 Apple Design Skill。

### 示例一：完整 UI 设计审查

```
请使用 apple-design Skill 检查当前项目的 UI 是否符合
Apple Human Interface Guidelines。

重点检查：

1. 页面布局和视觉设计
2. 导航结构
3. 深色模式
4. 无障碍设计
5. 按钮和交互行为
6. Liquid Glass 的使用

请结合 references 中的规范文件进行审查，
输出问题位置、规范依据、严重程度和修改建议。
```

### 示例二：iOS 应用设计优化

```
请分析当前 iOS 项目的界面设计。

根据 Apple HIG 检查当前页面的布局、
字体、颜色、间距和交互体验。

请指出不符合规范的地方，
并提出具体的优化建议。
```

### 示例三：深色模式审查

```
请使用 Apple Design Skill 对当前项目进行 Dark Mode 审查。

重点检查：

1. 颜色适配
2. 文本对比度
3. 图片和图标适配
4. 控件状态
5. 明暗主题切换

请结合 HIG 参考资料输出审查报告。
```

### 示例四：代码审查

```
请检查当前项目的 SwiftUI 代码是否符合 Apple HIG。

重点关注：

1. 控件使用是否符合平台惯例
2. 导航结构是否合理
3. 无障碍属性是否完善
4. 是否存在设备适配问题
5. 是否存在不合理的固定尺寸

请尽可能给出对应的文件路径、代码位置和修改建议。
```

## 6. 更新方法

本项目基于上游仓库进行适配。

当上游 Apple Design Skill 更新时，可以重新下载上游仓库，并按照本项目的目录要求更新文件。

上游项目：

https://github.com/dickwu/apple-design-skill

建议更新时：

1. 获取上游最新版本。
2. 检查 `SKILL.md` 的变化。
3. 同步更新 `references/`。
4. 检查所有相对路径是否有效。
5. 确保最终只有一个 Skill 入口文件。
6. 在 DSH Skill Center 中重新导入更新后的版本。

注意：重新导入时应确认 Skill Center 对同名技能的覆盖或更新机制，避免产生重复技能。

## 7. 常见问题

### Q1：为什么导入时提示压缩包包含多个 SKILL.md？

因为原始上游仓库可能包含多个不同用途的 Skill 入口。

需要按照本项目的适配结构整理文件，只保留当前要导入的唯一入口 `SKILL.md`。

### Q2：删除其他 SKILL.md 会影响功能吗？

如果删除的是其他工具专用的入口文件，并且保留了当前 Skill 主入口及其全部依赖资料，一般不会影响核心审查能力。

不要删除主入口引用的 `references/` 文件。

### Q3：导入成功后为什么没有按照规范审查？

建议检查：

- Skill 是否被正确加载。
- `SKILL.md` 是否完整。
- `references/` 是否完整。
- 模型是否具备读取项目文件的工具权限。
- 当前任务是否明确要求调用 Apple Design Skill。

### Q4：这是一个 Cordis 插件吗？

不是。

目前项目采用 DSH Skill Center 的技能导入机制，不是独立的 Cordis Bundle 插件。

## 8. 版权与致谢

本项目基于以下项目进行适配：

[dickwu/apple-design-skill](https://github.com/dickwu/apple-design-skill)

感谢原项目作者对 Apple Human Interface Guidelines 的整理和 Skill 工作流设计。

DeepSeekHarness：

[deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)

Apple Human Interface Guidelines：

[Apple Developer - Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)

本项目与 Apple、DeepSeek 官方均无隶属或官方背书关系。

上游代码、文档及 Apple HIG 内容应分别遵循其适用的许可和版权要求。请保留上游许可证及必要的来源声明。

## 9. 项目声明

本项目主要用于学习、研究和开发工作流集成。

AI 生成的设计审查结果仅作为辅助参考，不能替代专业设计师的判断、实际用户测试或 Apple 官方审核。

欢迎提交 Issue 和改进建议。

**项目名称：** Apple Design Skill for DeepSeekHarness

**上游项目：** https://github.com/dickwu/apple-design-skill

**目标平台：** DeepSeekHarness Desktop

**安装方式：** DSH Skill Center 导入