- 接続中のコンテナから抜ける場合は、Ctrl ＋ P → Ctrl ＋ Q の順番にキーを押す

# docker run
- -v オプションでホストの作業ディレクトリをマウントできる
- --rmで離れたら死ぬ
- -nameでコンテナに名前を付ける
- -itでコンテナ内でbashシェルが使える
- --runtime=でコンテナで使うランタイムを設定
- -eで環境変数を設定
- /bin/bashを最後に入れてbashを強制的に開く

# jupyter
- 以下のコードでbashからjupyterが起動できる

```
$ jupyter notebook --allow-root --ip=0.0.0.0
```