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


# モデルの学習
```
gcloud ml-engine jobs submit training object_detection_meat_master_`date +%m_%d_%Y_%H_%M_%S` \
    --runtime-version 1.9 \
    --job-dir=gs://${YOUR_GCS_BUCKET}/model_dir \
    --packages dist/object_detection-0.1.tar.gz,slim/dist/slim-0.1.tar.gz,/tmp/pycocotools/pycocotools-2.0.tar.gz \
    --module-name object_detection.model_main \
    --region us-central1 \
    --config object_detection/samples/cloud/cloud.yml \
    --model_dir=gs://${YOUR_GCS_BUCKET}/model_dir 
    --pipeline_config_path=gs://${YOUR_GCS_BUCKET}/data/ssdlite_mobilenet_v2_coco.config 
```