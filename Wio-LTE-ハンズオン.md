[LTEモデム搭載プロトタイプ向けデバイス 「Wio LTE」](https://soracom.jp/products/wio_lte/) を用いたハンズオンテキストです

# 概要

※本ハンズオンは90分程度を見込みます （開発環境の準備は+60分です)

## 手順

* [開発環境の準備](#%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%81%AE%E6%BA%96%E5%82%99)
* [ハンズオン](#%E3%83%8F%E3%83%B3%E3%82%BA%E3%82%AA%E3%83%B3)
    * [Wio LTE ハードウェア解説](#wio-lte-%E3%83%8F%E3%83%BC%E3%83%89%E3%82%A6%E3%82%A7%E3%82%A2%E8%A7%A3%E8%AA%AC)
    * [Wio LTE と 添付されている microUSB ケーブルで PC と接続](#wio-lte-%E3%81%A8-%E6%B7%BB%E4%BB%98%E3%81%95%E3%82%8C%E3%81%A6%E3%81%84%E3%82%8B-microusb-%E3%82%B1%E3%83%BC%E3%83%96%E3%83%AB%E3%81%A7-pc-%E3%81%A8%E6%8E%A5%E7%B6%9A)
    * [Wio LTE の "通常モード" と "DFUモード"](#wio-lte-%E3%81%AE-%E9%80%9A%E5%B8%B8%E3%83%A2%E3%83%BC%E3%83%89-%E3%81%A8-dfu%E3%83%A2%E3%83%BC%E3%83%89)
    * [ステップ 1: LED点灯](#%E3%82%B9%E3%83%86%E3%83%83%E3%83%97-1-led%E7%82%B9%E7%81%AF)
    * [ステップ 2: デバイス稼働時間を SORACOM Harvest で可視化](#%E3%82%B9%E3%83%86%E3%83%83%E3%83%97-2-%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E7%A8%BC%E5%83%8D%E6%99%82%E9%96%93%E3%82%92-soracom-harvest-%E3%81%A7%E5%8F%AF%E8%A6%96%E5%8C%96)
    * [ステップ 3: 温湿度センサーのデータを SORACOM Harvest で可視化](#%E3%82%B9%E3%83%86%E3%83%83%E3%83%97-3-%E6%B8%A9%E6%B9%BF%E5%BA%A6%E3%82%BB%E3%83%B3%E3%82%B5%E3%83%BC%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92-soracom-harvest-%E3%81%A7%E5%8F%AF%E8%A6%96%E5%8C%96)
    * [ステップ 4: 温湿度センサーのデータを SORACOM Funnel 利用して AWS IoT へ転送](#%E3%82%B9%E3%83%86%E3%83%83%E3%83%97-4-%E6%B8%A9%E6%B9%BF%E5%BA%A6%E3%82%BB%E3%83%B3%E3%82%B5%E3%83%BC%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92-soracom-funnel-%E5%88%A9%E7%94%A8%E3%81%97%E3%81%A6-aws-iot-%E3%81%B8%E8%BB%A2%E9%80%81)
    * [ステップ 5: SORACOM Beam と Amazon MQ を用いた MQTT Pub/Sub 双方向通信](#%E3%82%B9%E3%83%86%E3%83%83%E3%83%97-5-soracom-beam-%E3%81%A8-amazon-mq-%E3%82%92%E7%94%A8%E3%81%84%E3%81%9F-mqtt-pubsub-%E5%8F%8C%E6%96%B9%E5%90%91%E9%80%9A%E4%BF%A1)
    * [おわりに](#%E3%81%8A%E3%82%8F%E3%82%8A%E3%81%AB)

### Appendix(付録)

* [ハンズオンで使用した環境の構築方法](#appendix%E4%BB%98%E9%8C%B2-%E3%83%8F%E3%83%B3%E3%82%BA%E3%82%AA%E3%83%B3%E3%81%A7%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%9F%E7%92%B0%E5%A2%83%E3%81%AE%E6%A7%8B%E7%AF%89%E6%96%B9%E6%B3%95)
    * [AWS IoT + IAM & Cognito](#aws-iot--iam--cognito)
    * [Amazon MQ](#amazon-mq)

## 準備するもの

* パソコン / 1台
    * ※タブレット等の下記に当てはまらないPCでの受講は自己責任としております
    * Wi-Fi 接続可能
    * USB Type-A ポートが最低1つ以上あり、利用可能なこと
        * 電力供給が1A以上であること (USB 3.0対応していれば概ね安心です)
    * OS: macOS(10.12 Sierra もしくは 10.13 High Sierra) もしくは Windows(8 もしくは 10)
    * ブラウザ: Google Chrome
    * ※ソフトウェアをインストールするため、PCに対する管理者権限を持っている事 と ブラウザでのアクセス制限がかかっていない事
* 有効なSORACOMアカウント / 1つ
    * 持っていない場合: 有効なクレジットカード(1枚) と この場で確認可能なメールアドレス(1つ) を利用し [SORACOM アカウントの作成](https://dev.soracom.io/jp/start/console/#account) の手順に沿って作成します
* SORACOMアカウントに登録済みの SORACOM Air SIM (nanoサイズ) / 1つ
    * 未登録の場合: [Air SIM の登録](https://dev.soracom.io/jp/start/console/#registsim) の手順に沿って登録します
* Wio LTE (本体、 アンテナ2本、 電源兼シリアルコンソール用microUSBケーブル) / 1式
* Grove デジタル温湿度センサー (DHT11) / 1つ
* Grove コネクタケーブル / 1つ

## 受講における注意点    

* 本ハンズオンで利用するサービスには有料のものを含んでおります
* ハンズオンに伴い発生した費用（ハンズオン中、ハンズオン後問わず）は原則として受講者にご負担いただいております。係る費用について確認・ご理解いただいたうえでの受講をお願いしております
    *  [SORACOM Air 料金](https://soracom.jp/services/air/cellular/price/)、[SORACOM Harvest 料金](https://soracom.jp/services/harvest/price/)、[SORACOM Beam 料金](https://soracom.jp/services/beam/price/)、[SORACOM Funnel 料金](https://soracom.jp/services/funnel/price/)
* 本ドキュメントで発生した不具合等につきましては弊社は一切責任を負いません

# 開発環境の準備

Wio LTE を使うためには、開発環境の準備を行います

* [Arduino IDE (バージョン1.8.5以上)](#arduino-ide)
    * [Wio LTE を扱えるようにする定義のインストール](#%E3%83%9C%E3%83%BC%E3%83%89%E5%AE%9A%E7%BE%A9%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
    * [Wio LTE ライブラリのインストール](#wio-lte-%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
* 依存するソフトウェア
    * Windows のみ
        * [WinUSB ドライバ](#%E4%BE%9D%E5%AD%98%E3%81%99%E3%82%8B%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2windows--winusb-%E3%83%89%E3%83%A9%E3%82%A4%E3%83%90)
        * [Virtual COM Port ドライバ](#%E4%BE%9D%E5%AD%98%E3%81%99%E3%82%8B%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2windows--virtual-com-port-%E3%83%89%E3%83%A9%E3%82%A4%E3%83%90)
        * [TeraTerm](#%E4%BE%9D%E5%AD%98%E3%81%99%E3%82%8B%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2windows--teraterm)
    * macOS のみ
        * [libusb](#%E4%BE%9D%E5%AD%98%E3%81%99%E3%82%8B%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2macos--libusb)

## Arduino IDE

Wio LTE の開発（ソースコード記述、コンパイル、バイナリファイル転送）には、Arduino IDEを利用します。 Arduino のサイトから [Arduino IDE をダウンロード](https://www.arduino.cc/en/main/software)し、表記に従ってインストールしてください

**Windowsの方へ**

Arduino IDE を初めて起動するときにファイアウォールのウィンドウが開くことがあります。この時は「プライベートネットワーク」「パブリックネットワーク」双方にチェックを付けてください

![Arduino IDE ダウンロードの画面](https://dev.soracom.io/img/gs_wio-lte/step1-arduino-ide.png)

## ボード定義のインストール

Wio LTE を Arduino IDE で扱えるようにするための機能を追加します

1. Arduino IDE を起動する
2. Arduino IDE の [ファイル] > [環境設定]
    * 下記URLを 設定タブ にある **追加のボードマネージャのURL:** へ入力して、保存をクリックします  `https://raw.githubusercontent.com/Seeed-Studio/Seeed_Platform/master/package_seeeduino_boards_index.json`  
    ※追加の様子:  
    ![追加の様子](https://github.com/SeeedJP/WioLTEforArduino/wiki/img-ja/9.png)
3. Arduino IDE の [ツール] > [ボード] > [ボードマネージャ]
    * 一覧の中から **Seeed STM32F4 Boards by Seeed Studio** を選択しインストールをクリックします  
    ![インストールの様子](https://github.com/SeeedJP/WioLTEforArduino/wiki/img-ja/2.png)  
    ※ `seeed stm32` で検索すると見つけやすいです

上記の手順の動画です

[![Wio LTE のボード定義を Arduino IDE にインストール](http://img.youtube.com/vi/um75WzDJbfo/0.jpg)](http://www.youtube.com/watch?v=um75WzDJbfo)

## Wio LTE ライブラリのインストール

実際のプログラム（Arduino では スケッチと称します）で Wio LTE が使えるようにするライブラリを追加します

1. Arduino IDE を起動する
2. Arduino IDE の [スケッチ] > [ライブラリをインクルード] > [ライブラリを管理…]
    * 一覧の中から **Wio LTE for Arduino** を選択しインストールをクリックします  
    ※ `wio lte` で検索すると見つけやすいです

上記の手順の動画です

[![Wio LTE ライブラリを Arduino IDE にインストール](http://img.youtube.com/vi/PEVwPkEnXkc/0.jpg)](http://www.youtube.com/watch?v=PEVwPkEnXkc)

## 依存するソフトウェア(Windows) / WinUSB ドライバ

Wio LTE を DFU(Device Firmware Upgrade) モード に切り替えてファイル書き込みを行う際に必要なドライバです

1. [Zadigサイト](http://zadig.akeo.ie/) の Download にある **Zadig 2.3** をクリックして、zadig-2.3.exeをダウンロードします
2. Wio LTE を DFUモード に切り替えます (切り替え方は後述)
3. zadig-2.3.exe を起動する
4. zadig-2.3.exe の [Options] > [List All Devices]
5. **STM32 BOOTLOADER** を選んだ後、Driver欄の左を *STTub30* 、右を *WinUSB* に変更してから、Replace Driverをクリックします  
   ![](https://github.com/SeeedJP/WioLTEforArduino/wiki/img/11.png)

デバイスマネージャの *ユニバーサル シリアル バス デバイス* の一覧に **STM32 BOOTLOADER** が表示されていれば成功です

上記の手順の動画です

[![Wio LTE のボード定義を Arduino IDE にインストール](http://img.youtube.com/vi/CS2_AUyjXdA/0.jpg)](http://www.youtube.com/watch?v=CS2_AUyjXdA)

## 依存するソフトウェア(Windows) / Virtual COM Port ドライバ

Wio LTE を通常モードで動作させた際に、Wio LTE にシリアルポートでアクセスするためのドライバです

Virtual COM Port ドライバは [Github: SeeedJP/WioLTEforArduino - InstallVCOMDriver-ja](https://github.com/SeeedJP/WioLTEforArduino/wiki/InstallVCOMDriver-ja) の手順に従ってファイルの入手とインストールを行ってください

上記の手順の動画です

[![Virtual COM Port ドライバ](http://img.youtube.com/vi/RCPpMp2TXZc/0.jpg)](http://www.youtube.com/watch?v=RCPpMp2TXZc)

## 依存するソフトウェア(Windows) / TeraTerm

Wio LTE からのシリアルコンソールを読み書きするためのソフトウェアです

検索エンジンで TeraTerm を探し、ダウンロードとインストールを行ってください

上記手順の動画です

[![TeraTerm のインストール](http://img.youtube.com/vi/cSFl0CDnleI/0.jpg)](http://www.youtube.com/watch?v=cSFl0CDnleI)

## 依存するソフトウェア(macOS) / libusb

Wio LTE を DFU(Device Firmware Upgrade) モード に切り替えてファイル書き込みを行う際に必要なドライバです

1. Terminal.app を起動する
2. 下記コマンドを1行づつを実行し Homebrew と libusb をインストールします

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

```
brew install libusb
```

※注意: 本手順を完了するためには [Xcode 最新版](https://itunes.apple.com/jp/app/xcode/id497799835?mt=12) が必要になります。あらかじめご準備ください

# ハンズオン

## Wio LTE ハードウェア解説

Wio LTE は Seeed Studio が開発・販売しているマイコンモジュールです  
Grove コネクタと STM32F4 マイコン、LTE Cat.1 モジュールが搭載されており、 Arduino IDE で素早くプロトタイピングができます

![Wio LTE](https://soracom.jp/img/products_wio_lte.png)

### USB 電源・アンテナ・ Grove コネクタピンの番号

![Wio LTE 本体](https://docs.google.com/drawings/d/e/2PACX-1vSgTN46GBaOzqnnmg6tzc7S6UOvzefQhewbGrrRYCrn4RKz1_MMO77zPoCFisCRjztfmHYuac9VIQmN/pub?w=639&h=299)

### Grove IoT スターターキット for SORACOM

「Grove IoT スターターキット for SORACOM」は、 Wio LTE 本体に加え、７つのセンサーと SORACOM Air SIM (日本向け) と SORACOM クーポンが一つにパッケージされたキットです

本ハンズオンでは **デジタル温湿度センサー** を利用します

![Grove IoT スターターキット for SORACOM](https://docs.google.com/drawings/d/e/2PACX-1vT7i6svO5xJj56o0x1aUaW3qhkb4aCWynxSzbwVG3boCqe-TQooCC-qAm0Nfa3QBIb9YIum1G7Zkw-Z/pub?w=640&h=347)

## Wio LTE と 添付されている microUSB ケーブルで PC と接続

Wio LTE と 添付されている microUSB ケーブルで PC と接続してください

![Wio LTE と PC を microUSBケーブルで取り付けたところ](https://docs.google.com/drawings/d/e/2PACX-1vSgLUCOrN928URIfbcNC0VR4xwSBOCYm8ngs0d2edkWyu4ZC7VNoXjALvKOXv121zk3RZB2vF9J40fB/pub?w=640&h=480)

## Wio LTE の "通常モード" と "DFUモード"

Wio LTE は２つのモードを持っています

* 書き込まれたプログラムを実行する「通常モード」
* プログラムを書き込むことができる「DFUモード」

**この操作は Wio LTE の開発で何度も行うことになりますので、必ず覚えてください**

これらのモードの切り替えは Wio LTE 上の **RSTボタン** と **BOOTボタン** の組み合わせで行います  
各ボタンの位置は下記のとおりです（ Wio LTE の表裏にボタンがあるため、横からみた図で確認ください）

![Wio LTE を横からみた図](https://docs.google.com/drawings/d/e/2PACX-1vRnhRiZC7-jRCqLaxJO6E7Bmq0_8BxornXgP1y6UHdYXhr6iBm_RNoV148oSzJKeHBYXRjYai9msQoz/pub?w=480&h=249)

### 「通常モード」での動作のさせ方

microUSBをPC等に接続して電源が供給されると Wio LTE は 通常モード で起動します  
もしくは、起動中の Wio LTE の *RSTボタン* を押すと 通常モード に移行します

RSTボタンを利用した通常モードへの移行動画

[![RSTボタンを利用した通常モードへの移行動画](http://img.youtube.com/vi/ytdyl4mCVFc/0.jpg)](http://www.youtube.com/watch?v=ytdyl4mCVFc)

※動画ではmicroUSB接続をしていませんが、実際は接続した状態で行ってください

### 「DFUモード」での動作のさせ方

「通常モード」の Wio LTE に対して、下記操作を行います

1. *BOOTボタン* を押し、 **押し続けてください**
2. *RSTボタン* を押し、離します
3. 押し続けていた *BOOTボタン* を離します

DFUモードへの移行動画

[![DFUモードへの移行動画](http://img.youtube.com/vi/5hgTU6tyIJ0/0.jpg)](http://www.youtube.com/watch?v=5hgTU6tyIJ0)

※動画ではmicroUSB接続をしていませんが、実際は接続した状態で行ってください

### 各モードの確認方法(Windows) の場合

**通常モード**

デバイスマネージャの *ユニバーサル シリアル バス デバイス* の一覧に **STMicroelectronics Virtual COM Port** が表示されていれば、通常モードで動作しています

![Windows 通常モードの時のデバイスマネージャの表示](https://dev.soracom.io/img/gs_wio-lte/basic-normal-win.png)

**DFUモード**

デバイスマネージャの *ユニバーサル シリアル バス デバイス* の一覧に **STM32 BOOTLOADER** が表示されていれば、DFUモードで動作しています

![Windows DFUモードの時のデバイスマネージャの表示](https://dev.soracom.io/img/gs_wio-lte/basic-dfu-win.png)

### 各モードの確認方法(macOS) の場合

※macOSは表示が自動的に更新されません。Cmd + R 等で再表示するようにしてください

**通常モード**

システム情報の *USB* の一覧に **STM32 Virtual ComPort in FS Mode** が表示されていれば、通常モードで動作しています

![macOS 通常モードの時のデバイスマネージャの表示](https://dev.soracom.io/img/gs_wio-lte/basic-normal-macos.png)

**DFUモード**

システム情報の *USB* の一覧に **STM32 BOOTLOADER** が表示されていれば、DFUモードで動作しています

![macOS DFUモードの時のデバイスマネージャの表示](https://dev.soracom.io/img/gs_wio-lte/basic-dfu-macos.png)

## ステップ 1: LED点灯

Wio LTE ライブラリに付属しているスケッチ例から、内臓のLEDを点灯してみましょう

※Wio LTE 開発ツールの使い方を学びます

![ステップ1 ovewview](https://docs.google.com/drawings/d/e/2PACX-1vQuxiAIWQlqEF0aIgIZtYGemOl7BFPnqKTU3WxKbyk3F8PG0zkhYBWUrVUpJyq8LDqzQwAiBMFUxPKD/pub?w=371&h=247)

1. Arduino IDE を起動する
2. Arduino IDE の [ファイル] > [スケッチ例] > [Wio LTE for Arduino] > [basic] > [LedSetRGB]
3. Wio LTE を DFUモード にする
4. 新しく開いたウィンドウの 丸印に→ アイコン(マイコンボードに書き込む) をクリック
5. Arduino IDE のウィンドウ下部に、下記のように表示されたら書き込み完了です  
```
can't detach
DFU end

   もしくは

Resetting USB to switch back to runtime mode
DFU end
```
6. Wio LTE を 通常モードにする (RSTボタンを押せば通常モードになります)

### 確認

下図のように Wio LTE 内臓のLEDがカラフルに光ります

![Wio LTE / LedSetRGB](https://dev.soracom.io/img/gs_wio-lte/wio-lte_led.gif)

上記の手順の動画です

[![Wio LTE / LedSetRGB](http://img.youtube.com/vi/g9LiH_g-TuE/0.jpg)](http://www.youtube.com/watch?v=g9LiH_g-TuE)

### やってみよう(LEDの変更周期)

スケッチ※を編集して LED の色が変わる周期を変えてみましょう

スケッチ3行目の `INTERVAL` が周期を指定しています。ミリ秒(ms)単位になっており、 50 から変更し、マイコンボードに書き込んでみましょう

変更前

```
#define INTERVAL  (50)
```

変更後

```
#define INTERVAL  (20)
```

※Arduino IDE では、プログラムのことを「スケッチ」と呼びます

### トラブルシュート

**「マイコンボードに書き込む」を実行した結果、ウィンドウに下記のように表示された**

```
No DFU capable USB device available
DFU end
```

* 状態: 書き込みに失敗しています
    * 原因: Wio LTE が「通常モード」で書き込もうとした
    * 対策: Wio LTE を「DFU モード」にしてから、再度「マイコンボードに書き込む」を実行してください

**「マイコンボードに書き込む」を実行した結果、ウィンドウに下記のように表示された**

```
java.io.IOException: jssc.SerialPortException: ....
    ... 色々表示されて ...
    ... 4 more もしくは ... 6 more
```

* 状態: 書き込みに失敗しています
    * 原因: おもに Windows でシリアルモニタ―を表示した後に発生します。シリアルポートの解放に失敗しています
    * 対策: Arduino IDE 終了＆再度立ち上げてください。また Arduino IDE のシリアルモニターは使わずに TeraTerm を使うことで回避しやすくなります

## ステップ 2: デバイス稼働時間を SORACOM Harvest で可視化

Wio LTE の稼働時間を SORACOM Harvest で可視化してみましょう

※Wio LTE 単体の構成でモバイル通信の活用を学びます

![ステップ2 ovewview](https://docs.google.com/drawings/d/e/2PACX-1vQYbHwh3ec7Bfl7o8Hj3a6FvmnHJWfbeahOi0wsUn_BzhhC_-mX-sHmEV85-vFEdd5m6HQRAvh_lyrW/pub?w=371&h=247)

### Wio LTE にアンテナを取り付ける

**※Wio LTE に microUSB ケーブルが付いていない状態で行ってください**

Wio LTE に 添付されているアンテナ2本を取り付けます

![Wio LTE にアンテナを取り付けたところ](https://docs.google.com/drawings/d/e/2PACX-1vQeeuUwMU4t2mjArmyPGsciGmXCYxl8gXPt_gTFiCh-iMOnv-c0s22otGPmvG7-PsMDX34Pe0d3afqC/pub?w=640&h=480)

※アンテナは必ず2本取り付けてください

### Wio LTE に SIM を取り付ける

**※Wio LTE に microUSB ケーブルが付いていない状態で行ってください**

Wio LTE に SIM (nanoサイズ) を取り付けます

![Wio LTE に nano SIM を取り付ける](https://blog.soracom.jp/images/2017-10-30-wiolte-usage-faq/sim-insert2.jpg)

![nano SIM を挿入する場所](https://blog.soracom.jp/images/2017-10-30-wiolte-usage-faq/sim-insert1.jpg)

![SIM が入っているかを確認](https://blog.soracom.jp/images/2017-10-30-wiolte-usage-faq/sim-insert3.jpg)

### SORACOM Harvest の設定をする

1. [SORACOM Webコンソール](https://console.soracom.io/) で 左上[Menu] > [SIM グループ]
    * [追加] で、SIMグループを作成します (グループ名 `harvest` もしくは任意でかまいません)
2. 先ほど作成した SIMグループ をクリックし、 SORACOM Harvest の設定を ON にする
3. 左上[Menu] > [SIM 管理]
    * Wio LTE に取り付けている SIM を選択 > [操作] > [所属グループ変更]
    * 先ほど作成した SIMグループ に所属させる

以下、画面で解説します

![soracom-menu](https://docs.google.com/drawings/d/e/2PACX-1vRhgmsjqpncv2HQ0jAZwiYf0knTfvmCMl6x_flrdeGQV4N60trp8M981gCAfitVSmXU4tqAYm6MmyRb/pub?w=331&h=410)

![soracom-menu-sim-group](https://docs.google.com/drawings/d/e/2PACX-1vTqI-f2K8n-TuUvVEGPnmDcFxG2f87so3Qfe5K11sn0pXG8Q4v2lJX0UT9tjlH7sDQRb1FC7aFfckjb/pub?w=353&h=290)

![soracom-menu-sim-group-create](https://docs.google.com/drawings/d/e/2PACX-1vQ-wJ7Ixk-BQDtxXweBkhl-deBJzh3behOo_rQNNxm3gO73sKHEV_RvqO7cWrSKJT0AZltPaF_K0qPf/pub?w=381&h=315)

![soracom-menu-sim-group-create-dialog](https://docs.google.com/drawings/d/e/2PACX-1vRjDUj0AzCWEBNyy9GTqWf6jPANTk4WIEZcarMaYd9GhbM-_2AhBru9WglGRplqo0jUroC9rIq82G8h/pub?w=631&h=306)

![soracom-menu-sim-group-list](https://docs.google.com/drawings/d/e/2PACX-1vTpWazZ3_xwnViyK1XJXVo3Aa8BeqhLsdeE4v1SHsUNUhKQw-mS15ZovR4kEzNfhJZw2PYdGEcLB9Fr/pub?w=316&h=334)

![soracom-harvest-on](https://docs.google.com/drawings/d/e/2PACX-1vRjSkL7huwCXXSSknkDnuVbPqYSo9a-rJ0PInLFa-mmgBx1fhhHdVu339RbtSuAuhY2bcFlyMxsGWs1/pub?w=504&h=685)

![soracom-menu](https://docs.google.com/drawings/d/e/2PACX-1vRhgmsjqpncv2HQ0jAZwiYf0knTfvmCMl6x_flrdeGQV4N60trp8M981gCAfitVSmXU4tqAYm6MmyRb/pub?w=331&h=410)

![soracom-select-sim](https://docs.google.com/drawings/d/e/2PACX-1vQpULGXvkk5htY266aDd2iWJueVphdm8DFRVy_BF5JnWnZfBBLF19U42ni5lU6VxN5ucmwqKHx4ACjg/pub?w=526&h=489)

![sim-group-select](https://docs.google.com/drawings/d/e/2PACX-1vR1DJQnKw0NVvv83qxiTiDkh0AYfF6u8g3En7EDQtt2M2OjCRzl_tmlB-02cyiLBHLwWHjpOshFKTAA/pub?w=643&h=334)

![sim-list](https://docs.google.com/drawings/d/e/2PACX-1vSjr7j-ld8piy6POBYX1r8Ib2nW1DLjwanI1bqDXS0VsWh6SFK8RXvfDop5X0hzg2Auq2aSvdH8eDPm/pub?w=520&h=464)

### スケッチを作成する

1. Arduino IDE を起動する
2. Arduino IDE の [ファイル] > [スケッチ例] > [Wio LTE for Arduino] > [soracom] > [soracom-harvest]
3. Wio LTE を DFUモード にする
4. 新しく開いたウィンドウの 丸印に→ アイコン(マイコンボードに書き込む) をクリックします
5. 書き込みが完了したら、Wio LTE を 通常モードにする (RSTボタンを押せば通常モードになります)

通常モードで起動次第 SORACOM Harvest へデータを送信し始めます (電源投入から送信開始までは20~25秒程度かかります)

### 確認

1. 左上[Menu] > [SIM 管理]
    * Wio LTE に取り付けている SIM を SORACOM Webコンソール上で選択し [操作] > [データを表示]

以下、画面で説明します

![harvest-view](https://docs.google.com/drawings/d/e/2PACX-1vRGN09AF9n0GafAg8Ut9s8QYAmEd4h5Oj4fTYUQjqKEFXCj_aIRjyS3u5zpim0eqtnnh-csIl6sAHaU/pub?w=526&h=489)

下図のように SORACOM Harvest 上で稼働時間が表示されるようになります

![SORACOM Harvest で表示している様子](https://dev.soracom.io/img/gs_wio-lte/soracom-harvest-rendering.png)

※自動更新を ON にすると、画面の再描画が自動的に行われます

### やってみよう(送信間隔の変更)

スケッチを編集して稼働時間の送信間隔を変えてみましょう

スケッチ4行目の `INTERVAL` が周期を指定しています。ミリ秒(ms)単位になっており、 60000 (= 60秒) から変更し、マイコンボードに書き込んでみましょう

```
#define INTERVAL  (60000)
```

↓

```
#define INTERVAL  (5000) /* 5 sec */
```

※Arduino IDE では、プログラムのことを「スケッチ」と呼びます

### トラブルシュート

データが表示されない場合は、下記を確認してください

* Wio LTE へアンテナが正しく取り付けられているか？
* SIM が正しく挿入されているか？
* SIM が SORACOM に登録されているか？
* SORACOM Harvest が ON なグループに SIM が所属しているか？

また、Arduino IDE のシリアルモニターで接続やデータ送信状況が確認できます

※注意: Windows の Arduino IDE のシリアルモニタは、 Wio LTE 開発においては動作が不安定になることがあるため、Windows の方は TeraTerm を使用してください

## ステップ 3: 温湿度センサーのデータを SORACOM Harvest で可視化

デジタル温湿度センサーのデータを SORACOM Harvest で可視化してみましょう

※センサーを組み合わせた開発を学びます

![ステップ3 ovewview](https://docs.google.com/drawings/d/e/2PACX-1vSWZW16P0NALgTq2O1w1MuAhlK_NagFV-HwU8NNa4Sui1mxDXUdK6Y4TSRfzrAgqDhd5IXPWTvgZjpG/pub?w=615&h=247)

### Wio LTE にデジタル温湿度センサーを取り付ける

**※Wio LTE に microUSB ケーブルが付いていない状態で行ってください**

Grove デジタル温湿度センサーを Wio LTE に取り付けます

Wio LTE の **D38** に取り付けてください

![Wio LTE にデジタル温湿度センサーを取り付けたところ](https://docs.google.com/drawings/d/e/2PACX-1vTZiJ7ep0q7IR2KoNJPnvHcTA_JMGEWTn5qwrlp8AC2YLAtETPRAGXss98LMKm061OlM76hDasUyIoS/pub?w=640&h=480)

### スケッチを作成する

1. Arduino IDE を起動する
2. Arduino IDE の [ファイル] > [スケッチ例] > [Wio LTE for Arduino] > [soracom] > [soracom-harvest]
    * ステップ2の続きでも構いません
3. スケッチの7行目の行頭 `//` を取り除きます(アンコメント) (変更例は後述)
4. Wio LTE を DFUモード にする
5. 新しく開いたウィンドウの 丸印に→ アイコン(マイコンボードに書き込む) をクリック
6. 書き込みが完了したら、Wio LTE を 通常モードにする (RSTボタンを押せば通常モードになります)

通常モードで起動次第 SORACOM Harvest へデータを送信し始めます (電源投入から送信開始までは20~25秒程度かかります)

※標準では送信間隔が60秒です。早めたい場合は ステップ2 のやってみようを参考に `INTERVAL` を `5000` などに変えてください

**スケッチ7行目の変更例**

変更前

```
// #define SENSOR_PIN    (WIOLTE_D38)
```

変更後

```
#define SENSOR_PIN    (WIOLTE_D38)
```

### 確認

SORACOM Harvest 上で温度(temp)・湿度(humi)が表示されるようになります  
※SORACOM Harvest の操作は ステップ2 で確認してください

![harvest-all-plot](https://docs.google.com/drawings/d/e/2PACX-1vSwebGsd_kOHhagej9sCP5WEVVYZt45KKKa_vgd343pLYyIMj95sFvdMtDtDSe3eixfDjJBizt3wlS5/pub?w=674&h=333)

### トラブルシュート

先に行った稼働時間表示が原因で、データのY軸が大きすぎて表示されない場合があります

その場合は画面上で

* 凡例をクリックすることで当該のデータを非表示できる機能
* 他の形式で表示する機能
* 最大値/最小値の設定ができる機能

これらを使ってみてください

![harvest-exclude-plot](https://docs.google.com/drawings/d/e/2PACX-1vRa8wgI9GtmrCNPLiKhwF6o-tkCTg4QBC3xUBY_nxK3urV4B0r0b5yEsSLWjIy88tJJKAwCQYJVcvGm/pub?w=634&h=300)

![harvest-alt-plot](https://docs.google.com/drawings/d/e/2PACX-1vR_nFPgaTosGb5Ywy0KsNp6d7yP1MHkMcM6uUqT8fuw4WMdsSTn3fct1izl6MjEmeWLDq6yi3_5lnwW/pub?w=731&h=306)

## ステップ 4: 温湿度センサーのデータを SORACOM Funnel 利用して AWS IoT へ転送

本格的なデータ収集 IoT システムの構築として、クラウド側のデータ処理に AWS IoT を活用する構成を学びます

※本ハンズオンでは AWS IoT までとしていますが、下図は実際のシステム構成例として[IoT向けアーキテクチャパターン](https://www.slideshare.net/AmazonWebServicesJapan/aws-black-belt-online-seminar-2017-iot/34)を盛り込んでいます

![ステップ4 overview](https://docs.google.com/drawings/d/e/2PACX-1vRkHbjrlzpsr2HX34VyZsQIdlx5m7_BjbA-k3tiHmhkLh9OqbzXvuVLiOY3M6ZPwezpwKcMyU8cxnUH/pub?w=997&h=275)

### SORACOM へ認証情報を保管する

1. [SORACOM Webコンソール](https://console.soracom.io/) で 左上[Menu] > [セキュリティ]
    * [認証情報ストア] > [認証情報を登録] で 認証情報入力画面を開きます
2. 認証情報を登録する画面では下記の通り入力し、保存してください
    * 認証情報ID: `awsiot-dataaccess`
    * 概要: `AWS IoT DataAccess`
    * 種別: *AWS 認証情報* (これを選択すると、下記IDを入力するテキストボックスが増えます)
    * AWS Access Key ID: **ハンズオン運営から入手 (aws-accesskey-id)**
    * AWS Secret Access Key ID: **ハンズオン運営から入手 (aws-secret-accesskey-id)**

以下、画面で解説します

![soracom-menu](https://docs.google.com/drawings/d/e/2PACX-1vRhgmsjqpncv2HQ0jAZwiYf0knTfvmCMl6x_flrdeGQV4N60trp8M981gCAfitVSmXU4tqAYm6MmyRb/pub?w=331&h=410)

![soracom-menu-security](https://docs.google.com/drawings/d/e/2PACX-1vRjYW4eP-Cv1GTPmgGD01OEGiszvYmy1gmbsAQx50O6knq0UEPBozSQ8W3ezngFS6Z7B-8ArZkIXSWW/pub?w=344&h=334)

![soracom-cred-store](https://docs.google.com/drawings/d/e/2PACX-1vRoPNOwuGigBjl6MNfqQpXZL1MFmgPeUuwFLNF3TTRDZMQJf1G-HdwukH5otE7tdHy0YM9MWXmLac6z/pub?w=624&h=309)

![soracom-cred-save](https://docs.google.com/drawings/d/e/2PACX-1vR6S9T-9TZbcdB8XwcUrBE7MQCyIsT-zOA2LQGspbv5r72CxT_qc1pyIdgmIXqVU79qOEKfOzuA8vXZ/pub?w=644&h=642)

### SORACOM Funnel 設定

1. [SORACOM Webコンソール](https://console.soracom.io/) で 左上[Menu] > [SIM グループ]
    * [追加] で、SIMグループを作成します (グループ名 `funnel` もしくは任意でかまいません)
2. 先ほど作成した SIMグループ をクリックし、 SORACOM Funnel の設定を開きます
3. SORACOM Funnel の設定では、下記の通り入力し、保存してください
    * 接続先サービス: *AWS IoT*
    * 転送先URL: **ハンズオン運営から入手 (endpoint-url)**
    * 認証情報: *awsiot-dataaccess (AWS IoT DataAccess)*
    * 送信データ形式: *JSON*
4. 左上[Menu] > [SIM 管理]
    * Wio LTE に取り付けている SIM を選択 > [操作] > [所属グループ変更]
    * 先ほど作成した SIMグループ に所属させる

以下、 SORACOM Funnel の設定を画面で説明します  
※それ以外の操作は SORACOM Harvest と同じです。ステップ2 で確認してください）

![soracom-funnel](https://docs.google.com/drawings/d/e/2PACX-1vQ1u87_1m7Mlk-t9G33ho7s8f_4-F8pIGjksjJxBFRhgYYVwJiBWAOVRr0_XWv5ehjU_4hqDvH7kXI_/pub?w=926&h=435)

### スケッチを作成する

1. Arduino IDE を起動する
2. Arduino IDE の [ファイル] > [スケッチ例] > [Wio LTE for Arduino] > [soracom] > [soracom-harvest]
    * ステップ3 の続きでも構いません
3. スケッチの7行目の行頭 `//` を取り除きます(アンコメント)
    * すでに変更済みの場合はスキップしてください。変更が必要場合はステップ2を参考にしてください
4. スケッチの69行目の `harvest.soracom.io` と `8514` の2か所を `funnel.soracom.io` と `23080` へ変更します (変更例は後述)
5. Wio LTE を DFUモード にする
6. 新しく開いたウィンドウの 丸印に→ アイコン(マイコンボードに書き込む) をクリック
7. 書き込みが完了したら、Wio LTE を 通常モードにする (RSTボタンを押せば通常モードになります)

通常モードで起動次第 SORACOM Funnel へデータを送信し始めます (電源投入から送信開始までは15~20秒程度かかります)

※標準では送信間隔が60秒です。早めたい場合は ステップ2 のやってみようを参考に `INTERVAL` を `5000` などに変えてください

**スケッチ69行目の変更例**

変更前

```
  connectId = Wio.SocketOpen("harvest.soracom.io", 8514, WIOLTE_UDP);
```

変更後

```
  connectId = Wio.SocketOpen("funnel.soracom.io", 23080, WIOLTE_UDP);
```

### 確認

AWS IoT 上でのデータ着信は、運営側で行います（ Wio LTE に挿した SIM の IMSI を運営に伝えてください。 IMSI は SORACOM Web コンソールで確認することができます）  
運営側で表示している AWS IoT のデータモニターツールに表示されます

![awsiot-monitor](https://docs.google.com/drawings/d/e/2PACX-1vQLUnbGaPEdoizpw123ZhE2YB0P8PDFU2B-hrZ-R-OExdtZ971ijcz1gBXazAElVcXI2-mhpWVmQT--/pub?w=620&h=462)

#### 運営の方へ

[AWS IoT Monitor](https://ma2shita.s3.amazonaws.com/awsiot.html) を使ったり、AWS IoT 管理画面のテストツールを使ってください

### トラブルシュート

利用可能なツールは「シリアルモニター」「SORACOM Webコンソール上のSIMのログ」です  
※運営側は CloudWatch や AWS IoT ダッシュボードも利用できます

**(シリアルモニターを見ると) 1回しかデータを送っていない**

* 原因: SORACOM Funnel へのホスト名やポート番号が違う
    * 対策: スケッチ69行目の SORACOM Funnel へのホスト名やポート番号を確認し、再度マイコンへ書き込んでください

**データは送られているが AWS IoT 上で確認できない**

* 原因: SORACOM Funnel が ON なグループに SIM が所属していない
    * 対策: SIM を SIM グループへ所属させるようにしてください

#### 運営側の方へ

* IAM 確認
    * IAM アカウントに紐づいている Access Key ID
    * IAM アカウントへの割り当てポリシー ( AWSIoTDataAccess ポリシーが必要 )
* AWS IoT 確認
    * カスタムエンドポイント (リージョン違い等)
    * トピック名
* [AWS IoT Monitor](https://ma2shita.s3.amazonaws.com/awsiot.html) 使用時の確認
    * Cognito と AWS IoT のリージョン
    * ID プールの ID
    * 認証されていないロールへの割り当てポリシー ( AWSIoTDataAccess ポリシーが必要 )
    * トピック名

## ステップ 5: SORACOM Beam と Amazon MQ を用いた MQTT Pub/Sub 双方向通信

本格的な IoT システムの構築として、データ収集だけでなく、クラウド側からのデータをデバイス側で受信の仕組みを学びます

![ステップ5 全体構成](https://docs.google.com/drawings/d/e/2PACX-1vTxdhoBwbZGPH5WKQp6_BPQTzDPCzLWDS7nR46xgsqHLRzH6o44YwmJeOXHnRAd0gAOcgN3bX-AFDE1/pub?w=920&h=244)

### SORACOM Beam 設定

1. [SORACOM Webコンソール](https://console.soracom.io/) で 左上[Menu] > [SIM グループ]
    * [追加] で、SIMグループを作成します (グループ名 `beam` もしくは任意でかまいません)
2. 先ほど作成した SIMグループ をクリックし、 SORACOM Beam の設定を開きます
3. SORACOM Beam の「＋」をクリックし、一覧の中から **MQTT エントリポイント** をクリック
3. SORACOM Beam の設定では、下記の通り入力し、保存してください
    * 設定名: `to-amazon-mq`
    * プロトコル: *MQTTS*
    * ホスト名: **ハンズオン運営から入手 (amazonmq-host)**
    * ポート番号: **ハンズオン運営から入手 (amazonmq-port)**
    * ユーザ名: **ハンズオン運営から入手 (amazonmq-username)**
    * パスワード: **ハンズオン運営から入手 (amazonmq-password)**
    * IMSI 付与: *ON*
4. 左上[Menu] > [SIM 管理]
    * Wio LTE に取り付けている SIM を選択 > [操作] > [所属グループ変更]
    * 先ほど作成した SIMグループ に所属させる

以下、 SORACOM Beam の設定を画面で説明します  
※それ以外の操作は SORACOM Harvest や Funnel と同じです。ステップ2 や ステップ3 で確認してください）

![beam-menu](https://docs.google.com/drawings/d/e/2PACX-1vTomsQdSLg-QaoYG591c1-NJYobwgXI6YqppP8h16NnxBLi8sd-QXFJvrrKrKCz6JW4d0oVp-UXCIdT/pub?w=435&h=407)

![beam-setting](https://docs.google.com/drawings/d/e/2PACX-1vRSDWtOWelYGw9paqusSx3AEfC4nQPGzJ_xjZD8pb7bT3e1aaWtDYNt5iDi8rRGzVmxfq8FjjH5QXnu/pub?w=436&h=908)   

### PubSubClient ライブラリのインストール

MQTT 通信を行うにあたり PubSubClient というライブラリを利用します

1. Arduino IDE を起動する
2. Arduino IDE の [スケッチ] > [ライブラリをインクルード] > [ライブラリを管理…]
    * 一覧の中から **PubSubClient** を選択しインストールをクリックします  
    ※ `mqtt pubsub` で検索すると見つけやすいです

### スケッチを作成する

1. Arduino IDE を起動する
2. Arduino IDE の [ファイル] > [スケッチ例] > [Wio LTE for Arduino] > [mqtt] > [mqtt-client]
3. スケッチを下記の通りに変更します (変更例は後述)
    * 10行目: `hostname` を `beam.soracom.io` に変更
    * 13行目: `WioLTE` を **ハンズオン運営から入手した値 (mqtt-iid)** に変更
    * 14行目: `outTopic` を **ハンズオン運営から入手した値 (mqtt-pub-topic)** に変更
    * 15行目: `inTopic` を **ハンズオン運営から入手した値 (mqtt-sub-topic)** に変更
    * 17行目: `60000` を `5000` に変更
4. Wio LTE を DFUモード にする
5. 新しく開いたウィンドウの 丸印に→ アイコン(マイコンボードに書き込む) をクリック
6. 書き込みが完了したら、Wio LTE を 通常モードにする (RSTボタンを押せば通常モードになります)

通常モードで起動次第 SORACOM Beam へデータを送信し始めます (電源投入から送信開始までは15~20秒程度かかります)

**スケッチ69行目の変更例**

変更前 (10行目 ～ 17行目までを一括で表示)

```
#define MQTT_SERVER_HOST  "hostname"
#define MQTT_SERVER_PORT  (1883)

#define ID                "WioLTE"
#define OUT_TOPIC         "outTopic"
#define IN_TOPIC          "inTopic"

#define INTERVAL          (60000)
```

変更後 ( `ID` や `OUT_TOPIC` や `IN_TOPIC` の値はハンズオン運営から入手してください)

```
#define MQTT_SERVER_HOST  "beam.soracom.io"
#define MQTT_SERVER_PORT  (1883)

#define ID                "h1203-mqtt-01"
#define OUT_TOPIC         "h1203/04/cloud"
#define IN_TOPIC          "h1203/04/device"

#define INTERVAL          (5000)
```

### 確認

1. [Websockets Client](http://www.hivemq.com/demos/websocket-client/) を新しいタブ等で開きます
    * Host: **ハンズオン運営から入手した値 (ws-host)**
    * Port: **ハンズオン運営から入手した値 (ws-port)**
    * Username: **ハンズオン運営から入手した値 (ws-username)**
    * Password: **ハンズオン運営から入手した値 (ws-password**
    * SSL: *チェックを付ける*
    * 上記の設定が終わったら [Connect] をクリックしてください

![ws-setting](https://docs.google.com/drawings/d/e/2PACX-1vRw3hXv1K-hIs1wiKAFsOcdC_B8dyOu0ZQ1tR-FocEf4h6Q4Y20KPva6L4mT2_NGP9nuij6iAulZbxs/pub?w=792&h=388)

#### Subscribe

* Websockets Client の **Add New Topic Subscription** に **ハンズオン運営から入手した値 (ws-sub-topic)** を入力  
  例: `h1203/04/cloud/#`
* **Messages** に Wio LTE からのデータを受信していることが確認できます

#### Publish

* Websockets Client の **Topic** に **ハンズオン運営から入手した値 (ws-pub-topic)** を入力  
  例: `h1203/04/device`
* **Message** を入力し [Publish] をクリックすると Wio LTE 側のシリアルモニターに Message で入力した文字が受信できていることが確認できます

![mqtt-pub-sub](https://docs.google.com/drawings/d/e/2PACX-1vRxkDNums9W_ZrVgBfi6M0apq9TA0cx4rT8gjmgqkOxRsMxPl0ktDZwQX-oOTC8UJG-cKt2FVw1Wy_R/pub?w=960&h=720)

### トラブルシュート

**「マイコンボードに書き込む」を実行した結果、ウィンドウに下記のように表示された**

```
 #include <PubSubClient.h>  // https://github.com/knolleary/pubsubclient
                                                                        ^
compilation terminated.

exit status 1
ボードWio Tracker LTEに対するコンパイル時にエラーが発生しました。
```

* 状態: 書き込みに失敗しています
    * 原因: *PubSubClient* ライブラリが不足しています
    * 対策: ステップ5 の本文を読み *PubSubClient* をインストールした後、再度書き込みを行ってください

**(シリアルモニタ―で) `### Connecting to "soracom.io".` で止まってしまう**

* 原因: 電波状況などによりモバイル通信に失敗している
* 対策: RST ボタンを押す等して Wio LTE を再度起動しなおしてください

**最初の数回だけ Websockets Client 側で受信ができて、その後の受信が確認できない / Websockets Client 側からの Publish が Wio LTE に届かない**

* 対策: 下記を実施してみてください
    1. (Wio LTE の電源が入ったままで) SORACOM Webコンソール上で、当該の SIM のセッションを切断
    2. Wio LTE を再起動 (RST ボタンなど)

#### 運営側の方へ

* Amazon MQ 確認
    * エンドポイントアドレス
    * ブローカに割り当てられた セキュリティグループの allow ポート番号
    * ブローカ上のユーザ名/パスワード
        * 変更時におけるブローカーの再起動

## おわりに

おつかれさまでした  
Wio LTE ハンズオンは以上で終了です。最後に注意点の確認をお願いいたします

### 今後の費用について

SORACOM Air SIM は**実際の通信の有無に限らず**日当たりの基本料金が発生いたします    
詳細は [ご利用料金 - 日本向け Air SIM](https://soracom.jp/services/air/price/) をご覧ください

#### SORACOM Harvest

本ハンズオンで使用した SORACOM Harvest は、**実際の通信の有無に限らず** SORACOM Harvest が利用可能状態の SIM の枚数に応じて日当たりのオプション料金が発生します  
詳細は [SORACOM Harvest のご利用料金](https://soracom.jp/services/harvest/price/) をご覧ください

#### SORACOM Beam および SORACOM Funnel

本ハンズオンで使用した SORACOM Beam および SORACOM Funnel は、発生したリクエストに応じた課金がされるサービスです  
詳細は [SORACOM Beam のご利用料金](https://soracom.jp/services/beam/price/) ならびに [SORACOM Funnel のご利用料金](https://soracom.jp/services/funnel/price/) をご覧ください

#### クーポンの登録方法

[クーポンコードの使い方](https://soracom.zendesk.com/hc/ja/articles/218121348-%E3%82%AF%E3%83%BC%E3%83%9D%E3%83%B3%E3%82%B3%E3%83%BC%E3%83%89%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9%E3%82%92%E6%95%99%E3%81%88%E3%81%A6%E3%81%8F%E3%81%A0%E3%81%95%E3%81%84)をご覧ください

※その他[クーポンに関する注意事項](https://soracom.zendesk.com/hc/ja/articles/115002423011-%E3%82%AF%E3%83%BC%E3%83%9D%E3%83%B3%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E9%81%A9%E7%94%A8%E3%81%97%E3%81%A6%E3%81%84%E3%81%A6%E3%82%82%E6%96%99%E9%87%91%E3%81%8C%E8%AB%8B%E6%B1%82%E3%81%99%E3%82%8B%E3%81%AE%E3%81%AF%E3%81%AA%E3%81%9C%E3%81%A7%E3%81%99%E3%81%8B-)もご参照ください

#### 長期利用割引

Air SIM のご契約期間をお約束いただくことで、基本料金が割引になる仕組みをご検討ください

* [長期利用割引 - 日本向け Air SIM](https://soracom.jp/services/air/cellular/discount_price/)
* [長期利用割引に関する手続きやFAQ](https://blog.soracom.jp/blog/2017/05/23/long-term-discount/)

### Wio LTE を片付ける

#### Wio LTE の初期化

Wio LTE を初期化しておくことで、次回起動時に不用意な通信などを防ぐことができます

作業としては「空っぽのスケッチ」を書き込むことで、初期化できます

1. Arduino IDE を起動する
2. Arduino IDE の [ファイル] > [新規ファイル]
3. Wio LTE を DFUモード にする
4. 新しく開いたウィンドウの 丸印に→ アイコン(マイコンボードに書き込む) をクリック
5. 書き込みが完了したら、Wio LTE を 通常モードにする (RSTボタンを押せば通常モードになります)

#### SIM の取り出し

![Wio LTE から SIM を取り出す](https://blog.soracom.jp/images/2017-10-30-wiolte-usage-faq/sim-remove1.jpg)

![Wio LTE から SIM を取り出した様子](https://blog.soracom.jp/images/2017-10-30-wiolte-usage-faq/sim-remove2.jpg)

**抜く際フックを引っ張りすぎると金具が取れてしまうため、図示されている程度まで引っ張り出したらSIMを取り出し、金具を元に戻してください**

### 本コンテンツについて

TBD

# Appendix(付録): ハンズオンで使用した環境の構築方法

## AWS IoT + IAM & Cognito

* IAM
    * IAM で専用ユーザ作成 (e.g. `awsiot-dataaccess`)
    * *awsiot-dataaccess* の Access Key ID 発行
    * *awsiot-dataaccess* へ *AWSIoTDataAccess* ポリシー割り当て
* Cognito (AWS IoT Monitor を利用する場合のみ)
    * AWS IoT と同じリージョンに対し ID プール作成
        * 作成時に *認証されていない ID に対してアクセスを有効にする* を ON にする
    * IAM に移動、先ほど作成した ID プールに割り当てられている *認証されていないロール* に対して *AWSIoTDataAccess* ポリシーを割り当て
* AWS IoT
    * [設定] でカスタムエンドポイントを入手
    * 特に設定不要だが、CloudWatch Log は ON にしておいた方がトラブルシュートに役立ちます

## Amazon MQ

https://qiita.com/ma2shita/items/bfdd99a5b99c6baaba82

EoT