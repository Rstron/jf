# 小学生积分成长教育系统 - 技术设计方案

需求名称：student-points-growth-system
更新日期：2026-04-02

## 1. 概述

为小学生（6-12岁）提供一套积分累计与成长体系，通过游戏化激励方式鼓励学生积极参与学习、家务劳动和课外活动，培养良好习惯和价值观。

## 2. 功能需求

### 2.1 积分获取
- 日常签到积分
- 作业完成积分
- 课堂表现积分
- 课外活动参与积分
- 好人好事奖励积分
- 家务劳动积分
- 积分规则支持自定义配置（积分值、有效期、获取上限等）

### 2.2 积分商城
- 虚拟奖品兑换（勋章、称号、头像框）
- 实物奖品兑换（文具、图书等）
- **人民币兑换**（家长可设置提现额度限制）

### 2.3 成长体系
- 等级制度（青铜、白银、黄金、铂金、钻石）
- 称号系统（学习小达人、文明小标兵、家务小能手等）

### 2.4 排行榜
- 全校排名
- 班级排名
- 周榜/月榜

### 2.5 家长端功能
- 孩子积分账户绑定与管理
- 积分规则自定义配置
- 家务任务发布与验收
- 兑换审批（实物/人民币）
- 积分明细查看

### 2.6 教师端功能
- 学生积分批量发放
- 课堂表现评分
- 课外活动登记
- 班级积分统计

## 3. 系统架构

### 3.1 整体架构

```mermaid
graph TB
    subgraph 客户端
        A[微信小程序 - 学生端]
        B[微信小程序 - 家长端]
        C[Web管理后台 - 教师端]
    end
    
    subgraph 网关层
        D[API Gateway]
    end
    
    subgraph 业务服务层
        E[用户服务]
        F[积分服务]
        G[商城服务]
        H[任务服务]
        I[成长服务]
    end
    
    subgraph 数据层
        J[(MySQL)]
        K[(Redis)]
        L[文件存储]
    end
    
    A --> D
    B --> D
    C --> D
    D --> E
    D --> F
    D --> G
    D --> H
    D --> I
    E --> J
    F --> J
    F --> K
    G --> J
    H --> J
    I --> J
```

### 3.2 技术栈

| 层级 | 技术选型 |
|------|---------|
| 小程序 | 微信小程序 (原生开发) |
| Web后台 | Vue3 + Vite + Element Plus |
| 后端 | Spring Boot + MyBatis-Plus |
| 数据库 | MySQL 8.0 |
| 缓存 | Redis 7.0 |
| 文件存储 | 阿里云OSS |
| 部署 | Docker + Kubernetes |

### 3.3 微服务模块

| 服务名 | 职责 |
|--------|------|
| user-service | 用户注册、登录、权限管理 |
| points-service | 积分获取、扣减、查询 |
| mall-service | 商品管理、订单处理 |
| task-service | 家务任务发布、验收 |
| growth-service | 等级计算、称号管理 |

## 4. 数据模型

### 4.1 核心实体关系

```mermaid
erDiagram
    USER ||--o{ POINTS_RECORD : has
    USER {
        bigint id PK
        string openid UK
        string name
        int role "1学生 2家长 3教师"
        bigint class_id FK
        int level
        int total_points
        datetime created_at
    }
    
    POINTS_RULE ||--o{ POINTS_RECORD : generates
    POINTS_RULE {
        bigint id PK
        string name
        int points
        int max_daily
        int valid_days
        string event_type
        int status
    }
    
    POINTS_RECORD {
        bigint id PK
        bigint user_id FK
        bigint rule_id FK
        int points
        string reason
        datetime expired_at
        datetime created_at
    }
    
    USER ||--o{ GOODS_ORDER : places
    GOODS ||--o{ GOODS_ORDER : fulfilled_by
    GOODS {
        bigint id PK
        string name
        string type "virtual|physical|cash"
        int price
        int stock
        string image_url
    }
    
    GOODS_ORDER {
        bigint id PK
        bigint user_id FK
        bigint goods_id FK
        string status "pending|approved|rejected|completed"
        datetime created_at
    }
    
    CLASS ||--o{ USER : contains
    CLASS {
        bigint id PK
        string name
        bigint school_id FK
    }
    
    TASK ||--o{ TASK_SUBMISSION : received
    USER ||--o{ TASK_SUBMISSION : submits
    TASK {
        bigint id PK
        bigint parent_id FK
        string title
        string description
        int points
        string frequency "once|daily|weekly"
    }
    
    TASK_SUBMISSION {
        bigint id PK
        bigint task_id FK
        bigint user_id FK
        string image_urls
        string status "pending|approved|rejected"
        datetime submitted_at
    }
```

### 4.2 主要数据表

#### user 用户表
| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键 |
| openid | varchar(64) | 微信openid |
| name | varchar(50) | 姓名 |
| role | tinyint | 1学生 2家长 3教师 |
| class_id | bigint | 班级ID |
| level | int | 当前等级 |
| total_points | int | 累计积分 |
| avatar_url | varchar(255) | 头像URL |
| created_at | datetime | 创建时间 |

