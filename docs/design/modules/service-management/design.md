# systemd 服务管理模块设计

## 1. 模块目标

负责 Linux systemd 服务的声明、分发、启动与状态管理。

## 2. 职责范围

- 管理 unit 文件
- 写入 `/etc/systemd/system/*.service`
- `daemon-reload`
- `enable`
- `start` / `restart`
- 状态检查

## 3. 文件组织

- `workspace/environments/<environment-id>/services/systemd.yaml`

## 4. 示例

```yaml
services:
  - name: xenv-worker
    unitFile: |
      [Unit]
      Description=xenv worker
      After=network.target
      [Service]
      ExecStart=/usr/bin/xenv-worker
      Restart=always
      [Install]
      WantedBy=multi-user.target
```

## 5. xenv 自身启动方式

xenv 自身通过 Python wheel 安装后，也通过 systemd 服务启动。

## 6. 落地流程

1. 比较 unit 文件内容
2. 变化时覆盖目标文件
3. 执行 `systemctl daemon-reload`
4. 执行 `enable`
5. 执行 `start` 或 `restart`
