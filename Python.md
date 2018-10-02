- 属性
:	オブジェクトに存在する変数やメソッドのこと

- __call__メソッドはC++の関数オブジェクトのように呼ぶことができる

- オブジェクトの型を取得、確認: type()

## Pickle（[リファレンス](https://docs.python.jp/2/library/pickle.html#pickle-unpickle)）

オブジェクトをその名の通り漬物（Pickle）にする

オブジェクトを直列化してバイナリファイルとして出力することができる。

## Lambda

### 記法

```python
def func(a, b):
    return a+b
```

に対応するのが

```python
lambda a, b : a + b
```

それぞれの部分は以下の意味を表しています

```python
lambda 引数, 引数: 式
```

## Matplotlib

- matplotlibで表示先となるDISPLAYが設定されていない場合、エラーになるため、import部分で以下のように指定する

```python
import matplotlib as mpl
mpl.use('Agg')
import matplotlib.pyplot as plt
```

- matplotlibでbackendは以下のものが使用できる

| Renderere | Filetypes | Description |
| -------- | -------- | -------- |
| AGG     | png     | raster grapahics - high quality images using the Anti-Grain Geometry engine     |
|PS	    |ps eps	            |ector graphics - Postscript output|
|PDS    |pdf                |	vector graphics - Portable Document Format|
|SVG	|svg	            |vector graphics - Scalable Vector Graphics|
|Cairo	|png ps pdf svg ...	|vector graphics - Cairo graphics|
|GDK	|png jpg tiff ...	|raster graphics - the Gimp Drawing Kit|

- 改行文字以外をファイルから一度に読む

```python
alist = [line.rstrip() for line in open('filename.txt')]
```

## h5py

h5pyパッケージは、HDF5バイナリデータフォーマットに対するPythonのインターフェイス

今回は[iPython](https://qiita.com/5t111111/items/7852e13ace6de288042f)と併用して使った

[こちら](https://www.aipacommander.com/entry/2017/05/23/191915)を参照した

読み書きを同時にするときはオプション"a"

```python
>>> del <読み込んだデータ名>['<キーの名前>']
```
これでデータを削除できる