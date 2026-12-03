# GLOSSARY

DotNetAnalyzer 领域术语表（单一上下文；实现细节一律不进本文件）。多上下文化时按 docs/agents/domain.md 迁移为 GLOSSARY-MAP.md 布局。

## 上下文能力

- **ContextPack（上下文包）**：一次 MCP 调用返回的任务导向高密度代码上下文包；agent 拿到即可开工。
- **tier（档位）**：ContextPack 的预算档位，三档：concise / standard / deep。
- **seed（种子符号）**：使用者点名、排序加权围绕其展开的符号。
- **快路径（fast path）**：查询为单一符号名时，直达「定义源码 + 每条依赖行」的捷径。
- **Skeleton（骨架视图）**：按 scope 生成的编译器级签名视图，不含实现体。
- **entry（条目）**：Skeleton 中的单个符号条目。
- **信息密度（information density）**：每千字符可用事实数（usable facts per K chars）；可用事实 = 对完成基准任务有效的信息单元。

## 来源标注

- **source**：数据来源声明（graph=持久化图谱 / roslyn-realtime=实时分析）。
- **诚实交接（honest handoff）**：低置信度时在结果尾部如实声明不确定性并给出替代路径。