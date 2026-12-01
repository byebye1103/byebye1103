<div align="center">

### 刘源涛

写能上线的 AI 应用 &nbsp;·&nbsp; Java / Spring AI / 多租户

<a href="mailto:2569514965@qq.com">2569514965@qq.com</a> &nbsp;·&nbsp; <a href="https://github.com/byebye1103">github.com/byebye1103</a>

<sub>开放 AI 应用开发 / Java 全栈机会</sub>

</div>

---

这份主页不写自我评价。结论都在代码里，下面给出索引。

#### 一次对话请求，要过五道关

```mermaid
flowchart LR
    U([前端 · SSE]) --> A[AG-UI 接入]
    A --> R[ReAct Agent]
    R --> Q{额度校验}
    Q -- 不足 --> X([优雅终止])
    Q -- 通过 --> M[模型调用]
    M --> T[工具执行]
    T -. 高危操作 .-> H[HITL 二次确认]
    R --> C[(对话检查点)]
    R --> D[(MySQL)]
    F[MyBatis 租户拦截] -. tenant_id 行级过滤 .- D
```

每一道关都不是"接上就行"，都有一处必须做的判断：

| 关卡 | 真正的难点 | 实现 |
| --- | --- | --- |
| 租户隔离 | 过滤条件不能散落在业务 SQL 里 | [`ProjectTenantLineHandler`](https://github.com/byebye1103/ai-saas-starter/blob/main/common/src/main/java/com/byebye0316/common/config/ProjectTenantLineHandler.java) |
| 流式回答 | 断线、刷新后对话不能丢 | [`BusinessTableCheckpointSaver`](https://github.com/byebye1103/ai-saas-starter/blob/main/business/src/main/java/com/byebye0316/business/ai/checkpoint/BusinessTableCheckpointSaver.java) |
| 工具调用 | 模型不该直接改数据 | [`ToolApproval.vue`](https://github.com/byebye1103/ai-saas-starter/blob/main/frontend/src/views/Chat/ToolApproval.vue) |
| 成本 | 额度要在调用前拦，不是事后算 | [`QuotaInterceptor`](https://github.com/byebye1103/ai-saas-starter/blob/main/business/src/main/java/com/byebye0316/business/ai/interceptor/QuotaInterceptor.java) |
| 工具生效 | 入库、装配、执行要成一条链 | [`AiToolMountService`](https://github.com/byebye1103/ai-saas-starter/blob/main/core/src/main/java/com/byebye0316/core/tool/runtime/AiToolMountService.java) |

#### 三处取舍，说明我怎么想问题

<details>
<summary><b>租户过滤写在拦截器，而不是每个 Mapper</b></summary>

业务代码里出现 `where tenant_id = ?` 的那天，就是漏加条件的开始。改用 MyBatis 的 `TenantLineHandler` 在 SQL 改写层统一注入，并对平台级表（`sys_tenant`、`app_menu`、字典）做白名单豁免。

代价是调试时看到的 SQL 与写的 SQL 不一致，因此接入 `p6spy` 输出实际执行语句。

```java
public Expression getTenantId() {
    return new StringValue(TenantContextHolder.get());
}
```

</details>

<details>
<summary><b>额度不足时返回一条助手消息，而不是抛异常</b></summary>

`QuotaInterceptor` 挂在 `ModelInterceptor` 上：余额为零时直接产出一条"额度已用尽"的 `AssistantMessage`，让 ReAct 循环自然收敛。抛异常会打断流式响应，前端只看到断流，用户不知道发生了什么。

</details>

<details>
<summary><b>前端确认框不是多余的点击</b></summary>

Tool Calling 一旦放开，模型就能触发写操作。高危工具因此走 HITL：先落检查点，再等用户在前端确认，确认后才执行。宁可多一次点击，不可多一次误删。

</details>

#### 技术栈

```
后端    Java 21 · Spring Boot 4 · Spring AI · Spring AI Alibaba Graph
        MyBatis-Plus · Spring Security + JWT · MapStruct
数据    MySQL · Redis / Redisson · Flyway · MinIO / RustFS
前端    Vue 3 · TypeScript · Vite · Pinia · CopilotKit
工程    Docker Compose · Maven 多模块 · Knife4j · Tika / POI / PDFBox
```

#### 这个项目有多大

```
171 个 Java 文件 · 约 1.95 万行 · 46 张表 · 93 个 HTTP 接口 · 47 个页面组件
```

规模不算大，但每一层都是自己写的：从表结构、租户上下文、Agent 装配，到前端对话与确认弹窗。

---

<div align="center">
<sub>源码：<a href="https://github.com/byebye1103/ai-saas-starter">ai-saas-starter</a> &nbsp;·&nbsp; 有问题欢迎邮件讨论</sub>
</div>
