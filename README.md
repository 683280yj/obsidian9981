# 🔄 Git 同步文件夹

## 📁 用途

此文件夹专门用于同步到 GitHub 仓库，实现：
- 💾 笔记备份
- 🔄 多设备同步
- 📚 版本控制

## 🔧 配置步骤

### 1. 添加远程仓库
```bash
cd ~/Obsidian-Molili/Git
git remote add origin YOUR_GITHUB_REPO_URL
```

### 2. 首次推送
```bash
git add .
git commit -m "Initial commit"
git branch -M main
git push -u origin main
```

### 3. 日常同步
```bash
# 拉取最新
git pull

# 提交更改
git add .
git commit -m "Update notes"
git push
```

## 🤖 自动同步

### 使用 Obsidian Git 插件
1. 安装插件：Obsidian Git
2. 配置自动备份间隔
3. 设置自动拉取

### 推荐设置
- 自动备份：每 30 分钟
- 自动拉取：每 5 分钟
- 提交信息：`vault backup: {{date}}`

## 📂 文件夹结构

```
Git/
├── .gitignore          # Git 忽略配置
├── README.md           # 本说明文件
├── Notes/              # 重要笔记备份
├── Projects/           # 项目文档
└── Config/             # 配置备份
```

## ⚠️ 注意事项

1. **敏感信息**：不要上传包含密码、API Key 等敏感信息的文件
2. **私有仓库**：建议使用私有仓库
3. **冲突处理**：多设备编辑时注意解决冲突

## 🔗 相关链接

- GitHub 仓库：https://github.com/683280/obsidian9981
- 旧 git 仓库：`/Users/admin/git`

---
#Git #同步 #GitHub