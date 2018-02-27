# Fork 元のリポジトリ（本家）を upstream という名前でローカルのリポジトリに登録

```
git remote add upstream git@github.com:yoshinani/yoshinani.git
```

# ローカルの develop ブランチに upstream/develop を marge

```
git fetch upstream
git checkout develop
git merge upstream/develop
```

# 差分を反映させる

```
git push origin develop
```