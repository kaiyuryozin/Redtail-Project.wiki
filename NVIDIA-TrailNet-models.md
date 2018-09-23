# TrailNet models
This document describes how to create TrailNet model from scratch using NVIDIA DIGITS.  
このドキュメントでは、NVIDIA DIGITSを使用してTrailNetモデルをゼロから作成する方法について説明します。
# Creating a dataset
First, we need to create a dataset in DIGITS. Follow the steps in this document.  
まず、DIGITSでデータセットを作成する必要があります。 [この文書の手順に従ってください](https://github.com/NVIDIA-Jetson/redtail/wiki/Datasets)。
# Training a model
Once the dataset is created, the model can be trained and fine-tuned using DIGITS.  
Follow the steps in this document.  
データセットが作成されると、DIGITSを使用してモデルを訓練し、微調整することができます。   
[この文書の手順に従ってください](https://github.com/NVIDIA-Jetson/redtail/wiki/Training-TrailNet-model)。
# Deploying a model
Once the model is trained, resulting .prototxt and .caffemodel files can be used by ROS nodes running on Jetson.   
The models can be used either in a simulator environment or on a real drone.  
モデルが訓練されると、結果として生成される.prototxtと.caffemodelファイルは、Jetson上で動作するROSノードによって使用されます。  
モデルは、[シミュレータ環境](https://github.com/NVIDIA-Jetson/redtail/wiki/Testing-in-Simulator)または[実際の無人機](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying)のいずれかで使用できます。  