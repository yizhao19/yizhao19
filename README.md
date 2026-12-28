<div align="center">

# Hi, I'm yizhao19 👋

### Java 全栈开发 · AI Agent 应用 · 实时大数据

计算机科学与技术本科在读（2027 届）｜专注把 AI 能力做成可运行、可验证的工程系统

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Vue 3](https://img.shields.io/badge/Vue%203-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

## 🧭 我能做什么

| 能力方向 | 我能解决的问题 |
|---|---|
| 🤖 **AI 应用落地** | 把大模型接入真实业务流程：Agent 工具调用、RAG 答疑、流式输出、结果审计，而不是停留在单次对话 Demo |
| 🏗️ **全栈系统交付** | 从需求分析、架构设计到前后端开发与容器化部署，独立交付完整系统 |
| 🎓 **教学与评价系统** | 针对评价维度单一、代码反馈滞后、学情分散，构建作业—实践—判分—预警的评价闭环 |
| 📊 **数据处理与可视化** | 实时/离线数据链路搭建、指标计算与可视化呈现 |
| 🛡️ **工程质量治理** | 自动化测试、E2E 回归、性能优化、依赖漏洞治理，让项目可维护、可验证 |

## 🛠️ 技术栈

- **语言**：Java · Python · SQL · JavaScript / TypeScript
- **后端**：Spring Boot · Spring Cloud Gateway · Spring Security · MyBatis-Plus · RESTful API
- **前端**：Vue 3 · Element Plus · Pinia · ECharts · Vite
- **AI**：Agent 编排 / 工具调用 · RAG 混合召回 · Prompt 工程 · SSE · ONNX 本地嵌入 · DeepSeek API
- **大数据**：Flink · Kafka · Hive · HBase · Redis · ClickHouse
- **工程**：Docker Compose · Git · Linux · Maven · Nginx

## 🚀 精选项目

### 基于智能体的 ROS 机器人课程学习评价系统

> 解决 ROS 课程评价维度单一、代码实践反馈滞后、学情分散的问题，独立完成需求分析、架构设计、全栈开发与容器化部署。

| 指标 | 结果 |
|---|---|
| 系统规模 | 12 个业务服务 + 1 个网关 · 18 个前端模块 · 34 张表 / 75 个索引 |
| 部署 | Docker Compose 编排 15 个容器，全部 healthy |
| 测试 | 225 项后端测试 + 4 项前端测试全部通过 · Playwright 5 条 E2E 链路 · 23 页回归 0 报错 |
| 性能 | 主入口 JS 635 kB → **9.5 kB**（gzip 208 kB → 3.6 kB） |
| 安全治理 | 后端漏洞 92 → **3** · 前端 232 包 0 漏洞 |

**核心设计**

- **Agent 编排**：经「上下文 → 选工具 → 抽参回退 → 角色校验 → 调接口 → 落库审计」6 步完成工具调用，注册班级概览、个人学情、作业查询、代码生成、评分建议等 6 类工具，并做令牌桶限流
- **RAG 答疑**：课程资料切片后关键词 + 向量混合召回（ONNX 本地嵌入），回答引用带编号的资料片段；SSE 流式输出，会话持久化，支持多会话切换与刷新续聊
- **代码判分**：Python AST 检查 + 定义顺序 + 空位静态规则 + 模拟运行四层证据，按空位权重逐空反馈；沙箱四级隔离，模型不参与确定性判分

`Spring Boot 3` `Spring Cloud` `Vue 3` `MySQL 8` `DeepSeek API` `Docker Compose`

## 🌱 开源与 Skill 沉淀

正在把项目中可复用的部分逐步整理为开源项目与 Skill：

- Agent 工具调用与审计的工程化模板
- RAG 混合召回与引用溯源的实践方案
- 代码判分与沙箱隔离的安全设计
- 微服务系统质量治理清单（测试 / 性能 / 漏洞）

## 🔭 当前关注

- AI Agent 在教育与业务系统中的工程化落地
- Java 微服务架构与系统质量治理
- 实时数据处理与数据可视化

---

<div align="center">

欢迎通过 GitHub 与我交流技术问题与项目合作 🤝

</div>
