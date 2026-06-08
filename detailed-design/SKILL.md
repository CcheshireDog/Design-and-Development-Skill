---
name: detailed-design
description: 在接口设计完成后使用 - 进行详细设计，包括数据库设计、业务流程设计和安全设计。
---

# 详细设计

在架构设计和接口设计完成后，进行系统化的详细设计。

**核心原则：** 详细设计是实现的蓝图，应该足够清晰，让任何开发者都能理解和实现。

## 流程

```dot
digraph detailed-design {
    "数据库设计" -> "ER图绘制";
    "ER图绘制" -> "表结构设计";
    "表结构设计" -> "索引设计";
    "索引设计" -> "业务流程设计";
    "业务流程设计" -> "状态机设计";
    "状态机设计" -> "异常处理设计";
    "异常处理设计" -> "安全设计";
    "安全设计" -> "鉴权机制";
    "鉴权机制" -> "权限模型";
    "权限模型" -> "敏感数据处理";
    "敏感数据处理" -> "输出详细设计文档";
}
```

## 检查清单

你必须为以下每项创建任务并按顺序完成：

1. **数据库设计** — 表结构、ER图、索引、关联关系
2. **业务流程设计** — 流程图、状态机、异常处理
3. **安全设计** — 鉴权、权限、敏感数据处理
4. **输出详细设计文档** — 写入 `docs/design/`

---

## 1. 数据库设计

### 1.1 设计原则

#### 范式与反范式

**三大范式：**

| 范式 | 要求 | 优点 | 缺点 |
|------|------|------|------|
| 1NF | 字段不可再分 | 消除重复列 | 可能存在数据冗余 |
| 2NF | 消除部分依赖 | 减少冗余 | 可能存在传递依赖 |
| 3NF | 消除传递依赖 | 数据一致性好 | 查询可能需要多表关联 |

**反范式设计：**

```sql
-- 范式设计（规范）
CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    status VARCHAR(20),
    created_at DATETIME
);

CREATE TABLE order_items (
    id BIGINT PRIMARY KEY,
    order_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    quantity INT,
    price DECIMAL(10,2)
);

-- 反范式设计（性能优化）
CREATE TABLE orders_denormalized (
    id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    user_name VARCHAR(100),        -- 冗余用户名
    total_amount DECIMAL(10,2),    -- 冗余总金额
    item_count INT,                -- 冗余商品数量
    status VARCHAR(20),
    created_at DATETIME
);
```

**设计决策：**
- OLTP 系统：优先遵循范式，保证数据一致性
- OLAP 系统：适度反范式，提高查询性能
- 高频查询场景：考虑冗余关键字段

#### 字段类型选型

| 数据类型 | MySQL | PostgreSQL | 选型建议 |
|----------|-------|------------|----------|
| 主键 | BIGINT AUTO_INCREMENT | BIGSERIAL | 分布式系统用雪花算法 |
| 字符串 | VARCHAR(N) | VARCHAR(N) | 定长用CHAR，变长用VARCHAR |
| 文本 | TEXT | TEXT | 超长文本，注意性能 |
| 整数 | INT/BIGINT | INTEGER/BIGINT | 根据范围选择，预留空间 |
| 小数 | DECIMAL(M,N) | NUMERIC(M,N) | 金额必须用DECIMAL |
| 时间 | DATETIME/TIMESTAMP | TIMESTAMP | 时区敏感用TIMESTAMP |
| 布尔 | TINYINT(1) | BOOLEAN | 语义清晰 |
| JSON | JSON | JSONB | 灵活结构，PostgreSQL用JSONB |

**金额字段设计：**

```sql
-- ✅ 正确：使用DECIMAL
price DECIMAL(19,4) NOT NULL COMMENT '价格，精确到分'

-- ❌ 错误：使用FLOAT/DOUBLE
price FLOAT COMMENT '会有精度丢失问题'

-- ✅ 替代方案：存为整数（分）
price_cents BIGINT NOT NULL COMMENT '价格（分）'
```

### 1.2 ER图绘制

**实体关系类型：**

