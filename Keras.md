- もう実装読めよ！つ（[GitHub](https://github.com/keras-team/keras)）
- Applicationはこっち（[GitHub](https://github.com/keras-team/keras-applications)）

- model.summary()でモデルの出力、名前、接続を列挙できる

# Kerasの基本

## Sequentialモデル

### Sequentialモデルの作成
```python
from keras.models import Sequential
from keras.layers import Dense, Activation

model = Sequential([
    Dense(32, input_shape=(784,)),
    Activation('relu'),
    Dense(10),
    Activation('softmax'),
])

# or

model = Sequential()
model.add(Dense(32, input_dim=784))
model.add(Activation('relu'))
```
コンストラクタか.add()でレイヤーを作成

* Denseは二次元層
* Denseコンストラクタの第一引数はバッチ数
* 最初のレイヤーではimput_shapeをタプルで指定する

```python
model = Sequential()
model.add(Dense(32, input_shape=(784,)))
```
* 二次元層ならimput_dimだけ、三次元層ならimput_dimとimput_lengthでも代用可

```python
model = Sequential()
model.add(Dense(32, input_dim=784))
```


---

relu
:
```python
#Example
def relu(x) :
    return np.maximum(0, x)
```
![](https://i.imgur.com/n054MR7.png)

softmax
:	
```python
#Example
def softmax(a) :
    c = np.max(a)
    exp_a = np.exp(a - c)
    sum_exp_a = np.sum(exp_a)
    y = exp_a / sum_exp_a
    return y
```


---


### コンパイル

```python
# マルチクラス分類問題の場合
model.compile(optimizer='rmsprop',
              loss='categorical_crossentropy',
              metrics=['accuracy'])

# 2値分類問題の場合
model.compile(optimizer='rmsprop',
              loss='binary_crossentropy',
              metrics=['accuracy'])

# 平均二乗誤差を最小化する回帰問題の場合
model.compile(optimizer='rmsprop',
              loss='mse')

# 独自定義の評価関数を定義
import keras.backend as K

def mean_pred(y_true, y_pred):
    return K.mean(y_pred)

model.compile(optimizer='rmsprop',
              loss='binary_crossentropy',
              metrics=['accuracy', mean_pred])
```
compileメソッドでどのような学習処理を行うかを設定する

引数は以下の３つ
1. 最適化アルゴリズム optimizer（[リファレンス](https://keras.io/ja/optimizers/)）
最適化手法の識別子もしくはoptimizerクラスのインスタンスを与える
optimizerのインスタンスであればパラメータを設定できる
```python
sgd = optimizers.SGD(lr=0.01, decay=1e-6, momentum=0.9, nesterov=True)
model.compile(loss='mean_squared_error', optimizer=sgd)
```

2. 損失関数 loss（[リファレンス](https://keras.io/ja/losses/)）
損失関数の識別子、もしくは自分で定義した関数を関数として与える

3. 評価関数リスト metrics（[リファレンス](https://keras.io/ja/metrics/)）
評価関数の識別子、もしくは自分で定義した関数を関数として与える
分類問題では精度としてmetrics=['accuracy']を指定しがち

### 学習

KerasモデルはNumpy配列として入力データとラベルデータから学習する

```python
model = Sequential()
model.add(Dense(32, activation='relu', input_dim=100))
model.add(Dense(10, activation='softmax'))
model.compile(optimizer='rmsprop',
              loss='categorical_crossentropy',
              metrics=['accuracy'])

# ダミーデータ作成
import numpy as np
data = np.random.random((1000, 100))
labels = np.random.randint(10, size=(1000, 1))

# ラベルデータをカテゴリの1-hotベクトルにエンコードする
one_hot_labels = keras.utils.to_categorical(labels, num_classes=10)

# 各イテレーションのバッチサイズを32で学習を行なう
model.fit(data, one_hot_labels, epochs=10, batch_size=32)
```
1つの入力から10クラスの分類を行なう（カテゴリ分類）

学習を行うには一般的にfit関数を用いる（[リファレンス](https://keras.io/ja/models/sequential/)）


---


epochs
:	整数で，モデルを訓練するエポック数． エポックは，提供されるxおよびyデータ全体の反復

verbose
:	0, 1または2．詳細表示モード．0とすると標準出力にログを出力しない． 1の場合はログをプログレスバーで標準出力，2の場合はエポックごとに1行のログを出力する

validation_data
:	各エポックの損失関数や評価関数で用いられるタプル


---


# MNIST Training Tutorial

```python
# jupyter notebookでノート上にグラフを書くためのコード
%matplotlib inline
```

```python
# mnistのデータを読み込む
(x_train, y_train), (x_test, y_test) = mnist.load_data()
```

```python
# 読み込んだデータを画像として表示
for i in range(9):
    plt.subplot(3,3,i+1)
    plt.imshow(x_train[i], cmap='gray')
    plt.axis('off')
    plt.title("class {}".format(y_train[i]))
```
subplotで3×3個のグラフを作成
imshowで画像を描画
axis('off')で軸とラベルを削除

```python
# データの前処理

# データを行列に成型する
X_train = x_train.reshape(x_train.shape[0], img_rows, img_cols, 1)
X_test = x_test.reshape(x_test.shape[0], img_rows, img_cols, 1)

# データの型をfloat32に
X_train = X_train.astype('float32')
X_test = X_test.astype('float32')

# データの正規化
X_train /= 255
X_test /= 255
```

```python
# number of convolutional filters to use
nb_filters = 32
# size of pooling area for max pooling
nb_pool = 2
# convolution kernel size
nb_conv = 3
```


---


convolutional filter
:	畳み込みを計算するフィルター
    ![](https://gitlab.fixstars.com/tech/behavioral-cloning/uploads/690bacfa2589994f729705a5e0b47fca/image.png)
    
max pooling
:	次元の削減のために領域内の最も大きい値を残す

### Conv2D（[リファレンス](https://keras.io/ja/layers/convolutional/#conv2d)）
2次元の畳み込みレイヤーを指す

```python
model.add(Conv2D(nb_filters, (nb_conv, nb_conv), padding='valid', input_shape=(img_rows, img_cols,1)))
```
モデルの第一層ではinput_shapeを指定しなくてはならない

input_shapeは整数のタプルで、画像の場合（高さ、幅、チャンネル数）

paddingは畳み込みを画像の端にも正しく行うために、画像を覆うように0を敷き詰める操作のこと。
validでpaddingを行い、sameで行わない

第一引数はフィルター数、第二引数は畳み込みのカーネルの大きさをとる

### Activation（[リファレンス](https://keras.io/ja/layers/core/#activation)）

```python
model.add(Activation('relu'))
```

Activationは活性化関数（[リファレンス](https://keras.io/ja/activations/)）を指定できる

### MaxPooling2D（[リファレンス](https://keras.io/ja/layers/pooling/#maxpooling2d)）

引数pool_size（整数タプル）でMaxプーリングを行い、空間を圧縮するレイヤー
![](https://cdn-images-1.medium.com/max/1200/1*ReZNSf_Yr7Q1nqegGirsMQ@2x.png)

### Dropout （[リファレンス](https://keras.io/ja/layers/core/#dropout)）

第一引数のrate（0~1の浮動小数点数）の割合で入力ユニットをドロップする


---

optimizer='adadelta'
:	AdadeltaはAdaGradやRMSPropを改良したもので、新しい勾配情報を優先して計算し、かつ初期学習係数を必要としない


---


### Model::evaluate() （[リファレンス](https://keras.io/ja/models/model/#evaluate)）

テストモードで、モデルの損失値と評価値を返す

## Functional API

Sequential Modeとは異なり、LayerInstance(InputTensor) -> OutputTensor というリズムでレイヤーを重ねていく記法のこと

具体的には以下のようになる
```python
inputs = Input(shape=(784,))
x = Dense(64, activation='relu')(inputs)
x = Dense(64, activation='relu')(x)
predictions = Dense(10, activation='softmax')(x)
model = Model(input=inputs, output=predictions)
```

'Class()()'と書くことで作成したインスタンスに対して()関数を呼び出している

## Lambda（[リファレンス](https://keras.io/ja/layers/core/#lambda)）

```python
inputs = Input((10, ))
x0_4 = Lambda(lambda x: x[:, :5], output_shape=(5, ))(inputs)
x5_9 = Lambda(lambda x: x[:, 5:], output_shape=lambda input_shape: (None, int(input_shape[1]/2), ))(inputs)
d1 = Dense(10)(x0_4)
d2 = Dense(10)(x5_9)
```

- 任意の式をラップし、Layerオブジェクトのように扱う

- 引数は以下の4つ

1. **function**:評価する関数、ラムダ式で表すと楽、引数として渡す関数の第一引数は入力テンソルであり、テンソルの最初の次元はbatch_sizeの次元になっていることに注意
2. **output_shape**:第一引数が入力テンソルの関数かタプルを渡す、inputとshapeが同じなら省略可　タプルならばbatch_sizeの次元を含めないものでよいが、関数ならば含める（基本的にNone）
3. **mask**:？
4. **arguments**:関数に通されるキーワード引数の追加辞書