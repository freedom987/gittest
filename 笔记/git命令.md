## git 常见的命令


### 仓库初始化与配置

```ssh
git init
git clone <url>
git config --global user.name 'name'
git config --global user.email 'email'
git config --list : 查看当前git配置

```

### 文件操作

```ssh
git add <file>
git add .
git commit -m "message"
git commit -am 'message' : 直接提交所有已跟踪的修改（跳过add步骤）
git rm <file>
git mv <old> <new>

```

### git 状态查看

```ssh
git status：查看工作区和暂存区的状态
git diff：查看工作区与暂存区的差异
git diff --cached：查看暂存区与本地仓库的差异
git log：查看提交历史
git log --oneline：简洁显示提交历史
git log --graph：图形化显示分支合并历史

```

### 分支操作

```ssh
git branch：查看所有本地分支
git branch <name>：创建新分支
git checkout <branch>：切换到指定分支
git checkout -b <name>：创建并切换到新分支
git merge <branch>：将指定分支合并到当前分支
git branch -d <branch>：删除已合并的分支
git branch -D <branch>：强制删除未合并的分支
git push origin <branch>：推送本地分支到远程
```

### 远程仓库操作

```ssh
git remote：查看远程仓库信息
git remote add <name> <url>：添加远程仓库
git fetch <remote>：拉取远程仓库最新内容（不合并）
git pull <remote> <branch>：拉取远程分支并合并到本地
git push <remote> <branch>：推送本地分支到远程
git push -u <remote> <branch>：推送并关联远程分支（后续可直接 git push）
git remote remove <name>：删除远程仓库关联
```