```
┌─────────────────────────────────────────────────────────────────┐
│                        实体关系类型                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  一对一 (1:1)                                                    │
│  用户 ────── 用户详情                                            │
│  1         1                                                    │
│  例如：用户-用户档案、订单-订单详情                                │
│                                                                 │
│  一对多 (1:N)                                                    │
│  用户 ─────< 订单                                                │
│  1         N                                                    │
│  例如：用户-订单、分类-商品                                       │
│                                                                 │
│  多对多 (M:N)                                                    │
│  学生 >────< 课程                                                │
│  M         N                                                    │
│  需要中间表：选课表                                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**ER图绘制规范：**

```
┌───────────────┐         ┌───────────────┐
│    用户        │         │    订单        │
├───────────────┤         ├───────────────┤
│ PK id         │────┐    │ PK id         │
│    name       │    │    │ FK user_id    │──┐
│    email      │    │    │    status     │  │
│    phone      │    │    │    total      │  │
│    created_at │    │    │    created_at │  │
└───────────────┘    │    └───────────────┘  │
                     │                       │
                     │    ┌──────────────┐   │
                     └───>│ 1          N │<──┘
                          └──────────────┘
                          
图例：
PK = 主键 (Primary Key)
FK = 外键 (Foreign Key)
UK = 唯一键 (Unique Key)
IX = 索引 (Index)
```

**Mermaid ER图语法：**

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER {
        bigint id PK
        string name
        string email UK
        string phone
        datetime created_at
    }
    ORDER ||--|{ ORDER_ITEM : contains
    ORDER {
        bigint id PK
        bigint user_id FK
        string status
        decimal total
        datetime created_at
    }
    ORDER_ITEM }|--|| PRODUCT : includes
    ORDER_ITEM {
        bigint id PK
        bigint order_id FK
        bigint product_id FK
        int quantity
        decimal price
    }
    PRODUCT {
        bigint id PK
        string name
        decimal price
        int stock
    }
```

### 1.3 表结构设计

**表结构模板：**

```sql
-- ============================================================
-- 表名：t_order
-- 描述：订单表
-- 作者：张三
-- 创建时间：2024-01-01
-- 修改记录：
--   2024-01-15 新增支付时间字段
-- ============================================================

CREATE TABLE t_order (
    -- 主键
    id              BIGINT          NOT NULL COMMENT '订单ID，雪花算法生成',
    
    -- 业务字段
    order_no        VARCHAR(32)     NOT NULL COMMENT '订单号，格式：yyyyMMddHHmmss+6位随机数',
    user_id         BIGINT          NOT NULL COMMENT '用户ID',
    status          VARCHAR(20)     NOT NULL DEFAULT 'PENDING' COMMENT '订单状态：PENDING/PAID/SHIPPED/COMPLETED/CANCELLED',
    total_amount    DECIMAL(19,4)   NOT NULL COMMENT '订单总金额',
    pay_amount      DECIMAL(19,4)   NULL COMMENT '实付金额',
    
    -- 时间字段
    created_at      DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at      DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    paid_at         DATETIME        NULL COMMENT '支付时间',
    
    -- 软删除
    is_deleted      TINYINT(1)      NOT NULL DEFAULT 0 COMMENT '是否删除：0-否，1-是',
    
    -- 主键约束
    PRIMARY KEY (id),
    
    -- 唯一约束
    UNIQUE KEY uk_order_no (order_no),
    
    -- 普通索引
    KEY ix_user_id (user_id),
    KEY ix_status (status),
    KEY ix_created_at (created_at)
    
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='订单表';
```

**表设计检查清单：**

- [ ] 主键设计合理（自增 vs 雪花 vs UUID）
- [ ] 字段类型选择正确
- [ ] 必填字段设置 NOT NULL
- [ ] 默认值设置合理
- [ ] 时间字段完整（created_at, updated_at）
- [ ] 软删除字段（is_deleted 或 deleted_at）
- [ ] 字段注释完整
- [ ] 字符集和排序规则正确（utf8mb4_unicode_ci）
- [ ] 存储引擎选择合理（InnoDB vs MyISAM）

### 1.4 索引设计

**索引类型：**

| 索引类型 | MySQL | 说明 | 使用场景 |
|----------|-------|------|----------|
| 主键索引 | PRIMARY KEY | 聚簇索引，数据按主键组织 | 每张表必须有 |
| 唯一索引 | UNIQUE | 不允许重复值 | 订单号、手机号等 |
| 普通索引 | INDEX | 加速查询 | 高频查询条件 |
| 联合索引 | INDEX(col1,col2) | 多列组合索引 | 多条件查询 |
| 全文索引 | FULLTEXT | 全文搜索 | 文本搜索 |
| 前缀索引 | INDEX(col(N)) | 索引前N个字符 | 长字符串 |

**索引设计原则：**

