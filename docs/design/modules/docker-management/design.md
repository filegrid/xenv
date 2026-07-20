# Docker 管理模块设计

## 1. 模块目标

负责 Docker 运行时初始化、Registry 配置、标准服务部署与自定义镜像服务管理。

## 2. 职责范围

- 安装 Docker Engine
- 配置 `/etc/docker/daemon.json`
- 配置 Docker 登录
- 部署标准容器服务
- 管理分类自定义镜像

## 3. Registry 支持

- docker.io
- 阿里云
- 其他兼容 Registry

## 4. 服务分类

### 4.1 标准服务

直接基于标准镜像部署，如：

- nginx
- redis
- mysql
- postgres

### 4.2 自定义镜像服务

按场景分类：

- `general`
- `bigdata`
- `ai`

目录示例：

```text
dockerfiles/
  general/
    1.0.0/Dockerfile
  bigdata/
    1.0.0/Dockerfile
  ai/
    1.2.0/Dockerfile
```

## 5. 关键原则

- 服务运行依赖优先生成到分类 Dockerfile 中
- 主机只保留少量必要基础依赖
- 镜像定义与实例配置分离

## 6. docker.yaml 示例

```yaml
enabled: true
registry:
  provider: aliyun
  credentialRef: docker-aliyun
services:
  - name: redis
    type: standard
    image: redis:7
    ports: [6379]
  - name: app-web
    type: custom
    category: general
    version: 1.0.0
    build:
      dockerfile: dockerfiles/general/1.0.0/Dockerfile
```
