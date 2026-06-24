---
name: project-spec
description: 项目级静态 spec。换项目 = 改这一个文件，骨架不动。骨架与项目之间的唯一接缝。
type: project-injection
---

# <项目名称> — 项目级静态 Spec

> **职责**：本文件是**骨架与项目之间的唯一接缝**。
> - 骨架（`agents/`、`skills/loop-engine/`）从这里读约束
> - 换项目 = 改这一个文件 + `scenes/`，骨架一字不动
>
> **禁止往骨架里硬编码任何项目专属内容**。
> **禁止往这里塞任务级动态信号**——那些在 `memory/runtime-spec.md`。

---

## 1. 项目身份

```yaml
project:
  name: <项目名>
  domain: <领域描述>
  description: <一句话描述项目做什么>
  owner: <团队名>
  branch: <待定>              # Git 分支名。Master 向用户确认后填入。Builder 动代码前必校验。
                              # 用户不确定 → 自动创建 llm-{描述}-{日期}
  # 注意：是否有前端 UI 由各 scene 的 type 字段决定（frontend/backend/fullstack），
  # 不在项目级设置。一个项目可能同时有前端和后端场景。
```

---

## 2. effort_tier（替代硬编码 `--limit N`）

> **来源**：Anthropic Engineering Blog 的 Effort Scaling 规则。
> 骨架层只接受三档名（quick_check / dev / full），具体 limit 值从这里读。

| 档位 | limit | 耗时预估 | 何时用 | 谁决定 |
|------|------:|---------:|--------|--------|
| **quick_check** | <待定> | 秒级 | 单点验证、bug 修复确认 | Builder / Planner 自决 |
| **dev** | <待定> | 分钟级 | 开发自测 | Builder / Planner 自决 |
| **full** | null（全部） | <待定> | 全量验证 | **用户签字** |

**铁律**：
- `quick_check` / `dev` 可由 Builder / Planner 自动选择，写入 `runtime-spec.effort_tier.current`
- `full` 必须经 checkpoint 注入 → 用户明确签字才能继续
- `full` 触发后，Reviewer 发现未签字直接判 CRITICAL_FAIL

---

## 3. completion_dimensions（什么才算做完）

> **机制**：单一 Gate PASS 只验证了"代码有没有做对"，验证不了"系统是不是完整"。
> 本段定义项目级的**多维度完成标准**，Planner / Reviewer / Controller 三层逐级校验。
>
> **B 起步 + A 兜底**：Master 先问用户"你认为什么才算做完"（B），再根据 `project_type` 自动补全遗漏维度（A），标注 `source: auto_suggest`。

