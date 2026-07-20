# 代码仓库管理模块设计

## 1. 模块目标

负责环境关联代码仓库、代码镜像仓库、版本引用与目录落地策略管理。

## 2. 职责范围

- 源仓库接入
- 镜像仓库接入
- 仓库凭据引用
- branch / tag / commit 管理
- 仓库与环境、模板绑定

## 3. 远端策略

- **下载/拉取**：优先镜像仓库，失败回源仓库
- **推送**：优先源仓库，成功后再推镜像仓库

## 4. 文件组织

- `workspace/environments/<environment-id>/repositories.yaml`
- `workspace/repositories/<repository-id>/repository.yaml`

## 5. repositories.yaml 示例

```yaml
repositories:
  - name: app-web
    provider: github
    sourceRepoUrl: git@github.com:org/app-web.git
    mirrorRepoUrl: git@git-mirror.example.com:org/app-web.git
    auth:
      type: ssh_key
      credentialRef: repo-github-app-web
    checkout:
      ref: main
      tag: ""
      commit: ""
      shallow: true
    workspace:
      deployPath: /opt/app-web
      strategy: clone_or_pull
```

## 6. 多仓库场景

支持：

1. 单环境单仓库
2. 单环境多仓库
3. 模板绑定多个仓库

## 7. 差异同步范围

可比较：

- `sourceRepoUrl`
- `mirrorRepoUrl`
- `ref/tag/commit`
- `deployPath`

默认不同步：

- 仓库认证凭据

## 8. 执行流程

1. 读取仓库配置
2. 解析凭据引用
3. 校验镜像仓库可达性
4. 镜像仓库失败时回退源仓库
5. clone 或 pull
6. checkout 到目标版本
7. 记录最终 commit
