```shell
git checkout main
# work on <file>
git add <file>
git commit
git fetch origin
git rebase origin/main
# resolve conflict on <file>
git add <file>
git rebase --continue
git push origin main
```