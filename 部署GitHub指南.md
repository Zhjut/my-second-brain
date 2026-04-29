# 知识库项目部署到 GitHub 操作指南

## 第一步：生成 GitHub Token

1. 打开 https://github.com/settings/tokens?type=beta
2. 点击 **Generate new token**
3. Token name 随便填，比如 `deploy-knowledge-base`
4. Expiration 选个你觉得合适的时间（比如30天）
5. Permissions 里只勾选 **Repository** → **Read and write**
6. 点 **Generate token**
7. ⚠️ 复制生成的 token，只显示一次！

## 第二步：创建 GitHub 仓库

1. 打开 https://github.com/new
2. Repository name 填 `my-second-brain`
3. 选 Public 或 Private（看你需求）
4. ❌ **不要**勾选 Add a README / .gitignore / License
5. 点 **Create repository**

## 第三步：本地操作

先确保你电脑装了 git（没装的搜 "git 下载" 安装一下）。

然后打开终端/命令行，依次执行：

```bash
# 1. 进入你解压后的知识库模板目录
cd 知识库模板

# 2. 初始化 git
git init

# 3. 添加所有文件
git add .

# 4. 首次提交
git commit -m "init: 个人知识库模板"

# 5. 设置远程仓库（把 YOUR_USERNAME 换成你的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/my-second-brain.git

# 6. 推送到 GitHub
git branch -M main
git push -u origin main
```

第6步 push 时会弹窗让你登录，输入 GitHub 用户名和刚才生成的 Token（密码那里填 Token，不是你的 GitHub 密码）。

## 完成！

推送成功后，访问 `https://github.com/YOUR_USERNAME/my-second-brain` 就能看到你的知识库了。

---

### 后续更新文件

以后改了文件想同步到 GitHub：

```bash
cd 知识库模板
git add .
git commit -m "更新了xxx"
git push
```
