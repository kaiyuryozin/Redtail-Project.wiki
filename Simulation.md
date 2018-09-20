# Introduction
シミュレータでコードをテストすることは、高価なハードウェアの障害を回避するのに役立ちます。
このページでは、提供されたDockerイメージを使用して、ArduCopter上のプロジェクトコードのSITLシミュレータ（ソフトウェア内ループ）テストを可能にするGazeboシミュレーションプラットフォームを使用する方法を紹介します。
　個別の独立仮想マシン上にすべての要件をインストールする提供されたDockerイメージを使用することをお勧めしますが、コンピュータにコンポーネントをインストールする場合は、必要なコンポーネントが一覧表示されます。
# Ardupilot Docker
Dockerは、ユーザーがホストシステムからすべてのソフトウェア変更を完全に分離できるだけでなく、同じマシン上に複数のシミュレーション環境を持つことができるため、シミュレーション環境をセットアップするための好ましい方法です。

現在の設定では、すべてのコンポーネントがUbuntu 16.04を実行するx86ホストプラットフォームにインストールされているものとします。 Jetsonにはいくつかのコンポーネントをインストールすることができます（Gazeboなど） - ホストマシン上にインストールすることも可能です。 Redtail DNNモデルを実行できるように、システムにGPUとCudaツールキットがインストールされている必要があります。

Docker用のNVIDIA Container Runtimeを利用してGPUをドッカーにパススルーし、NVIDIA GPUを活用したDockerコンテナを構築して実行することができます。
### Install Docker CE
Nvidia Dockerを使用するには、NVIDIA Docker対応のDockerパッケージに基づいてサポートされているDockerバージョンをインストールする必要があります。 システムにDocker CEをインストールすることをお勧めします.Docker CEをUbuntu 16.04にインストールするのに必要な最小限のコマンドはここにあります。 詳細が必要な場合は、UbuntuのGet Docker CE | ドッカーのドキュメンテーション。

システムにDockerの他の/旧バージョンがインストールされていないことを確認してください：

```
$ sudo apt-get remove docker docker-engine docker.io
```

Docker Repositoryを使用してDocker CEをインストールする

```
$ sudo apt install apt-transport-https ca-certificates curl software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ sudo add-apt-repository \  
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \  
   $(lsb_release -cs) \      
   stable"
$ sudo apt update
$ sudo apt install docker-ce
```



Install Docker CE using Docker Repository
[オプション]インストールが成功したかどうかを確認できます：

```
$ sudo docker run hello-world  
```
### Install NVIDIA Docker to passthrough GPUs
元のRdtailドキュメントでは、v1をフル機能の体験版としてインストールすることを提案しています。

この設定はNVIDIA Docker v1でテストされています。 v2には既知の問題があります（OpenGLドライバなどはありません）。可能であれば、v1をフル機能の体験として試してみてください。

```
$ wget -P /tmp https://github.com/NVIDIA/nvidia-docker/releases/download/v1.0.1/nvidia-docker_1.0.1-1_amd64.deb
$ sudo dpkg -i /tmp/nvidia-docker*.deb && rm /tmp/nvidia-docker*.deb
```


[オプション] Ubuntuのユーザーがdockerとnvidia-dockerのグループになり、sudoでコンテナをもう実行する必要がないようにしたい場合は、毎回Dockerをsuとして毎回実行する必要はありません。
```
$ sudo usermod -a -G docker $USER
$ sudo usermod -a -G nvidia-docker $USER
```
これらの変更を有効にするには、ログアウトしてから再度ログインする必要があります。

