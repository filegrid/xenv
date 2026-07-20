# Host 管理模块设计

## 1. 模块目标

负责 Ubuntu 主机纳管、连接信息维护、基础状态识别与可达性检查。

## 2. 职责范围

- 新增、编辑、删除主机
- 维护主机名称、IP、标签、用途
- 维护 SSH 用户、端口、认证引用
- 探测 Ubuntu 版本、CPU、内存、磁盘
- 执行连通性检查

## 3. 配置文件

建议文件：

- `workspace/hosts/<host-id>/host.yaml`

示例：

```yaml
id: host-dev-01
name: dev-01
ip: 10.0.0.11
ssh:
  user: ubuntu
  port: 22
  credentialRef: ssh-host-dev-01
labels:
  env: dev
  purpose: app
os:
  type: ubuntu
```

## 4. 核心流程

1. 录入主机信息
2. 校验 SSH 凭据引用
3. 执行 SSH 连通性检查
4. 采集基础系统信息
5. 保存主机配置文件

## 5. 输出数据

- 主机状态：reachable / unreachable
- OS 版本
- 资源概况

## 6. 约束

- 本期仅支持 Ubuntu
- 不直接修改主机业务配置
- 主机删除前需校验是否仍被环境引用
