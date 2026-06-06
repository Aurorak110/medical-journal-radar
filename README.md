# Medical Journal Radar (医学期刊雷达)

一套**每日自动化的医学期刊学习系统**，为临床医生和研究生精选全球顶级医学期刊的最新进展，按临床价值分类（A/B/C），生成结构化精读卡，并沉淀到个人知识库。

## 🎯 核心功能

- **每日自动检索** - 从 NEJM, Lancet, JAMA, BMJ, Nature Medicine, Blood 等顶级期刊抓取最新文章
- **智能评分与分级** - 100 分制评分系统，自动分类为 A（必读）/ B（浏览）/ C（观察）
- **深度精读框架** - 8 大问题结构化分析（PICO、证据质量、改变实践判断）
- **知识库沉淀** - Markdown 知识库 + HTML 交互式仪表板
- **Obsidian 融合** - 双向链接、自动同步、知识图谱可视化
- **自动化工作流** - Windows 任务计划器 + Python 脚本，无需手工干预

## 📊 系统架构

```
PubMed API → Fetch (24h)
    ↓
Deduplication & Classification
    ↓
Scoring Engine (100-point, dynamic weights)
    ↓
A/B/C Triage
    ↓
AI-Assisted Deepread Card Generation (70%)
    ↓
Human Review (30%)
    ↓
Markdown Knowledge Base + HTML Dashboard
    ↓
Obsidian Vault (auto-sync via git)
    ↓
GitHub Backup + Version Control
```

## 🚀 快速开始

### 前置要求
- Python 3.8+
- Git
- Windows (for Task Scheduler) / Linux (for Cron)
- Obsidian (optional but recommended)
- PubMed API Key (free, 1 request/sec)

### 安装步骤

1. **克隆仓库**
```bash
git clone https://github.com/YOUR_USERNAME/medical-journal-radar.git
cd medical-journal-radar
```

2. **创建虚拟环境并安装依赖**
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
# 或
venv\Scripts\activate  # Windows

pip install -r requirements.txt
```

3. **配置环境变量**
```bash
# 复制配置模板
cp .env.example .env

# 编辑 .env，填入：
# PUBMED_API_KEY=your_key_here
# GITHUB_TOKEN=your_token_here (optional, for auto-commit)
# OBSIDIAN_VAULT_PATH=C:\Users\YOUR_NAME\Documents\Obsidian Vault
```

4. **初始化本地知识库**
```bash
python scripts/init_knowledge_base.py
```

5. **运行首次日报（测试）**
```bash
python scripts/daily_radar_job.py --test
```

### Windows 自动化设置

使用 PowerShell 注册任务计划器：

```powershell
# 打开 PowerShell as Administrator

# 每日 08:00 运行日报
$TaskName = "医学期刊雷达_每日08点"
$TaskPath = "\医学期刊学习\"
$ScriptPath = "C:\Users\admin\Documents\medical-journal-radar\scripts\daily_radar_job.py"
$PythonPath = "C:\Users\admin\Documents\medical-journal-radar\venv\Scripts\python.exe"

$Action = New-ScheduledTaskAction `
    -Execute $PythonPath `
    -Argument $ScriptPath `
    -WorkingDirectory "C:\Users\admin\Documents\medical-journal-radar"

$Trigger = New-ScheduledTaskTrigger -Daily -At 08:00

$Settings = New-ScheduledTaskSettingsSet `
    -AllowStartIfOnBatteries `
    -DontStopIfGoingOnBatteries `
    -StartWhenAvailable `
    -RunOnlyIfNetworkAvailable

Register-ScheduledTask `
    -TaskName $TaskName `
    -TaskPath $TaskPath `
    -Action $Action `
    -Trigger $Trigger `
    -Settings $Settings `
    -RunLevel Highest
```

## 📁 项目结构

```
medical-journal-radar/
│
├── README.md                              # 本文件
├── SKILL.md                               # 完整技术规范
├── IMPROVEMENT.md                         # 改进清单与 bug 修复
├── LICENSE                                # MIT License
├── requirements.txt                       # Python 依赖
├── .env.example                           # 环境变量模板
├── .gitignore                             # Git 忽略规则
├── _config.yml                            # 全局配置文件
│
├── scripts/
│   ├── daily_radar_job.py                 # 每日 08:00 运行
│   ├── weekly_review_job.py               # 每周日 20:00 运行
│   ├── monthly_summary_job.py             # 每月末运行
│   ├── scoring_engine.py                  # 评分引擎（含 bug 修复）
│   ├── deepread_card_generator.py         # 深读卡生成器
│   ├── ai_deepread_generator.py           # AI 辅助生成（可选）
│   ├── pubmed_fetcher.py                  # PubMed API 封装
│   ├── deduplicator.py                    # 去重逻辑
│   ├── markdown_builder.py                # Markdown 日报生成
│   ├── html_builder.py                    # HTML Dashboard 生成
│   ├── obsidian_linker.py                 # Obsidian 链接生成
│   ├── feedback_loop.py                   # 权重反馈优化（Q3）
│   └── init_knowledge_base.py             # 初始化脚本
│
├── config/
│   ├── scoring_weights.json               # 评分权重配置
│   ├── journal_list.json                  # 期刊列表与关键词
│   ├── lmchk_mapping.json                 # LMCHK 考纲映射
│   └── specialty_taxonomy.json            # 专科分类表
│
├── data/
│   ├── knowledge_base/                    # Markdown 知识库（推荐同步 Obsidian）
│   │   ├── 01_每日雷达/
│   │   ├── 02_A类精读卡/
│   │   ├── 03_专题库/
│   │   ├── 04_每周回顾/
│   │   ├── 05_每月总结/
│   │   ├── 06_临床应用追踪/
│   │   └── 07_学习进度/
│   └── cache/                             # 缓存（去重、API 响应）
│
├── web/
│   ├── dashboard.html                     # HTML 仪表板
│   ├── dashboard.jsx                      # React 组件（可选升级）
│   └── styles/
│       └── dashboard.css
│
├── docs/
│   ├── setup-guide.md                     # 详细安装指南
│   ├── workflow.md                        # 工作流说明
│   ├── troubleshooting.md                 # 常见问题
│   └── api-reference.md                   # API 文档
│
└── tests/
    ├── test_scoring_engine.py
    ├── test_deduplicator.py
    └── test_deepread_generator.py
```

