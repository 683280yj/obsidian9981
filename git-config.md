# Git 配置说明

## 📊 Git 仓库信息

### Obsidian-Molili/Git
- **路径**: `~/Obsidian-Molili/Git`
- **用途**: 新的同步仓库
- **状态**: ✅ 已初始化

### 旧 Git 仓库 (/Users/admin/git)
- **路径**: `/Users/admin/git`
- **远程**: `https://github.com/683280/obsidian9981.git`
- **状态**: 🔄 已关联 GitHub

## 🔧 配置 Git

### 设置用户信息
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### 生成 SSH 密钥
```bash
ssh-keygen -t ed25519 -C "your.email@example.com"
```

### 添加到 GitHub
1. 复制公钥：`cat ~/.ssh/id_ed25519.pub`
2. GitHub → Settings → SSH Keys → New SSH key
3. 粘贴公钥

## 📝 同步策略

### 方案一：使用现有仓库
将 `/Users/admin/git` 的内容整合到 Obsidian-Molili

### 方案二：创建新仓库
1. 在 GitHub 创建新仓库
2. 将 Obsidian-Molili/Git 关联到新仓库

### 方案三：多仓库管理
- `/Users/admin/git` - 保持原有同步
- `Obsidian-Molili/Git` - 新的同步仓库

## 🔗 相关文档

- [[README|Git 文件夹说明]]
- [[../Config/README|配置文件索引]]

---
#Git #配置