# AI 驾驭能力综合学习手册

> 汇编日期：2026-06-14
> 定位：不学写代码，只学驾驭 AI。每个领域仅给 1 个主链接 + 1 个备选，都是中文真实地址。
> 数据支撑：Boss直聘/猎聘/牛客网 23 个 AI Agent 岗位 + 多份企业 JD

---

## 学习路线图总览

```
阶段 1（第1-2周）：基础认知 — 搞懂名词和方法论
阶段 2（第3-6周）：工程能力 — 会搭 RAG、会用 Agent 框架、会写 MCP
阶段 3（第7-12周）：生产级 — 质量评估、安全防御、人机分工、可观测性
```

---

## 一、AI 核心术语扫盲

### 要搞懂什么

| 术语 | 一句话解释 |
|------|-----------|
| LLM | 大语言模型，所有 AI 对话产品的底层引擎 |
| Token | AI 阅读的最小单位，≈0.75 个英文单词 ≈1.5 个汉字 |
| 上下文窗口 | AI 一次能"记住"多少东西，GPT-4o 约 128K token |
| Embedding | 把文字变成一串数字，语义相近 = 数字距离近 |
| RAG | 先查资料再回答——减少 AI 说瞎话 |
| Agent | 能自主思考+调用工具+完成任务的 AI |
| Fine-tuning | 用你自己的数据"教"模型，费钱 |
| Prompt Engineering | 写好指令让 AI 表现好，免费 |

### 学习材料

| 优先级 | 资源 | 地址 |
|--------|------|------|
| 主 | 提示工程指南中文站（含术语详解） | https://promptingguide.haodxi.cn/ |
| 备 | 知乎：一文读懂上下文工程 | https://zhuanlan.zhihu.com/p/1960773760736036530 |

**预计学习时间**：2h

---

## 二、Prompt Engineering 系统化

### 要搞懂什么

| 技能 | 说明 |
|------|------|
| Zero-shot | 不给例子直接问 |
| Few-shot | 给 2-3 个例子再问 |
| Chain-of-Thought | 让 AI 一步步推理 |
| 结构化输出 | 用 JSON Schema / Function Calling 约束输出格式 |
| A/B 测试 | 科学化对比 prompt 效果 |
| 量化指标 | 一次通过率、人工修改率、Token 效率 |

### 学习材料

| 优先级 | 资源 | 地址 |
|--------|------|------|
| 主 | 提示工程指南中文站（全模块） | https://promptingguide.haodxi.cn/ |
| 备 | 知乎：Prompt 工程化迭代体系 | https://zhuanlan.zhihu.com/p/1983257802173617784 |

**预计学习时间**：3h（读）+ 2h（实战调优）

---

## 三、上下文工程学

### 要搞懂什么

| 概念 | 说明 |
|------|------|
| 上下文预算 | 每次对话有总容量上限，越接近越不稳定 |
| 信息密度 | 同等 token 下传递的有效信息量 |
| 注意力衰减 | AI 对窗口中间的信息关注度最低 |
| 上下文污染 | 无关信息占用预算 → 有效信息被挤出 |
| 记忆分层 | 长期(SOUL.md) > 会话(当前对话) > 临时(刚说过) |

### 实战策略

1. 前置关键信息——最重要放最前面
2. 定期重置上下文——功能完成就开新对话
3. 文件注入——大段需求写 Markdown 注入
4. 阶段性摘要——每完成模块输出摘要做下一阶段起点

### 学习材料

| 优先级 | 资源 | 地址 |
|--------|------|------|
| 主 | 掘金：AI Agent 上下文管理实战 | https://juejin.cn/post/7649270833298604032 |
| 备 | 阿里云：上下文工程方法论 | https://developer.aliyun.com/article/1686825 |

**预计学习时间**：2h

---

## 四、Token 经济学

### 要搞懂什么

| 概念 | 说明 |
|------|------|
| Token 构成 | 输入 token + 输出 token + 工具调用 token |
| 隐藏成本 | 工具调用（读文件、搜代码）往往比你想象的多 |
| 模型分层 | 强模型做架构设计，弱模型做简单代码生成 |
| 浪费重灾区 | 重复搜索、读不需要的大文件、多轮试错 |
| 成本估算 | 多数模型 ¥1-10/百万 token，一次对话 ¥0.05-0.5 |

### 学习材料

| 优先级 | 资源 | 地址 |
|--------|------|------|
| 主 | 掘金：大模型 API 成本优化五条策略 | https://juejin.cn/post/7623451386637860870 |
| 备 | 在线 Token 计算器（直观理解 token） | https://tokenctl.com/ |

**预计学习时间**：1.5h

---

## 五、RAG 检索增强生成

### 要搞懂什么

```
文档（Markdown/PDF/代码）
  → 切片（Chunking）
    → 向量化（Embedding）
      → 存入向量数据库（Chroma）
        → 用户提问 → 问题向量化 → 相似度检索
          → 拼接上下文 → LLM 生成回答
```

### 关键概念

