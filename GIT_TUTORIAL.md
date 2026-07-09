# Trae 中使用 Git 教程

本教程将带你在 Trae IDE 中完整使用 Git 进行版本控制，通过实际操作演示所有常用功能。

---

## 一、Git 基础配置

### 1.1 配置用户信息

在首次使用 Git 前，需要配置你的用户名和邮箱：

```bash
# 配置用户名（用于提交记录显示）
git config --global user.name "Your Name"

# 配置邮箱（用于提交记录关联）
git config --global user.email "your.email@example.com"

# 查看当前配置
git config --list
```

### 1.2 配置 Trae 默认编辑器（可选）

```bash
# 设置默认编辑器为 VS Code（与 Trae 兼容）
git config --global core.editor "code --wait"
```

---

## 二、初始化仓库

### 方案一：在现有目录初始化（推荐）

```bash
# 进入项目目录
cd /path/to/your/project

# 初始化 Git 仓库
git init

# 查看仓库状态
git status
```

### 方案二：克隆远程仓库

```bash
# 克隆公开仓库
git clone https://github.com/username/repository.git

# 克隆私有仓库（需要认证）
git clone https://github.com/username/private-repo.git
```

---

## 三、基础工作流程

### 3.1 文件状态生命周期

Git 中的文件有四种状态：
- **未跟踪 (Untracked)**：新创建的文件，Git 还未开始管理
- **已修改 (Modified)**：文件已更改但未暂存
- **已暂存 (Staged)**：文件已标记为下次提交的内容
- **已提交 (Committed)**：文件已安全保存到本地仓库

### 3.2 常用命令操作

#### 查看状态
```bash
# 查看当前所有文件状态
git status

# 简洁模式查看状态
git status -s
```

#### 添加文件到暂存区
```bash
# 添加单个文件
git add filename.html

# 添加多个文件
git add file1.js file2.css

# 添加当前目录所有更改
git add .

# 添加所有 js 文件
git add *.js
```

#### 提交更改
```bash
# 提交暂存区的文件，并添加提交信息
git commit -m "feat: 添加登录页面功能"

# 添加所有已跟踪的修改文件并直接提交
git commit -am "fix: 修复登录按钮bug"

# 修改最后一次提交（未push的情况下）
git commit --amend -m "新的提交信息"
```

---

## 四、查看历史与差异

### 4.1 查看提交历史
```bash
# 查看完整提交历史
git log

# 简洁模式查看（单行显示）
git log --oneline

# 图形化显示分支合并历史
git log --oneline --graph --all

# 查看最近 n 次提交
git log -n 5
```

### 4.2 查看差异
```bash
# 查看工作区与暂存区的差异
git diff

# 查看暂存区与最新提交的差异
git diff --staged

# 查看两个提交之间的差异
git diff commit1 commit2

# 查看某个文件的修改历史
git log -p filename.html
```

---

## 五、分支管理

分支是 Git 最强大的功能之一，让你可以并行开发多个功能。

### 5.1 基础分支操作
```bash
# 查看所有本地分支
git branch

# 查看所有分支（包括远程）
git branch -a

# 创建新分支
git branch feature/login

# 切换到新分支
git checkout feature/login

# 创建并切换到新分支（推荐简写）
git checkout -b feature/login

# 新版 Git 推荐使用 switch
git switch -c feature/login
```

### 5.2 合并分支
```bash
# 首先切换到要合并到的目标分支（如 main）
git checkout main

# 将 feature/login 分支合并到当前分支
git merge feature/login

# 删除已合并的分支
git branch -d feature/login
```

### 5.3 解决合并冲突
当两个分支修改了同一文件的同一位置时，会产生冲突：

1. Git 会在冲突文件中标记冲突区域：
```html
<<<<<<< HEAD
这是当前分支的内容
=======
这是要合并分支的内容
>>>>>>> feature/login
```

2. 手动编辑文件，选择保留的内容，删除标记
3. 然后重新添加并提交：
```bash
git add conflict-file.html
git commit -m "merge: 解决合并冲突"
```

---

## 六、远程仓库操作

### 6.1 管理远程仓库
```bash
# 查看当前配置的远程仓库
git remote -v

# 添加远程仓库
git remote add origin https://github.com/username/repo.git

# 修改远程仓库地址
git remote set-url origin https://new-url.com/repo.git

# 删除远程仓库配置
git remote remove origin
```

