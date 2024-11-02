1. Start from `main`

```shell
git fetch origin
git checkout main
git status
```


```shell
# make sure main is up to date with origin/main
git branch <feature>
git checkout <feature>
# work on <file>
git add <file>
git commit
git push origin feature
# other developers review the diff between <feature> and main
git fetch origin
git rebase origin/<feature>
# work on <file> based on code review
git add <file>
git commit
git push origin feature
# other developers approve the diff between <feature> and main
git checkout main
git fetch origin
git rebase origin/main
git merge <feature>
# resolve conflict on <file>
git add <file>
git merge --continue
git push origin main
```