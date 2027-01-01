# NewLife.Presto 版本更新记录

## v1.0.2027.0101 (2027-01-01)

### Bug 修复
- **[fix] NativeAOT 下的泛型取值**：`GetFieldValue<T>` 改为按泛型参数直接转换，避免 net8+ 裁剪分析器无法识别列类型变量导致 NativeAOT 运行期失败；元数据取值补齐 `DynamicallyAccessedMembers` 标注并说明抑制理由，保持零 IL 告警。

### 测试与质量
- **AOT 冒烟覆盖读取链路**：新增假 HTTP 处理器驱动的解析、类型转换、各 `GetXxx` 取值与 `GetSchemaTable` 元数据场景，无需真实数据库即可离线运行；AotSmoke 开启程序集签名并由驱动授予 InternalsVisibleTo。
- **参数成员覆盖**：补齐 `PrestoParameter` 的 `IsNullable`、`Size`、`Precision`、`Scale`、`SourceColumnNullMapping`、`SourceVersion` 测试，维持行覆盖率 100% 门禁。
- **EF6 构建适配**：移除 EF6 工程内与 NewLife.Core 12.2.2027.101 本地化源生成器重复的 `ModuleInitializerAttribute` 手写垫片，net45/net461 恢复 0 警告 0 错误，词表注册由生成器静态构造完成。

### 构建与兼容
- **三包同版本发布**：驱动 `NewLife.Presto`、`NewLife.Presto.EntityFrameworkCore` 与 `NewLife.Presto.EntityFramework` 继续保持 1.0 小版本，公开 API 无破坏性变更。
- **EF Core 依赖线更新**：net8.0 升至 8.0.34、net10.0 升至 10.0.16、net11.0 升至 11.0.1；net6.0 保持最新正式版 6.0.36。

### 文档与协作
- **文档同步**：同步多语言 README 与 NuGet 包说明，更新生态版图、架构设计中的 AOT 支持边界与功能清单测试基线。

### 依赖更新
- **NewLife.Core 12.2.2027.101**：由 `12.1.2026.1201` 升级为最新正式版；Microsoft.SourceLink.GitHub 11.0.101、Microsoft.EntityFrameworkCore.Relational 8.0.34/10.0.16/11.0.1（对应 net8.0/net10.0/net11.0）升级至最新正式版，Trino.Ado 2.0.1（性能测试）升级并同步显示标识；EntityFramework 6.5.2、Microsoft.EntityFrameworkCore.Relational 6.0.36（net6.0）、NewLife.UnitTest 1.2.2026.1201、Microsoft.NET.Test.Sdk 18.13.0、xunit 2.9.3、xunit.runner.visualstudio 4.0.2、coverlet.collector 10.1.1、NReco.PrestoAdo 1.1.0、Trino.Client.ADO/CSharp 1.0.11 已是最新正式版。

---

## v1.0.2026.1201 (2026-12-01)

### 首个正式版本
- **三个 NuGet 包**：`NewLife.Presto` 驱动、`NewLife.Presto.EntityFrameworkCore` 与 `NewLife.Presto.EntityFramework` 只读提供程序同版本发布
- **零第三方依赖**：只依赖 `NewLife.Core`，纯 C# 实现 PrestoDB 与 Trino 的 HTTP REST v1 客户端协议
- **多目标框架**：驱动覆盖 net45 ~ net11，EF Core 提供程序覆盖 net6/net8/net10/net11，EF6 提供程序覆盖 net45/net461

### 协议与查询
- **语句提交与轮询**：`POST /v1/statement` 提交后按 `nextUri` 推进状态机；状态按字符串解析，服务端新增状态不会导致失败
- **瞬态错误重试**：429/502/503/504 按 `Retry-After` 或指数退避加抖动重试；语句提交本身不重试，避免重复执行
- **按页消费结果**：结果分页及时消费，内存占用与结果规模解耦
- **错误映射**：errorCode、sqlState、failureInfo 与查询 ID 完整保留，映射为对应的 ADO.NET 异常类型
- **取消与超时**：取消通过 `DELETE nextUri` 通知服务端，超时按建连、单次请求、整体三级控制
- **响应压缩**：gzip/deflate 自动解压，默认不请求压缩以降低延迟，广域网可显式开启
- **Spooling 分段下载**：Trino 466+ 支持 `Spooling=true` 请求未压缩 JSON 分段并从对象存储下载

