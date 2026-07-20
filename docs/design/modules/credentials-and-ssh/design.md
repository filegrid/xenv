# 密钥与 SSH 模块设计

## 1. 模块目标

负责 SSH 公私钥、仓库凭据、对象存储凭据等敏感信息管理，并支撑免密登录。

## 2. 职责范围

- 生成 SSH key pair
- 保存凭据引用关系
- 管理主机 SSH 连接凭据
- 管理代码仓库凭据
- 管理对象存储同步凭据

## 3. 配置文件

建议目录：

- `workspace/credentials/<credential-id>/credential.enc.yaml`

示例：

```yaml
id: ssh-host-dev-01
type: ssh_key
scope: host
encryptedPayload: ENC(...)
publicKeyPath: files/id_ed25519.pub
```

## 4. SSH 免密流程

1. 生成 SSH key pair
2. 将公钥注入目标主机 `authorized_keys`
3. 保存私钥密文
4. 通过凭据引用绑定到主机
5. 执行 SSH 登录验证

## 5. 设计原则

- 私钥不明文保存
- 配置文件只保存 `credentialRef`
- 仓库凭据与主机 SSH 凭据分离
- 临时使用的私钥文件任务结束后清理

## 6. 约束

- 凭据文件与普通配置目录隔离
- 默认脱敏展示
