# Introduction
以下のコンポーネントを搭載し、ArduCopterを実行している任意の無人機を使用して、これらの手順を使用してNVIDIA Redtailプロジェクトを実行することができます。
```
Any of NVIDIA Jetson TX1/TX2 as companion computer
An optical flow sensor for navigation in GPS denied environments
A rangefinder sensor required by optical flow sensor
A front facing camera connected to the companion computer
```
```
コンパニオンコンピュータとしてのNVIDIA Jetson TX1 / TX2のいずれか
GPS拒否環境でのナビゲーション用オプティカルフローセンサー
オプティカルフローセンサが必要とするレンジファインダセンサ
コンパニオンコンピュータに接続された正面向きのカメラ
```
ハードウェアの選択はこのwikiの範囲外ですが、ここではこのプロジェクトのハードウェアとデザインの選択についての情報を見つけることができます。
# Installing this project on companion computer
コンパニオンコンピュータを準備し、ApsyncをTX1/TX2にインストールしたことを前提としています。  
この場合、コンパニオンコンピュータは、SSIDとパスワードがardupilotとして設定されたWiFiアクセスポイントを作成します。  
このモジュールにAuvidea J120ブレイクアウトボードを使用している場合は、Jetsonボードに小型WiFiアンテナを追加することをお勧めします。 

Taoglas Limited FXP522.A.07.A.001デュアルチャネル3dBiアンテナは非常に小さく、平らに置くことができますまた、数メートル離れた場所からWiFiを使用してJetsonモジュールに接続できるほど強力です。  

JetsonモジュールからSSHできるコンピュータを使用して、このWiFiアクセスポイントに接続します。  
ApsyncはJetsonのアプリケーション同期ユーザー名を作成し、デフォルトログインとして設定し、インストール中にこのアカウントのパスワードを設定するよう求めます。  
また、モジュールのデフォルトのIPアドレスを10.0.1.128の静的アドレスに設定します。  
/etc/hostsの既知のホストにpsync 10.0.1.128を追加して、SSHのホスト名を使用することができます。  
```
$ ssh apysync@10.0.1.128
```
このログイン処理を高速化し、ログインごとにパスワードを入力しないようにするには、ssh-copy-idを使用するか、次のエイリアスを定義することをお勧めします。
```
$ echo 'alias sshap="sshpass -p '<your-password>' ssh apsync@10.0.1.128"' >> ~/.bashrc
$ source ~/.bashrc
```
将来的にSSHを使用することができます：  
```
$ sshap
```
すべての依存関係をダウンロードしてインストールし、このプロジェクトのコードをビルドするシェルスクリプトが用意されています。  
JetsonモジュールがJ120に接続されたLANケーブルを介してインターネットにアクセスできることを確認してください。  
```
$ wget https://raw.githubusercontent.com/Voidminded/redtail/master/ros/scripts/jetson_ros_install.sh
$ ./jetson_ros_install.sh
```
このスクリプトでは、ライセンスを受け入れ、aptitudeからROSなどの依存関係をインストールするためのスーパーユーザーのパスワードを入力するなどの小さな対話が必要です。  
このスクリプトはすべての依存関係をインストールし、このプロジェクトのコピーをクローン作成し、Python Catkinツールを使用して ~/wsにCatkinワークスペースを作成し、必要なコードをすべてビルドします。  

mavros経由でmavlinkと通信するには、mavlink-routerにUDPポートを開いていることを確認してください。  
~/start_mavlink-router/mavlink-router.confを編集し、最後に以下を追加してください：  
```
[UdpEndpoint to_ros]
Mode = Normal
Address = 127.0.0.1
Port = 14855
```

このスクリプトが終了すると、テストして飛ぶ準備が整いました。  

