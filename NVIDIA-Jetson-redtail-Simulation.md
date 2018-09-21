　Redtail Docker image には、ROS Kinetic、Gazebo、PX4スタック、cuDNNとTensorRT、GStreamerなどのCUDAなど、完全な
Redtailシミュレーションを実行するために必要なすべてのコンポーネントが含まれています。  
imageから作成されたコンテナは、DNN、コントローラ、カメラ、ジョイスティックなどのROSノードを実行したり、Gazebo
シミュレータでシステムの動作をデバッグすることができます。  
NVIDIA Dockerがインストールされている必要があります。  
　以下の手順では、image を作成してコンテナを作成する方法について説明します。  
この設定はNVIDIA Docker v1でテストされています。  
v2には既知の問題があります（OpenGLドライバなどはありません）。  
可能であれば、v1をフル機能の体験として試してみてください。  
# Building Docker image
Redtailイメージは現在Docker Hubにはないので、最初に構築する必要があります。  
RedtailプロジェクトはNVIDIA TensorRT 3.0ライブラリを使用します。  
このライブラリは最初にダウンロードする必要があります。  
Ubuntu 16.04およびCUDA 9.0 tarパッケージ用のTensorRT 3.0.4をダウンロードしてください。  
次に、redtail/tools/simulation/dockerに行き、ビルドスクリプトを実行します：  
```
./build_redtail_image.sh <path to TensorRT-3.0.4 tar file>
```
画像の作成には時間がかかることがあります。
ビルドが終了したら、docker imagesコマンドを実行して確認します。
```
$ docker images
REPOSITORY                     TAG                            IMAGE ID            CREATED             SIZE
nvidia-redtail-sim             kinetic-v2                     b23157eb05e7        21 hours ago        7.59GB
```
# Creating container
コンテナを作成するには、redtail/tools/simulationに移動し、run_redtail_docker.shスクリプトを実行します。  
スクリプトには3つのオプションのパラメータがあります。  
```
run_redtail_docker.sh [container_name] [host_data_dir] [container_data_dir] 
```
container_data_dirはコンテナの名前（default: redtail-sim）、host_data_dirはコンテナにマウントするディレクトリの
フルパス（default: /data）、container_data_dirはコンテナ内のディレクトリへの完全パスどのhost_data_dirがマップさ
れます。（default: /data）　

注：コンテナを始める前に、カメラやジョイスティックなどのすべてのデバイスを接続してください。
# Building components
コンテナには ~/wsで作成されたcatkinワークスペースがあります。  
ワークスペースには、Redtailソースコードを除くすべてのコンポーネントが含まれています。    
Redtailソースはホスト上に配置され、すべてのコンテナで共有される可能性があります。  
catkinワークスペースへの適切なシンボリックリンクを作成し、コンポーネントをビルドするには、コンテナから次のスク
リプトを実行します。
```
~/build_redtail.sh/data/src/redtail
```
必要に応じてパスを交換してください。
# Running components
通常、同じコンテナに接続された異なる端末ウィンドウから実行する必要があるいくつかのコンポーネントがあります。
## Running Gazebo simulator
```
cd ~/px4/Firmware/
make posix_sitl_default gazebo
```
## Running MAVROS
新しいターミナルウィンドウを開き、run_redtail_docker.shスクリプトを再度実行して、既存の実行中のコンテナに接続
します。  
デフォルトのコンテナ名（redtail-sim）を使用した場合、スクリプトを実行するためのパラメータは必要ありません。  
コンテナに入ったら、次のコマンドを実行します。  
```
cd ${CATKIN_WS}/
roslaunch mavros px4.launch fcu_url:="udp://:14540@127.0.0.1:14557" gcs_url:="udp://@172.17.0.1"
```
今すぐQGroundControlを実行すると、正常に車両に接続できるはずです。
## Running Redtail components
### Running controller and joystick
実行中のコンテナに接続された別のターミナルウィンドウ：
```
cd ${CATKIN_WS}/
rosrun joy joy_node _dev:=/dev/input/js0 _autorepeat_rate:=30 &
rosrun px4_controller px4_controller_node _altitude_gain:=2
```
ガゼボウィンドウに切り替えて少し待ってください。  
ドローンは離陸し、ジョイスティックでドローンをコントロールできるはずです。  
デフォルトのジョイスティックタイプはNVIDIA Shieldで。  
XBoxをお持ちの場合は、適切なjoy_typeパラメータをpx4コントローラノードに渡してください。  
DNNとイメージ発行コンポーネントを実行するには、次の手順に従ってください。  
（注意：ステップ1をスキップするようにシンボリックリンクを作成する必要はありません）。   
image_pubノードの代わりに、実際のカメラをgscam ROSノード経由で使用することができます。  
　例：  
```
cd ${CATKIN_WS}/
export GSCAM_CONFIG="v4l2src device=/dev/video0 ! video/x-raw, width=640, height=360 ! videoconvert"
rosrun gscam gscam
```
別のオプションは、事前記録されたrosbagファイルを使用することです。  
詳細については、ROS wikiを参照してください。  

