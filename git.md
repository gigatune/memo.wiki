# git のいろいろ

## ローカル管理していたgitリポジトリを、新たに作ったWeb-Davのgitリポジトリにpushする

ローカル管理しているgitディレクトリは local.git 、http://dummy.com/git/hoge.git がbareレポジトリ 、Web-Davのユーザ名は USER とする。

```
$ cd local.git/
$ git remote add origin http://dummy.com/git/hoge.git
$ vi .git/config     # USER を追記
-----
[remote "origin"]
        url = http://USER@dummy.com/git/hoge.git
        fetch = +refs/heads/*:refs/remotes/origin/*
-----
$ git push origin master
$ git push origin branch-1
```


## .gitconfig で、名前/メールアドレスが間違っていた場合の対処

```
git rebase -i (修正したい一番最初のコミットの一つ前のmd5の値)
# コミットログが出てくるので、修正したいコミットの行の pick を e に変更して保存
git commit --amend --author="名前 <メールアドレス>"
git rebase --continue
```

## git push origin master でエラー

```
$ git push origin master
To git@xxxxxxxxxxxxxxxxxxxx
 ! [rejected]        master -> master (non-fast-forward)
error: failed to push some refs to 'xxxxxxxxxxxxxxxxxxxxxxxxx'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. Merge the remote changes (e.g. 'git pull')
hint: before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```
というエラーが出てoriginにpushできず。

reflog は以下の通り
```
$ git reflog
3a6ca23 HEAD@{0}: commit: modify : UIをボタンに変更。選択肢も修正 #27
ade42d6 HEAD@{1}: reset: moving to HEAD@{1}
112a5a7 HEAD@{2}: commit: modify : スライダーを削除
ade42d6 HEAD@{3}: commit: modify : word spec の変更
2c32bed HEAD@{4}: rebase -i (finish): returning to refs/heads/master
2c32bed HEAD@{5}: commit (amend): add : ワイルドカードをサポート #25
f0ad517 HEAD@{6}: cherry-pick
69b8a18 HEAD@{7}: checkout: moving from master to 69b8a188c344741eb39ffb3493f961fafb6c6d9e
f0ad517 HEAD@{8}: rebase: aborting
```

git show-branch は以下の通り
```
$ git show-branch master origin/master
* [master] modify : UIをボタンに変更。選択肢も修正 #27
 ! [origin/master] debug : cookieを修正 #22
--
*  [master] modify : UIをボタンに変更。選択肢も修正 #27
*  [master^] modify : word spec
*  [master~2] add : ワイルドカードをサポート #25
 + [origin/master] debug : cookieを修正 #22
 + [origin/master^] add : ワイルドカードをサポート #25
 + [origin/master~2]  debug : スライダーに関する css が読み込まれていない不具合を修正
*+ [master~3] debug : phpページに、スライダーの js/css がインクルードされていない不具合を修正
```

## gitのコミットメッセージ修正でハマった事例

コミット f0ad517 のauthorがおかしくなってる。
※ git では、author と commit は違うので、挙動としては正しかった(追記)

### gigatuneユーザが実行したコマンド履歴
```
  516  git status
  517  git commit -a -m "add : ワイルドカードをサポート"
  518  git push origin master
  519*
  520  git push origin master
  521  git reset --soft HEAD^
  ...
  525  git push -f origin HEAD^:master
  526  git status
  527  git commit --amend -m "add : ワイルドカードをサポート #25"
  528  git status
  529  git push -f origin HEAD^:master
  530  git push origin master
```

### bitbucketで見ると
``` 
other User     f0ad517    add : ワイルドカードをサポート #25
Gigatune       69b8a18    debug : phpページに、スライダーの js/css がインクルードされていない不具合を修正
Gigatune       eadadc7    debug : 速度調整のスライダー対応が、PHPページに適用されていなかったのを修正
```

### git logを見ると
```
ommit f0ad517cd9b479f054df61cd2a1aa54f621133f6
Author: other user
Date:   Fri Apr 5 02:02:24 2013 +0900

    add : ワイルドカードをサポート #25

commit 69b8a188c344741eb39ffb3493f961fafb6c6d9e
Author: gigatune
Date:   Fri Apr 5 01:53:42 2013 +0900

    debug : phpページに、スライダーの js/css がインクルードされていない不具合を修正

commit eadadc7caf862b4281231c19a73e348da62f79e9
Author: gigatune
Date:   Fri Apr 5 01:49:42 2013 +0900

    debug : 速度調整のスライダー対応が、PHPページに適用されていなかったのを修正
```

### git reflogを見てみる
```
f0ad517 HEAD@{0}: commit (amend): add : ワイルドカードをサポート #25
fc9a121 HEAD@{1}: reset: moving to HEAD^
59da757 HEAD@{2}: commit (amend): add : ワイルドカードをサポート #25
5334c93 HEAD@{3}: commit: add : ワイルドカードをサポート
fc9a121 HEAD@{4}: pull: Fast-forward
69b8a18 HEAD@{5}: commit: debug : phpページに、スライダーの js/css がインクルードされていない不具合を修正
eadadc7 HEAD@{6}: commit: debug : 速度調整のスライダー対応が、PHPページに適用されていなかったのを修正
```

### 対処方法

「なぜそうなったか」を理解するのは重要だけど、ちょっと時間の余裕がないので、暫定対応として、ログを強制的に修正。

```
$ git rebase -i HEAD~1  # (f0ad517 コミットを editに変更して保存)
$ git commit --amend --author='gigatune'
$ git rebase --continue

# bitbucketレポジトリに反映
$ git push -f origin master
```

(git rebase -i HEAD~1の画面)
```
pick f0ad517 add : ワイルドカードをサポート #25

# Rebase 69b8a18..f0ad517 onto 69b8a18
#
# Commands:
#  p, pick = use commit
#  r, reword = use commit, but edit the commit message
#  e, edit = use commit, but stop for amending
#  s, squash = use commit, but meld into previous commit
#  f, fixup = like "squash", but discard this commit's log message
#  x, exec = run command (the rest of the line) using shell
#
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
# However, if you remove everything, the rebase will be aborted.
#
# Note that empty commits are commented out
```