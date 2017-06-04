* `git diff`查看修改  `git diff`是工作区(work dict)和暂存区(stage)的比较 `git diff --cached` 是暂存区(stage)和分支(master)的比较(--staged 和 --cached 是同义词) `git diff HEAD -- <file>`命令可以查看工作区和版本库里面最新版本的区别
* `git log`命令显示从最近到最远的提交日志 可加`--pretty=oneline`参数 返回数字是commit id（版本号）   
`git log --graph --pretty`查看分支的合并情况 
* `git reflog`用来记录每一次命令   
* `git reset`版本回退 HEAD表示当前版本 上一个版本就是HEAD^，上上一个版本就是HEAD^^，上100个写成HEAD~100  `--hard`  
`git reset --hard HEAD^` `git reset --hard 3628164`   
`git reset HEAD file`可以把暂存区的修改撤销掉（unstage），重新放回工作区   HEAD表示回到最新的版本
* `git checkout -- file`丢弃工作区的修改  
`git checkout`其实是用版本库里的版本替换工作区的版本，无论工作区是修改还是删除，都可以“一键还原”  
* `git push -u origin master`第一次推送master分支的所有内容  `-u`means -set-upstream   
`git push origin master`推送修改
* `git checkout`命令加上`-b`(branch)参数表示创建并切换 等于`git branch <name>` `git checkout <name>`  
`git checkout -b branch-name origin/branch-name`在本地创建和远程分支对应的分支   
`git branch --set-upstream branch-name origin/branch-name`建立本地分支和远程分支的关联   
* `git branch`命令查看当前分支 当前分支前面会标一个*号
* `git merge <name>`命令用于合并指定分支到当前分支
* `git branch -d <name>`软删除分支 未merge则删除失败 硬删除`git branch -D`  
* `git merge --no-ff` 表示禁用Fast forward  Fast forward模式下，删除分支后，会丢掉分支信息  
合并分支时，加上`--no-ff`参数就可以用普通模式合并，合并后的历史有分支，能看出来曾经做过合并，而fast forward合并就看不出来曾经做过合并  
* `git stash`藏匿 暂存工作区任务 `git stash list` 查看暂存  
`git stash apply`恢复，但是恢复后，stash内容并不删除，你需要用`git stash drop`来删除 `git stash pop`恢复的同时把stash内容也删了  
* `git remote`查看远程库的信息 `git remote -v`显示更详细的信息
* `git tag <name>`创建新标签 默认为HEAD，也可以指定一个commit id  `git tag`查看所有标签 `git show <tagname>`查看标签信息  
用`-a`指定标签名，`-m`指定说明文字 `-s`用私钥签名一个标签 签名采用PGP签名，因此，必须首先安装gpg（GnuPG），如果没有找到gpg，或者没有gpg密钥对，就会报错 `git show <tagname>`可以看到PGP签名信息  
* `git push origin <tagname>`可以推送一个本地标签 `git push origin --tags`可以推送全部未推送过的本地标签  
`git tag -d <tagname>`可以删除一个本地标签 `git push origin :refs/tags/<tagname>`可以删除一个远程标签。  
* 忽略某些文件时，需要编写.gitignore .gitignore文件本身要放到版本库里，并且可以对.gitignore做版本管理
