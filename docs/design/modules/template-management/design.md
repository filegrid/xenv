# 模板管理模块设计

## 1. 模块目标

负责环境模板的创建、保存、版本化与复用。

## 2. 职责范围

- 新建模板
- 从现有环境生成模板
- 管理模板版本
- 将模板应用到新环境

## 3. 文件组织

```text
workspace/
  templates/
    <template-id>/
      versions/
        1.0.0.yaml
        1.0.1.yaml
```

## 4. 模板结构

模板内容可直接承载环境定义中的可复用部分：

- packages
- env vars
- docker services
- systemd services
- repositories
- ports

## 5. 核心流程

1. 选择来源环境或空模板
2. 生成模板文件
3. 写入版本号
4. 保存到模板目录
5. 同步到对象存储映射目录

## 6. 约束

- 模板只保存可复用配置
- 主机唯一信息不进入模板
- 凭据只保存引用，不保存明文