#### points_rule 积分规则表
| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键 |
| name | varchar(50) | 规则名称 |
| event_type | varchar(30) | 事件类型 |
| points | int | 积分值 |
| max_daily | int | 每日上限 |
| valid_days | int | 有效期(天) |
| status | tinyint | 1启用 0禁用 |

#### points_record 积分记录表
| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键 |
| user_id | bigint | 用户ID |
| rule_id | bigint | 规则ID |
| points | int | 积分值 |
| reason | varchar(200) | 原因描述 |
| expired_at | datetime | 过期时间 |
| created_at | datetime | 创建时间 |

#### goods 商品表
| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键 |
| name | varchar(100) | 商品名称 |
| type | varchar(20) | virtual/physical/cash |
| price | int | 兑换积分 |
| stock | int | 库存(-1无限) |
| image_url | varchar(255) | 图片 |

#### goods_order 订单表
| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键 |
| user_id | bigint | 用户ID |
| goods_id | bigint | 商品ID |
| status | varchar(20) | 状态 |
| address | varchar(500) | 收货地址 |
| created_at | datetime | 创建时间 |

#### task 家务任务表
| 字段 | 类型 | 说明 |
|------|------|------|
| id | bigint | 主键 |
| parent_id | bigint | 家长ID |
| title | varchar(100) | 任务标题 |
| description | text | 描述 |
| points | int | 奖励积分 |
| frequency | varchar(20) | 频率 |

## 5. 核心接口

### 5.1 积分服务

| 接口 | 方法 | 说明 |
|------|------|------|
| /api/points/earn | POST | 获取积分 |
| /api/points/consume | POST | 消耗积分 |
| /api/points/balance | GET | 查询余额 |
| /api/points/records | GET | 积分明细 |
| /api/points/rules | GET | 积分规则列表 |
| /api/points/rules | PUT | 更新规则(管理员) |

### 5.2 商城服务

| 接口 | 方法 | 说明 |
|------|------|------|
| /api/goods/list | GET | 商品列表 |
| /api/goods/detail/{id} | GET | 商品详情 |
| /api/order/create | POST | 创建订单 |
| /api/order/list | GET | 我的订单 |
| /api/order/approve/{id} | POST | 审批订单(家长) |

### 5.3 家务任务

| 接口 | 方法 | 说明 |
|------|------|------|
| /api/task/create | POST | 创建任务 |
| /api/task/list | GET | 任务列表 |
| /api/task/submit | POST | 提交完成 |
| /api/task/verify | POST | 验收通过 |

### 5.4 成长体系

| 接口 | 方法 | 说明 |
|------|------|------|
| /api/growth/level | GET | 当前等级 |
| /api/growth/titles | GET | 已获称号 |
| /api/growth/rank | GET | 排行榜 |
| /api/growth/progress | GET | 升级进度 |

## 6. 等级体系

| 等级 | 称号 | 累计积分要求 |
|------|------|-------------|
| 1 | 青铜 | 0 |
| 2 | 白银 | 500 |
| 3 | 黄金 | 2000 |
| 4 | 铂金 | 5000 |
| 5 | 钻石 | 10000 |

## 7. 积分规则配置示例

| 事件类型 | 积分值 | 每日上限 | 规则名称 |
|----------|--------|----------|----------|
| daily_sign | 5 | 1 | 每日签到 |
| homework | 10 | 2 | 完成作业 |
| class_performance | 5 | 3 | 课堂表现 |
| activity | 20 | 1 | 课外活动 |
| good_deed | 30 | 5 | 好人好事 |
| housework | 15 | 3 | 家务劳动 |

## 8. 安全性设计

### 8.1 身份认证
- 微信小程序使用 wx.login() 获取 code，换取 session_key
- Web端使用 JWT Token 认证
- 家长端操作需二次验证（如支付密码）

### 8.2 权限控制
- 学生：查看积分、兑换商品、完成任务
- 家长：管理孩子账户、配置规则、审批兑换
- 教师：发放积分、查看班级统计
- 管理员：系统配置、全局参数设置

### 8.3 数据安全
- 敏感操作日志记录
- 积分扣减需事务保证
- 人民币兑换需家长确认

## 9. 性能设计

### 9.1 缓存策略
- 用户等级信息：Redis 缓存，5分钟过期
- 商品列表：Redis 缓存，10分钟过期
- 积分余额：数据库主表 + Redis 热数据

### 9.2 高并发场景
- 签到接口：防刷机制（同一用户每分钟限1次）
- 排行榜：定时计算，实时查询仅显示缓存结果

## 10. 部署架构

```mermaid
graph LR
    A[微信小程序] --> B[CDN]
    A --> C[API Gateway]
    C --> D[Nginx]
    D --> E[Spring Boot Cluster]
    E --> F[(MySQL)]
    E --> G[(Redis)]
```

## 11. 测试策略

### 11.1 单元测试
- 积分计算逻辑
- 等级升级判断
- 规则配置校验

### 11.2 集成测试
- 积分获取流程
- 商品兑换流程
- 任务验收流程

### 11.3 性能测试
- 签到接口压测
- 排行榜查询压测

## 12. 后续迭代建议

1. **V2.0**：增加家长PK挑战赛
2. **V2.0**：接入学校德育评分系统
3. **V3.0**：开发积分借贷功能（培养理财观念）
