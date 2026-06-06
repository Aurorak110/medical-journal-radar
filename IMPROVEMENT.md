# Medical Journal Radar - 改进清单

## I. 架构级 Bug 修复

### Bug #1: 重复检测机制缺失 🔴 Critical
**原问题**: 
- 同一篇论文在 medRxiv → NEJM 发表时被重复收录
- 预印本与正式出版版本无法去重

**改进方案**:
- ✅ 三层去重（DOI > PMID > Fuzzy title match）
- ✅ 记录所有版本但仅在主发表时作为 A 类
- ✅ `deduplicate_articles()` 函数自动化

**实现**: `/scripts/scoring_engine.py` 第 45-80 行

---

### Bug #2: 时间衰减模型缺失 🟠 High
**原问题**:
- 2020 年的大型 RCT 与 2026 年的同评分，临床实际不符
- 指南与小样本研究的衰减速率应不同

**改进方案**:
- ✅ 按文章类型定制衰减曲线
  - 指南: 5 年内无衰减，之后 -2%/年
  - 大型 RCT (N>1000): 3 年内无衰减，3-5 年 -5%，>5 年 -15%
  - 小样本研究: 1 年内无衰减，1-3 年 -10%/年
- ✅ `apply_temporal_decay()` 自动计算

**实现**: `/scripts/scoring_engine.py` 第 100-135 行

---

### Bug #3: 亚组分析的假阳性陷阱 🟠 High
**原问题**:
- 无法识别事后亚组分析，容易高估效应
- 多重比较未校正的亚组结果被过度解读

**改进方案**:
- ✅ 检查亚组分析是否预注册
- ✅ 无预注册 + p<0.05 的亚组 → 减分 20
- ✅ 多重比较（>5 个）无校正 → 减分 25
- ✅ `penalize_unregistered_subgroup_analysis()` 自动执行

**实现**: `/scripts/scoring_engine.py` 第 150-180 行

---

### Bug #4: 权重刻板，忽视文章类型差异 🟡 Medium
**原问题**:
- 新药 RCT 与基础科学研究用同一权重（evidence_strength: 30）
- 结果：新药研究过高分，基础科学（对 PhD 申请者）被贬低

**改进方案**:
- ✅ 按 `study_type` 动态调整权重
  - `drug_studies`: evidence ↑35%, safety ↑15%
  - `basic_science`: novelty ↑25%, learning ↑25%
  - `observational`: applicability ↑20%
- ✅ `apply_dynamic_weights()` 函数自动应用

**实现**: `/scripts/scoring_engine.py` 第 210-250 行

---

## II. 工程与自动化缺陷

### 缺陷 #1: 完全手工流程 🔴 Critical
**原问题**:
- "每天检索"需要手工登录 PubMed、手工筛选
- "深读卡生成"需要完全手工写 Markdown
- 无法真正实现"每日自动化"

**改进方案**:
- ✅ `daily_radar_job.py`: 08:00 自动执行
  - 自动 PubMed 检索（24h 窗口，500 结果）
  - 自动去重、分类、评分
  - 自动生成深读卡框架
  - 自动更新 HTML dashboard
  - 自动 Obsidian git commit + push
- ✅ `weekly_review_job.py`: 每周日 20:00 执行
- ✅ Windows 任务计划器集成（无需 cron）

**实现**: `/scripts/daily_radar_job.py`, `weekly_review_job.py`

---

### 缺陷 #2: 数据存储不规范 🟡 Medium
**原问题**:
- YAML 元数据格式可能不一致
- 评分历史无法追踪（修改后无法对比）
- 无版本控制

**改进方案**:
- ✅ 强制深读卡 YAML 格式（Templater 插件生成）
- ✅ 每篇文章保存 `article_history.json`（评分变化、备注）
- ✅ Git 自动版本控制（每日 21:00 commit）
- ✅ 目录结构规范化（见第 VI 部分）

**实现**: `/scripts/deepread_card_generator.py`, obsidian-git 配置

---

### 缺陷 #3: 评分引擎无质量反馈 🟢 Low
**原问题**:
- 评分权重年年相同，无根据实际反馈调整
- 无法学习"这篇文章真的改变了我的诊疗吗？"

**改进方案**:
- ✅ 月度反馈收集表（Google Form / Notion）
- ✅ 记录"改变实践"的 A 类文章实际转化率
- ✅ 若转化率 <30%，自动降低该类型权重
- ✅ 每季度重新校准权重

**实现**: `/scripts/feedback_loop.py`（可选，Q3 优先级）

---

## III. 实施优先级与时间表

### Phase 1: 基础（立即，1-2 周）
- ✅ Implement bug fixes #1-4（scoring_engine.py）
- ✅ Deploy daily_radar_job.py + Windows task scheduler
- ✅ Basic Markdown 日报格式定型
- **工作量**: 20-30 小时

### Phase 2: 工程化（本月，2-3 周）
- ✅ deepread_card_generator.py（框架 + YAML 自动填充）
- ✅ HTML dashboard 基础版（React）
- ✅ Obsidian vault 配置 + obsidian-git 集成
- ✅ 周回顾脚本
- **工作量**: 25-35 小时

### Phase 3: 智能化（Q2 末 - Q3 初，1 个月）
- ✅ AI 辅助深读卡生成（Claude API）
- ✅ 月度回顾脚本
- ✅ Feedback 机制 & 权重自适应
- **工作量**: 15-20 小时

### Phase 4: 优化（Q3，持续）
- ✅ Dashboard 升级为完整交互式应用
- ✅ UpToDate 集成（如可获取）
- ✅ 发布 5-10 篇专科综述
- **工作量**: 10-20 小时/月

---

## IV. 成功指标（KPI）

### 3 个月目标
- [ ] 日报生成自动化率 > 90%
- [ ] A 类文章月均 >60 篇（9 个月积累 500+ 高质文章）
- [ ] 改变实践的文章 >10 篇（目标：每月 3+ 篇）
- [ ] LMCHK 备考相关文章 >100 篇

### 6 个月目标
- [ ] 发布 3-5 篇专科综述（知识梳理 + 文献汇总）
- [ ] Obsidian 知识库双向链接完整度 > 80%
- [ ] 用户反馈一致性 > 0.7（修改权重后 A/B/C 分布更符合预期）

---

**创建日期**: 2026-05-15  
**作者**: Claude  
**状态**: Ready for implementation
