# AI Engineering Toolkit

> 个人 AI 工程资产库：项目文档 · Prompt 模板 · Skill 定义 · 约束规则 · 学习笔记
> 
> **核心理念**：代码交给 AI 写，人负责设计架构、写约束规则、验收质量。

---

## 仓库结构

```
ai-engineering-toolkit/
├── projects/                 # 项目资产（每个项目独立目录）
│   ├── cloud-guard/          # 支付系统
│   │   ├── docs/             #   架构设计、接口文档、方案文档
│   │   ├── prompts/          #   项目专用 Prompt 模板
│   │   ├── skills/           #   项目专用 Skill 定义
│   │   └── rules/            #   项目约束规则（Claude.md）
│   ├── hotel-platform/       # 酒店管理平台
│   │   └── (同上结构)
│   └── _template/            # 新项目骨架模板
├── shared/                   # 跨项目共享资产
│   ├── prompts/              #   通用 Prompt 模板
│   ├── skills/               #   通用 Skill 定义
│   └── rules/                #   通用约束规则
└── learning/                 # 学习笔记
    ├── ai-mastery/           #   AI 驾驭理论知识
    └── certification/        #   考证相关
```

## 每个项目 4 个子目录

| 目录 | 放什么 | 示例 |
|------|--------|------|
| `docs/` | 项目设计文档、架构方案、技术决策记录 | `分账方案.md`、`银盛对接.md` |
| `prompts/` | 该项目专用的 Prompt 模板 | `代码审查.prompt.md`、`接口生成.prompt.md` |
| `skills/` | 该项目专用的 Skill 定义 | `支付回调分析.skill.md` |
| `rules/` | 项目约束规则（供 AI 编程助手使用） | `Claude.md`、`.cursorrules` |

## 能力框架

> 以下是我对 AI 协作开发的系统性认知——六大元能力支撑五层操作栈

### 操作层（5 层）
```
指令层（Prompt） → 约束层（Rules） → 工具层（MCP/Skill） → 编排层（Multi-Agent） → 交付层（CI/CD）
```

### 元认知层（6 大理论）
- **上下文工程学** — 管理 AI 的注意力窗口，信息密度最大化
- **Token 经济学** — 成本估算、模型分层、优化策略
- **质量评估体系** — 五维质量模型、验证金字塔、自动化审查
- **AI 安全与防御** — 注入/泄露/权限/依赖风险防护
- **人机协作工作流** — L0-L5 自主度分级、任务分配矩阵
- **实验科学方法** — Prompt A/B 测试、量化指标体系

---

## 使用方式

1. **新项目启动**：复制 `projects/_template/` → 重命名 → 填写项目文档和约束规则
2. **日常开发**：AI 编程助手加载 `rules/Claude.md` → 按约束生成代码
3. **知识沉淀**：每次项目完成后，把可复用的 prompt/skill 提取到 `shared/`

---

> 这个仓库是我从 10 年 Java 后端向 AI 独立开发者转型的知识积累。
> 欢迎交流：通过 Issue 或 PR 讨论 AI 工程化实践。
