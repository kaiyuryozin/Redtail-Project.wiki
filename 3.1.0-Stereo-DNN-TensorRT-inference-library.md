# [Stereo DNN TensorRT inference library](https://github.com/NVIDIA-Jetson/redtail/tree/master/stereoDNN)

　　[Models](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/3.2.1-Stereo-DNN-TensorRT-inference-library%5D(https:--github.com-NVIDIA-Jetson-redtail-tree-master-stereoDNN)#models)  
　　[Converting TensorFlow model to TensorRT C++ API model](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/3.2.1-Stereo-DNN-TensorRT-inference-library%5D(https:--github.com-NVIDIA-Jetson-redtail-tree-master-stereoDNN)#converting-tensorflow-model-to-tensorrt-c-api-model)  
　　[Building inference code](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/3.2.1-Stereo-DNN-TensorRT-inference-library%5D(https:--github.com-NVIDIA-Jetson-redtail-tree-master-stereoDNN)#building-inference-code)  
　　

　このプロジェクトの目標は、[JetsonのNVIDIA Stereo DNN TensorFlow](https://github.com/NVIDIA-Jetson/redtail/tree/master/stereoDNN)モデル、およびNVIDIA TensorRTライブラリがサポートする他のプラットフォームの推論を可能にすることです。  
KITTIデータセットのビデオデモの推論を[ここ](https://youtu.be/0FPQdVOYoAU)で見ることができます。  

これは2段階のプロセスです。

1. TensorFlowモデルをTensorRT C ++ APIモデルに変換します。  
このステップはモデルごとに1回だけ実行され、ユーザーのデスクトップのようなあらゆる環境で実行できます。
アプリケーションでTRT C ++ APIモデルを使用します。  
モデルを作成したら、推論を実行するために任意の環境（たとえばJetson）で使用できます。  
注意：
```
TensorFlowは、推論のステップでは必要ありません。  
ライブラリは、CUDA 9.0、cuDNN 7.0、TensorRT 3.0のような基本的なコンポーネントしか必要と
しないため、JetPack 3.2のJetsonでそのまま動作します。
```
ライブラリには、次のTensorRTプラグインが実装されています。

* `conv3d`：implementation of TensorFlow-compatible 3D convolution  
　　　　　　TensorFlow互換3Dコンボリューションの実装  
* `conv3d_transpose`：implementation of TensorFlow-compatible 3D transposed convolution (aka deconvolution)  
　　　　　　TensorFlow互換の3D転置畳み込み（別名デコンボリューション）の実装  
* `cost_volume`：implementation of cost volume computation used in StereoDNN  
　　　　　　StereoDNNで使用されるコスト量計算の実装  
*`softargmax`：implementation of specific softargmax implementation used in StereoDNN  
　　　　　　StereoDNNで使用される特定のsoftargmax実装の実装  
* `elu`：implementation of ELU activation function  
　　　　　　ELUアクティベーション機能の実装  
* `transform`：implementation of tensor transformation required for certain operations  
　　　　　　特定の操作に必要なテンソル変換の実装  
* `slice` : implementation of tensor slicing required for certain operations  
　　　　　　特定の操作に必要なテンソルスライシングの実装  
* `pad`：implementation of tensor padding required for certain operations  
　　　　　　特定の操作に必要なテンソルパディングの実装  

これらのプラグインは、ステレオDNNの場合に有効な一定の前提を設定しています。  
スライスとパッドのプラグインは、推論を実行するために必要な機能のほんの一部を実装しています。  

## [Models](https://github.com/NVIDIA-Jetson/redtail/tree/master/stereoDNN#models)

このパッケージにはいくつかのステレオDNNモデルが含まれています。次の表は簡単な比較を示しています。  
TFは、TensorRTとcuDNNをベースにした実装のための、TensorFlowと`TRT`の略です。  
すべての時間は、イメージあたり200ミリ秒で、平均200イメージ以上です。  

| Model        | Input size  | Titan Xp (TF) | Titan Xp (TRT)| Jetson TX2 (TRT) FP32 / FP16  | D1 error (%)|  
|:-------------|------------:|:-------------:|:--------------|:------------------------------|:------------|
| NVSmall      | 1025x321    | 800           | 450           | 7800 / NA                     | 9.8         |
| NVTiny       | 513x161     | 75	     | 40	     | 360 / NA	                     | 11.12       |
| ResNet-18    | 1025x321    | 950           | 650           | 11000 / NA                    | 3.4(*)      |
| ResNet-18 2D | 513x257     | 15            | 9             | 110 / 55                      | 9.8         |

ノート：

1. このモデルではJetsonでTensorFlowを実行できませんでしたので、この場合は測定は行われませんでした。  
1. `NVSmall`および`NVTiny`のD1エラーは、[KITTI 2015 stereo benchmark](KITTI 2015 stereo benchmark)・イメージで測定されました。  
　このデータセットはモデルのトレーニングには使用されませんでした。  
1.  * -  [KITTI 2015 stereo test set](http://www.cvlibs.net/datasets/kitti/eval_scene_flow.php?benchmark=stereo)で測定。 このモデルは200のトレーニング画像で微調整されているため、そのデータセットにエラーを付けることは有用ではありません。
1. FP16は、現在、`ResNet-18 2D`モデルに対してのみ有効です。

# [Converting TensorFlow model to TensorRT C++ API model](https://github.com/NVIDIA-Jetson/redtail/tree/master/stereoDNN#converting-tensorflow-model-to-tensorrt-c-api-model)

TensorFlowモデルをTensorRT C ++ APIに変換するには、いくつかの名前付きパラメータを使用する`./scripts/model_builder.py`スクリプトを実行します。  
* model type
* network name to use in generated C++ code
* path to TensorFlow model
* path to resulting binary weights file
* path to generated C++ file.

必要に応じて、モデルデータタイプ（fp32またはfp16、デフォルトはfp32）を指定することもできます。  

Example:
```
cd ./scripts/
python ./model_builder.py --model_type nvsmall --net_name NVSmall1025x321 --checkpoint_path=../models/NVSmall/TensorFlow/model-inference-1025x321-0 --weights_file=../models/NVSmall/TensorRT/trt_weights.bin --cpp_file=../sample_app/nvsmall_1025x321_net.cpp --data_type fp32
```
現在、サポートされているモデルタイプは`nvsmall`と`resnet18`です。  
`NVTiny`は`NVSmall`のわずかなバリエーションですので、`nvsmall`モデルタイプで動作します。  
新しいモデルタイプを追加するのは比較的簡単です`./scripts/model_nvsmall.py`または`./scripts/model_resnet18.py`は良い出発点です。  

注：TensorFlow v.1.5以降が必要です。  
  
**`TensorFlow Docker container`は、TensorFlowでステレオDNNを使用するのに必要なすべてのコンポーネントが含まれているので、使用することを強くお勧めします。**

# [Building inference code](https://github.com/NVIDIA-Jetson/redtail/tree/master/stereoDNN#building-inference-code)

　TensorRT C ++モデルを作成したら、TensorRT対応アプリケーションで使用できます。  
`./lib/`にある推論静的ライブラリ`nvstereo_inference`には、Stereo DNNを実行するために必要なTensorRTプラグインが組み込まれています。  
`./sample_app/`にあるサンプルアプリケーションは、ライブラリの使用例を提供します。   
ライブラリ、サンプルアプリケーション、およびテストをビルドするには、次のコマンドを実行します。  
```
# Build debug:
mkdir build
cd ./build/
cmake -DCMAKE_BUILD_TYPE=Debug ..
make
# Build release:
cd ..
mkdir build_rel
cd ./build_rel/
cmake -DCMAKE_BUILD_TYPE=Release ..
```

GTestが見つからないというCMakeエラーが発生した場合は、以下を実行してください：  
```
cd /usr/src/gtest
cmake CMakeLists.txt
make
```
再度ライブラリを構築してみてください。
（環境に応じてsudoを使う必要があるかもしれません）。  
ビルドでは、`./bin/`ディレクトリにバイナリファイルが置かれます。  
最初にテストを実行して、すべてが正常に機能していることを確認することをお勧めします。  
```
./bin/nvstereo_tests_debug ./tests/data
```
アプリは8つのパラメータをとります：
* model type (`nvsmall` or `resnet18`)
* dimensions of the image (width and height - must be equal to dimensions of network input)
* path to weights file created by model builder script
* 2 images, left and right (e.g. PNG files)
* path to output file, the app will create 2 files: binary and PNG
* [optional] data type (fp32 or fp16). Note that FP16 implementation in cuDNN is currently not optimized for 3D convolutions so results might be worse than FP32.
```
・モデルタイプ（`nvsmall`または`resnet18`）
・画像の寸法（幅と高さ - ネットワーク入力の寸法と同じでなければなりません）
・モデルビルダースクリプトによって作成されたウェイトファイルへのパス
・左右2画像（PNGファイルなど）
・出力ファイルへのパス、アプリケーションは2つのファイルを作成します：バイナリとPNG
・[オプション]データ型（fp32またはfp16）。 cuDNNでのFP16の実装は現在、3D畳み込みのために最適化
されていないので、結果はFP32より悪くなる可能性があることに注意してください。
```
最初にデバッグバージョンを実行して、コード内のすべてのアサートが有効になっていることを確認することをお勧めします。  
次のスクリプトは、ステレオDNNの画像を正しく読み込み、プリプロセスする方法を示しています。  
OpenCVを使用する（C ++バージョンも`sample_app`にあります）：  
```
import numpy as np
import cv2

# Using OpenCV
img = cv2.imread('left.png')
img = cv2.resize(img, (1025, 321), interpolation = cv2.INTER_AREA)
# Convert to RGB and then CHW.
img = np.transpose(img[:, :, ::-1], [2, 0, 1]).astype(np.float32)
img /= 255.0
print(img.shape)
with open('left.bin', 'wb') as w:
    img.reshape(-1).tofile(w)
```
TensorFlowの使用：
```
import numpy as np
import tensorflow as tf

img = tf.image.decode_png(tf.read_file('left.png'), dtype=tf.uint8)
img = tf.image.convert_image_dtype(img, tf.float32)
img = tf.image.resize_images(img, [321, 1025], tf.image.ResizeMethod.AREA)
# Convert to CHW.
img_res = np.transpose(img.eval(), [2, 0, 1])
with open('left.bin', 'wb') as w:
    img_res.reshape(-1).tofile(w)
```
TFとOpenCVのリサイズアルゴリズムの実装が異なるため、結果はバイト単位ではないことに注意してください。  
