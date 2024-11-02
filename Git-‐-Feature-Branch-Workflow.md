1. Create a new branch from `main`

```shell
git checkout main
git branch <feature>
git checkout <feature>
```

2. Make and commit changes

```shell
git add <file>
git commit
```

3. Push the branch for other developers to review

```shell
git push origin feature
```

4. Make and commit changes based on code review

```shell
git add <file>
git commit
```

5. Rebase changes of other developers

```shell
git fetch origin
git rebase origin/<feature>
```

6. Push the branch again for other developers to approve

```shell
git push origin feature
```

7. Update `main`

```shell
git checkout main
git fetch origin
git rebase origin/main
```

8. Merge `feature` into `main`

```shell
git merge <feature>
```

9. Resolve conflicts and finish merging

```shell
git add <file>
git merge --continue
```

10. Push to `origin`

```shell
git push origin main
```