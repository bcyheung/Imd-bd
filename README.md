# IMS API · Immigration Management System (Backend)

> **前端仓库 / Frontend repository:** [YoungLee-coder/Ims-fd](https://github.com/YoungLee-coder/Ims-fd)
> **线上 API / Live API:** `https://ims-api.bcyheung.workers.dev/api/v1`
> **接口文档 / API reference:** [API.md](./API.md)

[中文](#中文) · [English](#english)

这是我们小组的课程期末项目（Final Project）：一套移民管理系统的后端，为工作人员使用的内部业务系统和面向申请人的自助服务门户提供接口。

This is our group's course final project: the backend of an immigration management system. It serves both the internal back-office system for staff and the self-service portal for applicants.

**技术栈 / Tech stack:** Cloudflare Workers · Hono · D1 (SQLite) · R2 · TypeScript

---

<a id="中文"></a>

## 中文

### 概览

- 运行在 Cloudflare Workers 上，业务数据存在 D1（SQLite），上传文件存在 R2。
- 接口前缀 `/api/v1`。错误体为 `{ code, message, fieldErrors? }`，分页返回 `{ items, total, page, pageSize }`。
- 工作人员与申请人门户使用**两套账号和两套 JWT**，互不通用。
- 越权读取他人的门户申请返回 **404**（而非 403）。

### 本地启动

```bash
npm install
cp .dev.vars.example .dev.vars   # 填入 JWT_SECRET
npm run db:migrate               # 本地 D1 迁移
npm run dev                      # http://127.0.0.1:8787
```

第一次请求时会自动写入内置角色和管理员账号 `admin` / `Admin@2026`。其他工作人员可在前端「账号申请」注册后由管理员审批；申请人在门户自行注册。

也可以用 Docker 启动（自动执行迁移，数据保存在 `ims-data` 卷里）：

```bash
docker compose up --build
```

前端指向本地后端：在前端的 `.env.local` 里设置

```bash
NEXT_PUBLIC_API_BASE_URL=http://127.0.0.1:8787/api/v1
```

### 常用脚本

| 命令 | 说明 |
| --- | --- |
| `npm run dev` | 本地开发服务器 |
| `npm run db:migrate` / `db:migrate:remote` | 对本地 / 线上 D1 执行迁移 |
| `npm run typecheck` | 类型检查 |
| `npm run smoke` | 对运行中的服务做冒烟测试（默认 `http://127.0.0.1:8787`，可用 `API_BASE` 覆盖） |
| `npm run check:requirements` | 校验各申请类型的材料清单与提交规则 |
| `npm run deploy` | 部署到 Cloudflare |

### 部署到 Cloudflare

1. `npx wrangler login`
2. `npx wrangler d1 create ims`，把返回的 `database_id` 写进 `wrangler.toml`
3. `npx wrangler r2 bucket create ims-files`
4. `npx wrangler secret put JWT_SECRET`
5. `npm run db:migrate:remote`
6. `npm run deploy`

部署后把前端的 `NEXT_PUBLIC_API_BASE_URL` 改成 `https://<worker 域名>/api/v1`。

**邮件提醒（可选）**：配置 `MAIL_WEBHOOK_URL`（可选 `MAIL_WEBHOOK_TOKEN`、`MAIL_FROM`）后，通知会通过邮件网关投递；每 5 分钟的定时任务会补投待发邮件。未配置时不发送。

### 功能与接口

完整的请求、响应格式见 [API.md](./API.md)。

- **工作人员鉴权与用户**：`/auth/*`、`/users`、`/roles`、`/permissions`
- **申请人档案与证件**：`/applicants`、`/documents`、`/dashboard/summary`
- **申请人门户**：`/portal/auth/*`、`/portal/applications`（草稿、提交、撤回、删除、材料上传）
- **申请受理与多级审批**：`GET /applications`、`GET /applications/:id`、`POST /applications/:id/decision`
  - `action`：`start_review` | `pass_first_review` | `return_to_first_review` | `request_supplement` | `approve` | `reject`
  - 返回 `approvalLevel` 与 `approvals`（审批意见记录）；初审人不能终审；材料未全部核验时不能初审通过或通过
  - 通过时若还没有档案编号，会自动建档并回填 `fileNo`
- **申请材料与核验**：`GET` / `POST /applications/:id/documents`、`DELETE /applications/:id/documents/:documentId`、`PUT /applications/:id/documents/:documentId/verification`
  - 所有上传入口都在服务端校验格式（PDF / JPG / PNG）、文件头、空文件、大小（≤ 10 MB）、重名和份数（≤ 10）
- **文件下载**：`GET /files/:id?exp&sig`，链接由接口签名，一小时后失效
- **报表**：`GET /reports?from&to`，申请量、通过率、平均处理天数、趋势、按类型、审批人工作量、在办与超期
- **通知**：`GET /notifications`、`POST /notifications/:id/read`、`POST /notifications/read-all`、`GET` / `PUT /notifications/preferences`（门户在路径前加 `/portal`）
- **审计日志**：`GET /audit-logs`，记录登录、审批、建档等写操作

权限码 `application.review`（受理与初审）、`application.approve`（终审）默认授予内置的系统管理员和签证审核官角色。

### 目录结构

```
src/
  index.ts           Worker 入口与定时任务
  routes.ts          全部路由
  middleware.ts      鉴权与权限中间件
  crypto.ts          密码哈希、JWT 与文件下载链接签名
  http.ts            统一错误响应、分页参数
  session.ts         读取当前工作人员 / 申请人账号
  permissions.ts     权限码
  requirements.ts    各申请类型的材料与校验规则
  notifications.ts   通知与邮件投递
  audit.ts           审计日志
  records.ts         申请与附件的读写、上传校验与 R2 存储
  seed.ts            首次启动写入的内置数据
migrations/          D1 迁移脚本
scripts/             冒烟测试与申请规则检查
API.md               接口文档
```

---

<a id="english"></a>

## English

### Overview

- Runs on Cloudflare Workers, with business data in D1 (SQLite) and uploaded files in R2.
- All endpoints are under `/api/v1`. Errors look like `{ code, message, fieldErrors? }`; paginated lists return `{ items, total, page, pageSize }`.
- Staff and the applicant portal use **separate accounts and separate JWTs**; a token from one doesn't work on the other.
- Reading another applicant's portal application returns **404** (not 403).

### Running locally

```bash
npm install
cp .dev.vars.example .dev.vars   # set JWT_SECRET
npm run db:migrate               # apply local D1 migrations
npm run dev                      # http://127.0.0.1:8787
```

The first request seeds the built-in roles and an admin account, `admin` / `Admin@2026`. Other staff request an account from the frontend and an admin approves it; applicants sign up in the portal themselves.

You can also run it with Docker (migrations run automatically; data is kept in the `ims-data` volume):

```bash
docker compose up --build
```

To point the frontend at your local backend, set this in the frontend's `.env.local`:

```bash
NEXT_PUBLIC_API_BASE_URL=http://127.0.0.1:8787/api/v1
```

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Local dev server |
| `npm run db:migrate` / `db:migrate:remote` | Apply migrations to local / remote D1 |
| `npm run typecheck` | Type checking |
| `npm run smoke` | Smoke test against a running server (defaults to `http://127.0.0.1:8787`; override with `API_BASE`) |
| `npm run check:requirements` | Check per-application-type document lists and submission rules |
| `npm run deploy` | Deploy to Cloudflare |

### Deploying to Cloudflare

1. `npx wrangler login`
2. `npx wrangler d1 create ims`, then put the returned `database_id` in `wrangler.toml`
3. `npx wrangler r2 bucket create ims-files`
4. `npx wrangler secret put JWT_SECRET`
5. `npm run db:migrate:remote`
6. `npm run deploy`

After deploying, set the frontend's `NEXT_PUBLIC_API_BASE_URL` to `https://<worker domain>/api/v1`.

**Email alerts (optional)**: set `MAIL_WEBHOOK_URL` (and optionally `MAIL_WEBHOOK_TOKEN` and `MAIL_FROM`) to deliver notifications through a mail gateway; a cron job retries pending emails every 5 minutes. Without it, no email is sent.

### Features and endpoints

See [API.md](./API.md) for full request and response formats.

- **Staff auth and users**: `/auth/*`, `/users`, `/roles`, `/permissions`
- **Applicant records and identity documents**: `/applicants`, `/documents`, `/dashboard/summary`
- **Applicant portal**: `/portal/auth/*`, `/portal/applications` (drafts, submit, withdraw, delete, document upload)
- **Intake and multi-level approval**: `GET /applications`, `GET /applications/:id`, `POST /applications/:id/decision`
  - `action`: `start_review` | `pass_first_review` | `return_to_first_review` | `request_supplement` | `approve` | `reject`
  - Returns `approvalLevel` and `approvals` (decision notes). The first reviewer can't give final approval, and an application can't pass first review or be approved until every document is verified.
  - On approval, a record is created and `fileNo` filled in if there isn't one yet.
- **Application documents and verification**: `GET` / `POST /applications/:id/documents`, `DELETE /applications/:id/documents/:documentId`, `PUT /applications/:id/documents/:documentId/verification`
  - Every upload is checked on the server for format (PDF / JPG / PNG), file signature, empty files, size (≤ 10 MB), duplicate names and count (≤ 10).
- **File downloads**: `GET /files/:id?exp&sig`; links are signed by the API and expire after one hour.
- **Reports**: `GET /reports?from&to` — volume, approval rate, average processing days, trends, by type, reviewer workload, open and overdue cases.
- **Notifications**: `GET /notifications`, `POST /notifications/:id/read`, `POST /notifications/read-all`, `GET` / `PUT /notifications/preferences` (prefix with `/portal` for the portal).
- **Audit log**: `GET /audit-logs` — sign-ins, approvals, record creation and other writes.

Permissions `application.review` (intake and first review) and `application.approve` (final approval) are granted by default to the built-in System Administrator and Visa Officer roles.

### Project structure

```
src/
  index.ts           Worker entry and cron handler
  routes.ts          all routes
  middleware.ts      auth and permission middleware
  crypto.ts          password hashing, JWTs and signed file links
  http.ts            error responses and pagination params
  session.ts         loading the current staff user / applicant
  permissions.ts     permission codes
  requirements.ts    document lists and rules per application type
  notifications.ts   notifications and email delivery
  audit.ts           audit log
  records.ts         applications and attachments: reads, upload checks, R2 storage
  seed.ts            built-in data written on first start
migrations/          D1 migrations
scripts/             smoke test and application-rule checks
API.md               API reference
```
