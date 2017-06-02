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
* `git branch`命令查看当前分支 当前分支前面会标一个*号
* `git merge <name>`命令用于合并指定分支到当前分支
* `git branch -d <name>`软删除分支 未merge则删除失败 硬删除`git branch -D`