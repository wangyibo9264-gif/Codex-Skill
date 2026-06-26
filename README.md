# frontend-practical-ui

这是一个用于前端页面实用化改造的 Codex Skill。它的目标是让页面更人性化、更清晰、更可用，同时减少常见的 AI 生成感，例如过大的圆角、过度卡片化、炫技动效、渐变光斑和不服务任务的装饰。

## 适用场景

- 美化已有前端页面，但希望结果更像真实产品而不是演示稿。
- 改造后台、SaaS、CRM、表单、仪表盘、工具页面等实用型界面。
- 减少页面中的大圆角、玻璃拟态、渐变堆叠、漂浮装饰和卡片套卡片。
- 让布局、文案、控件、交互状态和移动端适配更符合用户真实使用习惯。

## 文件结构

```text
frontend-practical-ui/
├── SKILL.md
└── agents/
    └── openai.yaml
```

- `SKILL.md`：技能主体说明，包含触发描述、工作流程、设计规则和完成前检查项。
- `agents/openai.yaml`：Codex UI 展示信息，包括名称、简短说明和默认调用提示。

## 使用方式

在 Codex 中可以这样调用：

```text
Use $frontend-practical-ui to refine this frontend page into a practical, human-friendly interface.
```

中文也可以直接说：

```text
使用 $frontend-practical-ui 美化这个前端页面，减少 AI 生成感，让它更实用、更人性化。
```

## 核心原则

- 先保证页面有用，再追求视觉表现。
- 圆角保持克制，常规组件优先控制在 `8px` 以内。
- 避免不必要的装饰、浮夸动效和单一色系堆叠。
- 优先使用真实用户会需要的导航、筛选、表单、状态反馈和错误处理。
- 完成前检查桌面端和移动端，确保文本不溢出、控件不重叠、交互状态清晰。
