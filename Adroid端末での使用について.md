## 事前準備
基本は[Object detection tutorial](https://medium.com/tensorflow/training-and-serving-a-realtime-mobile-object-detector-in-30-minutes-with-cloud-tpus-b78971cf1193)の**Running on mobile with TensorFlow Lite**に従う。
[TensorFlowをソースからビルド](https://www.tensorflow.org/install/source)し、
[AndroidStudio](https://developer.android.com/studio/install)からSDK Managerを使ってSDKをインストール。
[Android NDK](https://developer.android.com/ndk/downloads/)は、解凍したらフォルダ名をndk-bundleに変更し、sdkフォルダへ移動。
BazelがNDK15以上に非対応と書いてあるが、最新版では対応しているよう。現在の最新版は、Bazel0.18.0、SDK28、NDK16b。

## tfliteファイルの作成
環境変数を追加
```
export CONFIG_FILE=gs://${YOUR_GCS_BUCKET}/data/pipeline.config
export CHECKPOINT_PATH=gs://${YOUR_GCS_BUCKET}/train/model.ckpt-2000
export OUTPUT_DIR=/tmp/tflite
```
tfliteに変換
```
python object_detection/export_tflite_ssd_graph.py \
--pipeline_config_path=$CONFIG_FILE \
--trained_checkpoint_prefix=$CHECKPOINT_PATH \
--output_directory=$OUTPUT_DIR \
--add_postprocessing_op=true
```
## 

 FIX IT