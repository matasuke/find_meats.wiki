## 事前準備
基本は[Object detection tutorial](https://medium.com/tensorflow/training-and-serving-a-realtime-mobile-object-detector-in-30-minutes-with-cloud-tpus-b78971cf1193)と[Running on mobile with TensorFlow Lite](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/running_on_mobile_tensorflowlite.md)に従う。
[TensorFlowをソースからビルド](https://www.tensorflow.org/install/source)し、
[AndroidStudio](https://developer.android.com/studio/install)からSDK Managerを使ってSDKをインストール。
[Android NDK](https://developer.android.com/ndk/downloads/)は、解凍したらフォルダ名をndk-bundleに変更し、sdkフォルダへ移動。
BazelがNDK15以上に非対応と書いてあるが、最新版では対応しているよう。現在の最新版は、Bazel0.18.0、SDK28、NDK16b。

## TensorFlow Lite用にファイルを変換
環境変数を追加
```
export CONFIG_FILE=gs://${YOUR_GCS_BUCKET}/data/pipeline.config
export CHECKPOINT_PATH=gs://${YOUR_GCS_BUCKET}/train/model.ckpt-2000
export OUTPUT_DIR=/tmp/tflite
```
tfliteのgraphに変換
```
python object_detection/export_tflite_ssd_graph.py \
--pipeline_config_path=$CONFIG_FILE \
--trained_checkpoint_prefix=$CHECKPOINT_PATH \
--output_directory=$OUTPUT_DIR \
--add_postprocessing_op=true
```
flatbuffer形式に変換
```
bazel run --config=opt tensorflow/contrib/lite/toco:toco -- \
--input_file=$OUTPUT_DIR/tflite_graph.pb \
--output_file=$OUTPUT_DIR/detect.tflite \
--input_shapes=1,300,300,3 \
--input_arrays=normalized_input_image_tensor \
--output_arrays='TFLite_Detection_PostProcess','TFLite_Detection_PostProcess:1','TFLite_Detection_PostProcess:2','TFLite_Detection_PostProcess:3'  \
--inference_type=FLOAT \
--allow_custom_ops``
```
## 各種ファイル変更

```
cp /tmp/tflite/detect.tflite \
//tensorflow/contrib/lite/examples/android/app/src/main/assets
```


## アプリ作成
apk作成
[ここ](https://medium.com/@dribbleup/bunch-of-things-that-might-be-helpful-to-others-following-this-tutorial-a9960ade5b3f)を参考にオプションを少し変更
```
bazel build -c opt --cxxopt='--std=c++11' --fat_apk_cpu=armeabi-v7a tensorflow/contrib/lite/examples/android:tflite_demo
```
端末へのインストール
```
adb install bazel-bin/tensorflow/contrib/lite/examples/android/tflite_demo.apk
```

 FIX IT