```
1. 最左前缀原则
   联合索引 (a, b, c)
   ✅ WHERE a = 1                -- 命中索引
   ✅ WHERE a = 1 AND b = 2      -- 命中索引
   ✅ WHERE a = 1 AND b = 2 AND c = 3  -- 命中索引
   ✅ WHERE a = 1 AND c = 3      -- 部分命中（只用a）
   ❌ WHERE b = 2                -- 不命中索引
   ❌ WHERE c = 3                -- 不命中索引

2. 覆盖索引优化
   联合索引 (user_id, status)
   
   -- ✅ 覆盖索引，不需要回表
   SELECT status FROM t_order WHERE user_id = 123;
   
   -- ❌ 需要回表查询
   SELECT total_amount FROM t_order WHERE user_id = 123;

3. 索引选择性
   选择性 = DISTINCT值数量 / 总行数
   选择性越高，索引效果越好
   
   高选择性字段适合建索引：
   ✅ user_id, phone, email
   ❌ gender, status（低选择性）

4. 索引维护成本
   每个索引都会增加写操作开销
   索引数量建议：单表不超过 5 个
```

**索引设计模板：**

```markdown
## 索引设计文档

### 表：t_order

| 索引名 | 索引列 | 类型 | 选择性 | 使用场景 |
|--------|--------|------|--------|----------|
| PRIMARY | id | 主键 | 100% | 主键查询 |
| uk_order_no | order_no | 唯一 | 100% | 订单号查询 |
| ix_user_status | user_id, status | 联合 | 95% | 用户订单列表 |
| ix_created_at | created_at | 普通 | 99% | 按时间查询 |

### 索引分析

1. **ix_user_status (user_id, status)**
   - 场景：查询某用户某状态的订单列表
   - SQL：`SELECT * FROM t_order WHERE user_id = ? AND status = ?`
   - 选择性：user_id 选择性高，status 选择性低，符合最左前缀

2. **避免的索引**
   - ❌ ix_status (status)：选择性太低，只有5个值
   - ❌ ix_user_created (user_id, created_at)：与 ix_user_status 重复
```

### 1.5 关联关系设计

**外键约束：**

```sql
-- 强外键约束（数据库保证一致性）
CREATE TABLE t_order_item (
    id BIGINT PRIMARY KEY,
    order_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    
    CONSTRAINT fk_order_item_order 
        FOREIGN KEY (order_id) REFERENCES t_order(id)
        ON DELETE RESTRICT,    -- 有子记录时禁止删除
    CONSTRAINT fk_order_item_product
        FOREIGN KEY (product_id) REFERENCES t_product(id)
        ON DELETE RESTRICT
);

-- 弱外键约束（应用层保证一致性，推荐）
CREATE TABLE t_order_item (
    id BIGINT PRIMARY KEY,
    order_id BIGINT NOT NULL COMMENT '关联订单ID',
    product_id BIGINT NOT NULL COMMENT '关联商品ID',
    
    KEY ix_order_id (order_id),
    KEY ix_product_id (product_id)
    -- 不创建物理外键，通过应用层保证
);
```

**关联查询优化：**

```sql
-- 一对多关联查询
SELECT 
    o.id, o.order_no, o.status,
    oi.id AS item_id, oi.product_name, oi.quantity
FROM t_order o
LEFT JOIN t_order_item oi ON o.id = oi.order_id
WHERE o.user_id = 123;

-- 多对多关联查询（需要中间表）
SELECT 
    s.id, s.name,
    c.id AS course_id, c.name AS course_name
FROM t_student s
INNER JOIN t_student_course sc ON s.id = sc.student_id
INNER JOIN t_course c ON sc.course_id = c.id
WHERE s.id = 123;
```

---

## 2. 业务流程设计

### 2.1 业务流程图

**流程图符号：**

```
┌─────────────────────────────────────────────────────────────────┐
│                       流程图符号说明                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌───────┐                                                     │
│   │ 开始  │  椭圆：开始/结束                                     │
│   └───────┘                                                     │
│                                                                 │
│   ┌───────────┐                                                 │
│   │ 处理步骤   │  矩形：处理/操作                                │
│   └───────────┘                                                 │
│                                                                 │
│         ◇                                                       │
│        / \                                                       │
│       ◇   ◇  菱形：判断/决策                                     │
│        \ /                                                       │
│         ◇                                                       │
│                                                                 │
│   ══════════  平行四边形：输入/输出                              │
│                                                                 │
│   ┌───────────┐                                                 │
│   │  子流程   │  双边矩形：子流程                                │
│   └───────────┘                                                 │
│                                                                 │
│   ────────→  箭头：流程方向                                      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**订单处理流程图：**

```mermaid
flowchart TD
    A[开始] --> B[用户提交订单]
    B --> C{库存检查}
    C -->|库存充足| D[锁定库存]
    C -->|库存不足| E[返回缺货提示]
    E --> A
    D --> F[创建订单]
    F --> G[等待支付]
    G --> H{支付结果}
    H -->|支付成功| I[扣减库存]
    H -->|支付超时| J[取消订单]
    J --> K[释放库存]
    K --> L[结束]
    H -->|支付失败| J
    I --> M[生成发货单]
    M --> N[等待发货]
    N --> O[发货]
    O --> P[用户收货]
    P --> Q[订单完成]
    Q --> L