### ADO.NET 查询层
- **完整命令入口**：`ExecuteReader`/`ExecuteScalar`/`ExecuteNonQuery` 及异步版本，`CommandBehavior` 支持 SchemaOnly/SingleRow/CloseConnection/SequentialAccess
- **`@name` 参数替换**：跳过字符串、标识符与注释，缺失参数提前报错
- **类型映射**：布尔、整数、decimal、date/time/timestamp（含时区）、interval、UUID、IP、二进制全覆盖
- **复杂类型**：array/map/row 默认返回原始 JSON 文本，`ComplexTypes=Structured` 按类型签名解析为数组与字典
- **DbBatch**：.NET 6+ 批量命令顺序提交并汇总行数，取消可传播到整个批次
- **数据源与适配器**：.NET 8+ 提供 `PrestoDataSource`，只读 `PrestoDataAdapter` 可填充 `DataTable`

### 连接与认证
- **连接字符串别名**：`Host`/`Server`/`Data Source`、`Catalog`/`Database`、`Schema`/`Owner` 统一归一化
- **双协议头**：默认 `X-Presto-*`，`Protocol=Trino` 或 `TrinoHeaders=true` 切换到 Trino
- **认证方式**：基础认证、JWT/Bearer（支持令牌刷新回调）、OAuth2 客户端凭据（令牌自动缓存并提前刷新）、自定义网关请求头
- **TLS 与代理**：默认严格校验证书，私有 CA 需显式放宽并告警；支持反向代理与自定义路径
- **连接复用**：同一端点复用 `HttpClient`；默认不探测服务端，`TestConnection` 才请求 `/v1/info`

### 元数据与诊断
- **GetSchema**：MetaDataCollections、Tables、Columns、DataTypes、Catalogs、Schemas
- **反向工程**：类型、可空、序号与排序信息完整，满足 XCode 反向工程需要
- **查询诊断 API**：`GetQueries`/`GetQueryInfo`/`GetNodes` 只读查询与节点信息
- **链路追踪**：OpenTelemetry `ActivitySource("NewLife.Presto")`
- **敏感信息脱敏**：连接串与响应内容在日志中截断

### ORM 集成
- **EF Core 提供程序**：`UsePresto`/`AddPresto` 注册；双引号标识符、`OFFSET` 位于 `LIMIT` 之前；13 种存储类型映射与字符串、数学、日期函数翻译
- **EF6 提供程序**：`DbConfiguration` 注册与清单；支持投影、过滤、排序、分页、去重、连接、分组与联合
- **只读边界**：写入、事务与迁移统一拒绝并给出明确异常
- **XCode 集成**：`DbProviderFactory` 注册，新驱动优先、旧驱动兜底

### 多语言
- **33 种运行时语言**：编译期源生成词表，未知语言回退英文，AOT 安全
- **11 种 README 语言**：脚本生成与门禁校验，避免文档与实现漂移
- **元数据本地化**：驱动标题与描述支持按语言翻译

### 性能
- **短查询往返**：取消改为非阻塞、终态查询不再发 DELETE，Trino 35.8→12.5 ms、PrestoDB 36.2→22.2 ms
- **响应流式解析**：.NET 6+ 使用 `Utf8JsonReader` 与池化缓冲，标量查询分配 141→28 KB
- **扁平行存储**：单页数据存入连续数组按需展开，扫描分配 0.95→0.49 MB；单页扁平上限提升到 26 万单元格
- **数值与时间直转**：decimal、date、timestamp 从 UTF-8 字节直接转换，15000 行 36.0→24.1 ms
- **规模验证**：百万行扫描 557 ms、71 MB 峰值，8 路并发 244 次/秒

### 工程质量
- **574 项核心单元测试**：行覆盖 100%、分支覆盖 95.34%
- **真库集成测试**：Trino 476 与 PrestoDB 0.300，未配置连接串时自动跳过
- **NativeAOT**：`AotSmoke` 覆盖 7 个场景，net8+ 零 IL 告警
- **CI 与发布**：多平台测试矩阵、覆盖率门禁、多语言门禁、OIDC 受信发布与测试版流水线

---
