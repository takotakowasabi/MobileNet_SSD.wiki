SSDについて
==
Object Detection
:	オブジェクト候補領域の検出とクラス分類を同時に行うタスクのこと
    SSDはこれを単一のネットーワークで行う

## Network Architecture

![](https://gitlab.fixstars.com/tech/EDEN/mobilenet-SSD/uploads/78f3e173b7131ee139113d00fd82b816/image.png)

- ベースとなるネットワークはVGG-16
- ネットワークが**multi-scale feature map**を持つ
    - 解像度によって検出するオブジェクトのスケールを分ける
    - 大きい解像度のものは小さいオブジェクトを担当し、小さい解像度のものは大きいオブジェクトを担当する
- 図の最後から２番目のレイヤをpredictor layerと呼ぶことがある


---


#### VGG16
![](https://cdn-ak.f.st-hatena.com/images/fotolife/a/aidiary/20170110/20170110200655.png)

```python
from keras.applications.vgg16 import VGG16
model = VGG16(include_top=True, weights='imagenet', input_tensor=None, input_shape=None)
```


---


## Default Box

![](https://gitlab.fixstars.com/tech/EDEN/mobilenet-SSD/uploads/f3fcb20feadf45f364b88c1eeb91edcd/image.png)

ここ分かりやすかった→[リンク](https://avinton.com/blog/2018/03/single-shot-multibox-detector-explained1/)

DefaultBoxは画像内のオブジェクトの位置を予測するために置かれる8732個（SSD300の場合）の長方形で、その枠ごとに予測値を計算する

DefaultBoxの役割は自信と物体との距離（loc）と、その物体は何か（conf）を予測すること
→　それぞれのDefaultBoxに対してネットワークがオブジェクトクラスごとの予測値を出力する

背景以外に対して高い予測値を出した枠を選定し、そこから予測値が高いもの優先的に残す
ここで重なり度合いをIoU（Intersection over Union）を用いて判定する

![](https://i1.wp.com/avinton.com/wp-content/uploads/2018/03/Screen-Shot-2018-02-23-at-2.09.23-PM.png?w=651&ssl=1)

データとしては画像と正解短形、分類クラスを与える

解像度ごとに異なるアスペクト比のDefaultBoxが与えられる

## 損失関数

全体の目的誤差関数は位置特定誤差（loc）と確信度誤差（conf）の重み付き和となる

- total loss
![](https://camo.qiitausercontent.com/042ed30b5ba911e869234452f559320c01b7d36c/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f3132343433302f33373737646439622d353164352d376465612d643463612d3137393738643535623438382e706e67)

- loc
![](https://camo.qiitausercontent.com/0852b4eb50bd1ca7891e4e48ea223b7193cd8943/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f3132343433302f65303837383037662d363737362d646136372d326438382d3839393065353238326531642e706e67)

![](https://camo.qiitausercontent.com/7fafa17f51e978874afd7cee2d6f810ba229ba88/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f3132343433302f63303866616466302d366366312d396234622d356330642d6330653962393034363966612e706e67)

- conf
![](https://camo.qiitausercontent.com/4561d7a21cf08f29058b4f8d484281775b4a5775/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f3132343433302f32323838643433632d636364352d666438352d313332322d3235666334326166653132622e706e67)

## Hard-Negative Mining

各解像度の特徴マップごとにDefaultBoxを適用すると、DefaultBoxの数が膨大になり、アイテム候補領域でないNagativeBoxが多くなってしまう
→　よって正解短形（ground truth boxes）と重り率の低いものは学習させないようにし、PositiveBoxとNagativeBoxの比を、だいたい**1:3**にする