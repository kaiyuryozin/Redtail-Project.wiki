# [Dev board UART and Pixhawk connection](https://github.com/NVIDIA-Jetson/redtail/wiki/Dev-board-UART-and-Pixhawk-connection)

Jetson SDK開発ボードとPixhawkを接続する簡単な方法は、シリアルインターフェースを提供するdevボードJ17コネクタを使用しています。  
このインターフェースはLinuxの`/dev/ttyTHS2`デバイスを介してアクセスします。  
J17とPixhawkを次のように接続します。
```
Pixhawk TELEM2ポートのピン1 J17（GND）からピン6（GND）。
Pixhawk TELEM2ポートのピン4 J17（RX）をピン2（TX）に接続します。
Pixhawk TELEM2ポートのピン5 J17（TX）をピン3（RX）に接続します。
```

![](https://blog-imgs-122.fc2.com/k/a/i/kaiyuryozin/20181010225043818.png)  

ポートが接続されたら、接続をテストする簡単な方法は、Pixhawk TELEM2ポートが正しくセットアップされていると仮定してMAVROSを実行することです。  

PX4 stack:
```
roslaunch mavros px4.launch fcu_url:="/dev/ttyTHS2:921600" gcs_url:="udp://@YOUR_GCS_IP"
```

APM stack:
```
roslaunch mavros apm.launch fcu_url:="/dev/ttyTHS2:921600" gcs_url:="udp://@YOUR_GCS_IP"
```
`YOUR_GCS_IP`をQGroundControlが実行されているマシンのIPに置き換えます。  

たとえば、次のようになります。  
```
roslaunch mavros apm.launch fcu_url:="/dev/ttyTHS2:921600" gcs_url:="udp://@10.42.0.211"
```
すべてが正しく接続され、正しく設定されていれば、QGroundControlを実行してPixhawkに接続できるはずです。  
また、MAVROSの出力を確認することもできます（APMの場合）。  
```
...
[ INFO] [1513189530.955507488]: Known MAVLink dialects: common ardupilotmega ASLUAV autoquad matrixpilot paparazzi slugs standard uAvionix ualberta
[ INFO] [1513189530.955576800]: MAVROS started. MY ID 1.240, TARGET ID 1.1
[ INFO] [1513189531.011994048]: CON: Got HEARTBEAT, connected. FCU: ArduPilotMega / ArduCopter
[ WARN] [1513189531.215266432]: GP: No GPS fix
[ INFO] [1513189531.373249280]: RC_CHANNELS message detected!
[ INFO] [1513189532.035359552]: VER: 1.1: Capabilities         0x000000000000318f
[ INFO] [1513189532.035680832]: VER: 1.1: Flight software:     03020000 ( 22fe334)
[ INFO] [1513189532.036040736]: VER: 1.1: Middleware software: 00000000 ( 0384802)
[ INFO] [1513189532.036281696]: VER: 1.1: OS software:         00000000 ( 1bcae90)
[ INFO] [1513189532.036720928]: VER: 1.1: Board hardware:      00000000
[ INFO] [1513189532.036984768]: VER: 1.1: VID/PID:             0000:0000
[ INFO] [1513189532.037232480]: VER: 1.1: UID:                 0000000000000000
```

 
