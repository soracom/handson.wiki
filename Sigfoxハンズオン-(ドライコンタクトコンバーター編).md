[2017年7月にソラコムからリリース](https://blog.soracom.jp/blog/2017/07/05/release-air-sigfox/)された "[SORACOM Air for Sigfox](https://soracom.jp/services/air/sigfox/)" を利用できる Sigfoxデバイス "[オプテックス社 ドライコンタクトコンバーター](https://soracom.jp/products/sigfox/dcc/)" を用いたハンズオンテキストです

# 概要

※本ハンズオンは 20分～40分程度を見込みます

## 全体構成

本テキストは下記構成をゴールとしています

<img src="https://docs.google.com/drawings/d/e/2PACX-1vRxWaSgM7EpHqGfEWv72SiVtsEL6sTf0AkL1IP2ULY_ibUr2dFtIGkO3TqoMhIA8KipnMpMfYjTXuen/pub?w=960&amp;h=720">

### 手順

手順は以下の通りに進めていきます

1. SORACOM WebコンソールでSigfoxデバイスを確認する
2. DCCと磁気式リードスイッチを接続する
3. SORACOM Harvestで可視化

## 準備するもの

* 有効な[SORACOMアカウント](https://dev.soracom.io/jp/start/console/#account) / 1つ
* パソコン / 1台
* [ドライコンタクトコンバーター](https://soracom.jp/products/sigfox/dcc/) (以下、DCC) / 1台
    * プラスドライバ (DCCのフタの開け閉め) / 1本
* [磁気式リードスイッチ](http://akizukidenshi.com/catalog/g/gP-04025/) / 1式 
    * 同等品: [ドアセンサースイッチ（リードスイッチ）SPS-320](http://akizukidenshi.com/catalog/g/gP-13371/)

![](_img_sigfox_dcc/handson-list.png)

## 受講における注意点

* 本ハンズオンで利用するサービスには有料のものを含んでおります (e.g. SORACOM Harvest)  
  受講に伴い発生した費用は原則として受講者にご負担いただいております。[かかる費用](https://soracom.jp/services/air/sigfox/sigfox_price/)について確認・ご理解いただいたうえでの受講をお願いしております
* 本ドキュメントで発生した不具合等につきましては弊社は一切責任を負いません

### 金額の目安

* SORACOM Harvest: 5円/Sigfoxデバイス/日 → 5円の中に 2,000リクエスト/日 の費用が含まれています。Sigfoxデバイスは140リクエスト/日という制限があるため、十分かと思います

※上記金額は目安です。正確には[利用料金](https://soracom.jp/services/air/sigfox/sigfox_price/)をご覧ください

# ハンズオン

## 1. [SORACOM Webコンソール](https://console.soracom.io)でSigfoxデバイスを確認する

[SORACOM Webコンソール](https://console.soracom.io)にログインしたあと、**Menu** > **Sigfox デバイス管理** で、Sigfoxデバイスが登録されているか確認します

![](_img_sigfox_dcc/sigfox-devices.png)

登録されていない場合は [Sigfox デバイスの受取確認をする](https://dev.soracom.io/jp/start/sigfox_hw_sensit/) を行う必要があります

## 2. DCCと磁気式リードスイッチを接続する

DCC（ドライコンタクトコンバーター）と磁気式リードスイッチを接続します

### アンテナの取付けと、フタの取外し

アンテナを取り付けた後、プラスドライバーを使って4か所のネジを開け、フタを取り外します

![](_img_sigfox_dcc/open-dcc.png)

### DIPスイッチの設定確認

DIPスイッチの設定を確認します。今回は図の通り、すべてOFF側とします

![](_img_sigfox_dcc/dip-switch.png)

### 磁気式リードスイッチの取付けと、電源コネクタを接続する

図の通り、磁気式リードスイッチを **入力1** へ接続します。その後、電源コネクタを接続します

![](_img_sigfox_dcc/connect.png)

※製品購入後の初回のみ、青いボタンを3秒以上長押しすることで電源ONとなります。それ以降の電源ON/OFF運用は、電源コネクタの抜き挿しです

### 動作確認

磁気式リードスイッチの磁石側を近づけたり離したりすると、LEDが点灯し送信を行っている様子を見ることができます

**※近づけたり離したりする動作は3秒以上経過してからにしてください。** Sigfoxネットワークへの送信が約1~2秒かかるため、その間のデータは無視されてしまいます。

![](_img_sigfox_dcc/working.gif)

※LEDの点灯は送信実行を表しており、送信の成功（もしくは失敗）を意味しているわけではありませんので、ご注意ください

## 3. SORACOM Harvestで可視化

SORACOM Harvestで可視化を行います

## 「グループ」について

<img src="https://docs.google.com/drawings/d/e/2PACX-1vTzfyEME7khZ4augfGtk7KkfUwHuZLQJqBx1kLuBqShcmvoJM2Nao9OR93JFr3WDCOmPizW9PxubNtj/pub?w=954&amp;h=605">

SORACOM Air メタデータサービスや、SORACOM Beam等、高度な機能はグループに設定をします。そしてSIMやデバイスをグループに所属させることで、そのグループで有効になっているサービスを使うことができ、また解除することでSIMやデバイスにおける機能をOFFにすることができます。

グループ自体の作成や維持費は無料です。SIMやデバイスがグループに所属しているだけなら原則は無料です。たとえばSORACOM Beam等は、実際の通信が発生したときのみ課金となります。ただし、SORACOM Harvest等のサービスは、実際の利用の有無にかかわらずSIMやデバイスがグループに所属しているだけで課金されるサービスもありますので、ご注意ください。

### Sigfoxグループを追加する

**Menu** > **Sigfoxグループ** をクリックすると、Sigfoxグループ一覧が表示されます。この画面で **追加** をクリックします

![](_img_sigfox_dcc/menu.png)

![](_img_sigfox_dcc/add-group0.png)

ダイアログで下記の通り設定した後、 **グループ作成** をクリックします

* グループ名: `sigfox_demo0` (二人一組で行う場合: もう一人の方は `sigfox_demo1` として作成し、今後のグループ名を読み替えてください)

![](_img_sigfox_dcc/add-group1.png)

下記の通り、作成した `sigfox_demo0` が一覧に表示されます

![](_img_sigfox_dcc/add-group2.png)

### Sigfoxグループの設定

Sigfoxグループの中から、 `sigfox_demo0` をクリックします

![](_img_sigfox_dcc/sigfox-group.png)

#### バイナリパーサ設定

**SORACOM Air for Sigfox 設定** を下記の通りにした後、 **保存** をクリックしてください

* バイナリパーサー設定: **ON**
* フォーマット: `event:0:char:2 usr_channel:0:uint:2:2 usr_value:1:uint:1:2 count_ch1:2:uint:16 count_ch2:4:uint:16 battery_status:6:uint:8`

![](_img_sigfox_dcc/soracom-console-binary-parser.png)

#### SORACOM Harvestの設定

続いて同じページにある **SORACOM Harvest 設定** を下記の通りにした後 **保存** をクリックしてください

* SORACOM Harvest: **ON**

![](_img_sigfox_dcc/soracom-console-loragroup-harvest-on.png)

下記のダイアログが出ますので **OK** をクリックしてください

![](_img_sigfox_dcc/soracom-console-loragroup-harvest-confirm.png)

### SigfoxデバイスをSigfoxグループに所属させる

**Menu** > **Sigfox デバイス管理** をクリックして、Sigfoxデバイス一覧を表示します

先ほど作成した `sigfox_demo0` Sigfoxグループに所属させたいSigfoxデバイスのチェックボックスを選択した後、 **操作** > **所属グループ変更** をクリックしてください

ダイアログにて下記のように設定した後 **グループ変更** をクリックしてください

![](_img_sigfox_dcc/soracom-console-sigfoxdevice-add-to-group.png)

新しい所属グループ: `sigfox_demo0`

### データの確認をする

SigfoxデバイスをSORACOM Harvestが有効なSigfoxグループに所属させた直後から、データの可視化が始まります
※SORACOM Air for セルラーのようにセッションの再接続が不要です

**Menu** > **Sigfoxデバイス管理** をクリックし、データを表示させたいSigfoxデバイスのチェックボックスを選択した後、 **操作** > **データを確認** にで、データを確認することができます

![](_img_sigfox_dcc/soracom-harvest.png)

#### データの読み方

SORACOM Harvest のJSONが表示されているデータ読み方です

```java
{
    "device": "50XXXX",  /* SigfoxデバイスID */
    "time": "1504584891", /* 基地局での受信時間(UNIX Epoch) */
    "station": "XXXX", /* 基地局ID */
    "lat": "36.0", /* 基地局設置位置:緯度(固定値 2017年9月現在) */
    "lng": "140.0",  /* 基地局設置位置:経度(固定値 2017年9月現在) */
    "rssi": "-114.00",  /* 受信時電波強度(基地局測定) */
    "data": "3248000000001e00", /* データ(ASCI HEX形式) */
    "seqNumber": "44", /* 送信番号 */
    /* 以下、バイナリパーサーによる解析結果のデータ */
    "event": "2H", /* event (CH, (H|L)) */
    "usr_channel": 1, /* 対象チャンネル (0|1)) */
    "usr_value": 0, /* 接点状況 (0|1)) */
    "count_ch1": 0, /* カウントモード時のCH1のカウント数 */
    "count_ch2": 0, /* カウントモード時のCH2のカウント数 */
    "battery_status": 30 /* バッテリーレベル */
}
```

# あとかたづけ

## 1. SORACOM Harvestの設定

SORACOM Harvestは有料のサービスです  
ハンズオンが終了したら **必ず設定を確認し、不要な課金が発生しないように** してください

### SigfoxグループにSORACOM Harvestの設定

**Menu** > **Sigfoxグループ** をクリックすると、Sigfoxグループ一覧が表示されます  
Sigfoxグループ一覧の中から `sigfox_demo0` をクリックします

![](_img_sigfox_dcc/sigfox-group.png)

ページにある **SORACOM Harvest 設定** を下記の通りにした後 **保存** をクリックしてください

* SORACOM Harvest: **OFF**

![](_img_sigfox_dcc/soracom-console-loragroup-harvest-on.png)

※ONの時に出た様なダイアログは出ません
※上記スクリーンショットはONですが、OFFにしてください

## 2. オプション; Sigfoxグループを削除する

Sigfoxグループ自体には費用は発生しませんが、不要な課金を避けるためにも削除をお勧めします

手順は以下の通り

1. 削除対象のSigfoxグループに所属しているSigfoxデバイスをすべて解除する
2. 削除対象のSigfoxグループを表示し **高度な設定** タブから削除を実行する

EoT