[オプション] Dockerイメージでnvidia-smiをテストすることで、NVidia Dockerが正常にインストールされているか、コンテナ内からGPUにアクセスできるかどうかを確認できます。
```
$ nvidia-docker run --rm nvidia / cuda nvidia-smi
```
Dockerハブから必要なイメージをダウンロードしてコンテナを作成したら、ホストのGPUとNVidiaドライバがコンテナを介してホストにインストールされていることが示されます。そうであれば、DockerとNvidia-Dockerがインストールされ、すぐに使用できます：
### Building Docker image
Redtailイメージは現在Docker Hubにはないので、最初に構築する必要があります。 RedtailプロジェクトはNVIDIA TensorRT 3.0ライブラリを使用します。このライブラリは最初にダウンロードする必要があります。 Ubuntu 16.04およびCUDA 9.0 tarパッケージ用のTensorRT 3.0.4をダウンロードしてください。
```
$ cd <Path to Redtail clone>/redetail/tools/simulation/docker
$ ./build_ap_redtail_image.sh <Path to TensorRT-3.0.4 tar file>
```
画像の作成には時間がかかることがあります。 apt-getを使ったダウンロードに非常に時間がかかったり、タイムアウトによりビルが失敗する場合は、メインのUbuntuリポジトリを変更することを検討してください。 リポジトリアドレスを私たちの大学のローカルミラーに変更しなければなりませんでした.Ardupilot.kineticファイルから18行目と19行目をコメントアウトして、15行目と16行目のコメントを外すことで行えます。

ビルドが終了したら、docker imagesコマンドを実行して確認します。
### Creating container
注：コンテナを始める前に、カメラやジョイスティックなどのすべてのデバイスを接続してください。

コンテナを作成するには、redtail/tools/simulationに移動し、run_ardupilot_docker.shスクリプトを実行します。スクリプトには3つのオプションのパラメータがあります。
```
run_ardupilot_docker.sh [container_name] [host_data_dir] [container_data_dir]
```
container_nameはコンテナの名前です（デフォルト：redtail-sim-v2）。 host_data_dirは、ホストとコンテナ間の共有ディレクトリであるコンテナにマウントするホスト上のディレクトリへのフルパスです（デフォルト：/ data）。このリポジトリへのクローンを含むパスに設定することをお勧めします。後でコンテナにコンポーネントをインストールするのに必要なときにリポジトリのクローンにアクセスできます。 container_data_dirは、host_data_dirがマップされるコンテナ内のディレクトリへの絶対パスです（デフォルト：/ data）。

このスクリプトは、新しい名前を付けるたびに、ビルドされたイメージからコンテナを作成します。同じイメージから同じ名前のコンテナが既に作成されている場合、コンテナが起動し、コンテナが既に起動されている場合は、既に実行中のコンテナに接続されます。

実行中のコンテナに接続するにはいくつかの方法があります。「ドッカー画像で新しい端末を開く」と記載されている場合は、次のいずれかの方法を選択できます。

前述のように、run_ardupilot_docker.shを実行すると、スクリプトは現在実行中のコンテナに接続し、新しい端末を開きます。
通常、デフォルトの名前でコンテナを実行している場合、任意のコンテナで新しい端末（bash自体）を実行する場合は、$ docker exec -i -t <コンテナ名/ハッシュ> /bin/bashを使用できます。
```
$ docker exec -i -t redtail-sim-v2 /bin/bash
```
私は個人的にターミナルマルチプレクサを開き、必要なだけ多くのターミナルを開くことを好みます。 tmuxは自動的にコンテナにインストールされます。
### Building components
コンテナには〜/ wsで作成されたcatkinワークスペースがあります。 現代のcatkinコマンドラインツール（catkin_tools）を使用するようにワークスペースを変更しました。これで、元のcatkin_makeの代わりにcatkin buildを使用して〜/ wsでパッケージをビルドできるようになりました。 ワークスペースには、Redtailソースコードを除くすべてのコンポーネントが含まれています。 Redtailソースはホスト上に配置され、すべてのコンテナで共有される可能性があります。 catkinワークスペースへの適切なシンボリックリンクを作成し、コンポーネントをビルドするには、コンテナから次のスクリプトを実行します。
```
$ ~/build_ap_redtail.sh <redtailディレクトリへのパス>
```
おめでとう！ セットアップが完了し、コンポーネントを実行できるようになります
### Running components
通常、同じコンテナに接続された異なる端末ウィンドウから実行する必要があるいくつかのコンポーネントがあります。

