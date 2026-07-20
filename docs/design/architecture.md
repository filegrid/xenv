# xenv 系统设计总览

## 1. 背景与目标

xenv 是一个面向 Linux 环境复制与环境管理的系统，目标是在不同 Linux 主机之间快速、稳定地复制运行环境，覆盖：

- 镜像启动的服务
- Linux 系统 service
- 环境变量
- 工具包与依赖
- 各环境的免密登录公私钥管理
- 多环境之间的差异比较与配置同步
- 代码仓库、代码镜像仓库、分支、Tag、Commit 与部署来源管理

系统需要同时提供：

1. 环境管理视图：查看、变更、删除、新增环境与模板
2. 环境复制/任务视图：发起复制、查看执行状态与执行结果

## 2. 设计目标

### 2.1 功能目标

- 支持 Ubuntu 作为默认安装与运行环境
- 支持 Docker 环境初始化、Docker 服务安装与 Docker Hub 登录配置
- 支持标准镜像服务与自定义镜像服务的统一管理
- 支持多环境差异比较与选择性同步
- 支持代码仓库与代码镜像仓库管理
- 支持对象存储目录映射同步
- xenv 自身通过 wheel 安装后，以 Linux systemd 服务方式启动

### 2.2 非功能目标

- **可复制性**：同一模板在不同目标机上得到一致结果
- **可维护性**：所有环境配置以文件形式保存
- **可扩展性**：新增服务类型或镜像分类时尽量少改核心结构
- **安全性**：密钥、凭据、登录信息加密存储与最小权限使用

## 3. 范围定义

### 3.1 本期范围

- 环境资产建模与管理
- 环境模板管理
- Ubuntu 主机纳管
- SSH 免密接入与密钥分发
- Docker 初始化与 Docker 服务部署
- systemd service 管理
- 环境变量管理
- 工具包安装管理
- 端口占用校验
- 多环境差异比较与同步
- 代码仓库管理
- 对象存储持久化
- Web 管理界面

### 3.2 暂不纳入本期

- 非 Ubuntu 发行版的完整适配
- Kubernetes 编排
- 跨云复杂网络编排
- 自动迁移正在运行中的业务数据
- 面向公网的大规模多租户 SaaS 隔离方案

## 4. 总体架构

系统采用“**控制面 + 执行面 + 存储面**”架构。

### 4.1 控制面

控制面以 Python 为主，打包为 wheel 安装到 Linux 系统中，并在安装完成后以 systemd 服务方式启动。前端使用 React + Vite + pnpm + TypeScript + shadcn/ui，构建后的静态资源随 Python 包一起分发，由后端在固定端口 **20616** 提供服务。

### 4.2 执行面

执行面通过 SSH 免密登录远程主机，下发脚本或命令执行安装、配置、启动与校验。本期采用 **SSH 无 Agent** 模式。

### 4.3 存储面

- **本地配置目录**：唯一事实源
- **对象存储映射目录**：同步本地配置目录
- **本地运行目录**：日志、临时产物、静态资源

配置相关数据统一落为文件；对象存储只承担目录映射、备份与同步职责，不作为业务配置主存储。

## 5. 模块划分

首版按以下模块拆分详细设计：

1. Host 管理
2. 密钥与 SSH
3. 环境定义
4. 模板管理
5. 多环境差异与同步
6. 执行编排
7. Docker 管理
8. systemd 服务管理
9. 工具包与环境变量
10. 端口管理
11. 代码仓库管理
12. 对象存储与目录同步
13. 认证与权限
14. 前端控制台
15. Python 后端与 API

## 6. 设计原则

- 所有环境配置都保存为配置文件
- 能容器化的服务依赖，优先生成对应分类镜像的 Dockerfile，而不是直接安装到主机
- 主机只保留 Docker、SSH 和少量必要基础依赖
- 代码下载优先镜像仓库，失败回源仓库；代码推送优先源仓库，成功后再推镜像仓库
- xenv 自身安装完成后通过 systemd 服务启动

## 7. 文档索引

详细设计拆分到 `docs/design/modules/<module>/`，每个模块目录至少包含：

- `design.md`：模块设计文档
- `page-design.md`：模块页面功能设计

整体页面设计见：`docs/design/page-design.md`

| 模块 | 模块设计 | 页面设计 |
| --- | --- | --- |
| Host 管理 | `docs/design/modules/host-management/design.md` | `docs/design/modules/host-management/page-design.md` |
| 密钥与 SSH | `docs/design/modules/credentials-and-ssh/design.md` | `docs/design/modules/credentials-and-ssh/page-design.md` |
| 环境定义 | `docs/design/modules/environment-definition/design.md` | `docs/design/modules/environment-definition/page-design.md` |
| 模板管理 | `docs/design/modules/template-management/design.md` | `docs/design/modules/template-management/page-design.md` |
| 多环境差异与同步 | `docs/design/modules/environment-sync/design.md` | `docs/design/modules/environment-sync/page-design.md` |
| 执行编排 | `docs/design/modules/execution-orchestration/design.md` | `docs/design/modules/execution-orchestration/page-design.md` |
| Docker 管理 | `docs/design/modules/docker-management/design.md` | `docs/design/modules/docker-management/page-design.md` |
| systemd 服务管理 | `docs/design/modules/service-management/design.md` | `docs/design/modules/service-management/page-design.md` |
| 工具包与环境变量 | `docs/design/modules/package-and-envvars/design.md` | `docs/design/modules/package-and-envvars/page-design.md` |
| 端口管理 | `docs/design/modules/port-management/design.md` | `docs/design/modules/port-management/page-design.md` |
| 代码仓库管理 | `docs/design/modules/repository-management/design.md` | `docs/design/modules/repository-management/page-design.md` |
| 对象存储与目录同步 | `docs/design/modules/storage-sync/design.md` | `docs/design/modules/storage-sync/page-design.md` |
| 认证与权限 | `docs/design/modules/auth-and-rbac/design.md` | `docs/design/modules/auth-and-rbac/page-design.md` |
| 前端控制台 | `docs/design/modules/frontend-console/design.md` | `docs/design/modules/frontend-console/page-design.md` |
| Python 后端与 API | `docs/design/modules/backend-and-api/design.md` | `docs/design/modules/backend-and-api/page-design.md` |
