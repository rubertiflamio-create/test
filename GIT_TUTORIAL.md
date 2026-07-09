# Trae Git 快速上手指南

## 一、首次配置
```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

---

## 二、基础操作（最常用）

| 操作 | 命令 |
|------|------|
| 查看状态 | `git status` |
| 添加文件到暂存 | `git add .`（添加所有）/ `git add 文件名` |
| 提交 | `git commit -m "type: 描述"` |
| 查看历史 | `git log --oneline` |
| 查看差异 | `git diff` |

---

## 三、提交规范

提交信息格式：`type: 描述`

常用 type：
- `feat`: 新功能
- `fix`: 修复bug
- `docs`: 文档
- `style`: 格式调整
- `refactor`: 重构
- `chore`: 构建/工具变动

示例：
```bash
git commit -m "feat: 添加登录功能"
git commit -m "fix: 修复按钮点击问题"
```

---

## 四、分支操作

```bash
# 查看分支
git branch

# 创建并切换分支
git checkout -b feature/xxx   # 传统写法
git switch -c feature/xxx     # 推荐写法

# 切换分支
git checkout main
git switch main

# 合并分支（先切到目标分支）
git checkout main
git merge feature/xxx

# 删除分支
git branch -d feature/xxx
```

---

## 五、远程仓库

```bash
# 查看远程
git remote -v

# 添加远程
git remote add origin https://github.com/xxx/xxx.git

# 推送（首次加 -u）
git push -u origin main
git push

# 拉取
git pull
```

---

## 六、撤销操作

```bash
# 撤销工作区修改
git restore 文件名
git restore .  # 所有

# 撤销暂存
git restore --staged 文件名

# 撤销最后一次提交（保留修改）
git reset --soft HEAD~1
```

---

## 七、.gitignore 配置

项目根目录创建 `.gitignore`：
```
node_modules/
dist/
.env
.DS_Store
*.log
```

---

## 八、Trae 可视化 Git

- **打开面板**：左侧活动栏 Git 图标，或快捷键 `Cmd+Shift+G` (macOS) / `Ctrl+Shift+G` (Windows)
- **可视化操作**：点击文件旁的 + 暂存，输入框写提交信息，点击 ✓ 提交
- **切换分支**：点击左下角分支名快速切换

---

## 常用流程速查

```
日常开发：
git status → git add . → git commit -m "xxx" → git push

新功能开发：
git switch -c feature/xxx → 开发 → git add/commit → git push origin feature/xxx → 合并到main
```
