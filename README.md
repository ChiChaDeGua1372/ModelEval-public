# ModelEval · 大模型评估平台

> 面向研究 / 工程团队的一站式 LLM 评测平台。支持榜单、数据集多版本管理、模型接入（外部 + 内部）、评测任务编排（Benchmark / Suite / Arena）、评测过程 AI 助手、Skill 错误分析。

> ⚠️ **源代码仓库为私有，访客只能看到本展示仓**。如需阅读代码，请按下方「申请访问源码仓库」流程发起申请。

---

## 🖼️ 界面预览

### Leaderboard · 模型榜单

多 benchmark × 时间维度切换，Top3 奖牌展示、排名涨跌指示、ECharts 时间趋势折线图。

![Leaderboard](docs/screenshots/leaderboard.png)

### Datasets · 评测数据集中心

数据集卡片网格，支持创建 / 删除 / 搜索 / 多维筛选；点击进入详情页可查看多版本数据。

![Datasets](docs/screenshots/datasets.png)

### Models · 模型接入中心

外部模型（厂商接入，按厂商 / 状态筛选）与内部模型（仅填 URL 即可接入私有部署）双 Tab。

![Models](docs/screenshots/models.png)

### Evaluation · Benchmarks（评测练习项目）

项目级容器内可创建多个评测任务，每个任务可绑定后端代码仓库 → 分支 → commit → 执行集群。

![Benchmarks](docs/screenshots/benchmarks.png)

### Evaluation · Arena（模型竞技场）

批量跑 Suite 或直接在多个 Benchmark Task 上对比多模型，结果矩阵以热度色阶展示。

![Arena](docs/screenshots/arena.png)

### Copilot · 评测 AI 助手

回答「任务为什么失败」「失败模式分布」「中文能力哪家强」等问题，结合当前评测任务上下文给出建议。

![Copilot](docs/screenshots/copilot.png)

---

## ✨ 核心能力

| 模块 | 说明 |
|---|---|
| **Leaderboard** | 多 benchmark × 时间维度的模型榜单，Top3 奖牌展示 + ECharts 趋势图 |
| **Datasets** | 数据集列表 + 详情页，支持上传 Excel 创建多个 UUID 版本，可在线预览每一批数据 |
| **Models** | 拆分外部模型（厂商接入）和内部模型（仅填 URL 即可接入私有部署） |
| **Evaluation** | 三层评测体系：Benchmarks（单测试集任务）/ Suites（任务合集）/ Arena（批量跑） |
| **Skill Hub** | 上传自定义 skill，对评测结果做错误分析、对比、可视化 |
| **Copilot** | 评测过程 AI 助手，回答「任务为什么失败」「失败模式分布」等问题 |
| **后端评测引擎** | 发起评测时可选择代码仓库 → 分支 → commit → 执行集群 |

---

## 🧱 技术栈

- **前端**：React 19 + TypeScript + Vite
- **UI**：Ant Design 5
- **图表**：ECharts
- **路由 / 状态**：React Router + Context API
- **数据解析**：xlsx（Excel 上传解析）

---

## 🗂️ 模块结构概览（不含源码）

```
ModelEval/
├─ Leaderboard      # 榜单
├─ Datasets         # 数据集 + 多版本上传
├─ Models           # 外部 / 内部模型接入
├─ Evaluation
│   ├─ Benchmarks   # 单测试集任务
│   ├─ Suites       # 任务合集
│   └─ Arena        # 批量评测
├─ Skill Hub        # 错误分析 skill 市场
└─ Copilot          # AI 助手
```

完整的目录树、组件 API 与实现细节仅在私有源码仓提供。

---

## 🔐 申请访问源码仓库

源码仓位于 `ChiChaDeGua1372/ModelEval`（**Private**）。

如需访问，请通过以下任意方式提交申请：

1. **GitHub Issue（推荐）**：在本仓库 [New Issue](../../issues/new) 中说明
   - 你的 GitHub 用户名
   - 申请用途（研究 / 商业评估 / 协作开发 / 其它）
   - 联系邮箱
2. **邮件**：发送至 _your-email@example.com_，标题写 `[ModelEval Access Request]`

收到申请后，我们会评估并通过 GitHub「Add collaborators」邀请你加入私有仓库。

---

## 📅 路线图（公开部分）

- [ ] 评测过程实时日志流
- [ ] Skill 沙箱化执行
- [ ] 多租户 / 团队空间
- [ ] 评测结果导出（PDF / Excel）

---

## 📜 License

展示仓内容遵循 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)。源代码 license 在私有仓内单独说明。
