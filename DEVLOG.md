# DEVLOG — XDF Toolkits

> 变更时间线，**只追加不回改**。每条：日期 + 改了什么 + **为什么**。
> 面向"人肉可读的历史决策"；面向用户的 Release 说明由流水线自动生成，此处不重复。

---

## 2026-12-08 · 请假学员跳过反馈生成

- `src/xdf/tools.ts`：`generate_daily_feedback` 写回循环开头查 `attendance` 表，学员该课次状态为「请假」时不调 LLM，直接写固定文案「学员请假，无反馈」，结果标 `skipped_due_to_absence: true`；查不到出勤记录或非请假走原流程。
- **为什么**：请假学员原本照样会被生成正常反馈；定案写固定文案而非纯跳过，避免 pending 计数永远算它没写、下次重撞。数据库可信（attendance 由 base 从 Feedback 文件 `[x] 请假` checkbox 解析），不做 md fallback；固定文案硬编码不做设置项。
- **验证**：WSL 构建通过；部署测试库 `XDF_Vault_Test`（构建 01:57 版），老师真机实测通过（请假学员得固定文案且未触发 LLM，其他学员照常生成）。
- 关联：PENDING D 组「出勤感知跳过」候选条目随之销项；分支拓扑说明——改动先落在 `feat/absence-skip-feedback`（基于 G 组分支），再 cherry-pick 为 `feat/absence-skip-clean` 落 main，未把 G 组未验证工作带进 main。

---

## 2026-11-08 · v0.1.19 发布准备

- 用户确认提交、推送并发布补丁版；同步 `package.json`、`manifest.json` 与 `versions.json` 至 0.1.19，最低 Obsidian 版本仍为 1.11.0。
- **为什么**：交付本次日常反馈工具说明调整；同时包含此前已提交但尚未随 v0.1.18 发布的仓库改动（包括 `get_db_schema`）。
- **验证**：版本更新后 WSL `pnpm run build` 退出码 0。发布由推送 `v0.1.19` 标签触发既有 CI，实际发布结果以流水线和 Release 为准。

---

## 2026-11-08 · 日常反馈工具说明调整（未发布）

- `src/xdf/tools.ts`：`generate_daily_feedback` description 删除「锁死去AI味提示」，保留生成与写入说明，补充调用前通过其他查询工具确认课程反馈情况及是否需要反馈、部分课程无需反馈的提醒。
- **为什么**：避免调用方把缺少反馈直接当作应当生成反馈；本次只改工具说明，不改生成逻辑，也不新增程序级强制拦截。
- **验证**：WSL `pnpm run build` 退出码 0；只读 QA 确认源码差异仅 description 一行，无运行逻辑或无关行变更。未在 Obsidian 中实测调用方行为，未提交、未发布。验收后关闭本次 PENDING 条目；架构未变，无需更新 ARCHITECTURE。

---

## 2026-11-06 · 文档口径再收紧（未改 src、未发布）

- `get_db_schema` 改为「源码已实现，Release `v0.1.18` 不含」。不再写会随一次提交立刻失效的「仅未提交」。
- ARCHITECTURE 保留 Base ≥ 1.5.1、`.xdf/xdf.db`、pnpm 与 `dist/` 三件套。A9 仍是：忽略 npm 锁已完成，`packageManager` 未完成。
- 明确真实库的日期格式、出勤枚举、一对一关联尚未核实。QA 的静态检查与内存测试不等于这三项已证实。
- **为什么**：上一轮文档把发布差异和未核实的数据取值写得过满。
- **未验证**：本条没有新测试，也不引用未在本仓复跑的测试结果。真实库日期、出勤枚举、一对一关联仍未核实。
- 同日可见 `versions.json` 补了 `0.1.16`、`0.1.17`、`0.1.18`。这只是文件差，没有 Obsidian 安装器实测。

---

## 2026-11-06 · 文档与源码对齐（未改 src、未发布）

- README / ARCHITECTURE：库文件名由错误的 `.xdf/xdb.db` 改为 `.xdf/xdf.db`；最低依赖明确为 Base ≥ 1.5.1；开发命令改为 pnpm，产物改为 `dist/` 三件套。
- `get_db_schema` 保留为本地未提交能力，并标明不在 HEAD `v0.1.18`。
- PENDING A9 拆开：忽略 npm 锁文件已完成；补 `packageManager` 仍未做。
- **为什么**：文档把库名、包管理器和产物路径写错后，会让调用方和构建步骤对不上源码。
- **未验证**：没有重跑构建或 MCP 调用。QA 尚未验收 Toolkits。

---

## 2026-11-05 · query_db 提示补全 + 新增 get_db_schema

