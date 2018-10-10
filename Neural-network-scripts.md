# [Neural network scripts](https://github.com/NVIDIA-Jetson/redtail/wiki/Nets#neural-network-scripts)

　TrailNet DNNは、一般的な`ResNet-18`アーキテクチャーに基づいており、いくつかの変更が加えられています（詳細は[本書](https://arxiv.org/abs/1705.02550)を参照してください）。

ResNetディレクトリの`caffe_srelu_resnet.py`スクリプトは、元の`Trails`データセットを使用してトレーニングの最初の段階で使用されるDNNアーキテクチャの説明である`prototxt`ファイルを生成します。

トレーニングの第2段階では、ネットワークが修正され、第2の「ヘッド」が追加され、翻訳データセットで訓練されます。

この第2ヘッドの最後の層のみが訓練され、他のすべての層（畳み込みなど）は凍結される。

`srelu-resnet-dragonnet.prototxt`ファイルには、第2ステップのネットワークアーキテクチャが含まれています。  
  
トレーニング中に、両方のネットワークでカスタムデータ拡張手法とカスタム損失機能が使用されます。

この機能は、`python-layers.py`ファイルのCaffe Pythonレイヤーとして実装されています。  

このファイルは、ジョブを起動するときにDIGITSで指定する必要があります。