```

**泳道图（多角色流程）：**

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        订单处理泳道图                                     │
├─────────┬───────────────────────────────────────────────────────────────┤
│ 用户    │  提交订单 ──────────── 等待支付 ────── 支付 ────── 收货        │
├─────────┼───────────────────────────────────────────────────────────────┤
│ 订单    │           创建订单 ───────────────── 确认支付 ─── 发货通知    │
│ 服务    │                                                               │
├─────────┼───────────────────────────────────────────────────────────────┤
│ 库存    │           检查库存 ── 锁定库存 ───── 扣减库存                  │
│ 服务    │                                                               │
├─────────┼───────────────────────────────────────────────────────────────┤
│ 支付    │                                    处理支付                   │
│ 服务    │                                                               │
└─────────┴───────────────────────────────────────────────────────────────┘
```

### 2.2 状态机设计

**状态机要素：**

```
状态机 = {状态集合, 事件集合, 转换函数, 初始状态, 终止状态}

示例：订单状态机

状态集合 S = {
    PENDING,      // 待支付
    PAID,         // 已支付
    SHIPPED,      // 已发货
    COMPLETED,    // 已完成
    CANCELLED     // 已取消
}

事件集合 E = {
    PAY,          // 支付
    SHIP,         // 发货
    CONFIRM,      // 确认收货
    CANCEL,       // 取消
    TIMEOUT       // 超时
}
```

**状态转换表：**

| 当前状态 | 事件 | 目标状态 | 动作 | 条件 |
|----------|------|----------|------|------|
| PENDING | PAY | PAID | 扣减库存、发通知 | 支付成功 |
| PENDING | CANCEL | CANCELLED | 释放库存 | 未支付 |
| PENDING | TIMEOUT | CANCELLED | 释放库存 | 超过30分钟 |
| PAID | SHIP | SHIPPED | 生成物流单 | 已支付 |
| SHIPPED | CONFIRM | COMPLETED | 增加积分 | 用户确认或7天自动 |
| * | CANCEL | CANCELLED | 退款 | 已支付需退款 |

**状态图：**

```mermaid
stateDiagram-v2
    [*] --> PENDING: 创建订单
    PENDING --> PAID: 支付成功
    PENDING --> CANCELLED: 取消/超时
    PAID --> SHIPPED: 发货
    PAID --> CANCELLED: 取消(退款)
    SHIPPED --> COMPLETED: 确认收货
    COMPLETED --> [*]
    CANCELLED --> [*]
```

**状态机代码实现：**

```javascript
// 状态机定义
const ORDER_STATES = {
  PENDING: 'PENDING',
  PAID: 'PAID',
  SHIPPED: 'SHIPPED',
  COMPLETED: 'COMPLETED',
  CANCELLED: 'CANCELLED'
};

const STATE_TRANSITIONS = {
  [ORDER_STATES.PENDING]: {
    PAY: { 
      to: ORDER_STATES.PAID, 
      action: 'deductStock' 
    },
    CANCEL: { 
      to: ORDER_STATES.CANCELLED, 
      action: 'releaseStock' 
    },
    TIMEOUT: { 
      to: ORDER_STATES.CANCELLED, 
      action: 'releaseStock' 
    }
  },
  [ORDER_STATES.PAID]: {
    SHIP: { 
      to: ORDER_STATES.SHIPPED, 
      action: 'createShipping' 
    },
    CANCEL: { 
      to: ORDER_STATES.CANCELLED, 
      action: 'refund' 
    }
  },
  [ORDER_STATES.SHIPPED]: {
    CONFIRM: { 
      to: ORDER_STATES.COMPLETED, 
      action: 'addPoints' 
    }
  }
};

// 状态机执行
function transition(order, event) {
  const currentState = order.status;
  const transitions = STATE_TRANSITIONS[currentState];
  
  if (!transitions || !transitions[event]) {
    throw new Error(`Invalid transition: ${currentState} -> ${event}`);
  }
  
  const transition = transitions[event];
  order.status = transition.to;
  order.updatedAt = new Date();
  
  // 执行动作
  if (transition.action) {
    executeAction(transition.action, order);
  }
  
  // 记录状态变更日志
  logStateChange(order.id, currentState, transition.to, event);
  
  return order;
}
```

