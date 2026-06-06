# Medical Journal Radar - 快速开始指南

## 5 分钟快速上手

### 1️⃣ 克隆仓库
```bash
git clone https://github.com/YOUR_USERNAME/medical-journal-radar.git
cd medical-journal-radar
```

### 2️⃣ 配置环境
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/Mac
python3 -m venv venv
source venv/bin/activate
```

### 3️⃣ 安装依赖
```bash
pip install -r requirements.txt
```

### 4️⃣ 配置 .env
```bash
# 复制环境变量模板
cp .env.example .env

# 编辑 .env，填入：
# - PUBMED_API_KEY (从 https://www.ncbi.nlm.nih.gov/account/ 获取)
# - CLAUDE_API_KEY (可选，用于 AI 辅助)
# - 本地路径配置
```

### 5️⃣ 测试运行
```bash
python scripts/daily_radar_job.py --test
```

✅ 如果看到 `✅ Daily radar generated` 的日志，说明配置成功！

---

## 🚀 完整安装（15 分钟）

### Step 1: 本地知识库初始化

```bash
python scripts/init_knowledge_base.py
```

这将创建以下目录结构：
```
C:\Users\admin\Documents\codex\医学期刊学习\
  ├── 01_每日雷达/
  ├── 02_A类精读卡/
  ├── 03_专题库/
  ├── 04_每周回顾/
  ├── 05_每月总结/
  └── dashboard.html
```

### Step 2: Obsidian 集成（可选）

如果你使用 Obsidian：

1. 打开 Obsidian，创建新 Vault 或打开既有 Vault
2. 指向知识库目录：`C:\Users\admin\Documents\codex\医学期刊学习`
3. 安装插件：
   - **Obsidian Git**: 自动同步（可选）
   - **Dataview**: 动态查询
   - **Templater**: 自动填充模板
   - **Tag Wrangler**: 管理标签

### Step 3: Windows 任务计划器自动化

**方式 A: PowerShell（推荐）**

打开 PowerShell as Administrator，运行：

```powershell
$TaskPath = "\医学期刊学习\"
$PythonPath = "C:\Users\admin\Documents\medical-journal-radar\venv\Scripts\python.exe"
$ScriptPath = "C:\Users\admin\Documents\medical-journal-radar\scripts\daily_radar_job.py"

# 每日 08:00 运行日报
$Action = New-ScheduledTaskAction `
    -Execute $PythonPath `
    -Argument $ScriptPath

$Trigger = New-ScheduledTaskTrigger -Daily -At 08:00

$Settings = New-ScheduledTaskSettingsSet `
    -AllowStartIfOnBatteries `
    -DontStopIfGoingOnBatteries `
    -StartWhenAvailable

Register-ScheduledTask `
    -TaskName "医学期刊雷达_每日08点" `
    -TaskPath $TaskPath `
    -Action $Action `
    -Trigger $Trigger `
    -Settings $Settings `
    -RunLevel Highest

Write-Host "✅ Task registered successfully!"
```

**方式 B: GUI（图形界面）**

1. 按 `Win + R`，输入 `taskschd.msc`，打开任务计划器
2. 右侧 → "创建基本任务"
3. 名称：`医学期刊雷达_每日08点`
4. 触发器 → 每日，时间 08:00
5. 操作 → 启动程序 → 选择 Python 可执行文件 + 脚本路径
6. 确认

---

## 📖 第一次运行

### 首次日报生成

```bash
# 测试模式（不会保存到磁盘）
python scripts/daily_radar_job.py --test --verbose

# 实际运行（会生成文件）
python scripts/daily_radar_job.py
```

### 预期输出

```
[INFO] Medical Journal Radar - Daily Job Started
[INFO] Fetching articles from PubMed...
[INFO] Found 523 candidate articles
[INFO] Deduplication: 23 duplicates removed
[INFO] Scoring: 500 articles scored
[INFO] Classification: A=2, B=7, C=491
[INFO] Generating deepread cards for A-class...
[INFO] Building dashboard...
[INFO] ✅ Daily radar generated: 500 articles, 2 A-class cards

[Files Generated]
- 01_每日雷达/2026-05-15_医学期刊雷达.md
- 02_A类精读卡/2026-05-15_肾脏保护_新型醛固酮拮抗剂.md
- 02_A类精读卡/2026-05-15_肿瘤免疫_TIGIT抑制剂.md
- dashboard.html (updated)
```

---

## 🔧 常见配置

### 更改评分权重

编辑 `_config.yml`:

```yaml
scoring:
  dynamic_weights_config:
    drug_studies:
      evidence_strength: 0.35    # ← 修改这里
      clinical_impact: 0.28
      safety_relevant: 0.15
```

然后重启脚本。

### 添加新的期刊源

