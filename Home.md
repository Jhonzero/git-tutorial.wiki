Welcome to the git-tutorial wiki!
## 一、基本命令
git init 		初始化仓库
该命令会在目录下生成  .git  目录。用来存储管理当前目录内容所需的仓库数据。
该目录的内容 被称为 “附属于该仓库的工作树”。
文件的编辑等操作都在工作树中进行，然后记录到仓库中，以此管理文件的历史快照
如果要将文件恢复到原先的状态，可从仓库中调取之前的快照，在工作树中打开
git status			查看仓库的状态
touch filename		创建文件
git add			向暂存区中添加文件（暂存区是提交之前的临时区域）
git commit		保存仓库的历史记录
git commit -m "first commit"	-m 参数后表示提交信息，对此次提交的描述。
git commit 	不加 -m 参数，会启动编辑器编辑文件，从而可以输入更详细的信息
描述信息格式
第一行：用一行文字简述提交的更改内容
第二行：空行
第三行以后：记述更改的原因和详细内容
### 表示注释
git commit --amend		修改提交信息
git log 			查看提交日志（查看以当前状态为终点的历史日志）
--pretty=short	让程序只显示第一行简述信息，添加该参数
git log 目录名	只显示该目录下的日志
git log 文件名	只显示与该文件相关的日志
git log -p		显示文件的改动，文件前后的差别
git log --graph		以图形表形式输出提交日志
git reflog			查看当前仓库的操作日志
git diff			查看更改前后的差别
可以查看工作树、暂存区、最新提交之间的差别
git diff HEAD	查看工作树和最新提交的差别

## 二、分支操作
git branch 		显示分支一览表
可以将分支名列表显示，同时确认当前所在分支（有 * 表示）
git branch branchname	创建一个分支
git branch -d branchname 	删除分支
git branch -a		同时显示本地仓库和远程仓库的分支信息
git checkout -b	创建、切换分支
git checkout -b feature-A		创建feature-A 分支并切换到该分支进行提交
git checkout branchname 	切换到分支vvi
git checkout -	切换回上一个分支
分支之间的操作是相互隔离的，每个分支文件的新建或者修改都应该保存提交后在切换到另外一个分支进行操作。

git merge		合并分支
为了在历史记录中明确记录下本次分支合并，需要创建合并提交。
git merge --no-ff 分支名
git log --graph		以图形表形式输出提交日志

【特性分支】
集中实现单一特性（主题），除此之外不进行任何作业的分支。
日常开发中，往往会创建数个特性分支，同时在此之外保留一个随时可以发布软件的稳定分支。
稳定分支的角色通常由 master 分支担当。
【主干分支】
主干分支是特性分支的原点，同时也是合并的终点。
主干分支没有开发一半的代码，可以随时供他人查看。
拥有多个版本发布时，主干分支也有多个。