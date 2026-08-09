# kk-codegen

**企业级 Spring Boot 代码生成器 —— 内置生产级数据库规范，开箱即用。**

从数据库表结构一键生成符合企业规范的 Java 三层代码（DO/DTO/VO + Mapper + Service + Controller）与 Vue3 前端页面，支持 **PostgreSQL / Oracle / MySQL** 三方言。

> 为什么做这个项目？
> 市面上的代码生成器（MyBatis Generator、jeecg 等）只生成"能跑的代码"，不生成"符合企业规范的代码"。kk-codegen 把生产环境的建表规范、审计字段、逻辑删除、三层分层全部内置为默认行为——生成即合规。

**仓库**：[github.com/Reachil/kk-codegen](https://github.com/Reachil/kk-codegen) | 开源协议 MIT

## ✨ 特性

- 🔌 **多方言逆向**：连接数据库读取表结构，自动识别 PostgreSQL / Oracle / MySQL
- 🏗️ **三层分层**：`VO / DTO / DO` 命名规范，Controller / Service / Mapper 全量生成
- 🧬 **企业规范内置**：
  - 主键 `unique_id` + 序列生成（支持 PG `UUID` 与 Oracle `VARCHAR2(50)`）
  - 审计字段自动填充（`create_id/create_name/update_id/update_name`）
  - 逻辑删除（`delete_flag`）开箱即用
  - 三级前缀表名规范（`sys_` / `bsd_<app>_` / `app_<app>_` / `HIS_`）
- 🎨 **前端配套**：Vue3 + Element Plus 页面生成
- 🎛️ **多入口**：CLI 命令行 + Web UI 预览下载
- 🧩 **模板可定制**：FreeMarker 模板，业务团队可改模板改风格，不动引擎

## 🏗️ 模块结构

```
kk-codegen/
├── kk-codegen-core/        # 核心引擎：元数据模型、方言适配、模板渲染
│   ├── meta/               # TableMeta / ColumnMeta 元数据模型
│   ├── dialect/            # PostgreSQLDialect / OracleDialect / MySqlDialect
│   ├── generator/          # 生成编排器
│   └── template/           # FreeMarker 模板加载与变量注入
├── kk-codegen-cli/         # 命令行入口（java -jar kk-codegen-cli.jar）
├── kk-codegen-web/         # Web UI（Vue3 + Element Plus，预览/下载生成结果）
└── kk-codegen-templates/   # 默认模板库（DO/DTO/VO/Mapper/Service/Controller/Vue）
```

## 🚀 快速开始

> ⚠️ 开发中：引擎尚未发布首个版本，以下为规划用法。

```bash
# 方式一：CLI
java -jar kk-codegen-cli.jar \
  --url jdbc:postgresql://localhost:5432/app \
  --username postgres --password **** \
  --tables app_novel_info,app_novel_chapter \
  --output ./generated

# 方式二：Web UI（后续版本）
docker run -p 8080:8080 kk-codegen
```

生成结果：

```
generated/
├── main/java/com/xxx/
│   ├── controller/NovelInfoController.java   # Controller
│   ├── service/NovelInfoService.java         # Service 接口
│   ├── service/impl/NovelInfoServiceImpl.java
│   ├── mapper/NovelInfoMapper.java           # MyBatis-Plus Mapper
│   └── entity/NovelInfoDO.java               # DO（继承 BaseEntity）
├── main/resources/
│   └── mapper/NovelInfoMapper.xml
└── web/src/views/novel/NovelInfo.vue         # Vue3 + Element Plus 页面
```

## 📐 内置规范速览

### 主键

| 数据库 | 主键 | 生成方式 |
|--------|------|----------|
| PostgreSQL | `unique_id UUID` | 序列 `seq_<表名>` |
| Oracle | `unique_id VARCHAR2(50)` | 序列 `seq_<表名>` |
| MySQL | `unique_id VARCHAR(50)` | 应用层 ASSIGN_ID |

### 审计字段

```sql
create_time TIMESTAMPTZ DEFAULT NOW(),
update_time TIMESTAMPTZ DEFAULT NOW(),
create_id   UUID,   -- 创建人
create_name VARCHAR(100),
update_id   UUID,   -- 最后修改人
update_name VARCHAR(100),
delete_flag BOOLEAN DEFAULT FALSE,  -- 逻辑删除
delete_time TIMESTAMPTZ
```

### 三层命名

| 层 | 后缀 | 示例 |
|----|------|------|
| Controller | `VO` | `NovelVO` |
| App/Service | `DTO` | `NovelCreateDTO` |
| Core/Entity | `DO` | `NovelDO` |

## 🗺️ Roadmap

| 版本 | 内容 | 状态 |
|------|------|------|
| v0.1.0 | 核心引擎 MVP：PG 逆向 + DO 生成 | 开发中 |
| v0.2.0 | 模板库全量（三层 + XML + Vue）+ CLI | 规划 |
| v0.3.0 | Oracle / MySQL 方言 + 主从表 | 规划 |
| v1.0.0 | 测试完善 + 文档 + Web UI | 规划 |

## 🤝 贡献

欢迎 issue 与 PR。请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 📄 许可证

[MIT](LICENSE) © 2026 kk
