# 端口管理模块设计

## 1. 模块目标

负责端口声明、冲突检测和落地前校验。

## 2. 端口来源

- Docker 服务暴露端口
- systemd 服务监听端口
- 用户手工预留端口

## 3. 文件组织

- `workspace/environments/<environment-id>/ports.yaml`

## 4. 检查阶段

1. 模板保存时检查模板内冲突
2. 环境创建时检查环境内冲突
3. 任务执行前检查主机实时占用

## 5. 处理策略

- 默认禁止冲突
- 端口冲突时任务失败
- 系统保留端口可配置

## 6. ports.yaml 示例

```yaml
ports:
  - port: 20616
    protocol: tcp
    owner: xenv
```
