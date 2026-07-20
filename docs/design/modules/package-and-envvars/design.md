# 工具包与环境变量模块设计

## 1. 模块目标

负责主机级工具包管理与环境变量管理。

## 2. 工具包分类

### 2.1 主机级工具包

安装到主机：

- Docker
- git
- openssh-client
- 基础运维工具

### 2.2 服务级依赖

通过 `apt`、`pip`、`python` 等补充的服务运行依赖，优先转化为对应分类镜像的 Dockerfile 内容，而不是直接安装到主机。

## 3. 文件组织

- `packages.yaml`
- `env.vars.yaml`

## 4. packages.yaml 示例

```yaml
packages:
  - name: git
    installMethod: apt
    scope: host
  - name: python3-pip
    installMethod: apt
    scope: host
```

## 5. env.vars.yaml 示例

```yaml
env:
  - key: APP_ENV
    value: dev
    scope: service
  - key: HTTP_PROXY
    value: ""
    scope: system
```

## 6. 约束

- 敏感环境变量默认脱敏
- 服务级依赖不应散落在主机上
