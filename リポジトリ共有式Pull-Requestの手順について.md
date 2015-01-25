GitHubを使った開発の方法について、リポジトリ共有式Pull Requestの手順を整理してみました。  
GitHubを利用する上で、参考にしてください。

## 全体の流れ ##

大まかに以下のような手順になります。

* ローカルにclone
* ブランチ作成 (名前はissue[Issueの番号]とか※)
* 修正完了後、Push
* masterにプルリク作成
* 確認したらmasterにマージ

※本家GitHub Flowでは説明的なブランチを作成するようですが。

## ソースコードの取得 ##

### 新たにcloneする場合 ###

```
#!shell
$ git clone http://github.com/agilecommunity/oot  # ソースコードを取得
```

### 以前にcloneをしたことがある場合 ###

```
#!shell
$ git checkout master                               # 最新のリモートリポジトリを取得
$ git branch -a                                          # ブランチを確認
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/master
$ git pull     # 手元のソースコードを最新化
```

## 開発作業の流れ ##

１. 以下のコマンドでブランチを作成し、 リモートにpushします。

```
#!shell
$ git branch     # 現在のブランチを確認
* master
$ git checkout -b issue1               # Pull Request用ブランチを作成
$ echo "# Hello, Pull Request" > README.md     # 見出しを変更
$ git add README.md                            # 変更をadd
$ git commit -m "Update README.md"             # 変更をcommit
$ git push origin issue1                # リモートにpush
```

２. chiballののリポジトリを開いて、Create pull requestをクリックします。  
３. ブランチを指定して、Create pull requestをクリックし、masterに対してプルリクを実行します。

## Pull Requestの確認 ##

１. 以下のコマンドでチェックアウトし、 動作を確認します。

```
#!shell
$ git fetch                                              # 変更を取得
$ git branch -a                                          # ブランチを確認
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/master
$ git checkout -b issue1 origin/issue1     # チェックアウト
# ここから動作確認
```

２. chiballののリポジトリを開いて、pull requestをクリックします。  
３. Margeをクリックし、masterに対してマージを実行します。

## マージ後にリモートブランチが消えてもgit branch -aに出てくる場合 ##

```
#!shell
$ git fetch --prune
```
## 参考 ##

▽超簡単にGitが理解できる「郵便局メソッド」を考えてみた！  
https://twitter.com/nanapi/status/474815516532822016

▽GitHub初心者はForkしない方のPull Requestから入門しよう  
http://blog.qnyp.com/2013/05/28/pull-request-for-github-beginners/

▽GitHub Flowを採用した場合のブランチ名の付け方について  
http://qiita.com/knt45/items/f42288a2fe453b795be4

▽Gitでリモートブランチを消してもgit branch -aに出てくる件  
http://chulip.org/entry/20120516/1337132494