# GcloudでのObject detection APIの学習

[ここ](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/running_pets.md)参照

## GCPプロジェクトの作成
[参照](https://cloud.google.com/resource-manager/docs/creating-managing-projects)

## Google clound SDKのインストール
[参照](https://cloud.google.com/sdk/downloads)

## Google Cloud Strageの設定
学習に用いるデータは全てGoogle Cloud Strage(GCS)にアップロードされている必要があります．
GCSへのファイルアップロードは全てGoogle clound SDKを用いて行うことができます．

まずはじめに以下のコマンドでGCS backetを作成します．
```
gsutil mb gs://meat_master/
```

ここで作成したbucket名は都度アクセスするので環境変数に登録しておきましょう．
```
export YOUR_GCS_BUCKET=meat_master
```

### アップロード対象ファイル
次に学習に用いるデータをアップロードします．
GCSにアップロードする必要のあるデータは以下のとおりです．

```
meat_master_label_map.pbtxt
meat_master_train.record
meat_master_val.record
ssdlite_mobilenet_v2_coco.config
model.ckpt.data-00000-of-00001
model.ckpt.index
model.ckpt.meta
```

- meat_master_label_map.pbtxt


meat_master_label_map.pbtxtは'./data/object_detection_api/data/meat_master_label_map.pbtxt'に保存されています．
pbtxtの記述方法の詳細については(ここ)[]を参照．

- meat_master_train(val).record


meat_master_train.recordとmeat_master_val.recordはcreate_meat_master_tf_record.pyを用いて作成されてtfrecordファイルです．
'./sh/create_meat_master_tf_record.sh'を用いてtfrecordを作成している場合， './data/object_detection_api/data/meat_master_train(val).record'に保存されています．

- ssdlite_mobilenet_v2_coco.config


google cloud上で行う学習の設定ファイルをです．
記述方法の詳細は[ここ](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/configuring_jobs.md)を参照．
基本的には'./data/object_detection_api/data/config/ssdlite_mobilenet_v2_coco.config'を用いてば大丈夫です．
このファイルは'./detector/research/object_detection/samples/config/ssdlite_mobilenet_v2_coco.config'のnum_classesとPATH_TO_BE_CONFIGUREDを編集したものです．

- model.ckpt.*

fine-tuningするために，学習済みのモデルファイルを指定します．
[ここ](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/detection_model_zoo.md)からモデルをダウンロードできます．
'./sh/download_pretrained_ssdlite_mobilenet_v2_coco.sh'を使用した場合，‘./data/object_detection_api/data/pretrained/ssdlite_mobilenet_v2_coco'以下に保存されます．


### アップロード方法
先ほど作成したbucketの./data/以下に全て保存します．

アップロードの方法は以下のとおりです．

```
gsutil cp <path>/<to>/<file_to_upload> gs://${YOUR_GCS_BUCKET}/data/
```

BUCKETの構成は現段階で以下のようになっています．

```
+ ${YOUR_GCS_BUCKET}/
  + data/
    - ssdlite_mobilenet_v2_coco.config
    - model.ckpt.index
    - model.ckpt.meta
    - model.ckpt.data-00000-of-00001
    - meat_master_label_map.pbtxt
    - meat_master_train.record
    - meat_master_val.record
```


# モデルの学習

google cloud上でモデルの学習を始める前に、以下２つの作業を行う必要があります。

1. tensorflow object detection APIのパッケージ化
2. Google cloud ML上で用いるクラスター用のconfigurationファイルの設定

## tensorflow object detection APIのパッケージ化
tensorflow object detection APIのコードのパッケージ化は行うために、
'tensorflow/models/research/'以下のディレクトリで以下のコマンドを実行してください。

```
# From tensorflow/models/research/
bash object_detection/dataset_tools/create_pycocotools_package.sh /tmp/pycocotools
python setup.py sdist
(cd slim && python setup.py sdist)
```

上記コマンドによって'dist/object_detection-0.1.tar.gz', 'slim/dist/slim-0.1.tar.gz', 及び'/tmp/pycocotools/pycocotools-2.0.tar.gz'が作成されます。

## Google cloud ML上で用いるクラスター用のconfigurationファイルの設定
Google cloud ML上でモデルを学習させるためには、クラスタマシン用のconfigurationファイルを設定する必要があります。
configurationファイルは'object_detection/samples/cloud/cloud.yml'上にあります。

また、meat master 2018の学習で用いたconfigファイルは'find_meats/data/object_detection_api/gcloud/cloud.yml'以下に保存されています。
runtimeVersionはデフォルトでは1.8ですが、ssdliteの場合、上手く動かなかったため、tensorflow1.9が用いられる1.9を使用しました。
runtimeversionの詳細については[ここ](https://cloud.google.com/ml-engine/docs/tensorflow/runtime-version-list)を参照。
また、学習データサイズの関係？でworkerCountやparameterServerCountもデフォルトの値だとOOMによって終了してしまうため、変更を加えました。(要調査)

## モデル学習
モデルの学習を始めます。 
'tensorflow/models/research/'以下で以下のコマンドを実行してください。

```
gcloud ml-engine jobs submit training object_detection_meat_master_`date +%m_%d_%Y_%H_%M_%S` \
    --runtime-version 1.9 \
    --job-dir=gs://${YOUR_GCS_BUCKET}/model_dir \
    --packages dist/object_detection-0.1.tar.gz,slim/dist/slim-0.1.tar.gz,/tmp/pycocotools/pycocotools-2.0.tar.gz \
    --module-name object_detection.model_main \
    --region us-central1 \
    --config object_detection/samples/cloud/cloud.yml \ # or find_meats/data/object_detection_api/gcloud/cloud.yml
    --model_dir=gs://${YOUR_GCS_BUCKET}/model_dir 
    --pipeline_config_path=gs://${YOUR_GCS_BUCKET}/data/ssdlite_mobilenet_v2_coco.config 
```

学習中のログは以下のコマンドで表示することができます。
```
gcloud ml-engine jobs stream-logs <job name>
```

# Tensorboard
tensorboardを使用することで学習中のパラメータ、グラフ、テストデータでの検証など様々な情報を可視化することができます。
tensorboardでgoogle clound MLで学習中のモデルは以下のコマンドで確認することができます。

```
# This command needs to be run once to allow your local machine to access your
# GCS bucket.
gcloud auth application-default login

tensorboard --logdir=gs://${YOUR_GCS_BUCKET}/model_dir
```

localhost:6006にアクセスするとtensorboardを確認できます。

# tensorflow graphのexport
Google cloud上でモデルの学習が終了したら、 tensorflow graph protoをlocal machineへimportすることでローカル環境での学習済みモデルの検証ができます。
学習済みのモデル(checkpoint)は上述の通りに学習を行った場合、'${YOUR_GCS_BUCKET}/model_dir'以下に保存されています。
検証に必要となるcheckpointファイルの形式は以下の通りです。

```
model.ckpt-${CHECKPOINT_NUMBER}.data-00000-of-00001
model.ckpt-${CHECKPOINT_NUMBER}.index
model.ckpt-${CHECKPOINT_NUMBER}.meta
```

必要なcheckpointのファイル名を確認したら'tensorflow/models/research'以下のディレクトリで以下のコマンドを実行してください。

```
# From tensorflow/models/research/
gsutil cp gs://${YOUR_GCS_BUCKET}/model_dir/model.ckpt-${CHECKPOINT_NUMBER}.* .
python object_detection/export_inference_graph.py \
    --input_type image_tensor \
    --pipeline_config_path object_detection/samples/configs/faster_rcnn_resnet101_pets.config \ # or find_meats/data/object_detection_api/data/config/ssd_mobilenet_v1_fpn_shared_box_predictor_640x640_coco14_sync.config
    --trained_checkpoint_prefix model.ckpt-${CHECKPOINT_NUMBER} \
    --output_directory exported_graphs
```
output_directoryは適宜変更してください。
デフォルトの状態だと、exported_graphs以下のディレクトリにモデルとfrozen graphが作成されます。


## tensorflow graphの可視化
上記で作成したinference modelはjupyter notebookを使用することで簡単に実験することができます。
詳細は[ここ](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/running_notebook.md)を参照