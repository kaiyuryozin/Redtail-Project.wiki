# Introduction
シミュレータでコードをテストすることは、高価なハードウェアの障害を回避するのに役立ちます。
このページでは、提供されたDockerイメージを使用して、ArduCopter上のプロジェクトコードのSITLシミュレータ（ソフトウェア内ループ）テストを可能にするGazeboシミュレーションプラットフォームを使用する方法を紹介します。
　個別の独立仮想マシン上にすべての要件をインストールする提供されたDockerイメージを使用することをお勧めしますが、コンピュータにコンポーネントをインストールする場合は、必要なコンポーネントが一覧表示されます。
# Ardupilot Docker
Dockerは、ユーザーがホストシステムからすべてのソフトウェア変更を完全に分離できるだけでなく、同じマシン上に複数のシミュレーション環境を持つことができるため、シミュレーション環境をセットアップするための好ましい方法です。

現在の設定では、すべてのコンポーネントがUbuntu 16.04を実行するx86ホストプラットフォームにインストールされているものとします。 Jetsonにはいくつかのコンポーネントをインストールすることができます（Gazeboなど） - ホストマシン上にインストールすることも可能です。 Redtail DNNモデルを実行できるように、システムにGPUとCudaツールキットがインストールされている必要があります。

Docker用のNVIDIA Container Runtimeを利用してGPUをドッカーにパススルーし、NVIDIA GPUを活用したDockerコンテナを構築して実行することができます。
### Install Docker CE
### Install NVIDIA Docker to passthrough GPUs
### Building Docker image
### Creating container
### Building components
### Running components
### Running ArduCopter SITL
### Running Gazebo
### Running ArduPilot controller
### Running Redtail ArduCopter controller
### Running DNN for controlling the drone
# Trail navigation using Google Maps API in Gazebo simulator
### Preparing the simulator
### Running components
# Required Components List

