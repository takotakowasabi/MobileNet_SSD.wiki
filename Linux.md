- killでプロセスを終了できる（nohupなど）
- まずは今動いているプロセスを確認
```
$ ps -a
``` 
- killコマンドで終了
```
$ kill <プロセス番号>
```
- コマンドラインでctrl+Rすると過去の入力を検索できる
- codeでvscodeを起動できる
- lnコマンドでリンクを作成する
```
$ ln <リンク元> <登録名>
```

- /binにいろいろなコマンドがあるのでmanしてみよう

- GitHubのリポジトリ内のファイル単体をダウンロードする
    Rawで表示させたアドレスを使う

```
$ wget https://raw.githubusercontent.com/git/git/master/contrib/completion/git-prompt.sh
```

## nohupコマンドについて

```
$ nohup 何かのコマンド 引数 &
```
nohupを用いると仮想端末を閉じてもログアウトしてもコマンドを実行し続けさせることができる

## Bash

- .bash_profileのPS1を変更して色を付けたりブランチを表示する

![](https://camo.qiitausercontent.com/8bd5473bff96de10416b1f59c28287a5f9356262/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f36373835372f39656239313630332d386533342d303938352d666331312d3763646339373030663039652e706e67)