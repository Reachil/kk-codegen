# AGENT.md — kk-codegen

> 本文件是 Hermes 在此项目工作时的强制上下文。任何代码干预前必须先读本文件。

## 项目定位

**企业级 Spring Boot 代码生成器**——从数据库表结构一键生成符合生产规范的 Java 三层代码（DO/DTO/VO + Mapper + Service + Controller）与 Vue3 页面，支持 PostgreSQL / Oracle / MySQL 三方言。

**核心目的（勿忘）**：通过真实活跃的开源项目申请 **JetBrains OSS 免费授权**（路径 C）。审核关注：GitHub 活跃度（持续 commit）、项目存在时长、真实使用。**保持每周 2-3 次 commit，空壳/停更会导致授权申请失败。**

## 关键事实

| 项 | 值 |
|---|---|
| 仓库 | https://github.com/Reachil/kk-codegen（Public, MIT） |
| 开发机 | VM218 `/root/kk-codegen/`（sshfs 挂载 `/mnt/vm218/root/kk-codegen/`） |
| 技术栈 | Java 8 + Spring Boot 2.7.18 + MyBatis-Plus 3.5.5 + FreeMarker 2.3.32 |
| 构建 | `mvn -B -ntp clean verify`（CI 验证 JDK 8/11 双版本） |
| GitHub 凭据 | PAT: VM218 `/root/.github_token`（chmod 600）；SSH key `novel-vm` 已注册 |
| 当前状态 | W1 基建完成：`48b1584`+`980cdbc` 已推送，CI 双绿 |

## 目录结构

```
kk-codegen/
├── pom.xml                  # 父 pom：com.kk:kk-codegen:0.1.0-SNAPSHOT
├── kk-codegen-core/         # 核心引擎（元数据模型/方言/渲染）— 未开始
│   ├── meta/                # TableMeta / ColumnMeta
│   ├── dialect/             # PostgreSQLDialect / OracleDialect / MySqlDialect
│   ├── generator/           # 生成编排器
│   └── template/            # FreeMarker 模板加载
├── kk-codegen-cli/          # CLI 入口（spring-boot-maven-plugin）— 未开始
├── kk-codegen-web/          # Web UI（Vue3 + Element Plus）— 规划中
└── kk-codegen-templates/    # 模板库（DO/DTO/VO/Mapper/Service/Controller/Vue）— 规划中
```

## 技术约束（铁律）

1. **Java 8 语法**：禁 `var`、`Map.of()`、`List.of()`、`readAllBytes()`
2. **生成代码遵循 kk 规范**（加载技能 `kk-database-standards`）：
   - 主键 `unique_id` String + `@TableId(ASSIGN_ID)`（**禁止 Long 主键**）
   - 审计字段 create_id/create_name/update_id/update_name + 逻辑删除 delete_flag
   - 三层命名：Controller 用 VO / Service 用 DTO / Entity 用 DO
   - PG + Oracle 双方言：Oracle 用 `MODIFY_*` 审计、`VARCHAR2`、无 delete_time
3. **不复制 kk-framework 源码**（公开仓库必须干净），只借鉴规范思想重新实现
4. git 提交者：`kk <Reachil@users.noreply.github.com>`

## 12 周养项目时间线

| 阶段 | 内容 | 交付 |
|---|---|---|
| W1-2 | 核心引擎 MVP | 连 PG 逆向表结构 + 生成 DO |
| W3-4 | 模板库全量 + CLI | DO/DTO/VO/Mapper/Service/Controller + XML + 示例 |
| W5-6 | Oracle/MySQL 方言 + 主从表 | 三方言 + 主从表支持 |
| W7-8 | 测试 + 文档 + v1.0.0 | 首个 Release |
| W9-12 | Web UI、示例项目、issue 维护 | 持续活跃 |
| W13 | **申请 JetBrains OSS 授权** | 全家桶免费 |

## 开发流程（VM218）

```bash
# 编辑：本机工具直接改 /mnt/vm218/root/kk-codegen/（sshfs）
# 验证构建：
sshpass -f /root/.hermes/.vm_pass ssh root@10.3.20.218 \
  'cd /root/kk-codegen && mvn -B -ntp clean verify'
# 提交推送：
sshpass -f /root/.hermes/.vm_pass ssh root@10.3.20.218 \
  'cd /root/kk-codegen && git add -A && git commit -m "<conventional>" && git push'
# 查 CI：
# GET https://api.github.com/repos/Reachil/kk-codegen/actions/runs（PAT 认证）
```

## 已知坑

- GitHub API 建仓用 **JSON body**（form 编码 → 400）；SSH key 不能建仓只能 push
- VM218 路径一律 `/mnt/vm218/` 前缀（本机 `/root/` 是 Hermes 容器，勿混）
- sshfs 上 ripgrep 静默漏扫 → 内容搜索用 `grep -rn`（VM 侧）
- 构建验证以 VM 侧 `mvn` 输出为准，不凭 sshfs 读到的文件下结论
