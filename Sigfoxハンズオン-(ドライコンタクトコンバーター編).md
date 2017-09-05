[2017年7月にソラコムからリリース](https://blog.soracom.jp/blog/2017/07/05/release-air-sigfox/)された "[SORACOM Air for Sigfox](https://soracom.jp/services/air/sigfox/)" を利用できる Sigfoxデバイス "[オプテックス社 ドライコンタクトコンバーター](https://soracom.jp/products/sigfox/dcc/)" を用いたハンズオンテキストです

# 概要

※本ハンズオンは 20分～40分程度を見込みます

## 全体構成

本テキストは下記構成をゴールとしています

### 手順

1. [準備するものを確認する](#toc1)
1. [](#toc1)
1. [](#toc1)
1. [](#toc1)

## 準備するもの

* 有効な[SORACOMアカウント](https://dev.soracom.io/jp/start/console/#account) / 1つ
* パソコン / 1台
* [ドライコンタクトコンバーター](https://soracom.jp/products/sigfox/dcc/) (以下、DCC) / 1台
    * プラスドライバ (DCCのフタの開け閉め)
* [磁気式リードスイッチ](http://akizukidenshi.com/catalog/g/gP-04025/) / 1式

## 受講における注意点

* 本ハンズオンで利用するサービスには有料のものを含んでおります (e.g. SORACOM Harvest)  
  受講に伴い発生した費用は原則として受講者にご負担いただいております。[係る費用](https://soracom.jp/services/air/sigfox/sigfox_price/)について確認・ご理解いただいたうえでの受講をお願いしております
* 本ドキュメントで発生した不具合等につきましては弊社は一切責任を負いません

### 金額の目安

* SORACOM Harvest: 5円/Sigfoxデバイス/日 → 5円の中に 2,000リクエスト/日 の費用が含まれています。Sigfoxデバイスは140リクエスト/日という制限があるため、十分かと思います
* SORACOM Funnel: 約550リクエスト → 約1円

※上記金額は目安です。正確には[利用料金](https://soracom.jp/services/air/sigfox/sigfox_price/)をご覧ください

# ハンズオン

## SORACOM WebコンソールでSigfoxデバイスを確認する

## DCCと磁気式リードスイッチを接続する

### フタの取り外し

### DIPスイッチの設定確認

### 磁気式リードスイッチの取付け

### 電源ON

### 動作確認

## SORACOM Harvestで可視化

### Sigfoxグループを追加する

### バイナリパーサ設定

### SORACOM Harvestの設定

### SigfoxデバイスをSigfoxデバイスに所属させる

### データの確認をする

## あとかたづけ

### SORACOM Harvestの設定

### オプション; Sigfoxグループを削除する
