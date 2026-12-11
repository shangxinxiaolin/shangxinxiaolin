<div align="center">

<sub>BACKEND · FULL STACK · AI TOOLING</sub>

# Hi, I'm Markakis Broce 👋

### Code saves the world!

计算机科学本科在读 · 偏后端的全栈开发者

从 API 与数据库，到 AI 应用与桌面工具。

[Projects](#selected-projects) · [Tech Stack](#tech-stack) · [About Me](#about-me)

<a href="https://github.com/shangxinxiaolin?tab=repositories"><img alt="Explore my repositories" src="https://img.shields.io/badge/Explore_my_repos-0D1117?style=for-the-badge&logo=github&logoColor=white" /></a>
<a href="https://github.com/shangxinxiaolin/Token-Show/releases"><img alt="Download Token Show" src="https://img.shields.io/badge/Try_Token_Show-0F766E?style=for-the-badge&logo=electron&logoColor=white" /></a>

</div>

---

<a name="about-me"></a>

## 👨‍💻 About Me

- **后端与全栈**：关注 RESTful 服务、数据库驱动的应用，以及容器化开发与部署。
- **开发者工具**：构建 Token Show，让 AI 编程工具的 Token 用量更直观。
- **边学边做**：在 Redis MQ 中实践 Go、Redis Streams 与消息队列设计。
- **持久化执行**：Spool，面向量化 Agent 实盘交易与风控的 Java Runtime；持久化内核已可运行，用步骤重放、租约栅栏和幂等键让交易决策在崩溃后从断点继续。

<a name="selected-projects"></a>

## 🚀 Selected Projects

### 01 / [Spool](https://github.com/shangxinxiaolin/Spool)

**面向量化 Agent 实盘交易与风控的 Java Runtime。**

面向需要审批、持仓约束和成交对账的非高频量化策略：模型可以提出交易意图，最终下单权属于执行层。目标是让 Agent 在进程重启、断线或成交回报迟到之后，仍能回答：当时为什么决定交易？这笔单在券商那里是什么状态？账户现在还能承担多少风险？

现在可以运行的是持久化执行内核：用普通的同步 Java 方法写 Agent，等待审批或定时器时运行挂起，不占线程。步骤按顺序记录在 SQLite 或 PostgreSQL 中，进程重启后从头重放，已有回执的步骤直接复用结果，每个步骤带稳定的幂等键；换用 PostgreSQL 后，多个进程共用一个队列。内核由 11 道行为栅栏把关，在两种后端上各跑一遍，其中包括在步骤执行中杀掉一个真实进程，再由另一个进程从断点接管。意图协议、账户风控、订单台账、模拟盘和券商接入仍是设计，当前版本不能独立用于实盘。

下一步是让一笔单走完：先在模拟场所跑通「提案 → 风控预留 → 发单 → 部分成交 → 撤单 → 对账」，再在模拟场所已经接单、本地尚无回执时强杀执行进程，以场所台账核对订单数、成交和剩余预留；通过之后才接入首个券商。

`Java` `JDK 21` `SQLite` `PostgreSQL` `Virtual Threads` `Durable Execution` `Quant`

[查看源码 →](https://github.com/shangxinxiaolin/Spool) · [已验证的运行行为 ↗](https://github.com/shangxinxiaolin/Spool/blob/main/docs/verified-behavior.md) · [交易与风控设计 ↗](https://github.com/shangxinxiaolin/Spool/blob/main/docs/quant-domain-design.md)

---

### 02 / [Token Show](https://github.com/shangxinxiaolin/Token-Show)

**让 AI 编程用量一目了然。**

本地优先的 Windows 桌面仪表盘，聚合多个 AI 编程客户端的 Token、模型和会话用量。支持中英双语与深浅主题，数据保留在本机。

`JavaScript` `Electron` `Chart.js` `Local-first`

[查看源码 →](https://github.com/shangxinxiaolin/Token-Show) · [下载体验 ↗](https://github.com/shangxinxiaolin/Token-Show/releases)

---

### 03 / [Redis MQ](https://github.com/shangxinxiaolin/redis-mq)

**从零理解消息如何被可靠地传递。**

基于 Go 与 Redis Streams 的轻量级消息队列学习项目，实践消费组、消息确认、失败重试与死信队列。

`Go` `Redis Streams` `Message Queue` `Learning Project`

[查看源码 →](https://github.com/shangxinxiaolin/redis-mq) · [阅读文档 ↗](https://github.com/shangxinxiaolin/redis-mq#-文档)

<a name="tech-stack"></a>

## 🧰 Tech Stack

项目中使用的语言与工具：

<p>
  <img alt="Java" src="https://img.shields.io/badge/Java-E76F00?style=flat-square" />
  <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" />
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
</p>
<p>
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img alt="Electron" src="https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white" />
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
</p>

## 🤝 Let's Connect

欢迎围绕后端开发、AI 应用与开发者工具交流。项目的问题、建议与改进，欢迎通过对应仓库的 **Issues / Pull Requests** 讨论。

<div align="center">

---

**Build. Learn. Iterate.**

<sub>Layout inspiration: <a href="https://github.com/abhisheknaiidu/awesome-github-profile-readme">Awesome GitHub Profile README</a> · Badges by <a href="https://shields.io">Shields.io</a></sub>

</div>
