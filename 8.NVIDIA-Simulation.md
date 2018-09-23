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
~/build_redtail.sh　/data/src/redtail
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

# PX4 and ROS Docker setup
1. Redtail Docker イメージを使用できない場合は、イメージを手動で構築するオプションがあります。  
   
以下のセクションでは、そのようなプロセスについて説明します。  

Docker Hubには、PX4ファームウェア、シミュレーションツール、ROS Indigoを含むpx4-dev-rosイメージが含まれています。  
 
Dockerコンテナを作成するには、PX4開発者ページの指示に従ってください。  

注意：最新のタグではなく、px4io/px4-dev-ros：v1.0を必ず取り出してください。    

tools/simulation/run_px4_docker.shスクリプトは、既存のDockerコンテナへの新規作成/追加を簡単にします。 
 
スクリプトには4つのオプションのパラメータがあります。    
```
run_px4_docker.sh [container_name] [host_data_dir] [container_data_dir] [NVIDIA_named_volume]
```
container_nameはコンテナの名前（デフォルトはpx4-ros）、host_data_dirはコンテナにマウントするディレクトリのフルパス（デフォルトは/ data）、container_data_dirはコンテナ内のディレクトリへの完全パスhost_data_dirがマップされ（デフォルト：/ data）、NVIDIA_named_volumeはNVIDIAドライバをマッピングするボリュームの名前です（下記参照）。  

ホストからコンテナへのディレクトリのマッピングは、異なるコンテナ間でのソースコードとデータの簡単な共有を可能にします。  

フルシミュレーション（DNN +コントローラ）を実行するには、NVIDIAドライバの適切なマッピングが必要です。  
# NVIDIA GPU and CUDA support (optional)
デフォルト設定でスクリプトを実行すると、コントローラの実行とデバッグにのみ使用できるコンテナが作成されます。    
シミュレータでDNNノードを実行する場合は、いくつかの追加手順が必要です。  
このような構成では、最新のドライバとNVIDIA Dockerを備えたNVIDIA GPUが必要です。  

### Creating container with NVIDIA GPU support
Dockerという名前のボリュームが、現在インストールされているドライバのバージョンにマップされているかどうかを調べます。
```
docker volume ls
```
出力の例：
```
DRIVER              VOLUME NAME
nvidia-docker       nvidia_driver_378.13
```
これは、NVIDIA Dockerによって作成された名前付きボリュームです。  
ボリュームのバージョンがホストマシン上のNVIDIAドライバのバージョンと一致していることを確認します。  
ドライバのバージョンは、nvidia-smiコマンドを実行することで取得できます。  
run_px4_docker.shを4つのパラメータすべてで実行し、最後のパラメータはボリュームの名前（nvidia_driver_378.13）です。  
たとえば、次のようになります。
```
./run_px4_docker.sh px4-ros-cuda /data/ /data/ nvidia_driver_378.13
```
コンテナに入ったら、次のコマンドを実行して.bashrcファイル内の必要な環境変数を更新します。
```
echo "export PATH=\$PATH:/usr/local/nvidia/bin:/usr/local/cuda/bin" >> $HOME/.bashrc
echo "export LD_LIBRARY_PATH=\$LD_LIBRARY_PATH:/usr/local/nvidia/lib64:/usr/local/cuda/lib64" >> $HOME/.bashrc
echo "export LIBRARY_PATH=\$LIBRARY_PATH:/usr/local/cuda/lib64/stubs" >> $HOME/.bashrc
```
コンテナを終了し、次のコマンドを実行して再起動して再接続します。  
```
./run_px4_docker.sh px4-ros-cuda
```
コンテナに入れたら、nvidia-smiユーティリティを実行してGPUにアクセスできることを確認します。  

### CUDAツールキットのインストール
Ubuntu 14.04（.runfile）用のCUDA Toolkit 8.0をダウンロードしてください。  
このパッケージには、CUDA Toolkit、サンプル、およびドライバが付属しています。  
ツールキットのみをインストールする必要があります。  
ドライバをインストールしないでください（サンプルはオプションです）。  
コマンドラインの例：
```
./cuda_8.0.61_375.26_linux.run --silent --toolkit
```
nvcc --versionを実行してNVCCコンパイラを実行できることを確認します。

231/5000
### cuDNNのインストール
cuDNN v6をダウンロードして、CUDA 8.0（ランタイムライブラリ）用のDebianパッケージをインストールしてください。  
 例えば：
```
dpkg -i libcudnn6_6.0.21-1 + cuda8.0_amd64.deb
```
パッケージが正常にインストールされたことを確認します。 
```
dpkg -l | grep cudnn
```
### TensorRTのインストール
CUDA 8.0のTensorRT v2 tarファイルをダウンロードしてください。  
Debianパッケージのインストールにはいくつかの問題があることが知られているので、tarファイルからのインストールをお勧めします。  
 ファイルを解凍し、環境変数を更新します。
```
TENSORRT_BASE_DIR=/opt/tensorrt
TENSORRT_DIR=${TENSORRT_BASE_DIR}/TensorRT-2.1.2
tar -xf TensorRT-2.1.2.x86_64.cuda-8.0-14-04.tar.bz2 -C ${TENSORRT_BASE_DIR}
echo "export LD_LIBRARY_PATH=\$LD_LIBRARY_PATH:${TENSORRT_DIR}/lib" >> $HOME/.bashrc
echo "export LIBRARY_PATH=\$LIBRARY_PATH:${TENSORRT_DIR}/lib" >> $HOME/.bashrc
echo "export CPATH=\$CPATH:${TENSORRT_DIR}/include" >> $HOME/.bashrc
```
giexecユーティリティを実行してインストールを確認します。
```
${TENSORRT_DIR}/bin/giexec
```
### CUDAをサポートするOpenCVのインストール
DNNノードには、CUDAサポートがインストールされたOpenCVが必要です。  
すでにOpenCV 2.4がコンテナにインストールされていますが、CUDAをサポートせずにコンパイルされています。  
以下の手順に従って、ソースからOpenCV 2.4をビルドしてインストールします。   
```
cd ~
git clone https://github.com/opencv/opencv.git
cd opencv
git checkout 2.4.13.2
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=RELEASE \
    -D CMAKE_INSTALL_PREFIX=/usr/local \
    -D WITH_CUDA=ON \
    -D ENABLE_FAST_MATH=1 \
    -D CUDA_FAST_MATH=1 \
    -D WITH_CUBLAS=1 \
    ..
make -j4
make install
```

注：ビルドに失敗した場合は、次のスニペットをcmakeコマンドに追加して、やり直してください。
```
-D CUDA_CUDA_LIBRARY=/usr/local/cuda/lib64/stubs/libcuda.so
```

以下　作業中

# Building PX4 software stack
# Connecting QGroundControl to simulator