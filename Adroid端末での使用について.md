# 事前準備
基本は[Object detection tutorial](https://medium.com/tensorflow/training-and-serving-a-realtime-mobile-object-detector-in-30-minutes-with-cloud-tpus-b78971cf1193)の**Running our model on Android**に従う。
[TensorFlowをソースからビルド](https://www.tensorflow.org/install/source)し、
[AndroidStudio](https://developer.android.com/studio/install)からSDK Managerを使ってSDKをインストール。
[Android NDK](https://developer.android.com/ndk/downloads/)は、解凍したらフォルダ名をndk-bundleに変更し、sdkフォルダへ移動。
BazelがNDK15以上に非対応と書いてあるが、Bazel0.18.0とNDK16bで動いた。



 FIX IT