[ghq](https://github.com/motemen/ghq)コマンドと[hub](https://github.com/github/hub)コマンドを使うと、リポジトリの管理がとても手軽にできるようになります。

このリポジトリで実践すると・・・

```sh
% ghq get remotehs/h70
% cd .ghq/github.com/remotehs/hq70
% git fork
```

これだけで、クローンしてフォークできます。

フォークした場合、フォーク先である自分のremoteには自分のgithubユーザー名がつけられます。

```sh
% git remote
hogehoge         # <- これ
origin
```

masterブランチのプッシュ先を自分のフォークにする場合はトラッキングしておくとよいでしょう。

```sh
% git push -u hogehoge master
```