私たちは、必要なコンポーネントを可能な限り同時に起動し、使いやすくするためのROS起動ファイルを提供しようとしました。 しかし、一部のコンポーネントでは、初期化して次のコンポーネントが使用する準備が整うまでに時間が必要です。
### Running ArduCopter SITL
ArduCopter SITLでデフォルトの無人機を使用することはできますが、Gazeboをバックエンドシミュレータとして使用することをお勧めします。 ArduCopter SITLを実行してGazeboに接続する準備をするには、コンテナに接続された新しい端末で次のコマンドを実行します。
```
$ cd ardupilot/ArduCopter/
$ sim_vehicle.py -f gazebo-iris -D --console --map
```
地図とコンソールのロードが表示され、Gazeboが接続するのを待つ必要があります。
### Running Gazebo
今のところ、GazeboのIRISモデルをドローンとして使用しています.Gazebo 9に移行すると、フロントカメラを備えた無人機でアップデートされます。
```
$ gazebo - verbose /usr/share/gazebo-8/worlds/iris_arducopter_demo.world
```
初めてGazeboを起動すると、コンピュータに応じて初期化するのに時間がかかり、辛抱強く、次回から即座に実行されます。 それが完全にロードされると、無人機がSITLコンソールのSITLに接続されており、無人機がSITLのマップのホームポジションに表示されるはずです。
### Running ArduPilot controller
ROSを使用して無人機を制御できるようにするには、MavlinkプロトコルとROSインタフェースの間のブリッジであるMavrosパッケージを使用する必要があります。 mavrosノードを実行し、自動的にシミュレータに接続する起動ファイルを用意しました。
```
$ roslaunch px4_controller ap_sim_mavros.launch
```
シミュレータポートを変更したり、別のコンピュータ（たとえばJetson）でシミュレータを実行したり、シミュレータの代わりにハードウェアを使用したりする場合は、適切なfcu_urlパラメータを起動ファイルに渡します。

この起動ファイルは、Redtailコントローラにも必要なROSジョイノードを起動します。コンテナを起動する前にジョイスティックをコンピュータに接続してください。そうしないと、コンテナに表示されず、コンテナを再起動する必要があります。 / dev / input / folderをチェックしてジョイスティックが表示されているかどうかを確認するには、Xが接続されているジョイスティックの数と順序に依存するjsXが必要です。ジョイスティックが複数接続されていて、js0以外を使用している場合は、joy_devパラメータを使用して起動ファイルにアドレスを渡してください。
### Running Redtail ArduCopter controller
ROSを使用して無人機を制御できるようにするには、MavlinkプロトコルとROSインタフェースの間のブリッジであるMavrosパッケージを使用する必要があります。 mavrosノードを実行し、自動的にシミュレータに接続する起動ファイルを用意しました。
```
$ roslaunch px4_controller ap_sim_mavros.launch
```
シミュレータポートを変更したり、別のコンピュータ（たとえばJetson）でシミュレータを実行したり、シミュレータの代わりにハードウェアを使用したりする場合は、適切なfcu_urlパラメータを起動ファイルに渡します。

この起動ファイルは、Redtailコントローラにも必要なROSジョイノードを起動します。コンテナを起動する前にジョイスティックをコンピュータに接続してください。そうしないと、コンテナに表示されず、コンテナを再起動する必要があります。 / dev / input / folderをチェックしてジョイスティックが表示されているかどうかを確認するには、Xが接続されているジョイスティックの数と順序に依存するjsXが必要です。ジョイスティックが複数接続されていて、js0以外を使用している場合は、joy_devパラメータを使用して起動ファイルにアドレスを渡してください。

Redtail ArduCopterコントローラの実行
Redtailコントローラノードは、ArduCopter、PX4、およびAPMRoverで同じです。 vehicle_typeパラメータの正しい指定は非常に重要です。パラメータを気にせずにArduPilotのコントローラを実行できるROS起動ファイルを用意しました。

前のノードが完全に初期化されるのを待ち、それが正しく動作し、mavrosがシミュレータに接続されていることを確認します。コンテナに接続された新しい端末で、次のROS起動ファイルを起動します。

px4_controller ap_sim_controller.launchを起動します。
コントローラはFCUにハンドシェークコマンドを送信し、GUIDEDモードの場合は無人機を置いてドローンを作動させようとします。アーミングが成功すると、自動的に無人機がオフになり、DNNのジョイスティックからの制御コマンドを待ちます。

ガゼボウィンドウを開き、ドローンが離陸し、ホバリングするのを見てください。コントローラー（ジョイスティック）を使って無人機をナビゲートしてみてください。 GazeboとSITLのマップを並べて開くと、両方のドローンが動いているのがわかります。

