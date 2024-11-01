1. Start from `main`

```shell
git checkout main
```

2. Work on <file>
3. Commit changes

```shell
git add <file>
git commit
```

4. Rebase changes on `origin/main` onto `main`

```shell
git fetch origin
git rebase origin/main
```

5. Work on <file> to resolve (if conflict)
6. Finish rebasing (if conflict)

```shell
git add <file>
git rebase --continue
```

7. Push to `origin`

```shell
git push origin main
```