编辑 `_config.yml`:

```yaml
pubmed:
  keywords:
    - journal: "\"Nature\" OR \"Nature Immunology\""
      priority: 1
    - journal: "\"你的期刊名\""      # ← 添加新期刊
      priority: 2
```

### 修改自动化时间

编辑 `_config.yml`:

```yaml
automation:
  daily_job_time: "09:00"    # 改为 9 点
  weekly_job_time: "19:00"   # 改为下午 7 点
```

---

## 🐛 常见问题

### Q1: PubMed API 连接超时？

**A**: 
- 检查网络连接
- 如在中国大陆，配置代理（在 .env 中设置 `HTTP_PROXY`)
- 增加超时时间：编辑 `_config.yml` 中的 `pubmed_fetch_timeout`

### Q2: 运行后没有看到日报文件？

**A**: 
- 检查 `DATA_ROOT` 路径是否正确（在 .env 中）
- 运行 `python scripts/daily_radar_job.py --verbose` 查看详细日志
- 检查 `logs/` 目录中的错误日志

### Q3: Obsidian 中的链接无法打开？

**A**: 
- 确保 Obsidian Vault 路径与 .env 中的 `OBSIDIAN_VAULT_PATH` 一致
- 确保知识库文件已生成（检查 `01_每日雷达/`, `02_A类精读卡/` 目录）

### Q4: GitHub 自动推送失败？

**A**: 
- 检查 `GITHUB_TOKEN` 是否有效（需要 `repo` 权限）
- 运行 `git config user.name` 和 `git config user.email` 验证 Git 配置

### Q5: 任务计划器中的任务没有执行？

**A**: 
- 在任务计划器中右键点击任务 → "运行"，查看错误信息
- 确认 Python 路径正确：`venv\Scripts\python.exe`
- 检查任务是否被禁用（在"属性" → "常规"中查看）

---

## 📊 查看你的第一份雷达报告

生成日报后，打开：

```
C:\Users\admin\Documents\codex\医学期刊学习\01_每日雷达\2026-05-15_医学期刊雷达.md
```

你会看到：
- 📊 今日统计（A/B/C 分类）
- 🔴 A 类必读文章（2-3 篇）
- 🟡 B 类浏览文章（7-8 篇）
- 🟢 C 类存档文章（大量）
- 📚 推荐阅读顺序
- 🎓 背景知识补充建议

---

## 🎯 下一步

### 本周任务

1. ✅ 运行 3 天日报，验证系统稳定性
2. ✅ 调整评分权重（根据你的偏好）
3. ✅ 在 Obsidian 中创建个人知识库链接

### 本月任务

1. ✅ 累积 30+ A 类文章精读卡
2. ✅ 为每篇 A 类文章补充临床启示
3. ✅ 编写第一篇周回顾

### 本季度目标

1. ✅ A 类文章积累 180+ 篇
2. ✅ 发布 1-2 篇专科综述
3. ✅ 根据反馈调整评分权重

---

## 📚 深入学习

- **[README.md](../README.md)** - 项目全景
- **[SKILL.md](../SKILL.md)** - 完整技术规范
- **[IMPROVEMENT.md](../IMPROVEMENT.md)** - Bug 修复与改进
- **[docs/workflow.md](workflow.md)** - 日常工作流
- **[docs/troubleshooting.md](troubleshooting.md)** - 常见问题

---

## 💡 提示与技巧

### Tip #1: 优先阅读 A 类文章的"总结区"

每篇深读卡都有一个 2-3 分钟快速浏览的"总结区"。先读这个，决定是否需要深入阅读。

### Tip #2: 月度反馈循环

每月填写一份简单反馈表（Google Form）：
- "这篇改变了你的诊疗吗？"
- "这个专科的评分合理吗？"

这个反馈会自动调整评分权重。

### Tip #3: 建立背景知识链接

在 Obsidian 中，为每篇深读卡链接相关背景知识（指南、教材、先前的论文）。这样你的知识库就变成了一个活的、相互关联的系统。

### Tip #4: 定期清理 C 类文章

每月删除超过 180 天的 C 类文章（但保留索引），防止知识库过度膨胀。

---

## 🆘 获得帮助

- **常见问题**: 查看 [docs/troubleshooting.md](troubleshooting.md)
- **功能请求**: 提交 [GitHub Issue](https://github.com/YOUR_USERNAME/medical-journal-radar/issues)
- **讨论**: 参加 [GitHub Discussions](https://github.com/YOUR_USERNAME/medical-journal-radar/discussions)

---

**祝你阅读愉快！** 📚

如果这个项目对你有帮助，欢迎给个 ⭐ Star，也欢迎 Fork 并分享你的改进！

---

**最后更新**: 2026-05-15  
**维护者**: Rosie
