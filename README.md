<div align="center">

# 你好，我是 SunnyZest

**计算机相关专业大三在读 · 正在找 AI 应用开发 / Java 后端开发实习**

<a href="mailto:2178035583@qq.com"><img src="https://img.shields.io/badge/2178035583%40qq.com-0969da?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
<img src="https://img.shields.io/badge/在找实习-2ea043?style=flat-square" alt="open to internship"/>
<img src="https://komarev.com/ghpvc/?username=SunnyZest&label=Visitors&color=0969da&style=flat-square" alt="visitors"/>

<sub>JDK 21 · Spring Boot 3.5 · MyBatis-Plus · MySQL · Redis · FastAPI · Vue 3</sub>

</div>

---

## 关于我

大三在读，在找 AI 应用开发或 Java 后端方向的实习。

9 月底开始写 **MindForge AI（心铸智聘）** —— 一个把「简历 → 岗位 → 投递 → 面试 → 复盘」串成闭环的求职工作台。前端、Java 后端、Python AI 服务三个仓库，代码是我一个人写的。难点集中在这几处：

- **AI 一次要跑 60~180 秒**，同步 HTTP 会超时。所以做成异步任务：事务提交后派发、用活跃态唯一索引防重复提交、Redis 取消标记、15 分钟僵尸任务自愈。刷新页面，进度不丢。
- **数据和计算分开**：Java 侧持有数据和鉴权，Python 侧无状态，不连业务库、不拿存储密钥，读文件走 Java 下发的预签名链接。
- **调用是要计费的**：按 `用户 × 场景 × 自然日` 做配额，缓存命中不扣额度。
- **权限在后端校验**：双端 60 条权限码（用户端 31 + 管理端 29），接口级 `@PreAuthorize`。
- **后端有 59 个测试类、664 个用例**，数据库版本用 Flyway 管。

目前能跑通完整闭环，还没做多实例扩容和压测。

## 精选项目

| 仓库 | 它负责什么 | 技术栈 |
| :--- | :--- | :--- |
| **[mindforge-ai](https://github.com/SunnyZest/mindforge-ai)** | 业务后端。简历解析与结构化、人岗匹配、模拟面试与五维复盘、投递看板、双端 RBAC、异步长任务、AI 成本闸门 | Java 21 · Spring Boot 3.5 · MyBatis-Plus · MySQL · Redis · Flyway |
| **[mindforge-ai-service](https://github.com/SunnyZest/mindforge-ai-service)** | AI 计算服务。多格式文档解析与切块、Dense + BM25 双路召回、RRF 融合与 Rerank 精排、Agent 工具循环 + SSE 流式 | Python 3.12 · FastAPI · ChromaDB · DashScope |
| **[mindforge-web](https://github.com/SunnyZest/mindforge-web)** | 前端。pnpm workspace Monorepo，一套代码驱动求职工作台与运营后台两个应用 | Vue 3.5 · TypeScript · Vite · Element Plus · Pinia |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SunnyZest/SunnyZest/main/assets/arch-dark.svg">
    <img src="https://raw.githubusercontent.com/SunnyZest/SunnyZest/main/assets/arch-light.svg" alt="三个仓库是同一个产品的三块：Vue 前端、Spring Boot 后端、FastAPI AI 服务" width="900">
  </picture>
</p>

<a href="https://github.com/SunnyZest/mindforge-web">
  <img src="https://raw.githubusercontent.com/SunnyZest/mindforge-web/master/docs/screenshots/landing-hero.webp" alt="MindForge AI 首页" />
</a>

<sub>↑ 简历、岗位、面试、复盘共用一份资料，AI 给的每条建议都能回到原文核对。</sub>

### 其它项目

| 仓库 | 说明 |
| :--- | :--- |
| **[MeetingMinutes](https://github.com/SunnyZest/MeetingMinutes)** | 多人会议纪要助手（语音信号处理课程设计）。离线批处理 + 麦克风实时两条链路：ASR → 说话人分离 → 结构化纪要 → 可点回听 |
| **[sky](https://github.com/SunnyZest/sky)** | 餐饮管理系统，前后端分离。菜品/套餐/订单/数据统计 + 微信支付、WebSocket 来单提醒、阿里云 OSS |

## 技术栈

**后端**
<img src="https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>
<img src="https://img.shields.io/badge/Spring_Boot_3.5-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"/>
<img src="https://img.shields.io/badge/MyBatis--Plus-1a1a1a?style=flat-square" alt="MyBatis-Plus"/>
<img src="https://img.shields.io/badge/MySQL_8-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>
<img src="https://img.shields.io/badge/Redis_7-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis"/>
<img src="https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white" alt="Flyway"/>

**AI / 数据**
<img src="https://img.shields.io/badge/Python_3.12-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
<img src="https://img.shields.io/badge/ChromaDB-FF6F61?style=flat-square" alt="ChromaDB"/>
<img src="https://img.shields.io/badge/RAG-混合检索_·_RRF_·_Rerank-4B32C3?style=flat-square" alt="RAG"/>
<img src="https://img.shields.io/badge/DashScope-FF6A00?style=flat-square" alt="DashScope"/>

**前端与工程**
<img src="https://img.shields.io/badge/Vue_3.5-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite"/>
<img src="https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white" alt="pnpm"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"/>

## 最近的提交

<img src="https://streak-stats.demolab.com/?user=SunnyZest&theme=default&hide_border=true&locale=zh" alt="GitHub Streak" />

---

<div align="center">

<sub>在找 AI 应用开发 / Java 后端方向的实习，有问题或机会可以<a href="mailto:2178035583@qq.com">发邮件</a>给我。</sub>

</div>
