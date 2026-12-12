


# ZMK Studioを使用したキー設定

<img src="image/s006b.jpg" width="600">
  
[ZMK Studio](https://zmk.studio/)を使用してプッシュボタン(キー)の設定変更が可能です  
ホイールやマクロなどその他細かい設定を行う場合は[keymap-editor](setting_2.md#keymap-editorを使用したキー設定)を使用して下さい  

<br>
<br> 

## キー設定とビヘイビア

<img src="image/s006c.jpg" width="400">

キー設定は｢ビヘイビア + パラメータ｣の組合せで行います  
例:｢キーを押す + Zキー｣や｢レイヤーを切り替える + レイヤー3｣など  

<br>  

※ここで出てくるレイヤーとはキー配列レイヤーのことです  

<br>  
<br>

<img src="image/s006d.jpg" width="400">

設定を保存する場合は右上のボタンを  
設定をデフォルトに戻す場合は中央上のボタンを押して下さい

<br>  
<br>

以下はペイントソフトでよく使いそうなビヘイビアです  

---


**デフォルトのビヘイビア**

Key Pless(&kp)　　　　　　　キー入力　CtrlやAltなどとの組み合わせも可能  
Layer Tap(&lt)　　　　　　　短押しでキー入力　長押しをしている間はレイヤー切り替え  
Mouse Key Pless(&mkp)　　マウスボタン入力  
Mouse Scroll(&msc)　　　　マウスホイールのスクロール  
Toggle Layer(&tog)　　　　指定したレイヤーに切り替え　手動で戻すまで固定  
None(&none)　　　　　　　何もしない  

<br> 

**追加ビヘイビア**

TAP_HOLD200　　　　　短押しでキー入力　長押し0.2秒で別のキー入力  
TAP_HOLD300　　　　　短押しでキー入力　長押し0.3秒で別のキー入力  
HOLD200　　　　　　　長押し0.2秒でキー入力  
HOLD300　　　　　　　長押し0.3秒でキー入力  
TAP_TOGLAYER1500　　　短押しでキー入力　長押し1.5秒でToggle Layerビヘイビア実行  
TAP_TOGLAYER3000　　　短押しでキー入力　長押し　3秒でToggle Layerビヘイビア実行  
TAP_BT1500　　　　　　短押しでキー入力　長押し1.5秒でBluetoothビヘイビア実行  
TAP_BT3000　　　　　　短押しでキー入力　長押し　3秒でBluetoothビヘイビア実行  

---



<br> 
<br> 


## アプリごとにキー設定を変えたい場合  

アプリ別にプリセットを切り替える機能はZMKには無いのですが  
Toggle Layer(&tog)を使用すれば擬似的にプリセット切り替えが可能です  

<br> 

例えばクリスタとプロクリエイトで使い分けたい場合  

<br>

レイヤー0～3　クリスタ用キーセット  
レイヤー4～6　プロクリエイト用キーセット  

<br> 

こんな感じに設定を分け  
レイヤー0とレイヤー4両方の任意のキーに&tog(Layer4)を設定して下さい  
これで&togキーを押すたびにベースレイヤーが 0 ←→ 4 と切り替わります  

<br> 

※電源をオフにしたりディープスリープに入るとリセットされレイヤー0に戻ります  





<br>
<br> 

## 複数機器との接続

<br>

複数機器と接続する場合はボタンのどれかにTAP_BTビヘイビア  
パラメータに Next Profile または Select profileを設定して下さい    

Next Profile　　　　　　　プロファイル(接続先)が　0→1→2→3→4→0　と切り替わります  
Select profile　　　　　　指定した番号のプロファイルに切り替えます  

新しい機器と接続する場合､未使用のプロファイルに切り替えてからペアリングを行います  

<br>
<br>









<br>
<br>




# keymap-editorを使用したキー設定

<br>

<img src="image/s004.jpg" width="600">

<br>

## keymap-editorでできること

･キーとホイールの設定変更  
･コンボキーやマクロ､ビヘイビアの新規作成  
･キーの押下時間など細かい設定変更  
･saveするごとに履歴が残るので過去のキーマップに戻すことが可能

<br>




<br><br>

## 準備

①Githubのアカウントを作成  
-
<br>

[Github](https://github.com/)にアクセスして自分のアカウントを作成します  

<br>

②リポジトリをフォーク  
-
<br>

リポジトリ　=　共有フォルダ   
フォーク　=　他人の共有フォルダを丸ごと自分のアカウントにコピーして編集可能にする  

<br>

以下のリポジトリをフォークして下さい  
**[左手用](https://github.com/nishiiba/zmkconf_bunchinL_p)**　**[右手用](https://github.com/nishiiba/zmkconf_bunchinR_p)**


<img src="image/s009.jpg" width="600">

名前はそのままで右下のCreate forkボタンを押します


<br><br>

③keymap-editorのインストール
-

<br>

[keymap-editor](https://nickcoutsos.github.io/keymap-editor/)にアクセスしGithubアカウントでログインしてから  
zmkconf_bunchinL_p または zmkconf_bunchinR_pリポジトリを指定してinstallを押します  

※keymap-editorはgithubアカウントにインストールされます

<br>

<img src="image/s011.jpg" width="600">

<br>

<img src="image/s012.jpg" width="600">



<br>



これでkeymap-editorが使用できるようになりました

<br>
<br>


## キー設定

<img src="image/s003c.jpg" width="600">

キー設定方法はZMK Studioとだいたい同じです  


<br>
<br> 




## マクロの作成

<br>

ペイントアプリでよく使用するマクロの一例です  
マクロは上のMACROSのタブから作成することが出来ます  

<br>

### キーを順番に入力 

このようにキー入力とウェイトを交互に入れて下さい  
適度にウェイトを入れないと入力が速すぎてPCやアプリによっては取りこぼしがあります  

<img src="image/s019.jpg" width="600">

<br>
<br>


### 押した時と離した時に別々のキーを入力

<br>

ボタンを押した時にA､離した時にBを入力したい場合  
Aを押す動作とAを離す動作を入れてからBのタップを入れます

<img src="image/s021.jpg" width="600">


<br>

## 設定の保存

<br>

設定変更が終わったら左上のSaveを押し､右の青いボタンからActionsに移動します

<br>

<img src="image/s014.jpg" width="600">

<br>

フォークしたリポジトリのActionsにファームウェア(zipファイル)が生成されるので  
ダウンロードしてデバイスに書き込みます　　

<br>

<img src="image/s008.jpg" width="600">

<br>






#### [戻る](Index.md#目次)

<br>
<br>

---

このビルドガイド（文章・画像）は [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) の下に提供されています。

Copyright (c) 2026 nishiiba
