<div align="center">

### 刘源涛

写能上线的 AI 应用 &nbsp;·&nbsp; Java / Spring AI / 多租户

<a href="mailto:2569514965@qq.com">2569514965@qq.com</a> &nbsp;·&nbsp; <a href="https://github.com/byebye1103">github.com/byebye1103</a>

<sub>开放 AI 应用开发 / Java 全栈机会</sub>

</div>

---

#### 我的能力是五层，从上到下变厚

```mermaid
flowchart TB
    L1["交互层 &nbsp; Vue 3 · TypeScript · 流式渲染"]
    L2["智能层 &nbsp; Agent 编排 · 工具调用 · 人工确认"]
    L3["服务层 &nbsp; Spring Boot · 权限模型 · 多租户隔离"]
    L4["数据层 &nbsp; MySQL 建模 · Redis · 迁移版本化"]
    L5["交付层 &nbsp; Docker · 多模块构建 · 接口文档"]
    L1 --> L2 --> L3 --> L4 --> L5
```

越往下，我花的时间越多。写接口是快的，让接口在租户、权限、额度的约束下不出错是慢的。

#### 技术栈

```
语言    Java 21（主力）· TypeScript · SQL
后端    Spring Boot 3 / 4 · Spring Security + JWT · MyBatis-Plus
        MapStruct · 统一返回体 · 全局异常
AI 应用 Spring AI · Spring AI Alibaba Graph · Tool Calling
        AG-UI 流式协议 · 文档解析（Tika / POI / PDFBox）
数据    MySQL · Redis / Redisson · Flyway · MinIO / RustFS
前端    Vue 3 · TypeScript · Vite · Pinia · CopilotKit
工程    Docker Compose · Maven 多模块 · Knife4j · p6spy
```

#### 三条我真正执行的习惯

**边界先于抽象。** 与其争论该拆几个服务，不如先回答"谁的数据、谁能改"。把身份与租户在入口解析成上下文，比在每个方法签名里传一遍 ID 可靠得多——后者总有人忘。

**失败要能解释。** 限流、额度、超时、模型报错，任何一种拒绝都不能变成一条空流或 500。用户需要知道"为什么不行、下一步做什么"，这比日志里多打一行更重要。

**一致性靠机制，不靠自觉。** 凡是需要在 Code Review 里反复提醒的规范，都应该下沉成拦截器、基类或构建期检查。靠记忆维持的约定，三个月后一定退化。

#### 最近在研究

Agent 的工具编排粒度、人机协同的介入时机、长文档进上下文的取舍——都是"能跑"和"敢上线"之间的那一段。

---

<div align="center">
<sub>欢迎邮件交流 LLM 应用的工程化问题</sub>
</div>
