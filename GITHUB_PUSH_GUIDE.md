# 🚀 推送到 GitHub - 完整指南

## 📋 前置准备

### 1. GitHub 账户设置

确保你已经：
- [ ] 有一个 GitHub 账户（[github.com](https://github.com) 免费注册）
- [ ] 在本地配置了 Git
- [ ] 设置了 SSH 密钥或使用 HTTPS 个人令牌

---

## 方式 A: SSH 推送（推荐）

### Step 1: 生成 SSH 密钥（如果还没有）

```bash
# 检查是否已有 SSH 密钥
ls ~/.ssh/id_rsa

# 如果没有，生成新密钥
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
# 按 Enter 接受默认位置，输入密码（可留空）
```

### Step 2: 添加 SSH 密钥到 GitHub

```bash
# 复制公钥到剪贴板
cat ~/.ssh/id_rsa.pub

# 在 GitHub 中：
# 1. Settings → SSH and GPG keys
# 2. New SSH key
# 3. 粘贴公钥
# 4. 保存
```

### Step 3: 在 GitHub 上创建新仓库

1. 访问 [github.com/new](https://github.com/new)
2. **Repository name**: `medical-journal-radar`
3. **Description**: `Automated medical literature monitoring system for clinicians and researchers`
4. **Visibility**: `Private`（推荐）或 `Public`
5. ❌ **不要** 初始化 README（我们已经有了）
6. 点击 "Create repository"

### Step 4: 推送本地仓库到 GitHub

```bash
cd /path/to/medical-journal-radar

# 添加远程仓库
git remote add origin git@github.com:YOUR_USERNAME/medical-journal-radar.git

# 重命名分支为 main（可选但推荐）
git branch -M main

# 推送
git push -u origin main
```

**预期输出**：
```
Enumerating objects: 11, done.
Counting objects: 100% (11/11), done.
Delta compression using up to 8 threads
Compressing objects: 100% (10/10), done.
Writing objects: 100% (11/11), 5.32 KiB | 1.33 MiB/s, done.
Total 11 (delta 0), reused 0 (delta 0), pack-reused 0
To github.com:YOUR_USERNAME/medical-journal-radar.git
 * [new branch]      main -> main
Branch 'main' is set to track remote branch 'main' from 'origin'.

✅ Successfully pushed!
```

---

## 方式 B: HTTPS 推送（备选）

### Step 1: 生成个人访问令牌

1. 访问 [GitHub Settings → Developer settings → Personal access tokens](https://github.com/settings/tokens)
2. 点击 "Generate new token"
3. **Token name**: `medical-journal-radar`
4. **Scopes**: 勾选 `repo`（完整控制私有仓库）
5. 点击 "Generate token"
6. **复制令牌**（关闭后无法再看到）

### Step 2: 配置 Git 凭证

```bash
# 方式 1: 使用凭证管理器（推荐）
git config --global credential.helper store

# 方式 2: 在 URL 中包含令牌（不推荐，安全性低）
# git remote add origin https://YOUR_USERNAME:YOUR_TOKEN@github.com/YOUR_USERNAME/medical-journal-radar.git
```

### Step 3: 在 GitHub 上创建仓库

同 SSH Step 3。

### Step 4: 推送

```bash
cd /path/to/medical-journal-radar

git remote add origin https://github.com/YOUR_USERNAME/medical-journal-radar.git
git branch -M main
git push -u origin main

# 首次推送时，会提示输入用户名和密码
# 用户名: YOUR_USERNAME
# 密码: YOUR_PERSONAL_TOKEN（上面生成的）
```

---

## 📊 验证推送成功

1. 访问 `https://github.com/YOUR_USERNAME/medical-journal-radar`
2. 应该看到以下文件：
   ```
   ✅ README.md
   ✅ SKILL.md
   ✅ IMPROVEMENT.md
   ✅ LICENSE
   ✅ requirements.txt
   ✅ .gitignore
   ✅ .env.example
   ✅ _config.yml
   ✅ docs/setup-guide.md
   ✅ scripts/, config/, data/, web/, tests/ 目录
   ```

3. GitHub 应显示：
   ```
   "11 commits · 9 files changed · 1,600+ lines of code"
   ```

---

## 🔒 私密性与安全配置

### 推荐设置（GitHub Settings）

1. **General**
   - [ ] Private repository（推荐）
   - [ ] Require pull request reviews before merging（可选）

2. **Collaborators and teams**
   - 添加信任的协作者（可选）

3. **Secrets and variables** → **Actions secrets**
   - 添加敏感信息（如 API 密钥），在 CI/CD 中使用
   - 例：`PUBMED_API_KEY`, `GITHUB_TOKEN`, `CLAUDE_API_KEY`

4. **Code security and analysis**
   - [ ] Enable Dependabot alerts（自动检测依赖更新）
   - [ ] Enable secret scanning（检测泄露的密钥）

---

## 🔄 后续更新工作流

### 每日自动推送

在 Obsidian 中配置 **obsidian-git** 插件：

1. 安装插件：Community plugins → Search "obsidian-git"
2. 配置：
   ```
   Commit message: Daily radar update
   Auto push: Every 1 hour
   Auto commit: Every 1 hour
   ```

### 手动推送

```bash
cd /path/to/medical-journal-radar

# 查看更改
git status

# 添加更改
git add .

# 提交
git commit -m "Update: daily radar for 2026-05-15"

# 推送到 GitHub
git push origin main
```

### 一键脚本

创建 `push_to_github.sh`:

```bash
#!/bin/bash

cd /path/to/medical-journal-radar

echo "📝 Committing changes..."
git add -A
git commit -m "Auto-update: $(date '+%Y-%m-%d %H:%M')"

echo "🚀 Pushing to GitHub..."
git push origin main

echo "✅ Done!"
```

运行：
```bash
bash push_to_github.sh
```

---

## 🐛 常见问题

### Q1: "fatal: could not read Username"

**A**: 
- 使用 SSH：检查 SSH 密钥是否正确配置
- 使用 HTTPS：确保令牌有效，或使用凭证管理器

### Q2: "Permission denied (publickey)"

**A**: 
- SSH 密钥配置错误
- 运行 `ssh -T git@github.com` 测试连接
- 重新生成 SSH 密钥并添加到 GitHub

### Q3: "Repository not found"

**A**: 
- 仓库不存在（检查拼写）
- 访问权限不足
- 确认在 GitHub 上创建了仓库

### Q4: ".env 文件被上传到了 GitHub"

**A**: 
- ✅ 已在 `.gitignore` 中排除，不用担心
- 如果不小心上传，运行：
  ```bash
  git rm --cached .env
  git commit -m "Remove .env from tracking"
  git push origin main
  ```

### Q5: 想删除错误上传的敏感信息

**A**: 
- 仓库为 Private 时风险较低
- 建议更改所有相关的 API 密钥（invalidate old tokens）
- 考虑使用 GitHub's 检测到的泄露令牌自动禁用功能

---

## 🔐 安全最佳实践

### ✅ 应该上传到 GitHub

- 代码文件（`.py`, `.js`, `.md`）
- 配置模板（`.env.example`，不含敏感值）
- 文档（README, SKILL.md, 等）
- 依赖声明（`requirements.txt`）
- LICENSE 与 gitignore

### ❌ 不应该上传到 GitHub

- `.env`（已在 `.gitignore`）
- `api_keys/`, `credentials/`（已在 `.gitignore`）
- `data/knowledge_base/`（本地 Obsidian Vault）
- `logs/`（已在 `.gitignore`）
- 个人敏感数据

### 🛡️ 如果不小心上传了敏感信息

```bash
# 方式 1: 从 Git 历史中删除（推荐）
git filter-branch --tree-filter 'rm -f .env' HEAD
git push origin main --force

# 方式 2: 使用 BFG Repo-Cleaner（更快）
# https://rtyley.github.io/bfg-repo-cleaner/
```

---

## 📦 GitHub Pages（可选：发布为网站）

如果想让 README 显示为静态网站：

1. 仓库 Settings → Pages
2. Source: Deploy from a branch
3. Branch: main
4. Folder: / (root)
5. 保存

→ 你的项目文档会自动发布到 `https://YOUR_USERNAME.github.io/medical-journal-radar/`

---

## 🎯 下一步

### 完成推送后

1. ✅ 在 GitHub 仓库中创建以下 Issues：
   - [ ] Phase 1: Bug fixes & automation
   - [ ] Phase 2: Engineering & Obsidian integration
   - [ ] Phase 3: AI-assisted card generation
   - [ ] Phase 4: Dashboard & analytics

2. ✅ 创建 Project Board（可选）：
   仓库 → Projects → New → Table
   - 用于跟踪开发进度

3. ✅ 配置 Actions（CI/CD，可选）：
   仓库 → Actions → New workflow
   - 自动运行测试
   - 自动生成 API 文档

---

## 📖 参考资源

- **GitHub 官方指南**: https://docs.github.com/en/get-started
- **Git 教程**: https://git-scm.com/book/en/v2
- **SSH 密钥配置**: https://docs.github.com/en/authentication/connecting-to-github-with-ssh
- **个人访问令牌**: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token

---

## ✨ 恭喜！

你已经成功创建了一个完整的 GitHub 仓库！🎉

现在你可以：
- 📝 与他人分享你的项目
- 🔄 轻松备份和版本控制
- 🤝 邀请协作者改进代码
- 📊 追踪项目进度和 bug
- 🌐 在 GitHub Pages 上发布文档

---

**后续建议**：

1. 在 README 中添加"贡献者"段落
2. 定期更新 CHANGELOG.md 记录版本变化
3. 考虑发布到 PyPI（让用户通过 `pip install medical-journal-radar` 安装）
4. 创建发布版本（Releases tab）

---

**推送完成时间**: 2026-05-15  
**仓库地址**: `https://github.com/YOUR_USERNAME/medical-journal-radar`  
**状态**: ✅ Ready to share!
