# [Launch Sequence and Flying](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying)
　このページでは、Jetson TX1 / TX2コンパニオンコンピュータでコードを実行する無人機を準備し飛行する方法について説明します。  
すべての手順を読み、理解し、 コンポーネントは期待どおりに動作します。  

 　[Safety](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#safety)  
 　[Pre-launch stepsy](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#pre-launch-stepsy)  
 　　[Powering on](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#powering-on)  
 　　[Jetson initialization](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#jetson-initialization)  
 　　[Building the code](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#building-the-code)  
 　[Running the code](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#running-the-code)  
　　[Running all drone and ground station components](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#running-all-drone-and-ground-station-components)  
　　　[Navigation components](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#navigation-components)  
　　　[Joystick](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#joystick)  
　　　[Controller](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#controller)  
 　　[Running drone and ground station components separately]()  
　　　[MAVROS node](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#mavros-node)  
　　　[Camera node](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#camera-node)  
　　　[TrailNet DNN node](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#trailnet-dnn-node)  
　　　[Object detection (YOLO) DNN node](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#object-detection-yolo-dnn-node)  
 　[Flyingy](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#flyingy)  
 　[Troubleshootingy](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#troubleshootingy--)   
　　[Camera](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#camera)   
　　[DNN nodes](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Launch-Sequence-and-Flying#dnn-nodes)  

# 　[Safety](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#safety-warning)
無人機で飛行できる安全な環境を確保してください。

* すべての関連する地方の法律および規則をよく理解し、従ってください。
* トランスミッターからドローモーターを「キルスイッチ」を介して直接無効にする方法があることを確認し、指示に従ってこのスイッチを設定してください。
* 最初の実験では、RC飛行機と無人飛行が可能なオープンフィールドで無人機を飛行することを推奨します。安全対策として、ロープとロープを使用してドローンを地面に縛ることを推奨します。
* Jetsonでコードを実行して自律モードに切り替える前に、無人機でステッチを飛ばして問題がないことを確認してください。  
# 　[Pre-launch stepsy](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#pre-launch-steps)  
飛行前にいくつかのステップを実行する必要があります。
## 　　[Powering on](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#powering-on)  
* バッテリーを接続して無人機の電源を入れます。
* 安定化と視覚オドメトリーのためにPX4FLOWモジュールを使用する場合は、次のようにします。  
　* Pixhawkの初期化ビープ音を待ってから、無人機を地上20〜30cm持ち上げてください。  
　* 無人機のLEDランプが緑色になるのを待ちます（Iris +とPixhawkが使用されている場合）。PX4FLOWは初期化されます。  
　* 無人機を地面に戻す  
* バッテリーのコンパートメントを閉じ、アームボタンを押したままPixhawkを腕で握ってください。  
ボタンのLEDランプが速く短く点滅するはずですが、そうなると無人機が作動します。  
そうでない場合は、ハードウェアとPixhawkのファームウェアを再確認してください。
## 　　[Jetson initialization](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#jetson-initialization)  
Jetsonにも電源が供給されていることを確認してください。  
Jetsonが起動するまで数分待ってからWiFiネットワークに接続してください。次に、SSHをボードに接続します。  
```
ssh nvidia@10.42.0.1
```
このログイン処理を高速化し、ログインごとにパスワードを入力しないようにするには、次の別名を定義できます。  
```
alias sshtx="sshpass -p 'nvidia' ssh nvidia@10.42.0.1"
```
これは、Jetsonで使用されるデフォルトのユーザー/パスワードを前提としています。  
以前のバージョンのJetPack（3.0など）では、デフォルトのユーザーとパスワードの組み合わせが異なっていたことに注意してください：  
　　　`ubuntu / ubuntu。`  
より良いセキュリティのために、フィールド/トレイルに行く前にパスワードを変更することを強く推奨します。  
## 　　[Building the code](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#building-the-code)  
Jetsonに最新のソースコードがインストールされていることを確認してください。  
セットアップスクリプトをJetsonセットアップの一部として実行した場合、コードは`~/redtail`ディレクトリにあるはずです。
最新バージョンを引き出してビルドする。
必要に応じて（ネットワークケーブルをJetsonキャリアボードに接続します。）  
```
cd ~/redtail
git pull
cd ~/ws
catkin_make
```
ヒント：Jetsonのホームディレクトリをホストコンピュータの任意のディレクトリにマウントして、sshfsツールを使用してJetsonファイルシステムへのアクセスを簡単にすることができます。
```
sudo sshfs -o idmap=user -o allow_other nvidia@10.42.0.1:/home/nvidia /home/[your_directory]/tx2-01/
```
# 　[Running the code](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#running-the-code) 
コードを作成したら、ROSコンポーネントを実行する複数のオプションがあります。
## 　　[Running all drone and ground station components](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#running-all-drone-and-ground-station-components)  
無人機と地上局で動作するコンポーネントは合計3つあり、各コンポーネントは`roslaunch`または`rosrun`コマンドで起動されます。
### 　　　[Navigation components](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#navigation-components)  
TrailNet DNN、YOLO DNN、MAVROS、およびカメラROSノードがあります。  
これらのコンポーネントをすべて実行するには、Jetsonの`~/ws`ディレクトリから次のコマンドを実行します。
```
roslaunch caffe_ros everything.launch
```
サポートされているパラメータの詳細については、`~/redtail/ros/packages/caffe_ros/launch/everything.launch` を見てください。
### 　　　[Joystick](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#joystick)  
ジョイスティックで無人機制御を有効にするには、ジョイスティック（例：NVIDIA ShieldまたはMicrosoft XBoxコントローラ）を地上局コンピュータに接続し、地上局でジョイROSノードを実行します。
```
rosrun joy joy_node _dev:=/dev/input/js0 _autorepeat_rate:=30
```
ジョイスティックが複数ある場合は、入力デバイスを変更する必要があります。  
exportまたはbashrcファイルを使用して、次の環境変数を設定してください。
```
export ROS_MASTER_URI=http://10.42.0.1:11311
export ROS_IP=your_ground_station_computer_ip
```
ROS_MASTER_URIは、ROSマスタが動作しているマシン（例えばJetson）を指していなければならず、ROS_IPはジョイスティックノードが動作しているマシンのIPアドレスです（ifconfigを使ってこのアドレスを決定します）。   
コンテナを起動する前にジョイスティックがコンピュータに接続されていることを確認してください。
### 　　　[Controller](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#controller)  
注意：無人機がすでに空中にあり、POSITION CONTROLモードで飛んでいるときは、以下のコマンドを実行することを強く推奨します。
そのような場合、高度ゲインを0に設定する必要があります。
px4_controllerノードの初期化手順は、高度に急激な変化をもたらす設定に従って無人機の高度を変更しようとします。  
```
rosrun px4_controller px4_controller_node _altitude_gain:=0 _linear_speed=3 _joy_type:="shield" _obj_det_limit:=0.3
```
## 　　[Running drone and ground station components separately](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#running-drone-and-ground-station-components-separately)  
これを行うには、まずroslaunch（ROSマスターとMAVROSノードを実行する）を介してMAVROSを実行し、次にrosrunコマンドを使用して選択したコンポーネントを実行する必要があります。
### 　　　[MAVROS node](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#mavros-node)  
```
roslaunch mavros px4.launch fcu_url:="/dev/ttyTHS1:921600" gcs_url:="udp://@10.42.0.85"
```
注意：ホストのWiFi設定に応じて、gcs_urlパラメータのIPアドレスを変更する必要があります。ifconfigコマンドを実行して正しいIPアドレスを使用していることを確認してください。そうしないと、QGroundControlは無人機に接続できません。
### 　　　[Camera node](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#camera-node)  
まず、Jetsonボードにカメラが接続されていることを確認し、`ls/dev/video*`出力に表示されていることを確認します。
ROSでカメラフィードの公開を有効にするには、`gscam`nodeを実行します。
```
cd ~/ws/
rosrun gscam gscam _gscam_config:="v4l2src device=/dev/video0 ! video/x-raw, width=640, height=360 ! videoconvert"
```
あなたはH.265のエンコーダを使用して地上局にストリーミングビデオを有効にする場合は、`_gscam_config`パラメータの異なる値を使用します。
```
rosrun gscam gscam _gscam_config:="v4l2src device=/dev/video0 ! tee name=t ! queue ! videoconvert ! omxh265enc ! video/x-h265, stream-format=byte-stream ! h265parse ! rtph265pay config-interl=1 ! udpsink host=10.42.0.211 port=6000 t. ! queue ! video/x-raw, width=640, height=360 ! videoconvert"
```
必要に応じてホストのIPアドレスを変更します。パラメータの代わりに環境変数を使用して、`gscam` GStreamerパイプラインを設定することもできます。
```
export GSCAM_CONFIG="v4l2src device=/dev/video0 ! tee name=t ! queue ! videoconvert ! omxh265enc ! video/x-h265, stream-format=byte-stream ! h265parse ! rtph265pay config-interl=1 ! udpsink host=10.42.0.211 port=6000 t. ! queue ! video/x-raw, width=640, height=360 ! videoconvert" rosrun gscam gscam
```
### 　　　[TrailNet DNN node](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#trailnet-dnn-node)  
TrailNet DNNノードを実行するには、TrailNetモデルでcaffe_rosノードを実行します。
```
cd ~/ws/
rosrun caffe_ros caffe_ros_node __name:=trails_dnn _prototxt_path:=/home/nvidia/redtail/models/pretrained/TrailNet_SResNet-18.prototxt _model_path:=/home/nvidia/redtail/models/pretrained/TrailNet_SResNet-18.caffemodel _output_layer:=out _use_fp16:=true
```
### 　　　[Object detection (YOLO) DNN node](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#object-detection-yolo-dnn-node)  
YOLO DNNノードを実行するには、YOLOモデルでcaffe_rosノードを実行します。
```
cd ~/ws/
rosrun caffe_ros caffe_ros_node __name:=object_dnn _prototxt_path:=/home/nvidia/redtail/models/pretrained/yolo-relu.prototxt _model_path:=/home/nvidia/redtail/models/pretrained/yolo-relu.caffemodel _output_layer:=fc25 _inp_scale:=0.00390625 _inp_fmt:="RGB" _post_proc:="YOLO" _obj_det_threshold:=0.2 _use_fp16:=true
```
# 　[Flyingy](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#flying)  
下記の手順で自律飛行を開始する方法を説明しますが、必要に応じて手順が異なります。
1. コントローラ以外のすべてのコンポーネントが動作していることを確認してください。
1. 離陸し、POSITION CONTROLモードに切り替えます。無人機が飛行していることを確認します（ドリフトなしなど）。  
注記：GPSを使用しない場合は、自動離陸を行わずに、PX4FLOWモジュールを安定化および視覚的オドメトリーに使用してください。  
離陸にはこの手順に従う必要があります。  
　　・STABILIZEDモードで離陸する  
　　・PX4FLOWモジュールが初期化され、正常に動作していることを示しており、空中たら、ALT HOLDモードに切り替えて、  
　　　PixhawkのLEDライトが緑になるまで手動で水平面内であなたのドローンを安定させます。  
　　・POSITION CONTROLモードに切り替えます。  
1. 無人機を所望の位置および向きに配置する。
1. コントローラーノードを実行し、NAVIGATEモードに切り替わるまで待ってください（コンソール出力を見てください）。


# 　[Troubleshootingy](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#troubleshooting)   
 
何かが動作しない場合は、各コンポーネントを別々に実行し、期待どおりに動作しているかどうかを確認してください。　
## 　　[Camera](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#camera)  
カメラが取り付けられ、動作していることを確認します。
Jetsonが`ls/dev/video*`を実行してカメラを認識していることを確認します。少なくとも1つのビデオデバイスが出力に表示されます。
H.265ストリーミングを有効にしてgscamノードを実行し、ホストで次のコマンドを実行してビデオを受信できることを確認します。
```
gst-launch-1.0 udpsrc port=6000 ! application/x-rtp, encoding-name=H265,payload=96 ! rtph265depay ! h265parse ! avdec_h265 ! xvimagesink
```
ドローンからのカメラのフィードでウィンドウが開いているのを見てください。
次に、カメラのROSトピックが利用可能であることを確認します。
```
rostopic list | fgrep camera
```
`/camera/image_raw`と`/camera/camera_info` 最後に、次のコマンドを実行してROSトピックが公開されていることを確認します。
```
rostopic echo -n 1 /camera/image_raw
```
あなたは（たくさんの！）出力のを参照する必要があります。
## 　　[DNN nodes](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#dnn-nodes)  
DNNノードをデバッグする最初の`gscam`ノードを実行し、DNNのノードを実行するには（TrailNetまたはYOLOた上でデバッグしようとしているによって異なります）上記の適切なrosrunコマンドを使用して。DNNノードがデータを公開しているかどうかを確認します。
```
rostopic echo /caffe_ros/network/output
```
DNNノードの出力が表示されます。そうでない場合、コンソール出力とROSログを`~/.ros/log/latest/`にチェックします。

注：DNNを実行していることeverything.launchを使用してノードならば、ROSのトピック名は、`/trails_dnn/network/output`および`/object_dnn/network/output`出力されます。

YOLO DNN:

1. YOLO DNNノードが "ファイルが見つかりません"というエラーで失敗した場合は、最終モデルがあることを確認してください。
1. 最初にYOLOを実行している場合、YOLOをコンパイルしてロードするには最大3〜5分かかることがあります。
 コンパイルされたモデルはキャッシュされるので、最初に遅延だけです。