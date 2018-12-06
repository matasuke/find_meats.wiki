# Tensorflow Object Detection API
tensorflow object detection APIはFaster R-CNN, SSDなどといった物体検出アルゴリズムを使いやすい形にラッピングしたツールです。
モデル名やパラメーターなどを設定したconfigファイルを準備するだけで物体検出のアルゴリズムを学習させることが可能です。
詳細は[tensorflow object detection API](https://github.com/tensorflow/models/tree/master/research/object_detection)を参照して下さい。

正直公式の説明は分散しすぎて分かりづらい。
[Tensorflow Object Detection API - Finetuning with your own dataset](https://adriannunez.github.io/tensorflow-object-detection-api/)の方が体系的にまとまっていてわかりやすい。

## 事前準備
[Installation](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/installation.md)に従って、インストールを行う。
必要なライブラリ群はpipenvで既にインストール済みなので、その他の設定を行う。

### COCO API
```
# now you are at find_meats/
cd ..
git clone https://github.com/cocodataset/cocoapi.git
cd cocoapi/PythonAPI
make
cp -r pycocotools ../../find_meats/find_meats/detector/research/
```

### Protobuf(Ubuntu)
```
# From tensorflow/models/research/
protoc object_detection/protos/*.proto --python_out=.
```
上記でエラーが出る場合は、
```
# From tensorflow/models/research/
wget -O protobuf.zip https://github.com/google/protobuf/releases/download/v3.0.0/protoc-3.0.0-linux-x86_64.zip
unzip protobuf.zip

./bin/protoc object_detection/protos/*.proto --python_out=.
```

### Protobuf(mac)
```
brew install protobuf

# From tensorflow/models/research/
protoc object_detection/protos/*.proto --python_out=.
```

### PYTHONPATHへのライブラリ追加
```
# From tensorflow/models/research/
echo 'export PYTHONPATH=$PYTHONPATH:`pwd`:`pwd`/slim' > ~/.bashrc
```

### インストールのテスト
```
python object_detection/builders/model_builder_test.py
```

上記のコードを実行してエラーが出なかったら上手くいってる。


## データセットの変換
Tensorflow Object Detection APIではTf.slimを用いてデータを読み込みます。
Tf.slimでは、使用するデータを記述したexamplesファイルが必要になります。
まず始めに、examplesファイルの生成方法、そして次にMEAT_MASTER_2018のtfrecordsへの変換方法について記述します。

### examplesデータの作成
'MEAT_MASTER_2018/train'のディレクトリ内に’meat_master_2018_train.txt’というファイル名でexamplesファイルを作成して下さい。
このファイルには、学習に用いるアノテーションファイル名を拡張子を除いた形で記述します。
したがってファイルの内容は以下のようになります。

```
00000
00001
00002
00003
...
...
...
...
00991
00992
00993
00994
00995
00996
```

ファイルのindexingはファイルの数に応じて変更して下さい。
vimを使っている場合は、マクロを使用すると楽に上記のファイルを作成できます。
```
00000
qq
yyp$[ctr]+a
q

1000@q
```
上記を実行すると1000行分のindexingを作成します。

### tfrecordsの作成
以下のコマンドでtfrecordsへ変換できます。
```
pipenv run python ./find_meats/data/create_meat_master_tf_record.py \
--dataset_dir data/MEAT_MASTER_2018/train \
--output_dir ./data/detector/data output_name meat_master_2018 \
--label_map_path data/object_detection_api/data/meat_master_label_map.pbtxt \
--examples_path data/MEAT_MASTER_2018/train/meat_master_2018_train.txt \
--val_ratio 0.05
```

#### オプション詳細
- dataset_dir
tfrecordsへ変換するデータセットを指定します。
convert2voc_format.pyを用いて変換されたMEAT_MASTER_2018のデータセットを指定して下さい。

- output_dir
tfrecordsの出力先を指定します。

- label_map_path
class名とclass IDの対応関係を示したpbtxtファイルへのパスを指定します。
pbtxtファイルのフォーマット詳細は'data/detector/data/meat_master_label_map.pbtxt'を参照して下さい。

- examples_path 　
examplesファイルへのパスを指定して下さい。

- val_ratio
  検証用のデータサイズを指定します。指定したデータセットからval_ratioの割合でランダムで選択されます。

## configファイルの準備
学習にはssdlite_mobilenet_v2_cocoをfine tuningして行います。
その他のモデルについては、[Tensorflow detection model zoo](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/detection_model_zoo.md)で確認することができます。

以下のコマンドで学習済みのモデルをダウンロードできます。

```
sh ./sh/download_pretrained_ssdlite_mobilenet_v2_coco.sh
```

configファイルは'data/object_detection_api'
configファイルの記述については[Configuring the Object Detection Training Pipeline](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/configuring_jobs.md)を参照。
基本的にはデフォルトのファイル('./data/detector/models/model/ssd_mobilenet_v1_fpn_shared_box_predictor_640x640_coco14_sync.config') のデフォルト設定のままで学習を行います。

