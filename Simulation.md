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
### Running ArduPilot controller
### Running Redtail ArduCopter controller
### Running DNN for controlling the drone
# Trail navigation using Google Maps API in Gazebo simulator
### Preparing the simulator
### Running components
# Required Components List