# Testing the components for the first time after installation
これですべてのコンポーネントがインストールされ、コンポーネントをテストしてすべてが機能することを確認します。
### Camera and DNN
goscamを使用してJ120のUSBに接続されたUSBカメラを起動し、TrailNet CNNノードを実行し、Redtailデバッグノードを使用してデバッグ情報を提供するROS起動ファイルがあります。　　
試してください：
```
$ roslaunch redtail_debug ap_gscam_robot.launch
```
CNNをはじめて実行する場合、モデルがコンパイルされて読み込まれるまでに時間がかかります。  
コンパイルされたモデルはキャッシュされるので、初めての遅延だけです。  
これを実行すると、カメラは/ camera / image_raw ROSトピックの画像のストリーミングを開始し、caffe_rosノードはこのトピックを購読し、画像を使用してTrailNetを使用して無人機の回転角度を選択します。  

ホストコンピュータでrvizを実行して、イメージとモデルの出力を確認し、すべてが正しく動作していることを確認できます。  
ホストコンピュータをJetson上のROSコンポーネントに接続させたい場合は、ホストコンピュータのIPアドレスがJESON上であれば、ROS_IPとROS_MASTER_URIを作業端末にエクスポートする必要があります（または推奨しませんがbashrcに追加してください） 10.0.1.20（WiFiアクセスポイントによって割り当てられた最初のIPアドレス）  
```
$ export ROS_MASTER_URI=http://10.0.1.128:11311
$ export ROS_IP=10.0.1.20
```

