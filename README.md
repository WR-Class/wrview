# Product UI Design

跨领域、中文优先的产品 UI 设计 Agent Skill。先理解任务与事实，再选择并兑现视觉方向，最后验证交互、数据图、响应式与可访问性。

**版本：1.0.0 · 许可：MIT · 无脚本、无运行依赖、无需 API Key。**

## 能做什么

- 新建官网/品牌页：提出三个真正不同的方向，再选择 Art Direction Card；不把换颜色当作换设计。
- 工作台、目录、文档和表单：按阅读/操作路径组织信息，继承已有设计系统，不强迫艺术化重构。
- 数据界面：检查事实来源、字段、计算、权限、缺失状态与图形数值映射，不补造业务关系。
- 实现与评审：关注组件状态、键盘焦点、移动重排、图表边界、减弱动效和验证证据。
- 不使用 emoji 充当 UI 图标；不把渐变、玻璃、卡片墙当作默认答案。

它是给 AI 编程助手的流程文档，不是组件库、设计素材库或自动化验收软件；效果仍依赖模型、任务上下文、资产和工具能力。

## 安装

### Claude Code：项目内安装

下载本仓库，将 `skills/product-ui-design` 整个文件夹复制到目标项目的 `.claude/skills/` 中，结果应为：

```text
你的项目/
└── .claude/
    └── skills/
        └── product-ui-design/
            ├── SKILL.md
            └── LICENSE
```

也可以放到个人目录 `~/.claude/skills/product-ui-design/`（Windows 中 `~` 表示你的用户目录）。重新进入会话后可显式调用：

```text
/product-ui-design 为我们的产品设计一个响应式官网。先读取项目约束，不使用 emoji 图标。
```

安装路径与调用方式依据 [Claude Code 官方 Skills 文档](https://code.claude.com/docs/en/skills)。此发布进行了文件结构检查，未逐一在所有客户端实测自动发现。

### 其他支持 Agent Skills 的工具

复制 `skills/product-ui-design` 到该工具规定的 Skills 目录。标准入口为 [SKILL.md](skills/product-ui-design/SKILL.md)，具体目录和调用方式以对应工具文档为准，不保证所有客户端通用自动安装。

### 普通聊天窗口

上传 [SKILL.md](skills/product-ui-design/SKILL.md)，并明确要求：

```text
完整阅读并按附件 product-ui-design 的流程处理下面任务。
先判断页面类型、现有设计系统和事实/数据缺口，再决定视觉方向。
交付时区分实际验证与未验证事项。
任务：……
```

这是显式加载指令，不等同于安装自动触发 Skill。

## 建议提供的任务信息

- 谁使用、主要任务、页面类型与查看设备。
- 技术栈、现有组件/设计系统、允许的素材和网络依赖。
- 已确认文案、数据字典、计算关系、权限与缺失状态。
- 输出位置、哪些文件不能覆盖、是否需要先确认方案。

没有风格偏好时会主动探索方向；缺少关键数据或业务事实时先列问题，不用假数字填满界面。示例数据需要明确授权并标注。

## 交付与验证边界

应交付方向与理由、实现范围、状态清单、实际运行的检查和未验证项。静态源码检查不是视觉验收；截图不是完整交互测试；自评分数不是客观模型基准，也不是 WCAG 认证。此仓库没有附带自动浏览器测试或宣称跨模型提升百分比。

## 仓库结构

```text
skills/product-ui-design/SKILL.md  # 可安装入口
skills/product-ui-design/LICENSE # 单独分发时保留许可
README.md                        # 安装与使用
LICENSE                          # MIT
CHANGELOG.md                     # 版本记录
SOURCES.md                       # 调研参考与许可边界
```

## 来源与许可

本仓库规则与发布文档采用 [MIT](LICENSE)。调研参考见 [SOURCES.md](SOURCES.md)；没有捆绑第三方 Skill 原文、组件库代码、字体、图片、测试业务数据或本机调研资料。第三方项目仍按各自许可分发。本仓库不代表这些项目的官方产品或背书。
