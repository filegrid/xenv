# 环境定义模块设计

## 1. 模块目标

把一个可复制环境抽象成声明式配置集合，作为复制、同步、模板化的基础。

## 2. 配置边界

环境定义覆盖：

- 基础信息
- 环境变量
- 工具包
- systemd 服务
- Docker 服务
- 端口声明
- 代码仓库引用

## 3. 文件组织

```text
workspace/
  environments/
    <environment-id>/
      environment.yaml
      env.vars.yaml
      packages.yaml
      ports.yaml
      repositories.yaml
      services/
        systemd.yaml
        docker.yaml
```

## 4. environment.yaml 示例

```yaml
id: env-dev-app
name: app-dev
hostRef: host-dev-01
group: dev
templateRef: tpl-app-base
```

## 5. 设计原则

- 配置文件是唯一事实源
- 每类资源单独文件管理
- 所有资源都应可序列化为稳定结构
- 便于 diff 和同步

## 6. 约束

- 不在环境定义中保存明文凭据
- 不保存运行中的业务数据