- `src/xdf/tools.ts`：`query_db` 描述从「十个表名」扩成速查——关键表列名、`lessons.date` 的 ISO 格式（用 `substr(date,1,10)` 比日期）、`kind=class|vip`、`status=active|archived`、出勤中文枚举、`checked/submitted` 0/1、`course_types` 为 JSON 串、JOIN 关系、不支持 `?` 占位符。`sql` 参数说明补「单条只读，值直接内联」。
- 新增工具 `get_db_schema`（`table` 可选）：内部走 `sqlite_master` + `PRAGMA table_info`，返回表名、列名/类型/主键/非空与建表语句；表名先过标识符白名单再拼 PRAGMA。对外工具数 27 → **28**。
- **为什么**：agent 知道有哪些表，但列名/取值/日期格式全靠猜，跨表查询要试错多轮。L1 补高频坑，L2 让它需要时自查完整结构；`query_db` 的白名单仍只放 SELECT/WITH/EXPLAIN，不因新工具放宽。

---

## 2026-11-04 · 查询侧对齐 schema v3（十表 + 学员画像）

- `src/xdf/tools.ts`：`query_db` 描述由「七表」改为「十表」，补 `attendance` / `homework` / `student_profile`；新增 `loadStudentProfiles` / `profileOf`，`list_all_students` 每行追加 `school` / `english_level` / `target_score` / `exam_date` / `exam_score`（无画像时统一 `null`，字段形状稳定）。
- `src/xdf/db.ts`：`MIN_BASE_VERSION` `1.4.14` → `1.5.1`（1.5.1 / schema v3 才有 `student_profile`），报错文案同步说明原因。
- **为什么**：duowei 学员表已全量入库（xdf-base v1.5.1），但 MCP 之前看不到学校/程度/目标分，AI 只能靠手写 SQL；描述里的表清单也早已过期，会误导模型。画像查询包了 try/catch 兜底，即使库未重建也不会拖垮名单主体。

---

## 2026-11-04 · 临时禁用建档/建课工具（模板与 xdf-base 分叉）

- `src/xdf/tools.ts`：`TOOL_DEFS` 拆成 `ALL_TOOL_DEFS`（31 个）+ `DISABLED_TOOLS` 过滤后导出，对外暴露 27 个；`callTool` 入口对禁用工具直接返回可读错误（防老客户端缓存工具列表后仍能调进来）。
- 禁用范围：`create_class` / `create_one_on_one` / `create_class_lesson` / `create_one_on_one_lesson`。`create_test_feedback` 保留。
- **为什么**：这 4 个工具仍在用 2026-11-03 之前的硬编码模板——档案页写旧 md 九列表格、不生成 `{班号}学员表.duowei`、班课 Feedback 缺「🎯 学员状态面板」与 `^att-N`/`^hw-N` 锚、课程索引链接缺 `📖`（会让 `update_archive_index` 判重失效）。继续可用会产出与脚本不一致的档案，先下架。
- 对齐方案见 [PENDING.md](./PENDING.md) A0：直接复用 base 释放的 `00.SYSTEM/xdf_base/scripts/assets/ArchiveUtils.js`（CommonJS，可 `new Function` 求值），拿 `buildArchiveBody` / `buildClassFeedback` / `buildNav` / `buildIndexLink` / `buildRosterDuoweiDoc`，不再复制模板与 12 字段 schema。

---

## 2026-10-28 · A1 收尾：xdf-base 版本闸（≥1.4.14）

- `src/xdf/db.ts`：`resolveQuery` 读取 base 的 `manifest.version`，新增 `MIN_BASE_VERSION = "1.4.14"` 与三位比较的 `versionLess`；`query()` 遇低版本 base 抛可读报错（"旧版 api.db 仍开放写入口，只读无保障，请升级"），`available()` 同步判版本。`query_db` 现有文本校验（去尾分号 + 多语句拒绝 + SELECT/WITH/EXPLAIN 首词白名单）**保留**作双保险。
- **为什么**：A1（query_db 假只读）的根治在 base v1.4.14——api.db 门面删 exec/rebuild + 连接默认 `PRAGMA query_only=ON` 引擎级硬闸（见 base DEVLOG 同日条目）。本插件依赖该保护，低版本 base 下只读承诺不成立，必须在入口拒用。实测证实 CTE-DML（`WITH ... DELETE RETURNING`）在 SQLite 语法层即被拒、prepare 路径不执行分号堆叠的第二条语句——文本白名单因此不是唯一防线而是纵深防御，错误信息比引擎原生报错对用户/AI 更可读。

## 2026-10-24 · 安全整改批次一

- `src/mcp/httpServer.ts`：token 校验改 `crypto.timingSafeEqual` 恒定时间比较；SSE 连接登记 + `closeAllConnections`（修 stop() 挂起，2 秒兜底）；`version` 改由构造参数传入（取 manifest.version）。
- `src/main.ts`：API Key 迁入 Obsidian SecretStorage（旧明文配置自动迁移），设置页剥离密钥明文；bindLan 且无 token 时拒绝启动服务。
- 新增 `src/xdf/validateArgs.ts` 轻量入参校验，`callTool` 入口统一校验；lesson 传日期入参改为明确报错；write_checkbox 保留 CRLF；query_db limit 文档统一 200；`createVipArchive` 改 `writeIfNotExists` 防覆盖档案；LLM `max_tokens` 兜底 8000。
- manifest `minAppVersion` 提至 1.11.0；设置页新增「复制连接凭证 / 重新生成 token」。
- **为什么**：工具把教学数据经 HTTP 暴露给外部 agent，属敏感面；先堵「一眼就能被滥用」的问题（明文密钥、token 时序泄露、入参裸奔），修法全部走最小改动。