```yaml
completion_dimensions:
  project_type: <待定>  # 从下方 10 种类型中选择，Master 与用户确认后填入
  dimensions: []

  # ===== 10 种项目类型默认维度清单 =====
  # Master 在阶段 C 根据 project_type 自动加载对应清单，
  # 与用户确认后填入 dimensions 数组。
  # 用户可以增删改。

  type_templates:
    evaluation:      # 评测/测试系统
      - dimension_id: D1
        name: 产物正确性
        description: 输出格式、指标值是否符合预期
        check_method: 对比输出文件与预期格式/阈值
        priority: critical
      - dimension_id: D2
        name: 日志健康度
        description: 运行日志有无 ERROR / 配置异常 / 数据源错误
        check_method: grep ERROR/WARN 日志，检查关键配置加载日志
        priority: critical
      - dimension_id: D3
        name: 配置完整性
        description: 题目集路径、参数是否全部正确加载
        check_method: 检查运行日志中的配置加载条目，对比配置定义
        priority: high
      - dimension_id: D4
        name: 数据质量
        description: 题目集是否完整、无脏数据、标签正确
        check_method: 检查输入数据源的行数、字段完整性、标签分布
        priority: high

    feature:         # 功能开发
      - dimension_id: D1
        name: 需求达成
        description: 逐条对照需求验收，每条需求有对应验证
        check_method: 逐条运行需求对应的验证命令/测试
        priority: critical
      - dimension_id: D2
        name: 回归安全
        description: 已有测试全绿、baseline 无劣化
        check_method: 运行已有测试套件，对比 baseline 指标
        priority: critical
      - dimension_id: D3
        name: 稳定性
        description: 边界输入不崩溃、异常链路有兜底
        check_method: 边界值/异常输入测试，检查错误处理路径
        priority: high
      - dimension_id: D4
        name: 性能影响
        description: 响应时间/吞吐量无退化
        check_method: 对比改动前后的性能基准测试结果
        priority: high

    data_pipeline:   # 数据管道/ETL
      - dimension_id: D1
        name: 数据准确性
        description: 字段值是否正确反映真实世界
        check_method: 抽样对比源数据与目标数据字段值
        priority: critical
      - dimension_id: D2
        name: 数据完整性
        description: 必填字段无缺失、无丢记录
        check_method: 对比源端与目标端行数，检查 NULL 率
        priority: critical
      - dimension_id: D3
        name: 数据一致性
        description: 跨系统/跨时间的数据一致（参照完整性）
        check_method: checksum 对比，外键关联校验
        priority: high
      - dimension_id: D4
        name: 数据时效性
        description: 数据延迟在 SLA 内
        check_method: 检查最新数据时间戳与当前时间的差距
        priority: high
      - dimension_id: D5
        name: 数据量监控
        description: 记录数无异常波动（暴涨/暴跌）
        check_method: 对比历史同期记录数，检查波动是否超阈值
        priority: medium
      - dimension_id: D6
        name: Schema 一致性
        description: 类型、格式、值域符合规范
        check_method: schema 校验工具检查字段类型和约束
        priority: high
      - dimension_id: D7
        name: 血缘可追溯
        description: 每条数据可追溯到来源
        check_method: 检查数据血缘元数据是否完整记录
        priority: medium

    api:             # API 服务开发
      - dimension_id: D1
        name: 接口契约
        description: 输入输出格式、状态码、错误码符合 OpenAPI 定义
        check_method: contract test / OpenAPI schema 校验
        priority: critical
      - dimension_id: D2
        name: 向后兼容
        description: 不破坏已有调用方（字段只增不删，类型不变）
        check_method: 对比新旧 API schema diff，检查 breaking changes
        priority: critical
      - dimension_id: D3
        name: 错误率
        description: 5xx 比例 < SLA 阈值
        check_method: 压测或采样请求，统计 5xx 比例
        priority: critical
      - dimension_id: D4
        name: 响应延迟
        description: P50/P95/P99 达标
        check_method: 压测统计分位数延迟
        priority: high
      - dimension_id: D5
        name: 限流正确性
        description: 超限请求正确返回 429
        check_method: 超过限流阈值的请求验证返回 429
        priority: high
      - dimension_id: D6
        name: 认证鉴权
        description: 未授权请求正确拒绝，无越权漏洞
        check_method: 无 token / 过期 token / 低权限 token 请求测试
        priority: critical
      - dimension_id: D7
        name: 优雅降级
        description: 下游故障时返回合理错误而非崩溃
        check_method: 模拟下游超时/错误，检查返回码和日志
        priority: high

    microservice:    # 微服务改造/架构迁移
      - dimension_id: D1
        name: 功能完整性
        description: 核心业务链路已覆盖，跨服务调用闭环
        check_method: 端到端业务场景测试覆盖核心链路
        priority: critical
      - dimension_id: D2
        name: 接口稳定性
        description: 重试/降级/超时/熔断正确触发
        check_method: 故障注入测试（超时、错误响应、慢响应）
        priority: critical
      - dimension_id: D3
        name: 数据一致性
        description: 分布式事务、消息补偿、幂等处理可靠
        check_method: 重复消息测试、事务回滚测试
        priority: critical
      - dimension_id: D4
        name: 性能容量
        description: 并发/吞吐/限流/线程池无瓶颈
        check_method: 压测，检查资源利用率和吞吐量
        priority: high
      - dimension_id: D5
        name: 可观测性
        description: 日志、链路追踪、监控告警完备
        check_method: 检查日志格式、trace_id 传递、告警规则配置
        priority: high
      - dimension_id: D6
        name: 运维可控
        description: 配置中心、注册发现、灰度发布流程完善
        check_method: 检查配置是否外部化、服务是否注册、灰度开关是否可用
        priority: high

    db_migration:    # 数据库迁移
      - dimension_id: D1
        name: Schema 一致性
        description: 新旧库表结构、索引、约束一致
        check_method: 导出并 diff 新旧库 schema
        priority: critical
      - dimension_id: D2
        name: 数据完整性
        description: 行数匹配、checksum 校验
        check_method: COUNT + CHECKSUM TABLE 对比
        priority: critical
      - dimension_id: D3
        name: 性能基线
        description: 关键查询执行计划无退化
        check_method: EXPLAIN 对比关键查询新旧执行计划
        priority: critical
      - dimension_id: D4
        name: 回滚验证
        description: 回滚脚本已测试，能在 RTO 内完成
        check_method: 实际执行回滚并计时
        priority: critical
      - dimension_id: D5
        name: 应用兼容
        description: 新旧库双写/双读对比数据一致
        check_method: 双写期间抽样对比数据
        priority: high
      - dimension_id: D6
        name: 连接安全性
        description: 新库连接凭据已更新，旧凭据已废弃
        check_method: 检查凭据是否轮换，旧凭据是否失效
        priority: high

    security_fix:    # 安全漏洞修复
      - dimension_id: D1
        name: 漏洞复测
        description: 原利用方式已失效，无变体绕过
        check_method: 用原 PoC 重新测试，尝试变体绕过
        priority: critical
      - dimension_id: D2
        name: 依赖审计
        description: 修复引入的新依赖无已知 CVE
        check_method: 依赖扫描工具（npm audit / pip audit / trivy）
        priority: critical
      - dimension_id: D3
        name: 回归安全
        description: 安全修复未破坏正常功能
        check_method: 运行全量测试套件
        priority: critical
      - dimension_id: D4
        name: 攻击面评估
        description: 修复后未引入新的攻击路径
        check_method: 检查修改涉及的所有输入点、权限点
        priority: high
      - dimension_id: D5
        name: 配置变更检查
        description: 无意外修改系统配置、权限、网络规则
        check_method: git diff 检查非代码文件变更（配置、权限、网络）
        priority: high

    ml:              # ML 模型上线/迭代
      - dimension_id: D1
        name: 模型精度
        description: 线上实测指标 vs 离线验证指标，差异可解释
        check_method: 对比线上 A/B 指标与离线验证指标
        priority: critical
      - dimension_id: D2
        name: 数据漂移
        description: 特征分布、预测分布无异常偏移
        check_method: 漂移检测工具对比训练集与线上数据分布
        priority: critical
      - dimension_id: D3
        name: 公平性
        description: 不同群体/切片间指标无显著差异
        check_method: 按敏感属性切片对比指标
        priority: high
      - dimension_id: D4
        name: 推理延迟
        description: P95/P99 延迟在 SLA 内
        check_method: 压测统计推理延迟分位数
        priority: high
      - dimension_id: D5
        name: 可复现性
        description: 训练数据+代码版本+超参数可完全重建
        check_method: 检查训练配置、数据版本、代码 commit 是否完整记录
        priority: high
      - dimension_id: D6
        name: 回滚安全
        description: 模型版本管理+快速回滚到旧版本
        check_method: 验证模型版本切换流程和回滚时间
        priority: high

    frontend:        # 前端 UI 开发
      - dimension_id: D1
        name: 视觉还原
        description: 与设计稿像素级对比
        check_method: 截图对比设计稿（User Agent 可辅助）
        priority: critical
      - dimension_id: D2
        name: 多端兼容
        description: Chrome/Safari/Firefox + 主流屏幕尺寸
        check_method: 多浏览器截图 + 响应式断点测试
        priority: critical
      - dimension_id: D3
        name: 无障碍
        description: 语义标签、键盘导航、屏幕阅读器
        check_method: axe-core / Lighthouse a11y 审计
        priority: high
      - dimension_id: D4
        name: 前端性能
        description: LCP < 2.5s, FID < 100ms, CLS < 0.1
        check_method: Lighthouse / Web Vitals 测量
        priority: high
      - dimension_id: D5
        name: 状态完整性
        description: loading/empty/error/极端数据所有状态正确
        check_method: 逐状态截图验证
        priority: high

    library:         # 库/SDK 开发
      - dimension_id: D1
        name: API 稳定性
        description: 公共 API 签名不变，废弃接口有迁移路径
        check_method: API diff 工具检查 breaking changes
        priority: critical
      - dimension_id: D2
        name: 文档完整性
        description: API 文档+使用示例+迁移指南
        check_method: 检查文档覆盖率，示例是否可运行
        priority: high
      - dimension_id: D3
        name: 跨版本兼容
        description: 语义化版本，breaking change 有 changelog
        check_method: 检查版本号和 changelog 一致性
        priority: high
      - dimension_id: D4
        name: 包体积
        description: 构建产物大小无异常增长
        check_method: 对比改动前后构建产物大小
        priority: medium
      - dimension_id: D5
        name: 类型安全
        description: TypeScript 类型定义准确，无 any 泄漏
        check_method: tsc --noEmit 或等效类型检查
        priority: high
      - dimension_id: D6
        name: 平台兼容
        description: 各目标平台测试通过
        check_method: CI 矩阵测试（Node/Linux/macOS/Windows）
        priority: high

    # ===== 通用层维度（所有项目类型可选） =====
    # 从 ISO/IEC 25010:2023 + 生产可部署清单提取
    # Master 可根据项目需要建议补充
    universal:
      - dimension_id: U1
        name: 可观测性
        description: 结构化日志、关键指标监控、合理阈值告警
        check_method: 检查日志格式、指标暴露端点、告警配置
        priority: medium
      - dimension_id: U2
        name: 信息安全性
        description: 密钥管理、依赖漏洞、访问控制、数据加密
        check_method: 密钥扫描、依赖审计、权限校验
        priority: medium
      - dimension_id: U3
        name: 可维护性
        description: 模块化、可测试性、代码可分析性
        check_method: 圈复杂度、测试覆盖率、文档完整性
        priority: low
      - dimension_id: U4
        name: 部署与回滚
        description: CI/CD 流水线正常、回滚策略已验证
        check_method: 检查部署脚本、回滚流程测试
        priority: medium
      - dimension_id: U5
        name: 文档与 Runbook
        description: 常见故障处理流程、修复指南
        check_method: 检查 runbook 文档是否存在且内容完整
        priority: low
```

