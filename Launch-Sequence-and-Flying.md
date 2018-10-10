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
## 　　[Jetson initialization](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#jetson-initialization)  
## 　　[Building the code](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#building-the-code)  
# 　[Running the code](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#running-the-code)  
## 　　[Running all drone and ground station components](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#running-all-drone-and-ground-station-components)  
### 　　　[Navigation components](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#navigation-components)  
### 　　　[Joystick](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#joystick)  
### 　　　[Controller](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#controller)  
## 　　[Running drone and ground station components separately](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#running-drone-and-ground-station-components-separately)  
### 　　　[MAVROS node](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#mavros-node)  
### 　　　[Camera node](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#camera-node)  
### 　　　[TrailNet DNN node](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#trailnet-dnn-node)  
### 　　　[Object detection (YOLO) DNN node](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#object-detection-yolo-dnn-node)  
# 　[Flyingy](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#flying)  
# 　[Troubleshootingy](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#troubleshooting)  　
## 　　[Camera](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#camera)  
## 　　[DNN nodes](https://github.com/NVIDIA-Jetson/redtail/wiki/Launch-Sequence-and-Flying#dnn-nodes)  