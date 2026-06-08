---
name: interface-design
description: 在架构设计完成后使用 - 系统化地设计接口契约，包括接口定义、入参出参设计、错误码体系。
---

# 接口设计

系统化地设计 API 接口契约，确保接口清晰、一致、易用。

**核心原则：** 好的接口让简单的事情简单，复杂的事情可能。

## 流程

### 1. 接口定义

定义接口的契约，包括行为和约束。

**接口契约要素：**

```
接口契约 = 类型签名 + 不变量 + 错误模式 + 性能特征

示例：订单创建接口

类型签名：
  POST /api/v1/orders
  Request: CreateOrderRequest
  Response: CreateOrderResponse

不变量：
  • 订单创建后状态为 PENDING
  • 订单号唯一且有序
  • 订单金额 = 商品金额之和 - 优惠金额

错误模式：
  • 库存不足 → OUT_OF_STOCK (400)
  • 商品下架 → PRODUCT_NOT_AVAILABLE (400)
  • 参数错误 → INVALID_PARAMETER (400)
  • 系统错误 → INTERNAL_ERROR (500)

性能特征：
  • 平均响应时间 < 500ms
  • P99 响应时间 < 2000ms
  • 支持 1000 QPS
```

### 2. 入参设计

设计接口的输入参数结构。

**设计原则：**

| 原则 | 描述 | 示例 |
|------|------|------|
| 必填最小化 | 只要求必要信息 | 注册只需手机号+密码 |
| 语义清晰 | 参数名自解释 | `userId` 而非 `id` |
| 类型安全 | 使用明确类型 | 枚举而非字符串 |
| 默认合理 | 提供合理默认值 | `pageSize` 默认 20 |

**请求体设计模板：**

```typescript
interface CreateOrderRequest {
  // 必填字段
  items: OrderItem[];        // 商品列表
  addressId: string;         // 收货地址ID
  
  // 可选字段
  couponCode?: string;       // 优惠券码
  remark?: string;           // 订单备注
  invoiceInfo?: InvoiceInfo; // 发票信息
  
  // 元数据
  source: OrderSource;       // 订单来源（枚举）
  deviceId?: string;         // 设备ID
}

interface OrderItem {
  productId: string;         // 商品ID
  skuId: string;             // SKU ID
  quantity: number;          // 数量
}
```

### 3. 出参设计

设计接口的输出结构。

**设计原则：**

| 原则 | 描述 | 示例 |
|------|------|------|
| 结构扁平 | 避免过深嵌套 | 最多 3 层 |
| 信息完整 | 返回足够信息 | 包含关联实体摘要 |
| 一致性 | 相同概念相同结构 | 用户信息结构一致 |
| 可扩展 | 预留扩展空间 | 使用对象而非基本类型 |

**响应体设计模板：**

```typescript
interface ApiResponse<T> {
  code: number;              // 业务状态码
  message: string;           // 状态信息
  data: T;                   // 业务数据
  traceId: string;           // 追踪ID
  timestamp: number;         // 时间戳
}

interface CreateOrderResponse {
  orderId: string;           // 订单ID
  orderNo: string;           // 订单号
  status: OrderStatus;       // 订单状态
  totalAmount: number;       // 总金额
  payAmount: number;         // 实付金额
  createdAt: string;         // 创建时间
  
  // 关联信息摘要
  items: OrderItemSummary[]; // 商品摘要
  address: AddressSummary;   // 地址摘要
}
```

### 4. 错误码设计

设计统一的错误码体系。

**错误码结构：**

```
错误码格式：[服务码][模块码][错误类型][错误序号]

示例：
  10001 = 用户服务(1) + 用户模块(0) + 参数错误(0) + 序号(01)
  20101 = 订单服务(2) + 订单模块(0) + 业务错误(1) + 序号(01)
```

**错误码分类：**

| 范围 | 类型 | HTTP 状态码 | 说明 |
|------|------|-------------|------|
| 00000 | 成功 | 200 | 请求成功 |
| 1xxxx | 参数错误 | 400 | 请求参数不合法 |
| 2xxxx | 业务错误 | 400 | 业务规则校验失败 |
| 3xxxx | 权限错误 | 401/403 | 认证或授权失败 |
| 4xxxx | 资源错误 | 404 | 资源不存在 |
| 5xxxx | 系统错误 | 500 | 系统内部错误 |

**错误响应模板：**