### 维度使用规则

```yaml
dimension_rules:
  coverage:
    rule: "每个 dimension 至少被一条 Gate 覆盖"
    fail: "退回 Planner 补充 Gate"
  
  evidence:
    rule: "每个 dimension 在 Reviewer 报告中有独立验证证据"
    fail: "退回 Reviewer 重审"
  
  non_artifact:
    rule: "非产物维度（日志/配置/稳定性/性能等）必须有独立于产物验证的证据"
    example: "日志健康度 → 必须 grep 日志，不能仅凭'产物正确'推断日志无异常"
  
  priority:
    rule: "critical 维度缺覆盖 → CRITICAL_FAIL；high/medium/low → PARTIAL_FAIL"
  
  source_tracking:
    rule: "每条 dimension 标注来源：user_defined | auto_suggest"
    rule: "auto_suggest 的维度 Master 必须向用户确认后才生效"
```

---

## 4. 验证机制

> **来源**：业界共识（obra / bswen / Spec Kit）——指标名是项目级的，骨架不该硬编码。

```yaml
verification:
  primary_indicator:
    - <指标1>
    - <指标2>
    source: "<数据源路径>"
  
  methodology:
    path: <方法论文档路径>
    rule: <定位策略描述>
    forbid: "<禁止行为>"
  
  tests:
    path: <测试路径>
    strategy: <测试策略>
    pattern: "<测试文件模式>"
    methodology: <测试方法论文档路径>
```

