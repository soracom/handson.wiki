# LoRa Arduino 開発シールドを使用したハンズオン

Arduino で LoRaWAN 通信を可能にする [LoRa Arduino 開発シールド AL-050](https://soracom.jp/products/lora/al-050/) と [Arduino UNO R3](https://www.arduino.cc/) 、そして温度センサーを利用し、データ収集・蓄積サービス [SORACOM Harvest](https://soracom.jp/services/harvest/) でセンサーデータを可視化するハンズオンです

# 概要

※本ハンズオンは *30分～60分* 程度を見込みます

## 全体構成

![全体像](https://docs.google.com/drawings/d/1rBdfOdFnb_pVrOV6mZpWvi0OgO6rTuYj9Gx-nJhcVAg/pub?w=960&amp;h=720)

1. [Hello Arduino !! (Lチカ)](#user-content-hello-arduino--ledをチカチカさせる-通称lチカ)
2. [温度センサーで温度を計測する](#user-content-温度センサーで温度を計測する)
3. [LoRaWAN でデータ送信をして SORACOM Harvest で可視化する](#user-content-lorawanでデータ送信をしてsoracom-harvestで可視化する)
4. [あとかたづけ](#user-content-あとかたづけ)

## 準備するもの

- 有効なSORACOMアカウント / 1つ
- パソコン / 1台
    - USB-Aポートを持ち、 Arduino との接続時にOSからシリアルポートとして利用可能なこと
    - [Arduino IDE](https://www.arduino.cc/en/main/software) (1.8.3 以上) が [インストール済み](#user-content-appendix-arduino-ideのインストールと起動方法) であること
- Arduino UNO R3 / 1つ
- Arduino UNO R3 ⇔ パソコン接続用 USBケーブル / 1本
- LoRa Arduino 開発シールド / 1式
    - [購入後の登録](#user-content-appendix-lora-arduino-開発シールドal-050-の購入後の登録) が済んでいること
- [温度センサー LM61CIZ](http://akizukidenshi.com/catalog/g/gI-02726/) / 1つ
- ブレッドボード / 1つ
- ジャンパワイヤ / 3本

![準備するもの一覧](_imgs_lora/items.jpg)

## 受講における注意点

1. 本ドキュメントで利用するサービスには一部有料のものを含んでおります (e.g. SORACOM Harvest, SORACOM Funnel)  
   受講に伴い発生した費用は原則として受講者にご負担いただいておりますので、[係る費用](https://soracom.jp/pricing/)について確認・ご理解いただいた上での受講をお願いいたします
2. 本ドキュメントで発生した不具合等につきましては弊社は一切責任を負いません

### 金額の目安

* SORACOM Harvest: 5円/LoRaデバイス/日 → 本ハンズオンで通常の利用であれば 2,000 回/日のリクエストに収まります
* SORACOM Funnel: 600回のリクエスト → 約1円

# ハンズオン

※これ以降 Arduino UNO R3 本体の事は Arduino と称します

## Hello Arduino !! (LEDをチカチカさせる 通称:Lチカ)

**※この段階では、まだ LoRa 開発シールドは使用しません。取り付けないでください**

### 1. "blink" サンプルスケッチを読み込む

Arduino IDE から **ファイル > スケッチ例 > 01.Basics > Blink** を選んでください

![ファイル > スケッチ例 > 01.Basics > Blink](_imgs_lora/arduino-ide-blink.png)

すると、新しいウィンドウで Arduino 上のLEDをチカチカ点滅させる *Blink*スケッチ が開きます

### 2. Arduino とパソコンを接続する

Arduino とパソコンを USB ケーブルで接続してください

### 3. コンパイル＆Arduinoへの転送を行う

*Blink* スケッチ をコンパイル＆マイコンボードへの書き込みを行います

* ![コンパイルとArduinoへの書き込み](_imgs_lora/arduino-ide-compile-and-transfer.png)

初めて Arduino を使う場合や、これまで使っていたのと違う機種の Arduino を使う場合は、書き込み時にエラーが発生します。
その場合は **ツール > ボード** から "Arduino/Genuino Uno" を選び、**ツール > シリアルポート** から "Arduino/Genuino Uno が接続されているポート" を選んでください。

### 4. Arduino 上のLEDを確認する

書込みが完了すると Arduino は自動的に書き込まれたスケッチ（プログラム）を起動します。 LED が1秒毎に点滅し始めれば成功です

![LEDが点滅している様子](_imgs_lora/arduino-led.gif)

### 5. Arduino を停止する

Arduino を停止します。停止の方法は USB ケーブルを抜くことです

マイコン全般に言えることですが、電源OFFの際のシャットダウン処理などは、原則不要です。Raspberry Pi やノートPC等、汎用 OS が稼働するコンピュータとの大きな違いです

### やってみよう; LEDを制御してみる

*Blink スケッチ* は LED を 1 秒 (=1,000 ミリ秒)ごとに点滅するようにコーディングされています  
いろんな改造をしてみましょう

1. LED の点滅周期を 500 ミリ秒毎に変えてみましょう
    - ヒント: `delay` 関数によって周期が変更できます
2. 点灯は 2 秒、消灯は 1 秒と間隔を変えてみましょう
3. モールス信号 "SOS" を表現してみましょう
    - ヒント: SOS => トントントン ツーツーツー トントントン
    - ヒント: トンは 150 ミリ秒、ツーは 300 ミリ秒、休止は 600 ミリ秒

### トラブルシュート; コンパイル＆転送時; "指定されたファイルがありません"

![エラー画面](_imgs_lora/arduino-ide-notfound-arduino.png)

Arduino を接続しているシリアルポートがOSから認識できていません

* Arduino を再接続をしてみてください
* **ツール > ボード** から "Arduino/Genuino Uno" が選択されているか確認してください（選ばれていない場合は選んでください）
* **ツール > シリアルポート** から "Arduino/Genuino Uno が接続されているポート" が選択されているか確認してください（選ばれていない場合は選んでください）

## 温度センサーで温度を計測する

温度センサー (LM61CIZ) を取り付け、温度を実際に計測してみましょう

**※この段階では、まだ LoRa 開発シールドは使用しません。取り付けないでください**

### 1. Arduino を停止する

Arduino を停止してください。電源を入れたまま配線を行うと感電の恐れがあります。

### 2. 温度センサーを取り付ける

Arduinoを停止した後、 1/Arduino 2/ブレッドボード 3/温度センサー (LM61CIZ) 4/ジャンパワイヤー それぞれを準備し、下記の通り接続してください

![接続図](_imgs_lora/arduino+lm61ciz.png)

ブレッドボードと温度センサー (LM61CIZ) を実際につなげたところ

![ブレッドボードと温度センサー (LM61CIZ) を実際につなげたところ](_imgs_lora/IMG_6935.JPG)
![横から見た様子](_imgs_lora/IMG_6936.JPG)
![Arduinoとの接続](_imgs_lora/IMG_6953.JPG)

**注意点**

* 温度センサー (LM61CIZ) の取り付け向きに注意してください。平らになっている面がありますので、その面を活かして方向を確認してください
* ジャンパワイヤーの色自体には意味がありません。お好きな色をお使いください  
  (一般的には電源 (VCCとかVsとか書かれている) には赤を、GNDには黒を使います)
* Arduino 上には複数 *GND* が存在します。どの *GND* に接続しても大丈夫です

### 3. Arduino とパソコンを接続する

Arduino とパソコンを USB ケーブルで接続してください

※この時点では、前の *Blink*スケッチ が動作しているため LED が点滅します

**注意点** 

* この時点で温度センサー (LM61CIZ) が **「とても高熱になった」「焦げ臭い匂いがする」** 場合は、USBケーブルを抜いて Arduino を停止し、再度接続を確認してください

### 4. スケッチを作成してマイコンボードに書き込む

**ファイル > 新規ファイル** を選択すると、新たなスケッチウィンドウが立ち上がります  
骨組みコードが書かれていますが *すべて削除したうえで* 下記スケッチを張り付けて「マイコンボードに書き込む」をしてください

※その際スケッチを保存するように言われることがありますが、適切なファイル名を指定して保存してください

```c
#define SENSOR_PIN 0 // analog pin
#define PROBE_INTERVAL 5000 //msec

void setup() {
  Serial.begin(9600);
}

void loop() {
  int mV = analogRead(SENSOR_PIN);
  int dv  = map(mV, 0, 1023, 0, 5000);
  unsigned long tmpr = map(dv, 300, 1600, -30, 100); /* NOTE: Map by DataSheet */
  Serial.println(tmpr);
  delay(PROBE_INTERVAL);
}
```

#### スケッチ解説

前回のスケッチからの差分になります

1. `analogRead()` でセンサーからの電圧を読み取り
2. 読み取った電圧(0 ~ 1023) をセンサーの解像度(0 ~ 5000)にマッピング
3. マッピングされた後の値を、センサー仕様に沿ってマッピング (300 が -30 ℃、1600 が 100 ℃ になるように)

### 5. シリアルモニタを開く

実行し始めると、先ほどまで点滅していたLEDは点灯状態となり、温度センサーでの計測を開始します  
計測された温度は *シリアルモニタ* というところに表示されるので、それを確認します

**ツール > シリアルモニタ** を開くと、下記のように温度が表示されていることがわかります

![シリアルモニタの様子](_imgs_lora/arduino-ide-serialmonitor-tempture.png)

シリアルモニタは Arduino 開発で最も一般的な入出力画面です。使い方は [シリアルモニタの使い方](#user-content-appendix-arduino-ide-シリアルモニタの使い方) をご覧ください

### 6. Arduino を停止する

シリアルモニタの様子が確認出来たら Arduino を停止します

### トラブルシュート; Arduino を停止したら (USB ケーブルを抜いた)、パソコンの CPU が 100% になってしまう

"シリアルモニタ" のウィンドウを表示していると CPU 負荷がかかるようです

"シリアルモニタ" ウィンドウを閉じてください

## LoRaWANでデータ送信をしてSORACOM Harvestで可視化する

温度センサー (LM61CIZ) で計測した温度データを LoRaWAN を利用して SORACOM Harvest に送信し、可視化してみましょう

### 1. Arduino を停止する

Arduino を停止してください。電源を入れたまま配線を行うと感電の恐れがあります。

また、温度センサー (LM61CIZ) もすべて取り外してください。

### 2. LoRa開発シールドを取り付ける

#### 2-1. Arduinoの上にLoRa開発シールドを取り付けます

![LoRaシールドを取り付けた後の様子](_imgs_lora/IMG_6917.JPG)

**注意点**

* LoRa開発シールドのピンは折れ曲がりやすいため、取り付け時および取り外しの際にはご注意ください（原則保証外です）

#### 2-2. LoRaアンテナケーブルとアンテナを取り付けます

![LoRaアンテナケーブルのコネクタ](_imgs_lora/IMG_6920.JPG)

![LoRaアンテナ](_imgs_lora/IMG_6922.JPG)

**注意点**

* LoRa アンテナケーブルのコネクタはとても小さいため、取り付けができていない場合もあります。不安がある場合はスタッフにご確認ください。またコネクタを破損しないよう、取り付け時および取り外しの際にはご注意ください（原則保証外です）

### 3. 温度センサーを取り付ける

LoRa 開発シールドの上に、先ほどと同じ様に温度センサー (LM61CIZ) を取り付けます

![LoRa開発シールドの上にセンサーを取り付けた様子](_imgs_lora/IMG_6940.JPG)

**注意点**

* Arduino 上の表記と若干違うため、ピンの位置は再度確認するようにしてください。位置自体は全く同じです

この時点で、下記のようになっているはずですので、確認をしてください

![全体](_imgs_lora/IMG_6954.JPG)

以上でハードウェアの準備は完了です。

### 4. SORACOM-LoRaWAN Arduino ライブラリをダウンロード、インストールする

LoRa 開発シールドを Arduino で利用するには、 SORACOM からリリースされているソフトウェアライブラリをスケッチに取り込む必要があります

#### ライブラリをダウンロードする

下記から最新版の ZIP ファイルをダウンロードしてください

[SORACOM-LoRaWAN release ページ](https://github.com/soracom/SORACOM-LoRaWAN/releases)

※ "Source code (zip)" と表示されているリンクです

![ダウンロード](_imgs_lora/github-download-lib.png)

#### ライブラリをインストールする

Arduino IDE を起動してください。（すでに起動している場合は、次の手順に進んでください）

**スケッチ > ライブラリをインクルード > .ZIP形式のライブラリをインストール...** で、先ほどダウンロードした *SORACOM-LoRaWAN-1.0.6.zip* を選択してください  
  ![インクルード](_imgs_lora/arduino-ide-load-lib.png)

### 5. スケッチを作成してマイコンボードに書き込む

**ファイル > 新規ファイル** を選択すると、新たなスケッチウィンドウが立ち上がります  
骨組みコードが書かれていますが *すべて削除したうえで* 下記スケッチを張り付けて「マイコンボードに書き込む」をしてください

※その際スケッチを保存するように言われることがありますが、適切なファイル名を指定して保存してください

```c
#define SENSOR_PIN 0 //analog pin
#define PROBE_INTERVAL 5000 //msec

#include <lorawan_client.h>
LoRaWANClient lorawan;

void setup() {
  Serial.begin(9600);
  if(! lorawan.connect(true))
  {
    Serial.println(" failed to connect. Halt...");
    for(;;){};
  }
  Serial.println("\nConnected.\n");
}

void loop() {
  int mV = analogRead(SENSOR_PIN);
  int dv  = map(mV, 0, 1023, 0, 5000);
  unsigned long tmpr = map(dv, 300, 1600, -30, 100); /* NOTE: Map by DataSheet */
  Serial.println(tmpr);
  lorawan.sendData(tmpr);
  delay(PROBE_INTERVAL);
}
```

#### スケッチ解説

前回のスケッチからの差分になります

1. `setup()` 内に `lorawan.connect()` から始まる LoRaWAN ゲートウェイ接続処理を追加
2. `loop()` 内に `localwan.sendData()` によるデータ送信処理を追加

### 5. シリアルモニタを開く

実行し始めると、シリアルモニタは下記通りとなり、テキストと JSON それぞれの形式で温度が表示されるのと同時に LoRaWAN 通信をしている様子が確認できます

![シリアルモニタの様子](_imgs_lora/tempture_sensor_LM61CIZ-serialMonitor-LoRaWAN.png)

### 6. SORACOM Harvestの設定をする

#### 6-1. LoRaデバイスの登録状況を確認する

[ソラコムコンソール](https://console.soracom.io)にログインし **Menu > LoRa デバイス管理** をクリックします

ここには[LoRa 開発シールド購入後の登録](#user-content-appendix-lora-arduino-開発シールドal-050-の購入後の登録)が完了しているデバイスが表示されています

![LoRaデバイス管理](_imgs_lora/soracom-console-loradevices.png)

表示されていない、対象のデバイスが無い場合は、まず[LoRa 開発シールド購入後の登録](#user-content-appendix-lora-arduino-開発シールドal-050-の購入後の登録)を行ってください

#### 6-2. LoRa グループを追加する

**Menu > LoRa グループ** をクリックすると、LoRaグループ一覧が表示されます。この画面で **追加** をクリックします

![LoRaグループ画面](_imgs_lora/soracom-console-loragroup-start.png)

ダイアログで下記の通り設定した後、**グループ作成** をクリックします

* グループ名: `lora_demo0`

![LoRaグループ画面](_imgs_lora/soracom-console-loragroup-add.png)

下記の通り、先ほど作成した `lora_demo0` が一覧に表示されます

![LoRaグループ画面](_imgs_lora/soracom-console-loragroup-added.png)

#### 6-3. LoRa グループに SORACOM Harvest の設定を行う

LoRa グループ一覧の中から `lora_demo0` をクリックします

![LoRaグループ](_imgs_lora/soracom-console-loragroup-setup.png)

**SORACOM Air for LoRaWAN 設定** の通りになっていることを確認してください（なっていない場合は変更してください）  

* SORACOM LoRa Space を利用: **利用する** (※通常は変更の必要がありません。設定の確認を行ってください)
* LoRa ネットワークセットID: **------** (※通常は変更の必要がありません。設定の確認を行ってください)
* バイナリパーサー設定: **ON**
* フォーマット: `tmpr_c:2:uint:16`

<img src="https://docs.google.com/drawings/d/e/2PACX-1vT6ez7vhvOtpCX5tN4gHyRdxwX5DtEU-QzkFCBZEzD4t0Z0syiv15uPUNEaTNxZhOvO2Lyr1o0TF3Tw/pub?w=816&amp;h=385">

同じページ内の **SORACOM Harvest 設定** を下記の通りにした後 **保存** をクリックしてください

* **ON**

<img src="https://docs.google.com/drawings/d/e/2PACX-1vTsCL_sjv2UjLRsRt17A0IRtJHJ7DW5Lt3EFHLDCG5JvQn7TnQdneeC50FtWc1oK2Mh--5TWapN2CiL/pub?w=342&amp;h=186">

その際、下記のダイアログが出ますので **OK** をクリックしてください

![LoRaグループ Harvest確認](_imgs_lora/soracom-console-loragroup-harvest-confirm.png)

#### 6-4. LoRa デバイスを LoRa グループに所属させる

**Menu > LoRaデバイス管理** をクリックして、LoRaデバイス一覧を表示します

先ほど作成した `lora_demo0` LoRaグループに所属させたいLoRaデバイスのチェックボックスを選択した後、**操作 > 所属グループ変更**をクリックしてください

ダイアログにて下記のように設定した後 **グループ変更** をクリックしてください

* 新しい所属グループ: `lora_demo0`

![グループへ所属する](_imgs_lora/soracom-console-loradevice-add-to-group.png)

### 7. SORACOM Harvest でデータの確認をする

LoRa デバイスを SORACOM Harvest が有効な LoRa グループに所属させた直後から、データの可視化が始まります  

**Menu > LoRa デバイス管理** をクリックし、データを表示させたい LoRa デバイスのチェックボックスを選択した後、**操作 > データを確認** にてデータを確認することができます

<img src="https://docs.google.com/drawings/d/e/2PACX-1vTxvTubi5ZHqgI1D37f2_vyB2kkMeU_ykvX0oma2yalU4-XfIdzqp1cQWvj83g6EvpMjn3wxyDkygoD/pub?w=927&amp;h=672">

### 8. 変化を楽しむ

温度センサー (LM61CIZ) を指でつまんでみると温度が変化します

SORACOM Harvestは標準では手動での表示更新であるため更新ボタンを押す、もしくは自動更新をONにしてください

#### トラブルシュート; sendCmd: lorawan join otta の結果が "unseccess"

何回も *unsuccess* が表示される場合は LoRaWAN 通信に失敗しています（電波状況にもよりますが 0～2 回程度の失敗がありえます）

![unsuccessの例](_imgs_lora/failed-join-lorawan-serialmonitor.png)

* LoRaWAN ゲートウェイと通信できる距離・環境であるか確認してください
* LoRa 開発シールドと LoRa アンテナの接続を確認してください

#### トラブルシュート; SORACOM Harvest にデータが表示されない

* 「表示期間」が合ってないことがあります。調整してみてください

## あとかたづけ

### 1. SORACOM Harvestの設定をする

SORACOM Harvestは有料のサービスです  
ハンズオンが終了したら**必ず設定を確認し、不要な課金が発生しないよう**にしてください

#### LoRa グループに SORACOM Harvest の設定を行う

**Menu > LoRa グループ** をクリックすると、LoRa グループ一覧が表示されます  
LoRa グループ一覧の中から `lora_demo0` をクリックします

![LoRaグループ](_imgs_lora/soracom-console-loragroup-setup.png)

**SORACOM Harvest 設定** を下記の通りにした後 **保存** をクリックしてください  
※ONの時に出た様なダイアログは出ません

* **OFF**

![LoRaグループ Harvest](_imgs_lora/soracom-console-loragroup-harvest-on.png)

### オプション; LoRa グループを削除する

LoRa グループの SORACOM Harvest 設定が OFF になっていれば SORACOM Harvest の費用は発生しませんが、今後の不要な課金を避けるためにも削除をお勧めします

手順は以下の通り

1. 削除対象の LoRa グループに所属しているLoRaデバイスをすべて解除する
2. 削除対象の LoRa グループを表示し **高度な設定** から削除を実行する

# ハンズオン (応用編 / SORACOM Funnel AWS IoT アダプタ)

[SORACOM Funnel](https://soracom.jp/services/funnel/) の [SORACOM Funnel AWS IoT Adapter](https://blog.soracom.jp/blog/2017/04/06/funnel-aws-iot/) を利用して、LoRaデバイスからのデータを[AWS IoT Core](https://aws.amazon.com/jp/iot/)へデータを送信してみます

※本ハンズオンは *60分～90分* 程度を見込みます

### 対象者

* [LoRa Arduino 開発シールドを使用したハンズオン](#lora-arduino-%E9%96%8B%E7%99%BA%E3%82%B7%E3%83%BC%E3%83%AB%E3%83%89%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%9F%E3%83%8F%E3%83%B3%E3%82%BA%E3%82%AA%E3%83%B3)にて SORACOM Harvestでデータの可視化まで達成でき、同じものを用意できる
* 有効なAWSアカウントを持っている
    * 本ハンズオンにおいては有料サービスを利用するため課金されることをご理解ください
    * AWSの基本的なサービスは利用可能である
        * Amazon EC2のインスタンス作成・停止などの操作が行える
        * Amazon S3のバケット作成・削除などの操作が行える
        * AWS IAMのロールやポリシーを理解し、作成・削除などの操作が行える

## 全体構成

![全体像](https://docs.google.com/drawings/d/14FgP4PQ0F0BGeeJh0L8gM8PaeF1CSZmp9hTkPMgSBIU/pub?w=960&amp;h=720)

### 解説

SORACOM Air for LoRaWAN から SORACOM Funnel を通過した場合のデータフォーマットがHEXデータであるため※デコードが必要です  
※SORACOM-LoRaWANライブラリを使用した場合。2017年4月現在

本ハンズオンでは AWS Lambda によってHEXデータを生データに変換し、改めてAWS IoTのルールエンジンにて振り分けて Amazon Elasticsearch Serviceへデータ送信を行います

### SORACOM Air for LoRaWAN でデータ送信を行った場合において SORACOM Funnel で出力されるデータフォーマットについて

SORACOM Funnel では送信データ形式をいくつか選ぶことができます  
LoRaデバイスから `{"t":31.30}` というJSONデータを送った場合、それぞれで下記のような違いがあります

送信データ形式: (指定しない) or テキスト → `payloads` に **テキスト** としてJSONデータが格納されており、実際は `data` にHEX形式で格納されています

```
// 指定なし or テキスト
{
  "operatorId": "OP00XXXXXXXX",
  "timestamp": 1491822045245,
  "destination": {
    "resourceUrl": "XXXXXXXXXXXX.iot.ap-northeast-1.amazonaws.com/testing_awsiot/#{deviceId}",
    "service": "aws-iot",
    "provider": "aws"
  },
  "credentialsId": "XXXXXXXXXXXXXX",
  "payloads": "{\"date\": \"2017-04-10T11:00:42.185191\", \"gatewayData\": [{\"date\": \"2017-04-10T11:00:42.185191\", \"rssi\": -47, \"snr\": 11.5, \"gwid\": \"000b78XXXXXXXXXX\", \"channel\": 926400000}], \"data\": \"7b2274223a32352e35307d\", \"deveui\": \"000b78fYYYYYYYYY\"}",
  "sourceProtocol": "lora",
  "deviceId": "000b78fYYYYYYYYY"
}
```

送信データ形式: (JSON) → すべてJSONとして取り扱っており `payloads` -> `data` にHEX形式で格納されています

```
// JSON
{
  "operatorId": "OP00XXXXXXXX",
  "timestamp": 1491822207364,
  "destination": {
    "resourceUrl": "XXXXXXXXXXXX.iot.ap-northeast-1.amazonaws.com/testing_awsiot/#{deviceId}",
    "service": "aws-iot",
    "provider": "aws"
  },
  "credentialsId": "XXXXXXXXXXXXXX",
  "payloads": {
    "date": "2017-04-10T11:03:24.386070",
    "gatewayData": [
      {
        "date": "2017-04-10T11:03:24.386070",
        "rssi": -103,
        "snr": -10.2,
        "gwid": "000b78XXXXXXXXXX",
        "channel": 923400000
      }
    ],
    "data": "7b2274223a32362e30307d",
    "deveui": "000b78fYYYYYYYYY"
  },
  "sourceProtocol": "lora",
  "deviceId": "000b78fYYYYYYYYY"
}
```

送信データ形式: (バイナリ) → `payloads` に **JSONをBase64エンコードしたテキスト** としてJSONデータが格納されており、実際は Base64デコードした後のJSONの `data` にHEX形式で格納されています

```
// binary
{
  "operatorId": "OP00XXXXXXXX",
  "timestamp": 1491822410301,
  "destination": {
    "resourceUrl": "XXXXXXXXXXXX.iot.ap-northeast-1.amazonaws.com/testing_awsiot/#{deviceId}",
    "service": "aws-iot",
    "provider": "aws"
  },
  "credentialsId": "XXXXXXXXXXXXXX",
  "payloads": "eyJkYXRlIjogIjIwMTctMDQtMTBUMTE6MDY6NDcuMTQ1Mzk1IiwgImdhdGV3YXlEYXRhIjogW3siZGF0ZSI6ICIyMDE3LTA0LTEwVDExOjA2OjQ3LjE0NTM5NSIsICJyc3NpIjogLTQyLCAic25yIjogMTAuMiwgImd3aWQiOiAiMDAwYjc4ZmZmZWIwMDAwNiIsICJjaGFubmVsIjogOTI2NDAwMDAwfV0sICJkYXRhIjogIjdiMjI3NDIyM2EzMzMxMmUzMzMwN2QiLCAiZGV2ZXVpIjogIjAwMGI3OGZmZmUwNTA3NDQifQ==",
  "sourceProtocol": "lora",
  "deviceId": "000b78fYYYYYYYYY"
}

// payloads => Base64 encode
{
  "date": "2017-04-10T11:06:47.145395",
  "gatewayData": [
    {
      "date": "2017-04-10T11:06:47.145395",
      "rssi": -42,
      "snr": 10.2,
      "gwid": "000b78XXXXXXXXXX",
      "channel": 926400000
    }
  ],
  "data": "7b2274223a33312e33307d",
  "deveui": "000b78fYYYYYYYYY"
}
```

#### 要するに

* FunnelからはJSONで出力される
* 送信データ形式が 指定なし、テキスト、バイナリ においては、 `payloads` を必ず再JSONパースもしくはBase64エンコードする手間が必要
    * 送信データ形式がJSONにおいて、LoRaデバイスが壊れたJSONを送信した場合は TODO
* すべてのケースにおいて `payloads` 内の `data` に HEX形式でデータ格納がされており、pack関数等で生データ化する必要あり

### AWS Lambda

```
# runtime = python2.7
import json
import boto3
iot = boto3.client('iot-data', region_name='ap-northeast-1')

def lambda_handler(event, context):
    event["payloads"]["data"] = json.loads(event["payloads"]["data"].decode('hex')) # NOTE: Replace decoded hex data in payloads.data 
    iot.publish(topic='from_lambda/{0}'.format(event["deviceId"]), qos=0, payload=json.dumps(event))
    return None
```

### AWS IoT / Rule

```
{
    "ruleArn": "arn:aws:iot:ap-northeast-1:YOUR_AWS_ACCOUNT_ID:rule/from_funnel",
    "rule": {
        "ruleName": "from_funnel",
        "awsIotSqlVersion": "2016-03-23",
        "description": "Receive data from SORACOM Funnel that throught to AWS Lambda",
        "ruleDisabled": false,
        "actions": [
            {
                "lambda": {
                    "functionArn": "arn:aws:lambda:ap-northeast-1:YOUR_AWS_ACCOUNT_ID:function:extract_funnel_payload_pub_to_awsiot"
                }
            }
        ],
        "sql": "SELECT * FROM 'from_funnel/#'"
    }
}

{
    "ruleArn": "arn:aws:iot:ap-northeast-1:YOUR_AWS_ACCOUNT:rule/from_lambda",
    "rule": {
        "ruleName": "from_lambda",
        "awsIotSqlVersion": "2016-03-23",
        "ruleDisabled": false,
        "sql": "SELECT * FROM 'from_lambda/#'",
        "actions": [
            {
                "elasticsearch": {
                    "endpoint": "https://search-testing-awsiot0-kqdmmlv3urjzxpeh72xocljz4e.ap-northeast-1.es.amazonaws.com",
                    "id": "${newuuid()}",
                    "type": "lora-tempture",
                    "index": "testing-awsiot0",
                    "roleArn": "arn:aws:iam::YOUR_AWS_ACCOUNT:role/testing_awsiot_put"
                }
            }
        ]
    }
}
```

# Appendix: Arduino IDE のインストールと起動方法

## ダウンロードとインストール

[Download the Arduino IDE](https://www.arduino.cc/en/main/software)から、OSにあったファイルをダウンロードし、インストールしてください

- "Support the Arduino Software" のページで **JUST DOWNLOAD** を選べばダウンロードできます (もう一方のボタンは寄付のページに飛ばされますのでご注意)
- Windowsの場合: *Windows Installer* をダウンロードしてください。また、インストールは管理者権限で行ってください
- macOSの場合: インストール時に *Java SE* も同時にインストールを要求される場合があります。 Java SE もインストールしてください

## 起動方法

インストールが終われば ![Arduino IDEのアイコン](_imgs_lora/arduino_ide_icon.png) がデスクトップやスタートメニューに現れるので、これで起動可能です

# Appendix: LoRa Arduino 開発シールド (AL-050) の購入後の登録

LoRa 開発シールドの DevEUI (LoRaWAN におけるデバイス ID) はソラコムで管理※しており、ご利用者が直接管理する必要がありません  
その代わりに、ご購入いただき LoRa 開発シールドがお手元に届きましたら **受け入れ** をソラコムコンソールから行っていただく必要があります  
_※2018年3月現在_

**Menu > 発注** をクリックしてください。受け入れ可能な LoRa 開発シールドには _受け取り確認_ が表示されているので、**受け取り確認**をクリックしてください

![注文一覧](_imgs_lora/soracom-console-orderlist.png)

これで **Menu > LoRa デバイス管理** に受け取り確認ができたデバイスが一覧に表示され、利用準備が整います

詳細は[LoRaWAN ゲートウェイ/デバイス ハードウェアセットアップガイド](https://dev.soracom.io/jp/start/lora_hw/)をご覧ください

# Appendix: Arduino UNO R3を電池で動かす

Arduino UNO R3は 9Vの電池(006P)で動作させることが可能です

## 必要なもの

* [2.1mm DCプラグ付バッテリースナップ](http://akizukidenshi.com/catalog/g/gP-07356/)
* 006P形 9V電池

## このような形になります

![9V乾電池接続の図](_imgs_lora/IMG_6956.JPG)  

## 持続時間

検証中です

### Appendix: 各言語におけるデコード

#### Python 2.7

Base64デコード

```
import base64
raw_data = base64.b64decode(base64ed_str)
```

HEX文字列デコード

```
raw_data = '7b2274223a33312e33307d'.decode('hex')
```

#### Perl

Base64デコード

```
use MIME::Base64;
$raw_data = decode_base64($base64ed_str)
```

HEX文字列デコード

```
$raw_data =  pack("H*", "7b2274223a33312e33307d")
```

#### Ruby

Base64デコード

```
require 'base64'
raw_data = Base64.decode64(base64ed_str)
```

HEX文字列デコード

```
raw_data = ["7b2274223a33312e33307d"].pack("H*")
```