```typescript
interface ErrorResponse {
  code: number;              // 业务错误码
  message: string;           // 用户友好信息
  details?: ErrorDetail[];   // 详细错误信息
  traceId: string;           // 追踪ID
  timestamp: number;         // 时间戳
}

interface ErrorDetail {
  field: string;             // 错误字段
  value: any;                // 错误值
  reason: string;            // 错误原因
}
```

## RESTful API 设计规范

### URL 设计

```
资源命名规则：
• 使用名词复数：/users, /orders
• 使用小写字母和连字符：/order-items
• 避免动词：/get-orders ✗ → /orders ✓
• 表达层级关系：/users/{userId}/orders

示例：
GET    /users                    # 获取用户列表
GET    /users/{userId}           # 获取单个用户
POST   /users                    # 创建用户
PUT    /users/{userId}           # 更新用户（全量）
PATCH  /users/{userId}           # 更新用户（部分）
DELETE /users/{userId}           # 删除用户
GET    /users/{userId}/orders    # 获取用户的订单列表
```

### HTTP 方法语义

| 方法 | 语义 | 幂等性 | 安全性 |
|------|------|--------|--------|
| GET | 获取资源 | 是 | 是 |
| POST | 创建资源 | 否 | 否 |
| PUT | 全量更新 | 是 | 否 |
| PATCH | 部分更新 | 否 | 否 |
| DELETE | 删除资源 | 是 | 否 |

### 状态码使用

| 状态码 | 含义 | 使用场景 |
|--------|------|----------|
| 200 | 成功 | GET/PUT/PATCH/DELETE 成功 |
| 201 | 已创建 | POST 创建成功 |
| 204 | 无内容 | DELETE 成功 |
| 400 | 参数错误 | 请求参数不合法 |
| 401 | 未认证 | 缺少认证信息 |
| 403 | 禁止访问 | 无权限访问 |
| 404 | 未找到 | 资源不存在 |
| 409 | 冲突 | 资源冲突（如重复创建） |
| 429 | 限流 | 请求过于频繁 |
| 500 | 服务器错误 | 系统内部错误 |

## 接口版本管理

### 版本策略

```
URL 版本（推荐）：
  /api/v1/users
  /api/v2/users

Header 版本：
  Accept: application/vnd.myapi.v1+json

查询参数版本：
  /api/users?version=1
```

### 版本兼容规则

| 变更类型 | 是否需要升级大版本 | 示例 |
|----------|-------------------|------|
| 新增字段 | 否 | 响应增加 `nickname` 字段 |
| 新增接口 | 否 | 新增 `/users/search` |
| 删除字段 | 是 | 删除 `oldField` |
| 修改字段类型 | 是 | `id: number` → `id: string` |
| 修改字段语义 | 是 | `status` 含义变化 |

## 接口文档

### 文档模板

```markdown
# 接口名称

## 基本信息

| 项目 | 内容 |
|------|------|
| 接口名称 | 创建订单 |
| 接口路径 | POST /api/v1/orders |
| 接口描述 | 用户创建新订单 |
| 版本 | v1 |

## 请求参数

### Headers

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| Authorization | string | 是 | 认证令牌 |
| Content-Type | string | 是 | application/json |

### Body

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| items | array | 是 | 商品列表 |
| addressId | string | 是 | 收货地址ID |

## 响应参数

### 成功响应 (200)

| 参数名 | 类型 | 说明 |
|--------|------|------|
| code | number | 状态码 |
| data.orderId | string | 订单ID |
| data.orderNo | string | 订单号 |

### 错误响应

| 错误码 | 说明 |
|--------|------|
| 20101 | 库存不足 |
| 20102 | 商品已下架 |

## 请求示例

```json
POST /api/v1/orders
{
  "items": [
    {"productId": "p001", "skuId": "s001", "quantity": 2}
  ],
  "addressId": "addr001"
}
```

## 响应示例

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "orderId": "order001",
    "orderNo": "202401010001"
  }
}
```
```

## 检查清单

- [ ] 接口命名符合规范
- [ ] 入参设计合理
- [ ] 出参结构清晰
- [ ] 错误码体系完整
- [ ] 版本管理策略明确
- [ ] 接口文档完整
- [ ] 安全性考虑充分

## 与其他 Skill 的集成

**前置条件：**
- 使用 `requirements-analysis` 完成需求分析
- 使用 `architecture-design` 完成架构设计

**下一步：**
- 使用 `detailed-design` 进行详细设计
