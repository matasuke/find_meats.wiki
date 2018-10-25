# 編集済みアノテーションデータの変換
画像データはCICPディレクトリの'processed', 'pictures'以下に、アノテーションデータは'labels'以下のディレクトリにあることを前提にしています。
labelimgを用いて編集されたアノテーションフォーマットはVOデータセットで用いられるフォーマットと微妙に異なります。
また、画像データが各サブディレクトリに分散している、かつ命名規則がバラバラになっております。

そこで、各編集済みデータの命名規則を統一し、アノテーションフォーマットをVOCのものに変換する必要があります。

以下のスクリプトで編集済みアノテーションファイル及びそれに対応する画像ファイルをまとめたVOCフォーマットのデータセットを構築することができます。
```
pipenv run python ./find_meats/data/convert2voc_firmat.py \
--dataset_name 'MEAT_MASTER2018' \
--output_dir <path>/<to>/<preferred_dir> \
--dataset_dir <path>/<to>/<CICP_dir> \
--name-indexing \
```

## オプション詳細
- dataset_name
  - 保存するデータセットの名前、とりあえずはMEAT_MASTER2018
- output_dir
  - 編集済みデータセットの出力先ディレクトリ
- dataset_dir
  - アノテーションと画像を含むホームディレクトリ、google driveのCICPホームを指定すれば良い。
- name-indexing
  - 変換後のパスをindexingするかどうか。オプションを指定しない場合、デフォルトの名前が使用されます。