このドキュメントでは、プロジェクトによって使用または実装されるROSノードについて説明します。
```
1. Camera node
2. DNN node
 2.1 TrailNet  
 2.2 YOLO  
 2.3 INT8 inference  
 2.4 Running tests  
3. Controller node
4. Image publisher node
```
# Camera node
カメラノード（gscam）は、標準ROSイメージメッセージを使用して/ camera / image_rawトピックにパブリッシュします。  
これは、TrailNet DNNや障害回避などの他のノードに情報を提供するマスターソースです。
# DNN node
caffe_rosノードは、TensorRTライブラリを使用してDNN推論をサポートします。  
このノードは現在、分類（TrailNet）、YOLOベースのオブジェクト検出、回帰およびセマンティックセグメンテーションなどのCaffeモデルをサポートしています。  
  
ノードは、ネットワークのタイプと後処理オプション（TrailNetとYOLOなど）によって、さまざまな形式のメッセージを生成します。  

メッセージのヘッダーのタイムスタンプは、対応するカメラメッセージのタイムスタンプと同じです。  
 これにより、デバッグおよびロギングの目的でDNN出力および他のノードとの画像フレームの同期が簡単になります。
### TrailNet
このノードは、標準画像メッセージを使用してDNN（例えば、softmax層）の出力をパブリッシュする。

softmax層のような1D出力の場合、公開画像の寸法は1x1xCであり、Cは層のサイズである（例えば、TrailNet出力層の場合は6、ImageNetのsoftmax層の場合は1000）。  

メッセージのエンコードフィールドは、32FCXXXという形式です（XXXはチャネル数に等しい）。  
たとえば、TrailNetの場合：32FC6、ImageNetの場合：32FC1000。   
32は32ビットを意味し、Fは浮動を意味します。  
詳細については、ROSのマニュアルを参照してください。  

データフィールドにはDNNの出力がバイト配列形式で格納されているため、32ビットのfloat型にキャストする必要があります。  
デフォルトのトピック名は/caffe_ros/network/outputですが、起動ファイルまたはコマンドラインを使用して変更できます。  

ノードには2つのパラメータが必要です。

prototxt_path - Caffeモデルの.prototxtファイルへのパス  
model_path - Caffeモデルバイナリファイルへのパスさらに、入出力レイヤ名（input_layer / output_layer）のような他のパラメータも正しく設定されていることを確認してください。  

TrailNetのコマンドラインの例：  
```
rosrun caffe_ros caffe_ros_node __name:=trails_dnn _prototxt_path:=/data/src/redtail/models/pretrained/TrailNet_SResNet-18.prototxt _model_path:=/data/src/redtail/models/pretrained/TrailNet_SResNet-18.caffemodel _output_layer:=out
```
注意：rosrunを使用する場合は、パラメータにシステムパラメータの_（__）を接頭辞として使用し、値を割り当てるときは=を使用してください。

DNNノードが何らかのデータを生成していることを確認するには、カメラノード（gscamまたはimage_pubノード経由の実カメラ）が実行されていることを確認し、rostopic echo / trails_dnn / network / outputを実行します。  

 出力の例：
```
header: 
  seq: 201
  stamp: 
    secs: 1501106944
    nsecs: 796543294
  frame_id: ''
height: 1
width: 1
encoding: 32FC6
is_bigendian: 0
step: 24
data: [110, 74, 230, 58, 135, 125, 95, 60, 228, 14, 124, 63, 133, 26, 6, 61, 156, 75, 115, 63, 91, 87, 138, 60]
```
データバイト配列をfloat配列に変換するには、次の単純なPythonスクリプトを使用します。
```
import struct
data = bytearray([110, 74, 230, 58, 135, 125, 95, 60, 228, 14, 124, 63, 133, 26, 6, 61, 156, 75, 115, 63, 91, 87, 138, 60])
print(struct.unpack('<%df' % (len(data) / 4), data))
```
### YOLO
### INT8 inference
### Running tests
# Controller node
# Image publisher