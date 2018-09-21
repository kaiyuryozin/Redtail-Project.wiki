# PX4 and ROS Docker setup
Redtail Docker イメージを使用できない場合は、イメージを手動で構築するオプションがあります。  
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