コントローラの軸が無人機の軸と一致しない場合は、適切なjoy_typeパラメータを起動ファイルに渡します。


### Running DNN for controlling the drone
偽ビデオ入力（例えば、静止画像またはビデオ）を使用してDNNおよびコントローラで完全なシミュレーションを実行するために、trailnet_ap_debug.launch起動ファイルをredtail_debug ROSパッケージに提供しました。

これらは正しく動作するように設定する必要がある重要なパラメータです。

prototxt_pathは、TrailNetカフェprototxtファイルへのパスです。

デフォルトパスでは、/data/folderのルートにredtailリポジトリが存在するとみなされます。


model_pathは、TrailNetカフェモデルファイルへのパスです。デフォルトパスでは、redtailリポジトリは/data/folderのルートに存在します。


media_pathは、ネットワークにフィードしたい偽のメディアファイルのアドレスです。トレイルイメージまたはビデオです。

is_videは、メディアファイルが静止画像であるかビデオクリップであるかを判断することです。 

falseに設定すると、ノードはビデオをフェイクするために30Hzでイメージをパブリッシュします。

起動ファイルを起動することができます：
,,,
$ roslaunch redtail_debug trailnet_ap_debug.launch
,,,
rostopic listを実行して/ trails_dnn / network /出力トピックが存在することを確認します。追加のチェックとして、トピックは、rostopic echo / trails_dnn / network / outputを実行することによってデータをチェックすることができます。出力は次のようになります。
```
   header:
      seq: 96
      stamp:
        secs: 1501020201
        nsecs: 514571455
      frame_id: ''
    height: 1
    width: 1
    encoding: 32FC6
    is_bigendian: 0
    step: 24
    data: [110, 74, 230, 58, 135, 125, 95, 60, 228, 14, 124, 63, 133, 26, 6, 61, 156, 75, 115, 63, 91, 87, 138, 60]
```
データは、サイズが6バイトのローバイト形式の浮動小数点配列であり、あまり読み込めないことに注意してください。 float配列に変換するには、単純なPythonスクリプトを使用します。
```
    import struct
    data = bytearray([110, 74, 230, 58, 135, 125, 95, 60, 228, 14, 124, 63, 133, 26, 6, 61, 156, 75, 115, 63, 91, 87, 138, 60])
    print(struct.unpack('<%df' % (len(data) / 4), data))
```
以下は、ネットワークのサンプル出力です（2ヘッド、それぞれ3方向softmax）。
第1のヘッドは最初の3つの値を生成し、ドローンがそれぞれ左に回転する確率、中央または右に回転する確率を表す。
最後の3つの値は、ドローンがそれぞれオフセット、センタリングまたは右オフセットのままになる確率を表す、変換ヘッドの出力です。
この場合、ドローンがトレイルの右側に回転する確率は〜98％であり、ドローンがトレイルの中心にある確率は〜95％です（横方向にオフセットされていない）。
```
    （0.0017569789197295904,0.013640767894685268,09846022129058838,0.03274013474583626,0.9503724575042725,0.016887357458472252）
```
ガゼボに切り替えて無人機がホバリングしていることを確認してください。
ジョイスティックのAボタンを押してドローンフライを見てください！ DNNコントロールを無効にするには、Bボタンを押します。
フライト中いつでも、ジョイスティックからのDNN動作を無効にすることができます。
# Trail navigation using Google Maps API in Gazebo simulator
Gazeboシミュレータの地面としてGoogle Mapsの衛星ビューを使用することは可能です。  
この機能を使用して、Gazeboの軌跡の衛星ビューを挿入し、このシステムを使用して自律的に軌跡をナビゲートしました。  
私たちはGazeboでロードのSFUのトレイルをガゼボの世界に用意し、IRISクワッドコピターの修正版を世界に追加しました。
### Preparing the simulator
この世界を使用するには、次の要件が必要です。

