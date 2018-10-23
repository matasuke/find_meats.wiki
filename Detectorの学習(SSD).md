# SSDの学習方法
SSD-tenforflowを用いてモデルの学習を行うには、事前にMEAT_MASTER_2018をtfrecordsフォーマットに変換する必要があります。
ここではtfrecordsへ変換し、実際にSSDで学習を行うまでのプロセスを記述します。

## データ統計情報の編集
[matasuke/SSD-tensorflow](https://github.com/matasuke/SSD-Tensorflow)の
'datasets/meat_master_2018.py'のデータ統計情報について編集します。

TRAIN_STATISTICS及びTEST_STATISTICS, SPLITS_TO_SIZESをデータセットの任意の値に編集して下さい。
これは今度、データセットの分布情報を自動取得するように修正する予定です。

# MEAT_MASTER_2018の変換
データ統計情報を編集したらtfrecordsフォーマットにデータを変換します。
変換対象となるデータセットは'find_meats/data/convert2voc_format.py'によりgogle drive内部の肉データをMEAT_MASTER_2018に変換したもうのです。
以下スクリプトによってデータセットをtfrecordsフォーマットに変換します。

```
DATASET_DIR=<path>/<to>/<meat_master_2018>/train/
mkdir ./find_meats/detector/tfrecords
OUTPUT_DIR=./find_meats/detector/tfrecords
python find_meats/detector/tf_convert_data.py \
    --dataset_name=meat_master \
    --dataset_dir=${DATASET_DIR} \
    --output_name=meat_master_2018_train \
    --output_dir=${OUTPUT_DIR}
```

test,valデータを用いる場合は適宜オプションを変更して下さい。

# SSDモデルの学習
SSDモデルの学習にはVGG300またはVGG512を用いてpre-trainedされたモデルを用いてfine-tunigします。
基本的なトレーニングの方法は以下のとおりです。

```
DATASET_DIR=./find_meats/detector/tfrecords
TRAIN_DIR=./find_meats/detector/logs/
CHECKPOINT_PATH=./find_meats/detector/checkpoints/ssd_300_vgg.ckpt
python ./find_meats/detector/train_ssd_network.py \
    --train_dir=${TRAIN_DIR} \
    --dataset_dir=${DATASET_DIR} \
    --dataset_name=meat_master_2018 \
    --num_classes=12 \
    --dataset_split_name=train \
    --model_name=ssd_300_vgg \
    --checkpoint_path=${CHECKPOINT_PATH} \
    --save_summaries_secs=60 \
    --save_interval_secs=600 \
    --weight_decay=0.0005 \
    --optimizer=adam \
    --learning_rate=0.001 \
    --batch_size=32
```

CHECKPOINT_PATHはzip形式で圧縮されているので事前に解凍して下さい。

## オプション詳細
|   parameter                       | default        | description                                               |
|-----------------------------------|----------------|-----------------------------------------------------------|
| loss_alpha                        | 1              | Alpha parameter in the loss function.                     |
| negative_rati                     | 3              | Negative ratio in the loss function.                      |
| match_threshold                   | 0.5            | Matching threshold in the loss function.                  |
| train_dir                         | '/tmp/tfmodel/ | Directory where checkpoints and event logs are written to.|
| num_clones                        | 1              | Number of model clones to deploy.                         |
| clone_on_cpu                      | False          | Use CPUs to deploy clones.                                |
| num_readers                       | 4              | The number of parallel readers that read data from the dataset.|
| num_preprocessing_threads         | 4              | The number of threads used to create the batches.         |
| log_every_n_steps                 | 10             | The frequency with which logs are print.                  |
| save_summaries_secs               | 600            | The frequency with which summaries are saved, in seconds. |
| save_interval_secs                | 600            | The frequency with which the model is saved, in seconds.  |     
| gpu_memory_fraction               | 0.8            | GPU memory fraction to use.                               |                         
| weight_decay                      | 0.00004        | The weight decay on the model weights                     |
| optimizer                         | rmsprop        | The name of the optimizer, one of "adadelta", "adagrad", "adam","ftrl", "momentum", "sgd" or "rmsprop"|
| adadelta_rho                      | 0.95           | The decay rate for adadelta.                              |
| adagrad_initial_accumulator_value | 0.1            | Starting value for the AdaGrad accumulators.              |
| adam_beta1                        | 0.9            | The exponential decay rate for the 1st moment estimates.  |
| adam_beta2                        | 0.999          | The exponential decay rate for the 2nd moment estimates.  |
| opt_epsilon                       | 1.0            | Epsilon term for the optimizer.                           |
| ftrl_learning_rate_power          | -0.5           | The learning rate power.                                  |
| ftrl_initial_accumulator_value    | 0.1            | Starting value for the FTRL accumulators.                 |
| ftrl_l1                           | 0.0            | The FTRL l1 regularization strength.                      |
| ftrl_l2                           | 0.0            | The FTRL l2 regularization strength.                      |
| momentum                          | 0.9            | The momentum for the MomentumOptimizer and RMSPropOptimizer. |
| rmsprop_momentum                  | 0.9            | Momentum.                                                 |
| rmsprop_decay                     | 0.9            | Decay term for RMSProp.                                   |
| learning_rate_decay_type          | exponential    | Specifies how the learning rate is decayed. One of "fixed", "exponential", or "polynomial       |
| end_learning_rate                 | 0.0001         | The minimal end learning rate used by a polynomial decay learning rate |
| label_smoothing                   | 0.0            | The amount of label smoothing.                            |
| learning_rate_decay_factor        | 0.94           | Learning rate decay factor.                               |
| num_epochs_per_decay              | 2.0            | Number of epochs after which learning rate decays.        |
| moving_average_decay              | None           | The decay to use for the moving average. If left as None, then moving averages are not used. |
| dataset_name                      | imagenet       | The name of the dataset to load.                          |
| num_classes                       | 21             | Number of classes to use in the dataset.                  |
| dataset_split_name                | train          | The name of the train/test split.                         |
| dataset_dir                       | None           | The directory where the dataset files are stored.         |
| labels_offset                     | 0              | An offset for the labels in the dataset. This flag is primarily used to evaluate the VGG and ResNet architectures which do not use a background class for the ImageNet dataset. |
| model_name                        | ssd_300_vgg    | The name of the architecture to train.                   |
| preprocessing_name                | None           | The name of the preprocessing to use. If left as `None`, then the model_name flag is used. |
| batch_size                        | 32             | The number of samples in each batch.                     |
| train_image_size                  | None           | Train image size                                         |
| max_number_of_steps               | None           | The maximum number of training steps.                    |
| checkpoint_path                   | None           | The path to a checkpoint from which to fine-tune.        |
|checkpoint_model_scope             | None           | Model scope in the checkpoint. None if the same as the trained model. |
| checkpoint_exclude_scopes         | None           | Comma-separated list of scopes of variables to exclude when restoring from a checkpoint. |
| trainable_scopes                  | None           | Comma-separated list of scopes to filter the set of variables to train. By default, None would train all the variables.|
| ignore_missing_vars               | False          | When restoring a checkpoint would ignore missing variables.|   

ハイパーパラメーター多すぎてコード読み込まないとわからない部分も多いからそのうちやる。
とりあえずは上記の設定でやってみる。

# 性能評価
テストデータを用いた性能評価は以下のスクリプトで実行できます。
事前にMEAT_MASTER_2018のtestデータが必要です。
評価指標であるmAPについては[ここ](https://medium.com/@jonathan_hui/map-mean-average-precision-for-object-detection-45c121a31173)を参照
```
TRAIN_DIR=./find_meats/detector/logs/
DATASET_DIR=./find_meats/detector/tfrecords
EVAL_DIR=${TRAIN_DIR}/eval
python eval_ssd_network.py \
    --eval_dir=${EVAL_DIR} \
    --dataset_dir=${DATASET_DIR} \
    --dataset_name=meat_master_2018 \
    --dataset_split_name=test \
    --model_name=ssd_300_vgg \
    --checkpoint_path=${TRAIN_DIR} \
    --wait_for_checkpoints=True \
    --batch_size=1 \
    --max_num_batches=500
```

## オプション詳細

|   parameter                       | default        | description                                               |
|-----------------------------------|----------------|-----------------------------------------------------------|
| select_threshold                  | 0.01           | Selection threshold.                                      |
| select_top_k                      | 400            | Select top-k detected bounding boxes.                     |
| keep_top_k                        | 200            | Keep top-k detected objects.                              |
| nms_threshold                     | 0.45           | Non-Maximum Selection threshold.                          |
| matching_threshold                | 0.5            | Matching threshold with groundtruth objects.              |
| eval_resize                       | 4              | Image resizing: None / CENTRAL_CROP / PAD_AND_RESIZE / WARP_RESIZE.  |
| eval_image_size                   | None           | Eval image size.                                          |
| remove_difficult                  | True           | Remove difficult objects from evaluation.                 |
| num_classes                       | 21             | Number of classes to use in the dataset.                  |
| batch_size                        | 1              | The number of samples in each batch.                      |
| max_num_batches                   | None           | Max number of batches to evaluate by default use all.     |
| master                            | ''             | The address of the TensorFlow master to use.              |
| checkpoint_path                   | /tmp/tfmodel/  | The directory where the model was written to or an absolute path to a checkpoint file           |
| eval_dir'                         | /tmp/tfmodel/  | Directory where the results are saved to.                 |
| num_preprocessing_threads         | 4              | The number of threads used to create the batches.         |
| dataset_name                      | imagenet       | The name of the dataset to load.                          |
| dataset_split_name                | test           | The name of the train/test split.                         |
| dataset_dir                       | None           | The directory where the dataset files are stored.         |
| model_name                        | inception_v3   | The name of the architecture to evaluate.                 |
| preprocessing_name                | None           | The name of the preprocessing to use. If left as `None`, then the model_name flag is used. |
| moving_average_decay              | None           | The decay to use for the moving average. If left as None, then moving averages are not used. |
| gpu_memory_fraction               | 0.1            | GPU memory fraction to use.                               |
| wait_for_checkpoints              | False           | Wait for new checkpoints in the eval loop.               |

これもOption多すぎ、よく分からん。
difficultをevaluationデータに含まないoptionがあるから、annotation時に設定してれば省くことができた模様。

# ImageNetのみPre-trained
imagenetのみをpre-trainする　scriptも提供されている。
詳細は[SSD-Tensorflow](https://github.com/matasuke/SSD-Tensorflow)