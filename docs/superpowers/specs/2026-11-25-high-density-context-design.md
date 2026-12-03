# DotNetAnalyzer 高密度代码上下文设计
（ContextPack · Skeleton · 存量瘦身 · 安装与 agent 接入 · 密度度量）

> **For agentic workers**: 本文档是 wayfinder 地图 [#4 高密度代码上下文](https://github.com/CartapenaBark/DotNetAnalyzer/issues/4) 的终点交付物，由 10 张决策票结论汇编而成（2026-11-25 定稿）。实现遵循 docs/development-workflow.md 的 TDD 流程；编码规范见 docs/CODING_STANDARDS.md。

**Goal:** 让 DotNetAnalyzer 为 agent 提供信息密度更大的代码上下文：新增 ContextPack 与 Skeleton 两个高密度上下文 MCP 工具；对存量 80 个 MCP 工具做输出瘦身与信封统一；重做安装与 agent 接入体验；以可度量的密度指标验收。

**决策来源:** 地图 #4 Decisions so far（票 #5/#6/#7/#8/#10/#11/#12/#13/#14/#9）；四份调研笔记（分支 research/mcp-tool-output-inventory、research/codegraph-context-internals、research/industry-context-compression、research/agent-install-distribution，笔记位于 docs/superpowers/research/）。

**衔接:** docs/superpowers/specs/2026-05-27-codegraph-integration-design.md（SQLite 图谱，当前零实现）是可选数据底座；本设计全部能力必须**无图谱可运行**（Roslyn 实时），数据来源以 `source` 字段透明标注。图谱落地后查询自动提速，不改变任何接口形态。

---

## 0. 术语（已同步落盘根 GLOSSARY.md）

| 术语 | 定义 |
|------|------|
| ContextPack | 一次 MCP 调用返回的任务导向高密度代码上下文包 |
| tier | ContextPack 的预算档位：concise / standard / deep |
| seed | 维护者点名、排序加权围绕其展开的符号 |
| 快路径 | 查询为单一符号名时直达「定义源码+每条依赖行」 |
| Skeleton | 按 scope 生成的编译器级签名骨架视图，不含实现体 |
| entry | Skeleton 中的单个符号条目 |
| 信息密度 | 每千字符可用事实数（usable facts per K chars），见 §5 |

---

## 1. ContextPack — `graph_context`

### 1.1 工具签名

```
graph_context(
  query: string,          // 任务描述或符号名（必填）
  seeds?: string[],       // 点名符号，排序个性化加权
  tier?: "concise"|"standard"|"deep",   // 默认 standard
  format?: "json"|"markdown"            // 默认 json
)
```

`query` 为单一符号名时自动走**快路径**：直接返回定义源码 + 每一条依赖行，长度跟使用走、不跟预算走。

### 1.2 预算（字符，不引 tokenizer）

| tier | 预算 | 适用 |
|------|------|------|
| concise | 4,000 | 快速定位 |
| standard（默认） | 12,000 | 常规任务 |
| deep | 24,000 | 大范围影响面（压在宿主内联 ~25K 上限安全线内） |

### 1.3 返回信封（与 §3 统一信封合流）

```json
{
  "success": true,
  "query": "…", "tier": "standard",
  "budget": { "requested": 12000, "used": 9876, "unit": "chars" },
  "source": "graph|roslyn-realtime",
  "dedup": { "skipped": 3 },
  "items": [
    { "kind": "Method", "name": "…", "container": "…",
      "signature": "…", "docSummary": "…",
      "location": { "file": "…", "startLine": 0 },
      "score": 0.0, "code": "…", "edges": { "callers": 0, "callees": 0 } }
  ],
  "footer": "低置信度时如实声明（诚实交接）"
}
```

### 1.4 选择与排序（移植自 codegraph，见 research/codegraph-context-internals）

- 打分修正：测试文件 ×0.3、核心目录 +25、多词共现 ×(1+0.5n)、精确命中常见词 ×0.3（点名标识符保分）、低置信度输出诚实 footer。
- kind 权重表：callable=1.0 / 成员=0.5 / 参数=0.15；弱 kind 无使用边压 0.08。
- 字节分配：weight=score×worth×spine×2；相对悬崖 top×15% → 零源码只留指针；MIN_CHARS=700 保底 + 按权重比例分；MAX_SHARE=0.7（点名文件豁免）；整文件规则（预留买到 60% 即买整文件，15% 响应级共享池付超支）；渲染期 carry-forward。
- 多样性 cap：图扩展层级 maxNodes/4、每入口 maxNodes/入口数、每文件 20%、非生产文件 15%。
- 乘法惩罚：generated ×0.3、test ×0.5。
- seeds 存在时按 Aider personalization 思路加权（chat 文件高权重思路 → seeds 邻域高权重）。

### 1.5 搜索通道（Roslyn 四通道，FTS 通道待图谱落地补）

精确名匹配 → 定义前缀 → 驼峰边界匹配 + 分段词表（C# 不拆 camelCase，物化分段词表桥接）→ 同文件共位提升。通道合并取 max。

### 1.6 多态骨架化

≥3 个实现者的超类型且 off-spine → 骨架化为签名行；C# partial 类先做跨文件归并再骨架化（Roslyn 强项，codegraph 的遗留障碍在本设计不存在）。

### 1.7 跨调用去重（v1 内建）

常驻 MCP 进程内存缓存已发 span + 内容指纹（非 mtime）；指纹变化全量重发；<8 行不换指针；完全已持有的文件只发 header+指针不占槽。

### 1.8 降级（功能等价、来源透明）

无图谱（当前常态）：Roslyn 实时出**全功能**结果（`CallGraphBuilder` 现成，秒级延迟），`source:"roslyn-realtime"` 如实标注 + hint 建议 `dotnet-analyzer init`；**不做功能阉割式降级**。

---

## 2. Skeleton — `graph_skeleton`

### 2.1 工具签名

```
graph_skeleton(
  scope: "symbol"|"file"|"namespace"|"project",  // 默认 file
  target: string,           // 按 scope 解释
  budget?: number,          // 字符
  after?: string,           // 翻页游标
  format?: "markdown"|"json"   // 默认 markdown
)
```

### 2.2 条目字段（固定集，无开关）

name, kind, modifiers（static/abstract/virtual/override/async/sealed）, accessibility, 泛型参数与约束, signature（编译器级完整签名——Aider 历史教训：签名层必须用编译器精度）, docSummary（XML summary 截 120 字符）, attributes（名字+关键参数）；类型条目加 baseTypes + memberCount；保留 file+startLine。**private 成员默认隐藏、只显示计数。**

### 2.3 输出形态

payload 默认 **Markdown**（签名行树形列表，零转义膨胀），外层统一 JSON 信封 `{success, data, meta{entryCount, truncated, budget}}`；`format:"json"` 供程序化消费。

### 2.4 组织与排序（确定性结构序，不做相关性排序）

namespace 树形缩进 → 类型按 kind 分组（classes/interfaces/enums/records/delegates）→ 组内字母序；头部一行 stats（`N types, M members, ~X chars`）。

### 2.5 预算与截断

默认 file=8,000 / namespace=12,000 / project=16,000 chars；可见性优先截断（public > protected/internal > private 计数）；截断处输出 `… +N more symbols (truncated)` + `after` 游标翻页。

### 2.6 实现依赖

独立于图谱，实时遍历 Roslyn 符号树；与 ContextPack 共享签名/docSummary 提取层（`ExtractXmlSummary`、`GetSymbolInfo` 现成，SymbolTools.cs）；无降级问题。

---

## 3. 存量工具瘦身（80 个工具，随 2.0.0 发布）

### 3.1 口径

工具数口径 **80**（22 个工具类，develop@361de7e）；README/api-guide 的 93 为旧口径，随本设计实施一并更正。

### 3.2 统一信封（前置，一切瘦身的地基）

全部工具收敛为唯一形态：

```json
{ "success": true, "data": {}, "error": null,
  "meta": { "tool": "…", "durationMs": 0, "counts": {}, "truncated": false, "hint": null } }
```

（现状 4 种信封形态并存，见 research/mcp-tool-output-inventory §信封。）

### 3.3 默认紧凑

`JsonOptions.Default.WriteIndented=false`（实测省 20-40% 体积）；`pretty=true` 参数供人读场景 opt-in。

### 3.4 P0 巨型内联全文 → 落盘+路径+摘要

适用（>4,000 chars 阈值触发）：decompile_assembly（现 50 万字符上限）、using 清理三件套（整文件回传）、generate_documentation、两份质量报告、SARIF 直出（两工具）、get_syntax_tree（maxDepth=100 全树）。行为：写系统临时目录 → 信封返回绝对路径 + 头部摘要（前 20 行/统计）→ agent 用 Read 按需取全文。

### 3.5 P1 大列表分页

15+ 无上限工具（get_diagnostics、find_references、get_api_surface、analyze_il、detect_code_smells、Desktop 五件套、scan_dependencies_health 等）统一：`top`（默认 20，最大 200）+ `offset` 游标 + `meta.counts`（总数/过滤后数）；`find_references` 每条引用默认不带整行源码（location + ≤80 字符短上下文，`includeSource=true` 显式要）。

### 3.6 重叠收敛（80 → 约 72）

≥5 对功能重叠（scan_nuget_vulnerabilities ⊂ scan_dependencies_health；analyze_di_registration ⊇ find_missing_di_registrations；check_architecture_rules ≈ evaluate_architecture；get_definition_and_references 与 find_references 两套引用查找；quantify_technical_debt ≈ generate_quality_report；依赖分析被 3 个工具重复跑）——保留超集工具，砍其余；get_definition_and_references 并入 find_references 路径。

### 3.7 版本策略

统一信封 + 默认紧凑为破坏性变更，**随 2.0.0 一步到位**，CHANGELOG 明示；不做 1.x 双轨渐进（避免第 5 种信封形态）。

### 3.8 可推广样板（实现参照）

RefactoringTools 100 字符截断 + validation 计数化（RefactoringTools.cs:206-231）；AnalyzeChangeImpact `directImpacts.Take(10)`（MonitoringTools.cs:155）。

---

## 4. 安装与 agent 接入

1. **单一主入口**：README 唯一推荐 = 插件市场两步（`/plugin marketplace add CartapenaBark/DotNetAnalyzer` → `/plugin install`）；`dotnet tool install --global` 降为「手动档」章节。
2. **一行接入**：README 给 `claude mcp add dotnet-analyzer -- dotnet-analyzer mcp serve`；CLI 新增 `mcp register [--scope user|project]`。
3. **启动检测**：MCP 启动时检测 `dotnet-analyzer` 缺失 → 明确报错 + 可复制的安装命令（消灭静默失败）。
4. **官方 MCP Registry 登记**：server.json + NuGet 包所有权验证（registry.modelcontextprotocol.io，preview）。
5. **CI 校验**：`claude plugin validate` + marketplace 清单校验纳入 CI。
6. **命名统一**：marketplace entry、插件名、命令前缀统一 `dotnet-analyzer`（弃 netan 三态）。
7. **版本单一来源**：构建时从 CLI csproj 同步 plugin.json；verify-mcp.sh 排障文案修正；README 新增升级章节（`dotnet tool update --global` + `/plugin update`）。
8. **打包**：维持单包跨平台（.NET global tool AnyCPU）；插件自包含（AOT 多平台二进制）为 v2 候选，待可行性调研。

---

## 5. 信息密度度量与验收

### 5.1 四类指标

1. **体积**：单次调用返回字符数（近似 token ≈ chars/4）；压缩率按工具组统计。
2. **密度（核心）**：usable facts / K chars——可用事实 = 对完成基准任务有效的信息单元；评审判定有效/冗余。
3. **端到端轮次**：完成基准任务的调用次数 × 每次返回字符总量。
4. **保真**：关键符号漏检率；诚实性（source/degraded/hint 抽查零违例）。

### 5.2 基准任务集（5 个，仓内真实场景）

修一个 bug（含定位调用方）｜ 新增一个方法 ｜ 理解一条调用链 ｜ 找死代码 ｜ 评估改动爆炸半径。**基线在 2.0 分支动工前用 v1.7.0 采集，瘦身后同任务复测。**

### 5.3 验收基准

| 对象 | 基准 |
|------|------|
| P0 工具 | 单次内联 ≤4,000 chars（超即落盘） |
| P1 工具 | 默认 top=20 内联 ≤8,000 chars |
| 全局紧凑 | 平均体积降 ≥20% |
| ContextPack | standard ≤12,000 chars；端到端上下文较基线省 ≥50%；漏检率 ≤10% |
| Skeleton | file ≤8,000 chars；大文件场景较直接读文件省 ≥60% |
| 诚实性 | 抽查 20 次 source/degraded/hint 零违例 |

度量脚本化：CLI `graph measure` 子命令输出指标（实现期交付）。

---

## 6. 实施顺序建议

1. 统一 BaseTool 信封（前置）
2. 全局默认紧凑 + pretty opt-in
3. P0 落盘+路径+摘要（6 类工具）
4. P1 top/offset 分页（15+ 工具）
5. 重叠收敛（80→约 72）
6. `graph_skeleton`（无图谱依赖，先行可交付）
7. `graph_context`（含排序数学移植与快路径）
8. 安装接入五件套（register/检测/Registry/validate/命名与版本同步）
9. `graph measure` + 基线复测
10. CLI 直查模式：`dotnet-analyzer graph context …` / `graph skeleton …` 同步暴露为 CLI 子命令（循 05-27 spec §10 先例，F1 待定项收口）

每步体积变化纳入 §5 指标对比。

---

## 7. 遗留与后续

- **普通 issue（已另开）**：桩/假数据工具处置（CodeActionsTools 三件套、SimplifyGraph 空实现等）；get_document_list filter 疑似运算符优先级 bug（AdvancedQueryTools.cs:298）。
- **文档更正**：README/api-guide 工具数 93→80（随实施）。
- **雾区（后续 effort）**：图谱落地后 ContextPack 毫秒级加速；插件自包含 AOT 可行性调研；ILSpy 反编译输出是否纳入上下文来源；真 token 计数（tokenizer 选型）。
- **落盘注意**：本机全局 ~/.gitignore 的 `superpowers/` 规则会忽略本目录，提交前请给仓库 .gitignore 加 `!docs/superpowers/` 例外。

---

**版本**: v0.1（wayfinder 地图 #4 定稿）
**日期**: 2026-11-25