# Python 后端与 API 模块设计

## 1. 后端定位

负责 API、配置文件读写、SSH 执行编排、对象存储同步与前端静态资源服务。

## 2. 推荐目录

```text
xenv/
  api/
  core/
  configfs/
  domain/
  services/
  diff/
  executors/
  providers/
  repositories/
  schemas/
  web/
```

## 3. 推荐组件

- FastAPI
- Pydantic Settings
- 文件系统配置读写层
- 本地任务队列

## 4. API 范围

### 4.1 主机

- `GET /api/hosts`
- `POST /api/hosts`
- `GET /api/hosts/{id}`
- `POST /api/hosts/{id}/check`

### 4.2 环境

- `GET /api/environments`
- `POST /api/environments`
- `GET /api/environments/{id}`
- `PUT /api/environments/{id}`
- `DELETE /api/environments/{id}`
- `POST /api/environments/{id}/clone`
- `POST /api/environments/diff`
- `POST /api/environments/sync`

### 4.3 模板

- `GET /api/templates`
- `POST /api/templates`
- `GET /api/templates/{id}`
- `POST /api/templates/{id}/apply`

### 4.4 仓库

- `GET /api/repositories`
- `POST /api/repositories`
- `GET /api/repositories/{id}`
- `PUT /api/repositories/{id}`
- `POST /api/repositories/{id}/validate`
- `POST /api/repositories/{id}/bind`

### 4.5 凭据

- `GET /api/credentials`
- `POST /api/credentials`
- `POST /api/credentials/{id}/validate`

### 4.6 任务

- `GET /api/tasks`
- `GET /api/tasks/{id}`

## 5. 部署要求

- 通过 Python wheel 安装
- 注册并启动 xenv systemd 服务
- 监听固定端口 `20616`
