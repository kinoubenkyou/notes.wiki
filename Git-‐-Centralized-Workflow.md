1. Start from `main`

```shell
git checkout main
```

2. Make and commit changes

```shell
git add <file>
git commit
```

3. Rebase changes on `origin/main` onto `main`

```shell
git fetch origin
git rebase origin/main
```

4. Resolve conflicts
5. Finish rebasing

```shell
git add <file>
git rebase --continue
```

6. Push to `origin`

```shell
git push origin main
```