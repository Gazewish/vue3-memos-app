# NovaApp 备忘录 · 后端接口文档

> 版本：v1.0  
> 更新日期：2026-07-19  
> 说明：本文档根据前端原型（登录页、注册页、备忘录首页）整理，供后端开发使用。

---

## 1. 通用约定

### 1.1 基础信息

| 项目 | 说明 |
|------|------|
| 基础路径 | `/api` |
| 协议 | HTTPS（生产环境）/ HTTP（本地开发） |
| 数据格式 | `application/json; charset=utf-8` |
| 字符编码 | UTF-8 |
| 时间格式 | ISO 8601，如 `2026-07-19T14:30:00+08:00` |

### 1.2 统一响应结构

**成功响应：**

```json
{
  "code": 0,
  "message": "success",
  "data": {}
}
```

**失败响应：**

```json
{
  "code": 40001,
  "message": "账号或密码错误",
  "data": null
}
```

### 1.3 通用状态码（业务 code）

| code | 含义 |
|------|------|
| 0 | 成功 |
| 40001 | 参数校验失败 |
| 40101 | 未登录或 Token 无效 |
| 40102 | Token 已过期 |
| 40301 | 无权限访问 |
| 40401 | 资源不存在 |
| 40901 | 资源冲突（如账号已存在） |
| 50001 | 服务器内部错误 |

### 1.4 认证方式

除「注册」「登录」外，其余接口均需在请求头携带 Token：

```
Authorization: Bearer <accessToken>
```

### 1.5 分页参数（列表类接口通用）

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| page | number | 否 | 页码，从 1 开始，默认 1 |
| pageSize | number | 否 | 每页条数，默认 20，最大 100 |

**分页响应 data 结构：**

```json
{
  "list": [],
  "total": 100,
  "page": 1,
  "pageSize": 20
}
```

---

## 2. 认证模块（Auth）

对应页面：`login-prototype.html`、`register-prototype.html`

---

### 2.1 用户注册

创建新账号（账号 + 密码）。

| 项目 | 说明 |
|------|------|
| 接口路径 | `POST /api/auth/register` |
| 是否需要登录 | 否 |

**请求体：**

