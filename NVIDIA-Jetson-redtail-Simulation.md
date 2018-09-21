Redtail Docker image には、ROS Kinetic、Gazebo、PX4スタック、cuDNNとTensorRT、GStreamerなどのCUDAなど、完全な
Redtailシミュレーションを実行するために必要なすべてのコンポーネントが含まれています。


imageから作成されたコンテナは、DNN、コントローラ、カメラ、ジョイスティックなどのROSノードを実行したり、Gazebo
シミュレータでシステムの動作をデバッグすることができます。


NVIDIA Dockerがインストールされている必要があります。


以下の手順では、image を作成してコンテナを作成する方法について説明します。


この設定はNVIDIA Docker v1でテストされています。

v2には既知の問題があります（OpenGLドライバなどはありません）。

可能であれば、v1をフル機能の体験として試してみてください。