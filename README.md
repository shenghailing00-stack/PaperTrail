# PaperTrail

**Find your way through the literature.** 

PaperTrail 是一个基于 Python 的科研文献探索与管理工具。
当你读到一篇感兴趣的论文，想了解它建立在哪些研究之上、后来又有哪些研究引用了它，或者不知道下一篇论文该读什么时，PaperTrail 可以帮你梳理这些关系。
只需要提供 1–3 篇起始论文，PaperTrail 就能通过 Semantic Scholar Academic Graph API 获取相关文献，构建可交互的引用关系图，帮助你发现值得进一步阅读的论文，并建立自己的文献阅读库。

![PaperTrail 首页](docs/images/ui-00-home.jpg)

---

## 核心特性

- **论文检索：**支持通过 DOI、arXiv ID、Semantic Scholar ID 或论文标题查找论文。
- **文献探索：**从起始论文出发，查找其参考文献以及引用它的后续研究，了解一个研究方向的前后脉络。
- **引用关系可视化：**通过交互式网络图直观展示论文之间的引用关系，点击节点即可查看论文详情及原文链接。
- **相关论文推荐：**将前期工作与后续研究分开展示，根据论文与起始论文的关联程度进行排序，并提供排序依据。
- **文献统计：**对当前获取的文献及其引用关系进行统计，辅助了解研究脉络。
- **个人阅读库：**收藏感兴趣的论文，设置阅读优先级，管理后续阅读计划，并支持导出。
- **本地缓存：**减少重复的 API 请求，支持缓存有效期内的数据复用。

![引用网络与候选论文界面](docs/images/ui-03-candidates.jpg)

---

## 设计理念

- 希望让文献探索变得更加直观、有条理。
相比直接面对大量搜索结果，从几篇已知论文出发，沿着真实的引用关系展开阅读，或许是了解一个陌生研究方向更自然的方式。

---

## 快速开始

### 1. 环境安装（Windows / Python 3.11+）

在仓库根目录使用 PowerShell 执行（无需激活虚拟环境或修改执行策略）：

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

核心依赖精简：仅依赖 `requests`、`networkx`、`streamlit`、`plotly`（测试依赖 `pytest`），数据库使用 Python 内置 `sqlite3`。

### 2. 启动图形界面与离线演示

```powershell
.\.venv\Scripts\python.exe -B -m streamlit run streamlit_app.py
```

在浏览器打开 `http://127.0.0.1:8501`（默认仅监听本机，已关闭统计上传）。点击首页 **「试用演示」** 即可零网络、零 API Key 体验完整流程。

> 更新代码后请在运行服务的终端按 `Ctrl + C` 重启，再刷新浏览器。详细界面操作见 **[软件使用说明书](docs/USER_MANUAL.md)**。

### 3. 配置 Semantic Scholar API Key（仅联网采集需要）