```json
{
  "account": "user@example.com",
  "password": "123456"
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| account | string | 是 | 账号，支持手机号 / 邮箱 / 用户名，长度 3~50 |
| password | string | 是 | 密码，长度 6~32 |

**前端校验规则（后端需同步校验）：**

- `account` 不能为空
- `password` 长度不少于 6 位
- 注册前用户需勾选用户协议（纯前端校验，后端可选记录）

**成功响应 data：**

```json
{
  "userId": 10001,
  "account": "user@example.com",
  "accessToken": "YOUR_SECRET_HERE",
  "expiresIn": 7200
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| userId | number | 用户 ID |
| account | string | 注册账号 |
| accessToken | string | 访问令牌 |
| expiresIn | number | Token 有效时长（秒） |

**错误示例：**

| code | message |
|------|---------|
| 40001 | 账号格式不正确 |
| 40001 | 密码长度不能少于 6 位 |
| 40901 | 该账号已被注册 |

---

### 2.2 用户登录

账号密码登录，登录成功后进入备忘录首页。

| 项目 | 说明 |
|------|------|
| 接口路径 | `POST /api/auth/login` |
| 是否需要登录 | 否 |

**请求体：**

```json
{
  "account": "user@example.com",
  "password": "123456",
  "rememberMe": true
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| account | string | 是 | 账号 |
| password | string | 是 | 密码 |
| rememberMe | boolean | 否 | 是否记住登录，默认 false。为 true 时可返回更长效 Token |

**前端校验规则：**

- `account` 不能为空
- `password` 长度不少于 6 位

**成功响应 data：**

```json
{
  "userId": 10001,
  "account": "user@example.com",
  "accessToken": "YOUR_SECRET_HERE",
  "expiresIn": 7200
}
```

**错误示例：**

| code | message |
|------|---------|
| 40001 | 请输入账号 |
| 40001 | 密码至少 6 位 |
| 40101 | 账号或密码错误 |

---



### 2.4 获取当前用户信息

用于 App 启动时校验 Token 是否有效，并展示用户信息。

| 项目 | 说明 |
|------|------|
| 接口路径 | `GET /api/auth/user` |
| 是否需要登录 | 是 |

**成功响应 data：**

```json
{
  "userId": 10001,
  "account": "user@example.com",
  "createdAt": "2026-07-19T10:00:00+08:00"
}
```

---

### 2.5 忘记密码（可选，登录页已预留入口）

| 项目 | 说明 |
|------|------|
| 接口路径 | `POST /api/auth/forgot-password` |
| 是否需要登录 | 否 |

**请求体：**

```json
{
  "account": "user@example.com"
}
```

**成功响应 data：**

```json
{
  "message": "重置链接已发送，请查收"
}
```

> 若首版不做找回密码，可暂不实现，前端点击仅 Toast 提示。

---

## 3. 备忘录模块（Memos）

对应页面：`memos-home-prototype.html`

数据归属：每条备忘录属于当前登录用户，用户只能操作自己的数据。

---

### 3.1 数据模型 Memo

| 字段 | 类型 | 说明 |
|------|------|------|
| id | number | 备忘录 ID |
| userId | number | 所属用户 ID |
| title | string | 标题，1~100 字符 |
| content | string | 正文内容，0~5000 字符 |
| tag | string | 分类标签：`work`（工作）\| `life`（生活），默认 `life` |
| createdAt | string | 创建时间 |
| updatedAt | string | 更新时间 |

---

### 3.2 获取备忘录列表

首页双列卡片网格，支持搜索、分类筛选、排序、分页。

| 项目 | 说明 |
|------|------|
| 接口路径 | `GET /api/memos` |
| 是否需要登录 | 是 |

**Query 参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| keyword | string | 否 | 搜索关键词，匹配标题和内容 |
| tag | string | 否 | 分类筛选：`work` \| `life` |
| filter | string | 否 | 快捷筛选：`all`（全部，默认）\| `recent`（最近，建议返回近 2 天内） |
| sort | string | 否 | 排序：`desc`（最新在前，默认）\| `asc`（最早在前） |
| page | number | 否 | 页码 |
| pageSize | number | 否 | 每页条数 |

**请求示例：**

```
GET /api/memos?keyword=会议&tag=work&filter=all&sort=desc&page=1&pageSize=20
```

**成功响应 data：**

```json
{
  "list": [
    {
      "id": 1,
      "userId": 10001,
      "title": "项目进度会议",
      "content": "周三下午 3 点产品评审，需准备原型稿和设计说明文档，确认开发排期。",
      "tag": "work",
      "createdAt": "2026-07-19T08:15:00+08:00",
      "updatedAt": "2026-07-19T08:15:00+08:00"
    }
  ],
  "total": 8,
  "page": 1,
  "pageSize": 20
}
```

**前端展示说明：**

- 卡片标题：取 `title`，最多显示 2 行
- 卡片摘要：取 `content`，最多显示 4 行
- 卡片时间：由 `updatedAt` 格式化为「今天 09:30」「昨天 21:00」「3月18日」等

---

### 3.3 获取备忘录详情

点击卡片后，底部抽屉展示完整内容。

| 项目 | 说明 |
|------|------|
| 接口路径 | `GET /api/memos/{id}` |
| 是否需要登录 | 是 |

**路径参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| id | number | 备忘录 ID |

**成功响应 data：**

```json
{
  "id": 1,
  "userId": 10001,
  "title": "项目进度会议",
  "content": "周三下午 3 点产品评审，需准备原型稿和设计说明文档，确认开发排期。",
  "tag": "work",
  "createdAt": "2026-07-19T08:15:00+08:00",
  "updatedAt": "2026-07-19T08:15:00+08:00"
}
```

**错误示例：**

| code | message |
|------|---------|
| 40401 | 备忘录不存在 |
| 40301 | 无权访问该备忘录 |

---

### 3.4 新建备忘录

点击右下角 FAB「+」创建。

| 项目 | 说明 |
|------|------|
| 接口路径 | `POST /api/memos` |
| 是否需要登录 | 是 |

**请求体：**

```json
{
  "title": "周末购物清单",
  "content": "牛奶、鸡蛋、面包、水果、蔬菜。",
  "tag": "life"
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| title | string | 是 | 标题，不能为空 |
| content | string | 否 | 正文，可为空 |
| tag | string | 否 | 分类，默认 `life` |

**前端校验规则：**

- `title` 不能为空（`content` 可为空，前端默认显示「（无内容）」）

**成功响应 data：**

```json
{
  "id": 9,
  "userId": 10001,
  "title": "周末购物清单",
  "content": "牛奶、鸡蛋、面包、水果、蔬菜。",
  "tag": "life",
  "createdAt": "2026-07-19T15:30:00+08:00",
  "updatedAt": "2026-07-19T15:30:00+08:00"
}
```

---

### 3.5 更新备忘录

详情抽屉点击「编辑」后保存。

| 项目 | 说明 |
|------|------|
| 接口路径 | `PUT /api/memos/{id}` |
| 是否需要登录 | 是 |

**路径参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| id | number | 备忘录 ID |

**请求体：**

```json
{
  "title": "周末购物清单（更新）",
  "content": "牛奶、鸡蛋、面包、水果、蔬菜、纸巾。",
  "tag": "life"
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| title | string | 是 | 标题 |
| content | string | 否 | 正文 |
| tag | string | 否 | 分类 |

**成功响应 data：** 返回更新后的完整 Memo 对象（同 3.3）

---

### 3.6 删除备忘录

| 项目 | 说明 |
|------|------|
| 接口路径 | `DELETE /api/memos/{id}` |
| 是否需要登录 | 是 |

**路径参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| id | number | 备忘录 ID |

**成功响应 data：**

```json
null
```

---

## 4. 接口总览

| 序号 | 模块 | 方法 | 路径 | 说明 | 需登录 |
|------|------|------|------|------|--------|
| 1 | 认证 | POST | `/api/auth/register` | 用户注册 | 否 |
| 2 | 认证 | POST | `/api/auth/login` | 用户登录 | 否 |
| 3 | 认证 | POST | `/api/auth/logout` | 退出登录 | 是 |
| 4 | 认证 | GET | `/api/auth/user` | 获取当前用户 | 是 |
| 5 | 认证 | POST | `/api/auth/forgot-password` | 忘记密码（可选） | 否 |
| 6 | 备忘录 | GET | `/api/memos` | 备忘录列表 | 是 |
| 7 | 备忘录 | GET | `/api/memos/{id}` | 备忘录详情 | 是 |
| 8 | 备忘录 | POST | `/api/memos` | 新建备忘录 | 是 |
| 9 | 备忘录 | PUT | `/api/memos/{id}` | 更新备忘录 | 是 |
| 10 | 备忘录 | DELETE | `/api/memos/{id}` | 删除备忘录 | 是 |

---

## 5. 前端页面与接口映射

| 前端页面 | 用户操作 | 调用接口 |
|----------|----------|----------|
| 登录页 | 点击「登录」 | `POST /api/auth/login` |
| 登录页 | 点击「立即注册」 | 跳转注册页（无接口） |
| 登录页 | 点击「忘记密码」 | `POST /api/auth/forgot-password`（可选） |
| 注册页 | 点击「注册」 | `POST /api/auth/register` |
| 注册页 | 注册成功 → 前往登录 | `POST /api/auth/login` 或跳转登录页 |
| 备忘录首页 | 进入页面 | `GET /api/memos` |
| 备忘录首页 | 搜索 | `GET /api/memos?keyword=xxx` |
| 备忘录首页 | 分类筛选（全部/最近/工作/生活） | `GET /api/memos?filter=xxx&tag=xxx` |
| 备忘录首页 | 排序 | `GET /api/memos?sort=desc\|asc` |
| 备忘录首页 | 点击卡片 | `GET /api/memos/{id}` |
| 备忘录首页 | 点击 FAB 新建 | `POST /api/memos` |
| 备忘录详情 | 点击「编辑」并保存 | `PUT /api/memos/{id}` |
| 备忘录详情 | 删除（若后续增加） | `DELETE /api/memos/{id}` |

---

## 6. 建议的数据库表结构（参考）

### users 用户表

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT PK | 用户 ID |
| account | VARCHAR(50) UNIQUE | 账号 |
| password_hash | VARCHAR(255) | 密码哈希 |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

### memos 备忘录表

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT PK | 备忘录 ID |
| user_id | BIGINT FK | 用户 ID |
| title | VARCHAR(100) | 标题 |
| content | TEXT | 内容 |
| tag | VARCHAR(20) | 分类：work / life |
| created_at | DATETIME | 创建时间 |
| updated_at | DATETIME | 更新时间 |

**建议索引：**

- `memos(user_id, updated_at DESC)` — 列表查询
- `memos(user_id, tag)` — 分类筛选

---

## 7. 首版最小可行接口（MVP）

若需分期开发，建议优先级：

**P0（必须）：**

1. `POST /api/auth/register`
2. `POST /api/auth/login`
3. `GET /api/memos`
4. `POST /api/memos`
5. `GET /api/memos/{id}`
6. `PUT /api/memos/{id}`

**P1（建议）：**

7. `GET /api/auth/user`
8. `DELETE /api/memos/{id}`
9. `POST /api/auth/logout`

**P2（可选）：**

10. `POST /api/auth/forgot-password`

---

## 8. 本地联调示例

**登录：**

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"account":"demo@test.com","password":"123456"}'
```

**获取备忘录列表：**

```bash
curl -X GET "http://localhost:3000/api/memos?page=1&pageSize=20&sort=desc" \
  -H "Authorization: Bearer <accessToken>"
```

**新建备忘录：**

```bash
curl -X POST http://localhost:3000/api/memos \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <accessToken>" \
  -d '{"title":"测试标题","content":"测试内容","tag":"work"}'
```