### 2.3 异常流程处理

**异常分类：**

```
┌─────────────────────────────────────────────────────────────────┐
│                        异常分类                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  业务异常                                                        │
│  ├── 库存不足        → 提示用户，推荐替代商品                     │
│  ├── 余额不足        → 引导充值或更换支付方式                     │
│  ├── 商品已下架      → 提示用户，返回商品列表                     │
│  └── 优惠码已过期    → 提示用户，展示可用优惠                     │
│                                                                 │
│  系统异常                                                        │
│  ├── 数据库连接失败  → 重试 + 告警                               │
│  ├── 第三方服务超时  → 重试 + 降级                               │
│  ├── 网络异常        → 重试 + 断路器                             │
│  └── 内存溢出        → 重启 + 告警                               │
│                                                                 │
│  数据异常                                                        │
│  ├── 数据不一致      → 补偿机制                                  │
│  ├── 并发冲突        → 乐观锁重试                                │
│  └── 数据丢失        → 恢复机制                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**异常处理策略：**

| 策略 | 适用场景 | 实现方式 |
|------|----------|----------|
| 重试 | 网络抖动、临时故障 | 指数退避重试 |
| 熔断 | 下游服务故障 | 断路器模式 |
| 降级 | 非核心功能失败 | 返回默认值/缓存 |
| 补偿 | 分布式事务失败 | TCC/Saga模式 |
| 告警 | 严重异常 | 邮件/短信/钉钉 |

**重试机制：**

```javascript
// 指数退避重试
async function retryWithBackoff(fn, maxRetries = 3, baseDelay = 1000) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      
      const delay = baseDelay * Math.pow(2, i);
      await sleep(delay);
    }
  }
}

// 使用示例
const result = await retryWithBackoff(() => callExternalAPI());
```

**熔断器模式：**

```javascript
class CircuitBreaker {
  constructor(threshold = 5, timeout = 60000) {
    this.failures = 0;
    this.threshold = threshold;    // 失败阈值
    this.timeout = timeout;         // 开启时间
    this.state = 'CLOSED';          // CLOSED, OPEN, HALF_OPEN
    this.lastFailure = null;
  }
  