### 6.2 推送与拉取
```bash
# 首次推送本地分支到远程并建立追踪关系
git push -u origin main

# 推送到远程仓库（已建立追踪后）
git push

# 推送新分支到远程
git push origin feature/login

# 拉取远程最新代码并合并
git pull

# 仅获取远程更新但不自动合并（安全）
git fetch
```

---

## 七、撤销与回退

### 7.1 撤销工作区修改
```bash
# 撤销单个文件的修改（恢复到上次提交的状态）
git checkout -- filename.html

# 新版 Git 推荐
git restore filename.html

# 撤销所有工作区修改（谨慎使用！）
git restore .
```

### 7.2 撤销暂存
```bash
# 将文件从暂存区撤回，但保留工作区修改
git reset HEAD filename.html

# 新版 Git 推荐
git restore --staged filename.html
```

### 7.3 版本回退
```bash
# 回退到上一个版本，保留工作区修改
git reset --soft HEAD~1

# 回退到上一个版本，撤销暂存但保留工作区修改（默认）
git reset --mixed HEAD~1

# 回退到上一个版本，彻底丢弃所有修改（谨慎使用！）
git reset --hard HEAD~1

# 回退到指定版本（通过 commit hash）
git reset --hard a1b2c3d
```

---

## 八、Trae 中 Git 最佳实践

### 8.1 提交信息规范（Conventional Commits）

使用规范的提交信息格式：
```
<type>(<scope>): <subject>

<body>

<footer>
```

**type 类型说明：**
- `feat`: 新功能
- `fix`: 修复bug
- `docs`: 文档更新
- `style`: 代码格式调整（不影响功能）
- `refactor`: 重构
- `test`: 测试相关
- `chore`: 构建/工具/依赖等辅助工具的变动

**示例：**
```
feat(login): 添加手机号登录功能

- 新增手机号输入框和验证码按钮
- 实现验证码倒计时逻辑
- 对接手机验证码登录接口

Closes #123
```

### 8.2 .gitignore 文件

在项目根目录创建 `.gitignore` 文件，指定不需要 Git 管理的文件：

```
# 依赖目录
node_modules/

# 构建产物
dist/
build/

# 环境配置文件（含敏感信息）
.env
.env.local

# IDE 文件
.vscode/
.idea/
*.swp

# 系统文件
.DS_Store
Thumbs.db

# 日志文件
*.log
```

### 8.3 Trae 内置 Git 功能

Trae IDE 提供了可视化的 Git 操作界面：
1. **源代码管理面板**：点击左侧活动栏的 Git 图标，或按 `Ctrl+Shift+G` (macOS: `Cmd+Shift+G`)
2. **查看更改**：可以直接在 UI 中看到哪些文件被修改
3. **暂存/提交**：点击文件旁的 + 号暂存，在输入框写提交信息后点击 ✓ 提交
4. **分支切换**：点击左下角的分支名称可以快速切换/创建分支
5. **查看差异**：点击修改的文件可以在编辑器中并排查看对比

---

## 九、实战演示

现在我们通过实际操作来测试 Trae 的 Git 功能：

1. ✅ 初始化仓库 - 已完成
2. 🔄 创建 .gitignore 文件
3. 📝 添加项目文件
4. 💾 执行首次提交
5. 🌿 创建新分支做修改
6. 🔀 合并分支

执行以下命令即可看到本教程创建后的提交效果：
```bash
git status
git add .
git commit -m "docs: 添加 Trae Git 使用教程"
git log --oneline
```

---

## 十、常见问题排查

### Q1: 提交时提示 "Please tell me who you are"
A: 你还没有配置用户信息，执行本文档 1.1 节的配置命令即可。

### Q2: push 被拒绝 "rejected"
A: 远程仓库有新的提交，你需要先 `git pull` 拉取合并后再推送。

### Q3: 不小心 commit 了不该提交的文件（如 node_modules）
A:
```bash
# 先从 Git 追踪中移除但保留本地文件
git rm -r --cached node_modules
# 然后将 node_modules/ 加入 .gitignore
# 最后提交
git commit -m "chore: 移除不必要的追踪文件"
```

### Q4: 想撤销某次已经 push 的提交
A: 不建议使用 reset 强制修改历史，推荐使用 revert：
```bash
git revert <commit-hash>
git push
```

---

> **提示**：在 Trae 中你可以直接使用终端执行这些命令，也可以使用可视化的 Git 面板进行操作，两种方式是完全互通的。
