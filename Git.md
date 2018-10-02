- tigを使う
- コミットメッセージを変更するときは

```
$ git commit --amend -m <コミットメッセージ>
```
- コミットはgit commit -vで差分を見るべし

    - remote のブランチ一覧を確認する

        > git remote -v

    - remote のブランチを追加する

        > git remote add ${remote-name} ${remote-url}

    - remote で登録したアドレスを変える

        > git remote set-url ${remote-name} ${remote-url}

    - remote に push する

        > git push ${remote-name} ${local-branch}

    - remote に別名で push する

        > git push ${remote-name} ${local-branch}:${remote-branch}

    - commit するとき差分をみる

        > git commit -v

    - v のエディタを変える

        > git config --global core.editor ${なんかすきなやつ}

- shell で branch の名前を確認する（push 事故を減らす）

    - at-intern-pc には bash, zsh, fish がある
bash の場合

        https://qiita.com/jun68ykt/items/d95010ad7dae2f802474


    - zsh の場合

        https://qiita.com/nishina555/items/f4f1ddc6ed7b0b296825

        https://github.com/robbyrussell/oh-my-zsh を入れていい感じのテーマを入れる


    - fish の場合

        https://qiita.com/mom0tomo/items/b593c0e98c1eea70a114
或いは fishermanでいい感じのテーマを入れる

- commitの取り消しはrevert

```
$ git revert HEAD
```

- killはシステム上で動作しているプロセスに簡単なメッセージを送るコマンド
    - デフォルトで終了シグナルを送る
    - -9　でSIGKILLシグナルを送ることができる

## 基本的な考え方

- 1つのマージリクエストでは 1つのことをやる

    - 余分なファイルを含めないよう注意する
    - 2つの独立な変更はマージリクエストを分ける


- 1つのコミットでは1つの作業をやる

    - review 時にコミットを追いやすい
    - C++ の場合は、コミット毎にビルドが通ってる状態が望ましい（通らない場合は WIP）


- サイズの大きいバイナリファイルは master に含めない

    - VGG_VOC0712Plus_SSD_512x512_iter_240000.h5 とか
        wider_val_v1.npy numpy バイナリファイル など
    - レポジトリのサイズが肥大化すると clone が困難になる


- 中間ファイルは commit しない

    - clone して動作が再現できる必要最低限のファイルのみを含める

## Branch

- 特定のコミットからブランチを生やす

```
$ git checkout -b <ブランチ名> <commit id>
```

- ローカルの変更を取り消す

```
$ git checkout <filename>
```

- branch名の変更

```
$ git branch -m <古いブランチ名> <新しいブランチ名>
```

- gitで他ブランチの特定のコミットを取り込む
    commit-idはlogコマンドで確認できる

```
$ git cherry-pick <commit-id>
```

- リモートブランチからローカルブランチを作成

```
$ git checkout -b <ローカルに作成するブランチ名> origin/<作成元のリモートのブランチ名>
```