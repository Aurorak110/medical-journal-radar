---
name: medical-journal-radar
description: Use when the user wants to build a daily automated medical literature monitoring system. Generates daily journal radar reports with A/B/C classification, creates structured deep-reading cards (PICO, evidence appraisal, practice-changing judgment) for A-class papers, maintains a Markdown knowledge base and HTML dashboard, and integrates with Obsidian for long-term curation. Covers NEJM, Lancet, JAMA, BMJ, Nature Medicine, Blood, and specialty journals across internal medicine, surgery, pediatrics, O&G, hematology, pharmacology, critical care, and public health.
---

# Medical Journal Radar (医学期刊雷达)

## 核心目标

为临床医生建造一套**每日自动化的医学期刊学习系统**：

1. **每日筛选** → 从顶级期刊抓取新进展，按临床价值分类（A/B/C）
2. **深度精读** → A 类文章生成结构化精读卡（PICO、证据等级、改变实践判断）
3. **知识沉淀** → Markdown 知识库 + HTML 仪表板 + Obsidian 长期融合
4. **可持续学习** → 每周回顾、每月总结，支持专题关联和检索

---

## I. 核心工作流

### 阶段 1：搜集与初筛（Daily Sweep）

**输入源**（优先级排序）：

| 优先级 | 源 | 更新频率 | 备注 |
|--------|-----|---------|------|
| 1 | PubMed Recent Updates + Filters | Daily | 用 `((NEJM OR Lancet OR JAMA OR BMJ OR "Nature Medicine") AND ("last 1 day"))` |
| 2 | 期刊官方 RSS/Alert | Daily | Nature, Blood, Lancet specialty 等 |
| 3 | 医学数据库（UpToDate, DynaMed 更新标记） | Weekly | 如可获取 |
| 4 | Clinical Trials.gov 重大更新 | Weekly | 大型 RCT 或 FDA approval |
| 5 | 专业协会指南更新 | As needed | ACC/AHA, ASCO, NCCN 等 |

**去重与分类逻辑**：

```
For each candidate article:
  IF already in 02_A类精读/ OR 01_每日雷达/ (last 30 days)
    → Skip (duplicate)
  ELSE
    → Extract: PMC/DOI, Title, Authors, Abstract, Journal
    → Classify by: specialty, disease area, study type, population
    → Queue for scoring
```

### 阶段 2：评分与分级（Scoring Engine）

**100 分评分系统**（可配置权重）：

| 维度 | 满分 | 评分标准 |
|------|------|---------|
| **证据强度** | 30 | 大 RCT/MA +30; 小 RCT +25; 观察性 +15; 病例报告 +5 |
| **临床影响** | 25 | 改变诊断/治疗 +25; 优化方案 +18; 风险分层 +12; 机制 +5 |
| **新颖性** | 15 | 全新干预 +15; 新适应症 +12; 新人群 +8; 重复验证 +3 |
| **适用性** | 15 | 高收入国家通用 +15; 区域适用 +10; 专科限定 +5; 实验室 0 |
| **安全性** | 10 | 新安全信号 +10; 安全对比 +7; 无新数据 0 |
| **学习相关** | 5 | LMCHK 考纲 +5; 与既往冲突 +5; 一般 +2 |

**分级标准**：

```
IF score ≥ 80 → A 类（必须精读）
ELSE IF score ≥ 60 → B 类（值得浏览）
ELSE → C 类（存档观察）
```

### 阶段 3：A 类深读卡生成（Deep Reading Framework）

每篇 A 类文章必须回答以下 **8 大问题**：

1. 研究问题是什么？
2. PICO 是什么？
3. 随机和盲法是否可靠？
4. 主要终点是什么？
5. 统计方法是否匹配？
6. 结果是否有临床意义？
7. 安全性怎么看？
8. 这篇文章能改变临床实践吗？

### 阶段 4：日报生成（Daily Radar Report）

每日一份 `YYYY-MM-DD_医学期刊雷达.md`，包含：

- 📊 今日统计（A/B/C 数量）
- 🔴 A 类必读文章（含 1 句话结论 + 改变实践判断）
- 🟡 B 类浏览文章（按专科分组）
- 🟢 C 类存档文章（标题 + 分类 + 理由）
- 📚 今日建议精读顺序
- 🎓 需补充的背景知识
- 🔗 源文章与深读卡链接

### 阶段 5：知识库保存

```
医学期刊学习/
  01_每日雷达/YYYY-MM-DD_医学期刊雷达.md
  02_A类精读卡/YYYY-MM-DD_主题.md
  03_专题库/[内科/肾脏病.md]
  04_每周回顾/YYYY-Www_周回顾.md
  05_每月总结/YYYY-MM_月总结.md
  dashboard.html
```

---

## II. 自动化部署

### Windows 任务计划器

```powershell
# 每日 08:00 运行日报
$Action = New-ScheduledTaskAction -Execute "python" -Argument "daily_radar_job.py"
$Trigger = New-ScheduledTaskTrigger -Daily -At 08:00
Register-ScheduledTask -TaskName "医学期刊雷达_每日08点" -Action $Action -Trigger $Trigger
```

### 关键脚本

| 脚本 | 触发时间 | 功能 |
|------|---------|------|
| `daily_radar_job.py` | 每日 08:00 | 日报生成、深读卡框架 |
| `weekly_review_job.py` | 每周日 20:00 | 周回顾、Top 5 文章 |
| `monthly_summary_job.py` | 每月末 | 月总结、学习反思 |

---

## III. 与 LMCHK 的集成

每篇相关文章自动标记 `#LMCHK`，并链接到考纲条目：

```markdown
**LMCHK 相关**: 
- 考科: Internal Medicine - Renal Disease
- 考纲: CKD diagnosis and management
- 链接: [[LMCHK 内科 肾脏病]]
```

---

## IV. Obsidian 双向链接

```markdown
## 关联知识

**专科**: [[03_专题库/内科/肾脏病学]]
**相关疾病**: [[肾脏病 - CKD]], [[糖尿病肾脏病]]
**相关药物**: [[醛固酮拮抗剂]], [[SGLT2 抑制剂]]
**相关指南**: [[KDIGO 2024 CKD 指南]]
**后续跟踪**: 
  - [ ] Phase 3 试验结果 (预期 2027 年)
  - [ ] 本地实施指南更新
```

---

## V. 质量保证

### 评分系统防坑清单

- ⚠️ **统计显著 ≠ 临床显著** → 大样本微小差异降分 5-10
- ⚠️ **亚组分析猎枪** → 事后分析无校正降分 20
- ⚠️ **早期试验过度评价** → Phase 1/2 最高分 60
- ⚠️ **报告偏差** → 未预注册的研究标记风险

### 月度反馈循环

用户回答："这篇改变了你的诊疗吗？" → 优化权重配置

---

## VI. 长期维护

### 3 个月目标
- 日报自动化率 > 90%
- A 类文章 200+ 篇
- LMCHK 相关文章 100+ 篇

### 6 个月目标
- 发布 3-5 篇专科综述
- Obsidian 知识库完整度 > 80%

### 持续迭代
- 每月调整评分权重（基于反馈）
- 每季度清理 C 类过期数据
- 每半年发布系统性知识梳理

---

## 核心信念

**把医学期刊信息流变成可复习、可筛选、可积累的临床论文学习系统。**

这不是一个"新闻速报"工具，而是一个**知识转化系统**——帮你把每月 1000+ 篇期刊文章，凝聚成 10-20 篇真正改变诊疗实践的"必读"。

---

**最后更新**: 2026-05-15  
**技能状态**: Active Development
