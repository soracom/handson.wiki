Wio LTE を用いたハンズオンテキストです

# 概要

※本ハンズオンは90分程度を見込みます

## 手順

* ハンズオンの準備
  * Wio LTE の準備
  * Wio LTE の "通常モード" と "DFUモード"
  * Wio LTE の開発環境
  * その他必要なもの
* ステップ 1: Wio LTE 開発 / LED点灯
* ステップ 2: Wio LTE 開発 / セルラー通信 (デバイス稼働時間を SORACOM Harvest で可視化)
* ステップ 3: Wio LTE 開発 / 温湿度センサー
* ステップ 4: Wio LTE 開発 / セルラー通信 (温湿度センサーのデータを SORACOM Harvest で可視化)
* ステップ 5: Wio LTE 開発 / セルラー通信 (温湿度センサーのデータを SORACOM Funnel と Amazon Kinesis Firehose を利用して Amazon S3 へ保存)
* ステップ 6: Wio LTE 開発 / セルラー通信 (SORACOM Beam と Amazon MQ を用いた MQTT Pub/Sub 双方向通信)

## 準備するもの

* 有効な[SORACOMアカウント](https://dev.soracom.io/jp/start/console/#account) / 1つ
    * 上記アカウントで利用可能な SORACOM Air SIM (nanoサイズ) / 1つ
* パソコン / 1台
    * USB Type-A ポートが最低1つ以上あり、利用可能なこと
* Wio LTE (本体、アンテナ2本、電源兼シリアルコンソール用microUSBケーブル) / 1式
* Grove 温湿度センサー (DHT11) / 1つ
    * Grove コネクタケーブル / 1つ

## 受講における注意点

* 本ハンズオンで利用するサービスには有料のものを含んでおります (e.g. SORACOM Harvest)  
  受講に伴い発生した費用は原則として受講者にご負担いただいております。係る費用について確認・ご理解いただいたうえでの受講をお願いしております
    * [SORACOM Air 料金]()、[SORACOM Harvest 料金]()、[SORACOM Beam 料金]()、[SORACOM Funnel 料金]()
* 本ドキュメントで発生した不具合等につきましては弊社は一切責任を負いません

※上記金額は税抜きです

# ハンズオン

