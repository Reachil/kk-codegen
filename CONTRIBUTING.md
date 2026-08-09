# Contributing to kk-codegen

感谢你愿意参与贡献！请遵守以下约定，让协作更顺畅。

## 开发环境

- JDK 8+（CI 同时验证 JDK 8 / 11）
- Maven 3.6+
- 主分支 `main`

## 提 Issue

- 描述清楚复现步骤、期望行为、实际行为
- 附上数据库方言（PG/Oracle/MySQL）和版本信息

## 提 PR

1. fork 仓库，从 `main` 拉分支：`feature/<描述>` 或 `fix/<描述>`
2. 代码风格：
   - Java 8 语法（禁用 `var`、`Map.of()`、`List.of()`）
   - 完整 Javadoc
   - 字段/方法命名遵循项目规范
3. 新增功能必须有单元测试
4. 本地 `mvn clean verify` 全绿后再提交
5. PR 描述关联对应 issue

## Commit 约定

```
<type>(<scope>): <subject>

type: feat / fix / docs / style / refactor / test / chore
scope: core / cli / web / templates / build
```

示例：`feat(core): support Oracle dialect table introspection`

## 许可证

参与贡献即视为同意你的代码以 [MIT](LICENSE) 许可证发布。