これでホストコンピュータでrvizを実行し、このファイルを使用してイメージとCNNモデルの出力を確認できます：
```
$ rviz -d <path-to-redtail-repo-on-host-pc>/ros/packages/redtail_debug/rviz/ap.rviz
```
無人機を歩道に向けて、あなたは次のように見えるはずです：
![](https://github.com/NVIDIA-Jetson/redtail/wiki/images/TrailNet_RViz.png)  

注：あなたのホストIPが10.0.1.20以外のもの（WiFiアクセスポイントに複数のデバイスを接続している場合）の場合は、適切なIPアドレスを使用し、正しいhost_ip引数を使って起動ファイルを起動してください。   
あなたのホストコンピュータに直接ビデオ：
```
$ roslaunch redtail_debug ap_gscam_robot.launch host_ip：= <your-host-ip>
```
### Mavros and joystick
ワイヤレスジョイスティックのドングルをJ120の2番目のUSBポートに接続し、/dev/input/js *で確認してから、次の起動ファイルを使用してjoyノードとmavrosノードを起動します。  
```
$ roslaunch px4_controller ap_robot_mavros.launch
```
ジョイスティックのアドレスが異なる場合、またはmavrosのmavlink-routerに14655以外のポートを開いている場合は、起動ファイルを編集するか、起動ファイルの引数として渡してください：
```
$ roslaunch px4_controller ap_robot_mavros.launch joy_dev=/dev/input/<your-joy-address> fcu_url="udp://:<your-mavros-port-in-mavlink-router>@
```
このファイルを起動した後、mavrosはmavlinkに接続し、FCU情報を端末に表示する必要があります。  
ジョイスティックをテストするには、別の端末で：
```
$ rostopic echo /joy
```
ジョイスティックからのすべてのメッセージが表示され、自律航法をトリガして停止する必要があるジョイスティックのボタン0と1、高度変更の場合は軸0、マニュアルヨー補正の場合は1、手動の前後移動の場合は3 。
# Flying
### Safety warning
無人機で飛行できる安全な環境を確保してください。特に：  

すべての関連する地方の法律および規則をよく理解し、従ってください。  
ドローンに接続されたRCトランスミッターを使用して制御を行い、コントローラーのコマンドを無効にし、ドローンモーターを「キルスイッチ」を介してトランスミッターから直接無効にする安全パイロットがあることを確認してください。  
非常に最初の実験では、RC飛行機とドローンが許可されているオープンフィールドで無人機を飛行することをお勧めします。  
追加の安全対策として、十分に長くて軽量のロープを使用して無人機を地面に降ろすことをお勧めします。  
ジェットソンでコードを実行して自律モードに切り替える前に無人機が安定して飛行していることを確認してください。  
シミュレータで一度スタック全体を実行し、ジョイスティックで無人機を操縦することに完全に慣れていることを確認し、ジョイスティック上の2つのボタンが自律航法を有効/無効にする  
### Pre-launch steps
送信機の電源を入れ、Loiterモードで設定してください。  
バッテリーを接続して無人機の電源を入れます。  
バッテリを接続してPX4Flowを正しく初期化できない場合は、まずUSB経由でフライトコントローラの電源をオンにしてから、バッテリを接続する必要があります。  
フライトコントローラが初期化プロセスを完了するのを待ちます。  
オプティカルフローはオプティカルフローが有効なときに良好なソナー/レンジファインダデータを必要とするため、車両が武装解除されている間は車両を少なくとも50cm以上2m以下にまっすぐ持ち上げます。  
（レンジファインダが2m以上の距離を見た場合、 フライトコントローラを再起動してください）。  
ブザーを鳴らすと、LEDが緑色/青色（GPSロックあり/なし）に変わります。  
ドローンに安全スイッチがある場合は、押し続けて無効にします
### Jetson initialization
Jetsonにも電源が供給されていることを確認してください。  
Jetsonが起動するまで1〜2分待つと、WiFiリストにWiFiアクセスポイントが表示され、WiFiネットワークに接続します。  
次に、SSHをボードに送ります。 

無人機でいくつかのコンポーネントを実行する必要があります。
Jetsonにすでにインストールされている端末マルチプレクサ（tmux）を使用するか、ホストコンピュータ上のいくつかの端末とSSHをそれぞれ介して開きます。  
ホストコンピュータとJetsonの間のWiFi接続が切断されると、システムは問題なく動作し続けるように、tmuxを使用することを強く推奨します。  

マブロスとジョイスティックノードを起動する：
```
$ roslaunch px4_controller ap_robot_mavros.launch
```
ジョイスティックノードをJ120に接続する代わりに、ジョイスティックノードをホストコンピュータ上で実行することもできますし、ドローンに近づけて制御することもできますが、これはお勧めしません。  

ホストコンピュータで：
```
$ export ROS_MASTER_URI=http://10.0.1.128:11311
$ export ROS_IP=10.0.1.20
$ rosrun joy joy_node _dev:=/dev/input/js0 _autorepeat_rate:=30
```
mavrosにすべてのトピックを公開し、ストリームレートを設定するよう依頼する。
```
$ rosrun mavros mavsys rate --all 10
```
カメラ、TrailNet、およびredtail_debugノードを実行します。
```
$ roslaunch redtail_debug ap_gscam_robot.launch
```
コントローラー・ノードの実行：コントローラーを実行するには2つの方法があります。  
手動で取り外してLoiterモードで安定してホバーした後、このノードを起動ファイル（alt_gain = 0.0）のデフォルト設定で実行することを強く推奨します。  
無人機を希望する場所と向きに配置します。
```
$ roslaunch px4_controller ap_robot_controller.launch
```
しかし、コントローラが自動的に無人機を武装させて離陸させ、高度を得るのが好きなら、起動ファイルのalt_gainパラメータに希望の高度と浮動小数点数を渡してください：
```
$ roslaunch px4_controller ap_robot_controller.launch alt_gain：= 1.5
```
警告を受ける！ドローンが空中にあるときにコントローラを2番目の方法で起動すると、現在の高度に加えalt_gainメートル高度が得られ、トレイル上の樹木に簡単に衝突する可能性があります。  

コンソールをチェックし、コントローラのステートマシンがナビゲーション状態になるのを待ちます。  

ドローンがコントローラからのコマンドを取得できることを確認するには、ドローンをジョイスティックの右のスティックを使用して前後にわずかに動かします。  

ドローンを軌跡上に置き、ジョイスティックのAボタンを押して離します。  
無人機は、軌跡に沿って飛行を開始する必要があります。  
自律モードを無効にし、Bボタンを使用して無人機を停止することができます。  
自律モードでもジョイスティックまたはトランスミッタを使用して無人機を制御することができます。  
ジョイスティックとトランスミッタのコマンドはDNNよりも優先されます。  

警告：離陸後にコントローラが /mavros/setpoint_raw/local に制御コマンドを発行することを停止するという既知の問題がありますが、私たちはこの問題の解決に取り組んでいます。