  async call(fn) {
    if (this.state === 'OPEN') {
      if (Date.now() - this.lastFailure > this.timeout) {
        this.state = 'HALF_OPEN';
      } else {
        throw new Error('Circuit breaker is OPEN');
      }
    }
    
    try {
      const result = await fn();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
  
  onSuccess() {
    this.failures = 0;
    this.state = 'CLOSED';
  }
  
  onFailure() {
    this.failures++;
    this.lastFailure = Date.now();
    if (this.failures >= this.threshold) {
      this.state = 'OPEN';
    }
  }
}
```

**补偿机制（TCC）：**

```
TCC = Try - Confirm - Cancel

示例：转账

Try 阶段：
  - 检查A账户余额
  - 冻结A账户100元
  - 预留B账户增加额度

Confirm 阶段：
  - 扣减A账户冻结的100元
  - B账户增加100元
  - 记录转账流水

Cancel 阶段：
  - 解冻A账户的100元
  - 释放B账户的预留额度
  - 记录取消日志
```

**异常处理流程图：**

```mermaid
flowchart TD
    A[执行操作] --> B{是否成功}
    B -->|成功| C[返回结果]
    B -->|失败| D{异常类型}
    D -->|业务异常| E[返回错误信息]
    D -->|系统异常| F{重试次数}
    F -->|小于阈值| G[指数退避重试]
    G --> A
    F -->|达到阈值| H{是否开启熔断}
    H -->|是| I[返回降级结果]
    H -->|否| J[抛出异常+告警]
```

---

## 3. 安全设计

### 3.1 鉴权机制

**认证方式对比：**

| 方式 | 原理 | 优点 | 缺点 | 适用场景 |
|------|------|------|------|----------|
| Session | 服务端存储会话 | 简单、安全 | 不支持分布式 | 单体应用 |
| JWT | 签名的Token | 无状态、跨域 | 无法主动失效 | API服务 |
| OAuth2 | 授权码流程 | 安全、标准 | 复杂 | 第三方登录 |
| SSO | 单点登录 | 一次登录 | 依赖认证中心 | 企业应用 |

**JWT认证设计：**

```
JWT结构 = Header.Payload.Signature

Header:
{
  "alg": "RS256",
  "typ": "JWT"
}

Payload:
{
  "sub": "user123",        // 用户ID
  "name": "张三",
  "roles": ["user", "admin"],
  "exp": 1704067200,       // 过期时间
  "iat": 1704063600        // 签发时间
}

Signature:
RSASHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  privateKey
)
```

**认证流程：**

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Auth Server
    participant R as Resource Server
    
    C->>A: 1. 登录请求 (username, password)
    A->>A: 2. 验证凭证
    A->>C: 3. 返回 Access Token + Refresh Token
    C->>R: 4. 请求资源 (Authorization: Bearer {token})
    R->>R: 5. 验证 Token
    R->>C: 6. 返回资源
    Note over C,R: Token过期
    C->>A: 7. 刷新Token (Refresh Token)
    A->>C: 8. 返回新 Access Token
```

**Token安全策略：**

```markdown
| 安全措施 | 说明 |
|----------|------|
| HTTPS | 必须使用HTTPS传输 |
| 短过期时间 | Access Token: 15-30分钟 |
| Refresh Token | 有效期7天，存储在HttpOnly Cookie |
| 黑名单机制 | Redis存储已注销的Token |
| 签名算法 | 使用RS256而非HS256 |
| 敏感信息 | 不要在Payload中存储敏感信息 |
```

### 3.2 权限模型

**RBAC模型（基于角色）：**

```
用户 ←→ 角色 ←→ 权限

┌─────────────────────────────────────────────────────────────────┐
│                        RBAC权限模型                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  用户         用户角色关联         角色         角色权限关联       │
│ ┌─────┐      ┌─────────┐        ┌─────┐      ┌─────────┐        │
│ │张三 │←─────│ user_id │───────→│管理员│←─────│ role_id │        │
│ │李四 │      │ role_id │        │普通用户│     │ perm_id │        │
│ │王五 │      └─────────┘        │审计员│      └─────────┘        │
│ └─────┘                         └─────┘            │            │
│                                                      ↓            │
│                                                 权限              │
│                                               ┌─────────┐        │
│                                               │用户:创建 │        │
│                                               │用户:删除 │        │
│                                               │订单:查看 │        │
│                                               │订单:导出 │        │
│                                               └─────────┘        │
└─────────────────────────────────────────────────────────────────┘
```

**数据库设计：**

```sql
-- 用户表
CREATE TABLE t_user (
    id BIGINT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    status TINYINT DEFAULT 1 COMMENT '1-启用 0-禁用'
);

-- 角色表
CREATE TABLE t_role (
    id BIGINT PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE,
    description VARCHAR(255)
);

-- 权限表
CREATE TABLE t_permission (
    id BIGINT PRIMARY KEY,
    code VARCHAR(100) NOT NULL UNIQUE COMMENT '权限编码，如 user:create',
    name VARCHAR(100) NOT NULL,
    resource_type VARCHAR(50) COMMENT 'menu/button/api',
    resource_url VARCHAR(255) COMMENT '资源路径'
);

-- 用户角色关联表
CREATE TABLE t_user_role (
    user_id BIGINT NOT NULL,
    role_id BIGINT NOT NULL,
    PRIMARY KEY (user_id, role_id)
);

-- 角色权限关联表
CREATE TABLE t_role_permission (
    role_id BIGINT NOT NULL,
    permission_id BIGINT NOT NULL,
    PRIMARY KEY (role_id, permission_id)
);
```

**权限检查代码：**

```javascript
// 权限检查中间件
function checkPermission(requiredPermission) {
  return async (req, res, next) => {
    const user = req.user;
    
    // 获取用户所有权限
    const permissions = await getUserPermissions(user.id);
    
    // 检查是否拥有所需权限
    if (!permissions.includes(requiredPermission)) {
      return res.status(403).json({
        code: 40300,
        message: '无权访问'
      });
    }
    
    next();
  };
}

// 使用示例
router.delete('/users/:id', 
  authenticate(), 
  checkPermission('user:delete'),
  UserController.delete
);
```

**数据权限设计：**

```sql
-- 数据权限规则表
CREATE TABLE t_data_permission (
    id BIGINT PRIMARY KEY,
    role_id BIGINT NOT NULL,
    resource_type VARCHAR(50) NOT NULL COMMENT '资源类型：order/customer',
    scope_type VARCHAR(20) NOT NULL COMMENT '范围类型：ALL/DEPT/SELF',
    scope_value VARCHAR(255) COMMENT '范围值：部门ID列表'
);

-- 数据权限范围类型
-- ALL: 全部数据
-- DEPT: 本部门数据
-- DEPT_AND_SUB: 本部门及下级
-- SELF: 仅自己的数据
-- CUSTOM: 自定义规则
```

**数据权限过滤：**

```javascript
// 数据权限拦截器
function applyDataPermission(query, user, resourceType) {
  const dataPermission = user.dataPermissions.find(
    p => p.resourceType === resourceType
  );
  
  if (!dataPermission || dataPermission.scopeType === 'ALL') {
    return query; // 无限制
  }
  
  switch (dataPermission.scopeType) {
    case 'SELF':
      query.where('created_by', user.id);
      break;
    case 'DEPT':
      query.where('dept_id', user.deptId);
      break;
    case 'DEPT_AND_SUB':
      query.whereIn('dept_id', user.deptAndSubIds);
      break;
    case 'CUSTOM':
      // 自定义规则
      query.whereRaw(dataPermission.scopeValue);
      break;
  }
  
  return query;
}
```

### 3.3 敏感数据处理

**数据分类：**

| 级别 | 类型 | 示例 | 处理要求 |
|------|------|------|----------|
| 绝密 | 核心机密 | 私钥、密码 | 加密存储、不明文传输 |
| 机密 | 敏感信息 | 身份证、手机号 | 脱敏展示、加密存储 |
| 秘密 | 业务数据 | 订单、金额 | 访问控制、审计日志 |
| 公开 | 公开信息 | 商品描述 | 无特殊要求 |

**数据脱敏规则：**

```javascript
const MASK_RULES = {
  // 手机号：138****8888
  phone: (value) => {
    if (!value || value.length !== 11) return value;
    return value.replace(/(\d{3})\d{4}(\d{4})/, '$1****$2');
  },
  
  // 身份证：110***********1234
  idCard: (value) => {
    if (!value || value.length !== 18) return value;
    return value.replace(/(\d{3})\d{11}(\d{4})/, '$1***********$2');
  },
  
  // 银行卡：6222 **** **** 1234
  bankCard: (value) => {
    if (!value || value.length < 8) return value;
    const start = value.slice(0, 4);
    const end = value.slice(-4);
    return `${start} **** **** ${end}`;
  },
  
  // 姓名：张**
  name: (value) => {
    if (!value) return value;
    return value[0] + '*'.repeat(value.length - 1);
  },
  
  // 邮箱：a***@example.com
  email: (value) => {
    if (!value || !value.includes('@')) return value;
    const [name, domain] = value.split('@');
    const masked = name[0] + '***';
    return `${masked}@${domain}`;
  }
};

// 使用示例
const userData = {
  name: '张三',
  phone: '13812345678',
  idCard: '110101199001011234'
};

const maskedData = {
  name: MASK_RULES.name(userData.name),      // 张*
  phone: MASK_RULES.phone(userData.phone),   // 138****5678
  idCard: MASK_RULES.idCard(userData.idCard) // 110***********1234
};
```

**加密存储：**

```javascript
const crypto = require('crypto');

const ENCRYPTION_CONFIG = {
  algorithm: 'aes-256-gcm',
  key: process.env.ENCRYPTION_KEY,  // 32字节密钥
  ivLength: 16
};

// 加密
function encrypt(plaintext) {
  const iv = crypto.randomBytes(ENCRYPTION_CONFIG.ivLength);
  const cipher = crypto.createCipheriv(
    ENCRYPTION_CONFIG.algorithm,
    Buffer.from(ENCRYPTION_CONFIG.key),
    iv
  );
  
  let encrypted = cipher.update(plaintext, 'utf8', 'hex');
  encrypted += cipher.final('hex');
  
  const authTag = cipher.getAuthTag();
  
  return {
    encrypted,
    iv: iv.toString('hex'),
    authTag: authTag.toString('hex')
  };
}

// 解密
function decrypt(encrypted, ivHex, authTagHex) {
  const decipher = crypto.createDecipheriv(
    ENCRYPTION_CONFIG.algorithm,
    Buffer.from(ENCRYPTION_CONFIG.key),
    Buffer.from(ivHex, 'hex')
  );
  
  decipher.setAuthTag(Buffer.from(authTagHex, 'hex'));
  
  let decrypted = decipher.update(encrypted, 'hex', 'utf8');
  decrypted += decipher.final('utf8');
  
  return decrypted;
}
```

**安全审计日志：**

```sql
-- 审计日志表
CREATE TABLE t_audit_log (
    id BIGINT PRIMARY KEY,
    user_id BIGINT COMMENT '操作用户',
    user_name VARCHAR(100) COMMENT '用户名',
    operation VARCHAR(50) NOT NULL COMMENT '操作类型',
    resource_type VARCHAR(50) COMMENT '资源类型',
    resource_id VARCHAR(100) COMMENT '资源ID',
    request_method VARCHAR(10) COMMENT 'HTTP方法',
    request_url VARCHAR(500) COMMENT '请求URL',
    request_params TEXT COMMENT '请求参数（脱敏）',
    response_code INT COMMENT '响应状态码',
    ip_address VARCHAR(50) COMMENT 'IP地址',
    user_agent VARCHAR(500) COMMENT '用户代理',
    duration INT COMMENT '耗时(ms)',
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    
    KEY ix_user_id (user_id),
    KEY ix_operation (operation),
    KEY ix_created_at (created_at)
);
```

**审计日志记录：**

```javascript
// 审计日志中间件
async function auditLog(req, res, next) {
  const startTime = Date.now();
  
  // 拦截响应
  const originalEnd = res.end;
  res.end = function(chunk, encoding) {
    const duration = Date.now() - startTime;
    
    // 记录审计日志
    saveAuditLog({
      userId: req.user?.id,
      userName: req.user?.name,
      operation: getOperationFromPath(req.method, req.path),
      resourceType: getResourceType(req.path),
      resourceId: req.params.id,
      requestMethod: req.method,
      requestUrl: req.path,
      requestParams: maskSensitiveData(req.body),
      responseCode: res.statusCode,
      ipAddress: req.ip,
      userAgent: req.headers['user-agent'],
      duration
    });
    
    originalEnd.call(this, chunk, encoding);
  };
  
  next();
}

// 敏感字段列表
const SENSITIVE_FIELDS = ['password', 'passwordHash', 'token', 'secret'];

function maskSensitiveData(data) {
  if (!data || typeof data !== 'object') return data;
  
  const masked = { ...data };
  for (const field of SENSITIVE_FIELDS) {
    if (masked[field]) {
      masked[field] = '******';
    }
  }
  return masked;
}
```

---

## 4. 输出产物

### 4.1 数据库设计文档

```
docs/database/
├── schema.sql              # 表结构SQL
├── er-diagram.md           # ER图文档
├── index-design.md         # 索引设计说明
└── data-migration/         # 数据迁移脚本
    └── v1.0.0__init.sql
```

### 4.2 业务流程文档

```
docs/business-process/
├── order-process.md        # 订单处理流程
├── payment-process.md      # 支付流程
├── state-machine/
│   ├── order-state.md      # 订单状态机
│   └── payment-state.md    # 支付状态机
└── exception-handling.md   # 异常处理规范
```

### 4.3 安全设计文档

```
docs/security/
├── authentication.md       # 认证方案
├── authorization.md        # 授权模型
├── data-protection.md      # 数据保护方案
└── audit-logging.md        # 审计日志设计
```

---

## 5. 最终检查清单

### 数据库设计

- [ ] 表结构设计完整
- [ ] ER图已绘制
- [ ] 索引设计合理
- [ ] 关联关系清晰
- [ ] 字段类型正确
- [ ] 字段注释完整
- [ ] 分库分表方案（如需要）

### 业务流程设计

- [ ] 核心流程图已绘制
- [ ] 状态机已定义
- [ ] 异常处理策略完整
- [ ] 补偿机制已设计
- [ ] 并发处理方案

### 安全设计

- [ ] 认证方案已确定
- [ ] 权限模型已设计
- [ ] 数据权限规则
- [ ] 敏感数据脱敏规则
- [ ] 加密存储方案
- [ ] 审计日志设计
- [ ] SQL注入防护
- [ ] XSS防护
- [ ] CSRF防护

---

## 与其他 Skill 的集成

**前置条件：**
- 使用 `requirements-analysis` 完成需求分析
- 使用 `architecture-design` 完成架构设计
- 使用 `interface-design` 完成接口设计

**下一步：**
- 开始编码实现
- 使用 `devops-coding` 进行开发交付