---

## 5. 禁止触碰（隔离已有代码）

```yaml
forbidden_paths:
  hard:    # 绝对不能动（Reviewer 发现即 CRITICAL_FAIL）
    - <路径1>
  review_only:    # 只能引用，不能修改
    - <路径2>
  free:    # 可以改
    - <路径3>
    - .codebuddy/              # 骨架与沉淀
```

---

## 6. 必读沉淀（Agent 决策前必读）

| 文档 | 内容 | 何时读 |
|------|------|--------|
| <文档1> | <内容描述> | <读取时机> |
| `.codebuddy/memory/lessons-learned.md` | 踩坑记录 | Planner 产出 plan 前 / Builder 自检 |

---

## 7. Checkpoint（必须用户签字）

```yaml
checkpoint:
  interval: <待定>             # 每 N 个单元暂停一次
  must_sign: true              # 用户必须明确签字才能继续
  
  pause_protocol:
    - 产出一页摘要（做了什么 + 指标 + 待确认事项 + 任务 D 拿不准列表）
    - 把发现的新信号追加到 runtime-spec.ai_invisible_signals
    - 等待用户明确回复"继续" / "调整" / "回退"
  
  forbid: "AI 不允许'看着没问题就自动继续'"
```

---

## 8. AI 看不见信号模板（v3 核心）