## 2026-10-24 · 构建产物统一落盘 dist

- `esbuild.config.mjs` 产出从根目录 `main.js` 改为 `dist/main.js`，manifest.json 与 styles.css 一并复制进 dist；`release.yml` 的 `ARTIFACT_DIR` 同步改 `dist`；`.gitignore` 补 `dist/`、`main.js`，删除历史根目录 main.js。
- **为什么**：系统内其他插件（base / ClassTracker / gateway）产物均落 dist，tookits 是例外；统一后产物路径只有一种答案，release 收取目录不再特判。

## 2026-10-24 · CORS 删除回滚（事故记录）

- 上批安全整改误删 httpServer.ts 入口的 CORS 头与 OPTIONS 分支（净减 3 行），导致 AI Chatbot 插件页（`app://obsidian.md` 源）fetch 本服务全部被预检拦截而断连，已原样恢复并加注释。
- **为什么**：Obsidian 内插件互连也是浏览器语境——带 Authorization 等自定义头的请求必先发预检，而预检不带 Authorization，故 CORS 应答必须位于 token 校验之前。教训：删代码前先确认每处行为谁在依赖。

## 2026-10-17 · 清理历史裸 tag `0.1.5`

- 删除裸 tag `0.1.5` 及其 Release（非流水线产物，属旧 `tag-version-prefix: ""` 时代的遗留），仓库 tag 自此全部为 `v*`。
- **为什么**：流水线只由 `v*` 触发，裸 tag 不触发构建；且非 `v` 前缀会搅乱「取最新 tag」类脚本的排序。

## 2026-10-17 · 抽取 LLM 传输层为 `src/model.ts`

- 新建 `src/model.ts`：文本 / 视觉两套独立 provider（`resolveTextProvider` / `resolveVisionProvider`）→ 统一 `chatRequest` → `chatText` / `chatVision`。
- 删除 `src/xdf/tools.ts` 的 `chatComplete` 与 `src/settings.ts` 的 `chatJson`，调用点（日常反馈生成、设置页测试连接 / 提取语气）改用 `chatText`。
- 设置页新增「视觉模型」独立配置组（Base URL / API Key / 模型名），测试连接用 1×1 PNG 走 `chatVision`。
- **为什么**：原先两处 LLM 调用实现重复、只改一处会漂移；视觉能力需要独立供应商配置。传输层收口后，超时/`max_tokens`/`response_format` 只需在 `model.ts` 一处演进。

## 2026-10-16 · 统一发布流水线

- 新增 `.github/workflows/release.yml`：推送 `v*` tag 触发，校验 `package.json` / `manifest.json` / tag 三者版本一致后构建并发布，release notes 自动生成。
- **为什么**：统一发布口径，避免手搓 Release 与版本不一致。

## 2026-10-16 · 文档与测试资产

- `PENDING` 补充「代码审查整改计划（2026-10-04）」。
- 纳入 `test-grader/` 测试脚本与 prompts，忽略本地测试数据。

## 2026-09-14 · v0.1.13 / v0.1.14 Tool Schema 规范化

- 补全所有工具参数的 description，修正 `dates` 参数类型（string → string|array）。
- **为什么**：外部 agent 反馈 `target` 无描述、`dates` 类型写错导致试错。

## 2026-09-11 ~ 09-13 · 语气与索引体验

- v0.1.9：语气设置重构、测试连接按钮、端口冲突自动处理。
- v0.1.11 / v0.1.12：语气预设组 + Subject 注入 + 称呼加姓名；称呼说明细化、禁止第二人称、要求第三人称。
- 改用 `requestUrl` 替代 `fetch`（解决 CORS）。
- v0.1.8 / v0.1.9（索引）：档案页课程索引链接补全 nav 文件名；统一课程索引显示格式、去掉课型分隔符；新课型插入时删除原分隔符、块自身带 `---`。

## 2026-09-03 ~ 09-09 · 移植与建档

- 2026-09-03：把 XDF MCP 工具移植进 Obsidian HTTP 插件（首个可用版本）；通过 `_xdfBase.getDBApi` 绑定 xdf-base，恢复原始档案模板。
- 2026-09-04：对齐 Python MCP 逻辑，修复 4 个核心问题（v0.1.5）；反馈按 `md_utils` 完整学员块生成，禁止空名单班课建课（v0.1.4）；v0.1.6 统一 description 格式并加入 `references/` 上游目录。
- 2026-09-09：v0.1.7 frontmatter links 补全 nav 文件路径。
