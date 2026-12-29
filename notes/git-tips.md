# Git 常用命令备忘

- 查看简洁历史：`git log --oneline --graph --decorate`
- 只暂存部分改动：`git add -p`
- 撤销最近一次提交但保留改动：`git reset --soft HEAD~1`
- 查看某行代码最后修改：`git blame <file>`
- 临时保存工作区：`git stash push -m "wip"`