| 环节 | 要搞清楚的事 |
|------|------------|
| 文档切片 | 固定大小 vs 语义切片；overlap 的作用 |
| Embedding | 文本变数字；语义相近的向量距离近 |
| 向量检索 | 余弦相似度；Top-K 选择 |
| Chroma | pip install 即用，SQLite 持久化，LangChain 一等公民 |

### 学习材料

| 优先级 | 资源 | 地址 |
|--------|------|------|
| 主 | LangChain 中文站 RAG 教程 | https://langchaincn.cn/docs.html |
| 备 | SegmentFault：Chroma 官方入门中文版 | https://segmentfault.com/a/1190000047526436 |

**预计学习时间**：4h（读）+ 4h（实战）

---

## 六、Agent 框架实战

### 要搞懂什么

| 框架 | 定位 | 你什么时候用 |
|------|------|-------------|
| LangChain | LLM 应用全能框架 | 阶段 2 必学——RAG + Agent 的基础 |
| LangGraph | Agent 流程编排（状态图） | 阶段 2 后期——复杂多步骤 Agent |
| Dify | 低代码 AI 应用平台 | 快速验证想法，不用写代码 |

### Agent 核心范式

| 范式 | 说明 |
|------|------|
| ReAct | 思考(Thought) → 行动(Action) → 观察(Observation) 循环 |
| Function Calling | LLM 判断该调哪个函数，生成参数，你执行后返回结果 |
| Plan-and-Execute | 先把任务拆成子步骤，再逐步执行 |
| Multi-Agent | 多个专用 Agent 分工协作 |

### 学习材料

| 优先级 | 资源 | 地址 |
|--------|------|------|
| 主 | AI Agent 实战速成指南（中文） | https://didilili.github.io/ai-agents-from-zero/ |
| 备 | LangChain 中文站 Agent 文档 | https://langchaincn.cn/docs.html |

**预计学习时间**：4h（读）+ 6h（实战）

---

## 七、MCP / Skill 开发

### 要搞懂什么

| 概念 | 说明 | 你的优势 |
|------|------|---------|
| MCP | Model Context Protocol——标准化的 AI 工具协议 | 本质就是写接口，你做了 10 年 |
| Skill | 可复用的 Prompt 模板 + 工具组合 | 你支付系统那些排查流程就是天然素材 |

### MCP Server 的本质

```
AI 发出请求 → MCP Server 接收 → 调你的业务代码 → 返回结果给 AI
```

换个角度看：**MCP Server = REST API**，只是协议层换成了 MCP 标准。

### 学习材料

| 优先级 | 资源 | 地址 |
|--------|------|------|
| 主 | MCP 官方文档 | https://modelcontextprotocol.io/docs |
| 备 | 掘金搜索「MCP Server 开发实战」 | https://juejin.cn 搜索 MCP |

**预计学习时间**：2h（理解协议）+ 4h（实战写一个）

---

## 八、多 Agent 协作编排

### 要搞懂什么

| 概念 | 说明 |
|------|------|
| 任务拆分 | 一个复杂需求拆成 N 个子任务 |
| Agent 分工 | 每个子任务分配给最合适的 Agent |
| 通信协议 | Agent 之间怎么传递上下文和结果 |
| 冲突解决 | 多个 Agent 输出不一致时怎么办 |
| 容错机制 | 某个 Agent 失败时怎么恢复 |

### 经典模式

```
需求分析 Agent → 架构设计 Agent → 编码 Agent → 测试 Agent → 部署 Agent
     ↑                                                    ↓
     ←←←←←←← 你（人类）审核 + 决策 ←←←←←←←←←←←←←←←←←
```

### 学习材料

| 优先级 | 资源 | 地址 |
|--------|------|------|
| 主 | 掘金：5 种 AI 人机协作工作流实测对比 | https://juejin.cn/post/7633526424323719231 |
| 备 | LangGraph 多 Agent 教程 | https://langchain-ai.github.io/langgraph/tutorials/ |

**预计学习时间**：3h（理论）+ 5h（实战）

---

## 九、质量评估体系

### 五维质量模型

| 维度 | 检查内容 | 检查手段 |
|------|---------|---------|
| 正确性 | 逻辑是否符合需求 | 单元测试 + 边界值测试 |
| 安全性 | 注入/泄露/越权 | 安全扫描 + 人工审查 |
| 健壮性 | 异常输入下会不会崩 | 异常场景测试 |
| 可维护性 | 三个月后能不能看懂 | Code Review Checklist |
| 一致性 | 跟项目风格统一吗 | Linter + 项目规范约束 |

### 验证金字塔

```
人工审查（关键路径）→ 自动化测试 → Linter/Formatter → 项目规范约束
```

### 学习材料

| 优先级 | 资源 | 地址 |
|--------|------|------|
| 主 | 腾讯云：AI 驱动代码审查实践 | https://cloud.tencent.com/developer/article/2672089 |
| 备 | 阿里云：AI 代码审查落地实践 | https://developer.aliyun.com/article/1629127 |

**预计学习时间**：2h

---

## 十、AI 安全与防御

### 常见风险