> **机制来源**：Spec Kit Agents 论文（arXiv:2604.05278）——把 grounding 提升为**工作流原语**。
> **哲学**：AI 看不见的信号，必须由**人显式写进 spec**，AI 按 spec 机械匹配。

```yaml
ai_invisible_signals_template:
  fields:
    - signal_id        # S001, S002, ...
    - desc             # 一句话描述这个隐藏问题
    - check_method     # 怎么机械验证（grep / AST / 函数返回 / 文件存在）
    - severity         # critical / high / medium
    - example          # 已踩过的真实案例（可选）
  
  usage:
    stage: 1                   # Spec Compliance 阶段
    task: B                    # Reviewer 任务 B
    rule: "逐条 signal_id 匹配，给出 PASS / FAIL 证据，不允许'看着没问题'"
  
  populate:
    initial: Phase 0 Q2        # 用户回答"哪些脚本不报错但人能看出"
    growth: 每个 checkpoint    # 用户插入新发现
```

---

## 9. 失败处理（Fallback）

| 结论 | 动作 |
|------|------|
| ALL_PASS | 所有 Gate PASS + 所有 dimension 已验证 → 标记完成，推进下一个 case |
| PARTIAL_FAIL | 按 scene manifest 的 Fallback 处理 |
| CRITICAL_FAIL | 暂停，输出给人 |

**两轮连续放水** → 在 runtime-spec 标记 `reviewer_untrusted=true`，下轮强化 Reviewer 的怀疑 prompt（obra 经验）。

---

## 附：什么时候需要升级本文件

- 项目换 domain
- effort_tier 梯度需要调整（新增档位）
- completion_dimensions 变了（换 project_type / 增删维度）
- 验证机制变了
- 禁止触碰列表变了

**升级原则**：本文件改了，骨架**不**需要跟着改；只改这一个文件。