ここから取得できるGoogle APIキー。あなたのAPIキーを入力してください（私たちはこの行でのみ "静的マップ"機能を使用します）。
IRIS無人機の修正版では、固定角度0.6 radの "Small gimball 2D"と/ camera / image_rawトピックに画像を公開するためのROSCameraPluginを使用しています。 Gazeboがこのモデルを見つけることができるようにするには、このモデルが保存されているアドレスをGAZEBO_MODEL_PATHに追加する必要があります。
$ export GAZEBO_MODEL_PATH = <Path_to_redtail_cloned_repo> / ros / packages / redtail_debug / gazebo
ドッカーコンテナを使用している場合、このパスは/ data / redtail / ros / packages / redtail_debug / gazeboになります。

$ export GAZEBO_MODEL_PATH = / data / redtail / ros / packages / redtail_debug / gazebo
これをbashrcに追加して、あなたが世界を起動する必要があるたびにそれを入力しないようにすることができます：

echo 'export GAZEBO_MODEL_PATH = / data / redtail / ros / packages / redtail_debug / gazebo' >>〜/ .bashrc
ソース〜/ .bashrc
[オプション]あなたのArduCopter SITLが自分の地図上の無人機の正しい位置と軌跡を表示したい場合（上のビデオに示すように）、この位置をArduPilotの自動テスト位置リストに追加し、その場所に無人機をロードする必要があります-L <あなたの場所名>をsim_vehicle.pyに渡してSITLを実行します。 dockerイメージの場所リストにワールドファイルに設定されている現在の場所を追加するには：
$ echo `SFUTrail = 49.2699951、-122.8953930,0,0` >>〜/ ardupilot / Tools / autotest / locations.txt
### Running components
Gazeboのすべての設定が正しく行われていると、redtail_debugパッケージからGazeboの起動ファイルを起動すると、Gazeboシミュレータが起動し、Googleマップの画像が地面として表示され、IRISが中央に配置されます。

$ roslaunch redtail_debug ap_gazebo.launch
これは次のようになります：

GoogZebo + IRIS

次のエラーが表示され、画像をダウンロードした後にGazeboがクラッシュする場合があります。

ダムブースト::リネームエラー

boost :: renameが存在しない場合は、目的のフォルダを作成するので、Gazeboのmodelsフォルダを自分で作成してシミュレータを起動してください：

$ cd〜/ .gazebo
$ mkdirモデル
Gazeboを実行した後、ArduPilot SITLを実行する時間。別の端末で：

$ cd〜/ ardupilot / ArduCopter
$ sim_vehicle.py -L SFUTrail -f gazebo-iris -D --map
ArduCopter SITLを開くべきである：

SFUのArduCopter

/ dev / input / js0以外のアドレスであれば、ジョイスティックが接続され、/ dev / input / js *として検出されていることを確認してください。別の端末でmovros soを起動すると、次の起動ファイルにjoy_dev引数を使用して正しいアドレスを渡します。 ROSコントローラがシミュレータと通信できること：

$ roslaunch px4_controller ap_sim_mavros.launch
今すぐ別の端末の起動でRedtailコントローラを実行する時間ap_sim_controller.launch：

$ roslaunch px4_controller ap_sim_controller.launch
ノードが初期化されて無人機に接続するのを待ってから、無人機が離陸して1.5メートルの高度を得るはずです。その後、ジョイスティックコントローラーを使用してドローンを簡単にコントロールすることができます。

独立したトレイルフォローにDNNを使用する場合は、別の端末で：

$ roslaunch redtail_debug trailnet_ap_debug.launch
コントローラーのジョイスティックボタン0（AまたはX）を押して、TrailNetを使用して自律的にトレローに従うドローンを見ると、コントローラーのボタン1（BまたはO）を押して自律航法を止めることができます。あなたのコントローラーのチェック/ジョイトピックで正しいボタンを見つけるには
# Required Components List
提供されているDockerイメージを使用することを強くお勧めしますが、コンピュータから直接システムをインストールして実行する場合は、Dockerイメージ内のすべてのコンポーネントの一覧を以下に示します。
* GStreamer
* Gazebo 8
* Ardupilot Gazebo Plugin & Models
* PX4tools
* DroneKit Python
* Pymavlink
* MAVLink
* ArduPilot Project
* ROS Kinetic
* OpenCV 3.3.1 (custom build)
* NVIDIA TensorRT TensorRT 3.0.4 for Ubuntu 16.04 and CUDA 9.0
* Google cloud API key

