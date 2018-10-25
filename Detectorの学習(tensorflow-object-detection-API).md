# Tensorflow Object Detection API
tensorflow object detection APIはFaster R-CNN, SSDなどといった物体検出アルゴリズムを使いやすい形にラッピングしたツールです。
モデル名やパラメーターなどを設定したconfigファイルを準備するだけで物体検出のアルゴリズムを学習させることが可能です。
詳細は![tensorflow object detection API](https://github.com/tensorflow/models/tree/master/research/object_detection)を参照して下さい。

正直公式の説明は分散しすぎて分かりづらい。
![Tensorflow Object Detection API - Finetuning with your own dataset](https://adriannunez.github.io/tensorflow-object-detection-api/)の方が体系的にまとまっていてわかりやすい。

## 事前準備
![Installation](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/installation.md)に従って、インストールを行う。
必要なライブラリ群はpipenvで既にインストール済みなので、その他の設定を行う。

### COCO API
```
# now you are at find_meats/
cd ..
git clone https://github.com/cocodataset/cocoapi.git
cd cocoapi/PythonAPI
make
cp -r pycocotools ../../find_meats/find_meats/detector/models/research/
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
···
python object_detection/builders/model_builder_test.py
···

上記のコードを実行してエラーが出なかったら上手くいってる。


## データセットの変換