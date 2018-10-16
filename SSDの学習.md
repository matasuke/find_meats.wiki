# SSDの学習方法
SSD-tenforflowを用いてモデルの学習を行うには、事前にMEAT_MASTER_2018をtfrecordsフォーマットに変換する必要があります。
ここではtfrecordsへ変換し、実際にSSDで学習を行うまでのプロセスを記述します。

## データ統計情報の編集
[matasuke/SSD-tensorflow](https://github.com/matasuke/SSD-Tensorflow)の
'datasets/meat_master_2018.py'のデータ統計情報について編集します。

TRAIN_STATISTICS及びTEST_STATISTICS, SPLITS_TO_SIZESをデータセットのにん任意の値に編集して下さい。
これは今度、データセットの分布情報を自動取得するように修正する予定です。

# MEAT_MASTER_2018の変換
データ統計情報を編集したらtfrecordsフォーマットにデータを変換します。
変換対象となるデータセットは'find_meats/data/convert2voc_format.py'によりgogle drive内部の肉データをMEAT_MASTER_2018に変換したもうのです。
以下スクリプトによってデータセットをtfrecordsフォーマットに変換します。

'''
DATASET_DIR=<path>/<to>/<meat_master_2018>/train/
OUTPUT_DIR=./find_meats/detector/tfrecords
python find_meats/detector/tf_convert_data.py \
    --dataset_name=meatmaster \
    --dataset_dir=${DATASET_DIR} \
    --output_name=meat_master_2018_train \
    --output_dir=${OUTPUT_DIR}
'''

test,valデータを用いる場合は適宜オプションを変更して下さい。

# SSDモデルの学習
SSDモデルの学習にはVGG300またはVGG512を用いてpre-trainedされたモデルを用いてfine-tunigします。
基本的なトレーニングの方法は以下のとおりです。

'''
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
'''

CHECKPOINT_PATHはzip形式で圧縮されているので事前に解凍して下さい。

## オプション詳細
|   parameter                       | default        | description                                                     
                                             |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| loss_alpha                        | 1              | Alpha parameter in the loss function.                                  
                                             |
| negative_rati                     | 3              | Negative ratio in the loss function.                            
                                             |
| match_threshold                   | 0.5            | Matching threshold in the loss function.                        
                                             |    
| train_dir                         | '/tmp/tfmodel/ | Directory where checkpoints and event logs are written to.      
                                             |
| num_clones                        | 1              | Number of model clones to deploy.                               
                                             |
| clone_on_cpu                      | False          | Use CPUs to deploy clones.                                      
                                             |
| num_readers                       | 4              | The number of parallel readers that read data from the dataset.                                     |
| num_preprocessing_threads         | 4              | The number of threads used to create the batches.               
                                             |
| log_every_n_steps                 | 10             | The frequency with which logs are print.                        
                                             |
| save_summaries_secs               | 600            | The frequency with which summaries are saved, in seconds.       
                                             |
| save_interval_secs                | 600            | The frequency with which the model is saved, in seconds.                                                     
                                             |
| gpu_memory_fraction               | 0.8            | GPU memory fraction to use.                                                                                                                                                                            
                                             |
| weight_decay                      | 0.00004        | The weight decay on the model weights                           
                                             |
| optimizer                         | rmsprop        | The name of the optimizer, one of "adadelta", "adagrad", "adam","ftrl", "momentum", "sgd" or "rmsprop"|
| adadelta_rho                      | 0.95           | The decay rate for adadelta.                                    |
| adagrad_initial_accumulator_value | 