| 风险类型 | AI 常犯的错 | 防御方法 |
|---------|-----------|---------|
| 注入攻击 | SQL 拼接、命令注入 | 项目规范强制参数化查询 |
| 密钥泄露 | 硬编码 API Key | 规范声明"从环境变量读取" |
| 权限缺失 | 接口不加鉴权 | 架构阶段标明权限模型 |
| 数据泄露 | 日志打印完整请求体 | 统一日志脱敏规则 |
| 依赖风险 | 引入漏洞版本 | CI 加依赖扫描 |

### 学习材料

| 优先级 | 资源 | 地址 |
|--------|------|------|
| 主 | OWASP Top 10 2021 中文版 | https://zhuanlan.zhihu.com/p/453424697 |
| 备 | 腾讯云：Claude 代码安全审计 | https://cloud.tencent.com/developer/article/2552748 |

**预计学习时间**：2h

---

## 十一、人机协作工作流 + 可观测性

### AI 自主度分级

| 级别 | 含义 | 适用场景 |
|------|------|---------|
| L0 | 纯人工 | 战略决策 |
| L1 | AI 建议 | 技术选型 |
| L2 | AI 生成→人审核 | 核心业务代码 |
| L3 | AI 生成→自动测试→人确认 | 一般业务代码 |
| L4 | 高度自动 | 文档/脚本 |

### 可观测性核心指标

| 指标 | 监控什么 |
|------|---------|
| Token 消耗 | 每次调用了多少 token |
| 工具调用成功率 | Agent 调 API/DB 是否正常 |
| 任务完成率 | 需求是否完整实现 |
| 人工修改率 | 生成代码被人改了多少 |

### 学习材料

| 优先级 | 资源 | 地址 |
|--------|------|------|
| 主 | 掘金：5 种 AI 人机协作工作流实测对比 | https://juejin.cn/post/7633526424323719231 |
| 备 | AI Agent 实战速成指南（生产部署章节） | https://didilili.github.io/ai-agents-from-zero/ |

**预计学习时间**：3h

---

## 十二、12 周学习计划

| 周次 | 阶段 | 学习内容 | 产出 |
|------|------|---------|------|
| W1 | 基础认知 | AI 术语 + Prompt 基础 | 术语速查表 + 3 个 prompt 模板 |
| W2 | 基础认知 | 上下文工程 + Token 经济 | 上下文管理策略 + 成本估算公式 |
| W3 | 工程能力 | RAG 原理 + Chroma 入门 | 跑通 Chroma 增删查 |
| W4 | 工程能力 | LangChain RAG 完整链路 | 知识库问答系统 |
| W5 | 工程能力 | LangChain Agent + Function Calling | 一个能调工具的 Agent |
| W6 | 工程能力 | MCP Server 开发 + Dify 平台 | 自建 MCP + Dify Agent |
| W7 | 生产级 | 质量评估体系 | 质量 Checklist + 验证流程 |
| W8 | 生产级 | AI 安全与防御 | 安全规则清单 |
| W9 | 生产级 | 多 Agent 编排 | 多 Agent 协作项目 |
| W10 | 生产级 | 人机协作工作流 | 任务分配矩阵 |
| W11 | 生产级 | 可观测性 + 成本控制 | 监控面板 + 成本报告 |
| W12 | 汇总 | 完整项目实战 | 端到端 AI 项目交付 |

---

## 十三、全部链接速查

| 编号 | 领域 | 主链接 | 备链接 |
|------|------|--------|--------|
| 1 | 核心术语 | https://promptingguide.haodxi.cn/ | https://zhuanlan.zhihu.com/p/1960773760736036530 |
| 2 | Prompt | https://promptingguide.haodxi.cn/ | https://zhuanlan.zhihu.com/p/1983257802173617784 |
| 3 | 上下文工程 | https://juejin.cn/post/7649270833298604032 | https://developer.aliyun.com/article/1686825 |
| 4 | Token 经济 | https://juejin.cn/post/7623451386637860870 | https://tokenctl.com/ |
| 5 | RAG | https://langchaincn.cn/docs.html | https://segmentfault.com/a/1190000047526436 |
| 6 | Agent 框架 | https://didilili.github.io/ai-agents-from-zero/ | https://langchaincn.cn/docs.html |
| 7 | MCP/Skill | https://modelcontextprotocol.io/docs | 掘金搜索「MCP Server」 |
| 8 | 多Agent | https://juejin.cn/post/7633526424323719231 | LangGraph tutorials |
| 9 | 质量评估 | https://cloud.tencent.com/developer/article/2672089 | https://developer.aliyun.com/article/1629127 |
| 10 | 安全防御 | https://zhuanlan.zhihu.com/p/453424697 | https://cloud.tencent.com/developer/article/2552748 |
| 11 | 人机协作 | https://juejin.cn/post/7633526424323719231 | https://didilili.github.io/ai-agents-from-zero/ |

---

> 核心理念：代码交给 AI 写，你负责三件事——**设计架构 + 写约束规则 + 验收质量**。
> 11 个领域，每个领域 1 主 + 1 备链接，3 阶段 12 周，每周 3-5h。
