# [Skypad Optional ZED Camera Build](https://github.com/NVIDIA-Jetson/redtail/wiki/Skypad-Optional-ZED-Camera-Build)

　　[Introduction](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Skypad-Optional-ZED-Camera-Build#introduction)  
　　[Materials](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Skypad-Optional-ZED-Camera-Build#materials)  
　　[Optional ZED Camera Housing Replacement](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Skypad-Optional-ZED-Camera-Build#optional-zed-camera-housing-replacement)  
　　[Assembly & Attachment](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Skypad-Optional-ZED-Camera-Build#assembly--attachment)  
　　[RF Shielding](https://github.com/kaiyuryozin/ArduPiolot-redtail/wiki/Skypad-Optional-ZED-Camera-Build#rf-shielding)  

# [Introduction](https://github.com/NVIDIA-Jetson/redtail/wiki/Skypad-Optional-ZED-Camera-Build#introduction)  

ステレオビジョン（および姿勢推定）の場合、ZEDカメラをTBS Discoveryの前面にマウントできます。  

ハードウェアを変更する前に、まずソフトウェアセットアップガイドの関連する部分を完了することをお勧めします。  

# [Materials](https://github.com/NVIDIA-Jetson/redtail/wiki/Skypad-Optional-ZED-Camera-Build#materials)  
```
ZED Camera
Double-sided adhesive
Optional housing replacement:
Drill and/or pliers for disassembly 3D%20Printable%20Components/ - 3D-Printed housing (Front and Back)
6x M2 8mm nuts and bolts
2x rubber bands, glue, or tape
Optional RF shielding sheet (see the section on RF shielding)
```
```
ZEDカメラ
両面接着剤
オプションの住宅の交換：
3D％20Printable％20Components / - 3Dプリントハウジング（前後）
6x M2 8mmナットとボルト
2倍のゴムバンド、接着剤、またはテープ
オプションのRFシールドシート（RFシールドのセクションを参照）
```

# [Optional ZED Camera Housing Replacement](https://github.com/NVIDIA-Jetson/redtail/wiki/Skypad-Optional-ZED-Camera-Build#optional-zed-camera-housing-replacement)  

ZEDカメラの重量を削減するためには、ZEDから重いアルミニウムハウジングを削除することができ、軽量化、3Dプリントのハウジングに交換してください。あなたは、元の住宅を維持したい場合は、組立および添付ファイルにスキップ。

オリジナルアルミニウム/プラスチックハウジングは約120グラム、対の重〜使用される材料に応じて、当社の印刷ハウジング50グラム、変形プロセスは、厳密に必要なビット複雑ではないが、飛行時間を改善するはずです。

ZEDカメラからハウジングを取り外すには：

くるみ内部ネジ穴を塞ぐフロントプラスチックカバーを取り外します。あなたは、このガイドに記載されているように（潜在的な再利用のためのカバーを保存）ネジ穴ドリルスルー、または完全にフロントケースを持ち上げて外しするか（あなたは確信している場合あなたはそれを再使用する必要はありません）。

3本のネジ（下にある取り外したハウジングに表示）を外します。

！[]（./ images / Skypad-Camera Casing.jpg）

3本のネジを外しされたら、あなたは（主回路基板にネジ止めされた）バックプラスチックをこじあけることができ、バックプラスチックがで接着されていないが、上のレバレッジを得ることは困難することができます（コードを引っ張っては動作しません） 。

背面のプラスチックと回路基板を取り外した後、回路基板を背面のプレートから外します。

古いハウジングが取り外されたら、新しいハウジングの取り付けは簡​​単です。

付属のZED Housing Front.stlとZED Housing Back Plate.stlファイルを使用して、新しいハウジングを印刷します。

M2ナットとボルトを使用して、ZED基板をバックプレートにボルトで固定します。



フロントプレートをスライドさせ、ゴムバンド、接着剤、またはテープで固定します。

（オプション）カメラを再調整し、レンズを清掃します。

# [Assembly & Attachment](https://github.com/NVIDIA-Jetson/redtail/wiki/Skypad-Optional-ZED-Camera-Build#assembly--attachment)  

それが取り付けられている場合は、スタンドをZEDカメラハウジングの底面から外します。

両面接着ストリップを使用して、ZEDカメラハウジングをTBSディスカバリーの前面にマウントし、直面するように注意しながら取り付けます。



スペースの使用を最小限に抑えるためにツイストまたはジップタイを使用してZED USB3ケーブルを接続し、カメラのすぐ後ろの底板の周りを包むことをお勧めします。

ZED USB3ケーブルの自由端をJ120キャリアボードの一番上のUSB3ポートに接続します（下のものは動作しません）。

ZEDが接続されたら、zed-ros-wrapper ROSノードの1つを使用してカメラから画像を読み取ることができることを確認します（ソフトウェア設定ガイドを参照）。

# [RF Shielding](https://github.com/NVIDIA-Jetson/redtail/wiki/Skypad-Optional-ZED-Camera-Build#rf-shielding)  

ZEDカメラのUSB 3.0ケーブルは、GPSの信頼性を妨げる不要な無線ノイズを生成することがあります。実際には、ZEDがアクティブな間にGPSベースの安定化のパフォーマンスが低下する可能性があります。

我々は、GPS / Compassモジュールを無人機の後ろ（PixFalconの後ろ）に移動し、GPSシールドをGPSの下に重ねることが、USB 3.0ベースのGPSノイズを除去するのに効果的であることを発見しました。 GPS /シールドを取り付けるためのテープ）：
