# 可选演示数据（默认不导入）

本目录下的 `02_demo_data.sql` 是一份**人为构造的演示数据集**，用于快速呈现知识库、会话、工单、看板等内容与统计效果，覆盖「客户咨询 → AI 接待 → 转人工 → 工单流转」的完整业务场景。

它**不是真实业务数据**，不代表任何真实用户、订单或服务记录。

## 使用方式

```powershell
# 1. 先按顺序完成表结构与增量脚本（01_schema → 02_data → 03～20）
mysql -uroot -p --default-character-set=utf8mb4 < sql/01_schema.sql
mysql -uroot -p --default-character-set=utf8mb4 < sql/02_data.sql
# 03～20 增量脚本

# 2. 需要演示数据时再单独导入（会清空并覆盖核心业务表）
mysql -uroot -p --default-character-set=utf8mb4 < sql/demo/02_demo_data.sql

# 3. 演示数据会 TRUNCATE sys_user 清掉平台管理员，需要平台端时重新执行幂等脚本恢复 platform01
mysql -uroot -p --default-character-set=utf8mb4 < sql/13_s4a_tenant.sql
```

## 覆盖范围

脚本开头 `TRUNCATE` 以下 11 张表后重建数据，其余表保持原状（默认空态）：

| 表 | 行数 | 场景说明 |
| --- | ---: | --- |
| `sys_role` | 3 | ADMIN / AGENT / USER |
| `sys_user` | 6 | `admin`、`agent01`、`agent02`、`user01`、`user02`、`user03`（禁用） |
| `agent_status` | 2 | `agent01` 在线空闲、`agent02` 离线，用于演示上线与队列接入 |
| `kb_category` | 5 | 账号与登录、订单与支付、产品使用、售后与退款、其他 |
| `kb_entry` | 20 | 每类 4 条，关键词贴近真实问法，用于命中直答与知识检索 |
| `chat_session` | 10 | `CLOSED` 8 条（含 AI 直答结束与坐席接待结束）、`AI` 1 条、`WAITING` 1 条；`message_count` 与消息数一致 |
| `chat_message` | 44 | 每会话 3～7 条，USER / AI / AGENT / SYSTEM 混合，含完整上下文 |
| `work_order` | 14 | 覆盖全部工单状态、P0–P3 优先级、5 个分类、3 种来源，其中 4 条 SLA 超时 |
| `work_order_log` | 52 | 每单 2～5 条流转日志，`CREATE` 动作全覆盖 |
| `ai_call_log` | 19 | 成功 12、失败 7，用于 AI 调用统计与降级演示 |
| `sys_login_log` | 13 | 成功 10、失败 3 |

所有时间字段用 `NOW() - INTERVAL n DAY/HOUR/MINUTE` 生成，导入后数据落在最近 7 天，保证趋势图、看板与大屏有内容。

## 演示路径

1. 客户咨询：`user01` 登录 `/user/chat` 提问，或访客打开 `/embed/chat?appKey=<appKey>`；
2. AI 接待与转人工：`WAITING` 会话进入队列，`agent01` 登录 `/agent/workbench` 接入后到 `/agent/sessions` 接待，含 `HUMAN` 会话与历史消息；
3. 工单流转：`admin` 在 `/admin/orders` 按状态 / 优先级 / 分类筛选并查看 4 条 SLA 超时工单，抽屉内执行状态流转；`agent01` 在 `/agent/orders` 处理本人工单；`user01` 在 `/user/orders` 查看进度；
4. 运营视图：`/admin/dashboard`、`/admin/statistics`、`/admin/screen` 呈现会话量、工单分布、AI 调用成功率与登录趋势；
5. 知识运营：`/admin/knowledge` 命中测试与 `/admin/kb-ops` 健康度、未命中闭环。

质检、告警、客户之声、工单规则、多租户用量等后续模块的数据不在本脚本覆盖范围，导入后对应页面为真实空态，可通过页面真实操作产生数据。

## 注意

- 该脚本开头会 `TRUNCATE` 上述 11 张表，**禁止在生产库执行**；
- 导入后会覆盖 `sql/02_data.sql` 的最小初始化数据（所有演示账号密码统一为 `123456`，且没有 `platform01`，需要平台端时重跑 `sql/13_s4a_tenant.sql`）；
- 如不导入，系统默认只有最小初始化账号，业务页面保持真实空态。
