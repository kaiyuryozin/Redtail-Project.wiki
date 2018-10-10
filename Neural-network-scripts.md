# [Neural network scripts](https://github.com/NVIDIA-Jetson/redtail/wiki/Nets#neural-network-scripts)

当社のTrailNet DNNは、一般的なResNet-18アーキテクチャーに基づいており、いくつかの変更が加えられています（詳細は本書を参照してください）。

ResNetディレクトリのcaffe_srelu_resnet.pyスクリプトは、元のTrailsデータセットを使用してトレーニングの最初の段階で使用されるDNNアーキテクチャの説明であるprototxtファイルを生成します。

トレーニングの第2段階では、ネットワークが修正され、第2の「頭」が追加され、翻訳データセットで訓練されます。

この第2ヘッドの最後の層のみが訓練され、他のすべての層（畳み込みなど）は凍結される。

srelu-resnet-dragonnet.prototxtファイルには、第2ステップのネットワークアーキテクチャが含まれています。トレーニング中に、両方のネットワークでカスタムデータ拡張手法とカスタム損失機能が使用されます。

この機能は、python-layers.pyファイルのCaffe Pythonレイヤーとして実装されています。このファイルは、ジョブを起動するときにDIGITSで指定する必要があります。