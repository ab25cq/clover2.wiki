# コントリビューション

## 開発バージョン

develop が開発版で、masterがリリースバージョンです。

## FORK と PULL REQUEST のライフサイクル

1. https://github.com/ab25cq/clover2 リポジトリをフォークします

2. ローカルPCにクローンします。

```bash
$ git clone git@github.com:youraccount/clover2.git
$ cd clover2
```

3. develop をpull

```bash
$ git checkout develop
$ git pull origin develop
```

3. clover2 の upstream repository を追加して & fetch & 確認します。

```bash
$ git remote add upstream git@github.com:ab25cq/clover2.git
$ git fetch upstream
$ git branch -a

* develop
master
remotes/origin/HEAD -> origin/master
remotes/origin/master
remotes/origin/develop
remotes/upstream/develop
remotes/upstream/master
```

4. fetch と upstream の marge 

```
$ git fetch upstream
$ git merge upstream/master
```

5. 開発＆テスト

```
make
sudo make install
make test
```

6. github 上で develop に pull request します。