离线演示与打开已有本地样本均**无需联网、无需 Key**。如需使用「新建采集」，请先在 [Semantic Scholar API 门户](https://www.semanticscholar.org/product/api#api-key-form) 申请 Key，再写入当前用户的环境变量（输入时自动隐藏）：

```powershell
$s = Read-Host '粘贴 S2 API Key' -AsSecureString; [Environment]::SetEnvironmentVariable('SEMANTIC_SCHOLAR_API_KEY', [Runtime.InteropServices.Marshal]::PtrToStringBSTR([Runtime.InteropServices.Marshal]::SecureStringToBSTR($s)).Trim(), 'User'); Remove-Variable s
```

设置完成后请**关闭并重新打开所有终端窗口**。程序仅从 `SEMANTIC_SCHOLAR_API_KEY` 环境变量读取密钥，绝不写入日志或代码。Semantic Scholar 规定 Key 闲置约 60 天可能被静默移除（表现为全员 HTTP 429）。

---

## 命令行工具（CLI）

所有分析命令均为严格只读且不联网；仅 `collect.py` 的在线模式发起 API 请求：

```powershell
# 联网采集（2 篇种子，全局被引预算 150，参考文献上限 10000，最多 30 次 HTTP 尝试）
.\.venv\Scripts\python.exe -B scripts/collect.py DOI:10.3390/s17122762 ARXIV:2211.12498 --db output/my-sample.db --citation-budget 150 --reference-cap 10000 --page-size 100 --request-budget 30

# 使用内置离线夹具采集演示库（不联网）
.\.venv\Scripts\python.exe -B scripts/collect.py ARXIV:0000.00001 ARXIV:0000.00002 --offline-fixture tests/fixtures/s2_collection.json --db output/demo.db --page-size 2

# 只读查看已保存样本概况
.\.venv\Scripts\python.exe -B scripts/collect.py --db output/my-sample.db --show-run 1

# 只读有向图分析（支持 --json）
.\.venv\Scripts\python.exe -B scripts/analyze.py --db output/my-sample.db --run-id 1

# 候选发现、筛选与统计（默认按被种子引用数排序；看后续研究可指定 --sort-by cites_seed_count）
.\.venv\Scripts\python.exe -B scripts/discover.py --db output/my-sample.db --run-id 1 --sort-by cites_seed_count --top 20
```

---

## 项目架构

项目按单向依赖严格分离采集、存储、分析与展示层：

```text
PaperTrail/
├── streamlit_app.py              # Streamlit 启动入口
├── src/papertrail/
│   ├── api.py                    # Semantic Scholar HTTP 客户端、RequestBudget、重试退避与脱敏
│   ├── collector.py              # 1–3 篇种子单层分页采集、配额均分与 7 天缓存续传
│   ├── store.py                  # SQLite 样本库、run_items 归属隔离与 ?mode=ro 只读快照
│   ├── analysis.py               # 只读加载与严格校验，构建 NetworkX 有向图（citing -> cited）
│   ├── discovery.py              # 双类别候选发现、AND/OR 组合筛选、并列排名与全样本统计
│   ├── library.py                # 独立个人阅读库（output/library.db，与演示库严格隔离）
│   ├── ui_service.py             # 防重复提交状态机、批量 Plotly 构图缓存与安全导出转义
│   ├── ui.py / ui_library.py     # Streamlit 交互界面与个人阅读库面板
│   └── cli.py / analysis_cli.py / discovery_cli.py
├── scripts/                      # collect.py / analyze.py / discover.py / benchmark_ui_graph.py
├── tests/                        # 7 个测试模块（396 项纯离线自动化测试）与离线夹具
└── docs/USER_MANUAL.md           # 完整图形界面与 CLI 使用手册
```

---

## 离线测试与性能基准

所有自动化测试使用离线夹具与 HTTP Mock，不访问外网、不消耗配额：

```powershell
$env:PYTHONDONTWRITEBYTECODE="1"
.\.venv\Scripts\python.exe -m pytest -q -p no:cacheprovider
```

- **实测结果（Python 3.11.7）：** `396 passed`（覆盖 API 编码/重试/脱敏、采集分页/缓存、SQLite `?mode=ro` 只读隔离、NetworkX 有向图校验、并列与 `None != 0` 排序、Streamlit `AppTest` 状态机、个人阅读库及防注入导出）。
- **构图性能基准（`scripts/benchmark_ui_graph.py`）：** 通过批量构建 Plotly `annotations`/`shapes` 与单视图缓存，100 节点（293 边）构图中位耗时由 `27.55s` 降至 **`0.088s`（314×）**，200 节点（593 边）由 `119.67s` 降至 **`0.277s`（431×）**。

---

## 数据局限与声明

- **单层星型偏差：** 仅扩展种子周围一层，候选论文之间的引用边大多未采集；局部度数不能直接等同于学术影响力。
- **截断与时间偏向：** `citations` 接口按从新到旧返回，按预算截断（`bounded`）的样本偏向近期论文（可能包含期刊 online-first 的次年年份）；按 API 返回顺序截断不代表“最重要的 N 篇”。
- **外部接口限流：** Semantic Scholar 免费接口在高峰期可能间歇性返回 HTTP 429；系统采用 2.0 秒最小间隔、有界重试与 7 天本地缓存续传，并在报告中记录 `attempt_status_counts`。
- **数据来源与许可：** 文献元数据来自 [Semantic Scholar Academic Graph API](https://www.semanticscholar.org/product/api)，使用与再分发须遵守其官方条款；本仓库不提交个人 API Key、本地数据库或真实原始 API 响应。

## 相关文档

- **[软件使用说明书（完整图文指南）](docs/USER_MANUAL.md)**
- **[项目范围与设计规格](docs/PROJECT_BRIEF.md)**