## 🔧 核心特性

### 1. 智能评分系统

**100 分制**，包含 6 个维度：
- 证据强度 (30 分) - RCT > 观察性 > 个案报告
- 临床影响 (25 分) - 改变诊疗决策的程度
- 新颖性 (15 分) - 新干预、新适应症
- 适用性 (15 分) - 在你的医疗体系中可行性
- 安全性相关 (10 分) - 新安全信号的重要性
- 学习相关性 (5 分) - 与 LMCHK/PhD 考纲的关联

**动态权重**：
- 新药研究：evidence ↑35%, safety ↑15%
- 基础科学：novelty ↑25%, learning ↑25%
- 观察性研究：applicability ↑20%

**时间衰减**：
- 指南：5 年内无衰减，之后 -2%/年
- 大型 RCT (N>1000)：3 年无衰减，3-5 年 -5%，>5 年 -15%
- 小样本研究：1 年内无衰减，1-3 年 -10%/年

### 2. 深度精读框架 (8 大问题)

每篇 A 类文章必须回答：
1. 研究问题是什么？
2. PICO 是什么？
3. 随机和盲法是否可靠？
4. 主要终点是什么？
5. 统计方法是否匹配？
6. 结果是否有临床意义？
7. 安全性怎么看？
8. 这篇文章能改变临床实践吗？

### 3. 改变实践的 4 阶梯判断

- **等级 1**：立即改变（强证据 + 显著利益 + 安全 + 成本可控）
- **等级 2**：条件性改变（证据有限、需后续验证、实施有难度）
- **等级 3**：参考价值（早期研究、机制研究）
- **等级 4**：存档观察（低证据或方向相反）

## 📈 预期效果

### 3 个月目标
- ✅ 日报生成自动化率 > 90%
- ✅ A 类文章积累 200+ 篇（月均 60+）
- ✅ 改变实践的文章 ≥ 10 篇
- ✅ LMCHK 备考相关文章 ≥ 100 篇

### 6 个月目标
- ✅ 发布 3-5 篇专科综述
- ✅ Obsidian 知识库双向链接完整度 > 80%
- ✅ 用户反馈一致性 > 0.7

## 🐛 已修复的 Bug（vs 原始设计）

| Bug | 修复方案 |
|-----|--------|
| 重复检测缺失 | DOI/PMID/Fuzzy 三层去重 |
| 自动化不完整 | Cron + Python + 任务计划器 |
| 时间衰减缺失 | 按文章类型动态衰减曲线 |
| 亚组分析陷阱 | 自动检查预注册 + 多重比较校正 |
| 权重刻板 | 按 study_type 动态调整权重 |

详见 [IMPROVEMENT.md](IMPROVEMENT.md)

## 📚 文档

- **[SKILL.md](SKILL.md)** - 完整技术规范（含工作流、配置、集成）
- **[IMPROVEMENT.md](IMPROVEMENT.md)** - 改进清单与 bug 修复详解
- **[docs/setup-guide.md](docs/setup-guide.md)** - 详细安装与配置指南
- **[docs/workflow.md](docs/workflow.md)** - 日常工作流说明
- **[docs/troubleshooting.md](docs/troubleshooting.md)** - 常见问题与解决方案

## 🔗 集成工具

- **Obsidian** - 知识库管理与双向链接
- **Claude API** - AI 辅助深读卡生成（可选）
- **GitHub** - 版本控制与备份
- **Windows Task Scheduler** / **Cron** - 自动化调度

## 🤝 贡献

欢迎反馈与改进建议！

**反馈优先级**：
1. "这篇 A 类文章真的改变了你的诊疗吗？" → 影响权重优化
2. 缺失的期刊或关键词
3. 特定专科的评分调整

## 📞 支持

- 📖 查看 [文档](docs/)
- 🐛 提交 [Issue](https://github.com/YOUR_USERNAME/medical-journal-radar/issues)
- 💬 讨论 [Discussions](https://github.com/YOUR_USERNAME/medical-journal-radar/discussions)

## 📄 许可

MIT License - 详见 [LICENSE](LICENSE)

## 👩‍⚕️ 致谢

该项目为临床医生和研究生设计，旨在将医学期刊的信息流变成可复习、可积累、可转化的临床知识系统。

---

**建议阅读顺序**：

1. 本 README（项目概览）
2. [SKILL.md](SKILL.md)（完整功能规范）
3. [IMPROVEMENT.md](IMPROVEMENT.md)（改进细节）
4. [docs/setup-guide.md](docs/setup-guide.md)（安装配置）
5. 运行 `python scripts/daily_radar_job.py --test`（测试）

**预计投入时间**：
- Phase 1 (Bug fix + 自动化脚本): 20-30 小时
- Phase 2 (Obsidian 集成 + Dashboard): 25-35 小时
- Phase 3 (AI 辅助 + 反馈循环): 15-20 小时

**预期回报**：每月节省 50+ 小时手工筛选时间，知识转化率提升 3-5 倍。

---

**最后更新**: 2026-05-15  
**维护者**: Rosie  
**状态**: Active Development (Phase 1)
