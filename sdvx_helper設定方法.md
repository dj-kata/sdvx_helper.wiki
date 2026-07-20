# 推奨環境
以下の環境で検証しています。  
```
OS: Windows10 64bit(22H2)
CPU: Intel系(i7-12700F)
GPU: NVIDIA系(RTX3050)
ウイルス対策ソフト: Windows Defender
OBS: 29.1.2
```

最新のWebSocket APIを使う都合上、OBSは28以降が必須となります。  
CPUはAMD系でも問題ないはずです。  
OBSとの通信(tcp4444)を行うため、ウイルス対策ソフトによってはブロックされる可能性があります。  

# ダウンロードとインストール
[Releaseページ](https://github.com/dj-kata/sdvx_helper/releases)の一番上にあるsdvx_helper.zipをダウンロードし、好きなフォルダ(デスクトップ以外)に解凍してください。  
sdvx_helper.exeをクリックすると実行できます。

デスクトップ等のOneDriveが管理しているフォルダにインストールする場合は、設定ファイルなどがロールバックされる可能性があるため非推奨としています。

自動アップデート機能を搭載しており、更新データがある際は起動時にアップデートが走るようになっています。  

# 初期設定
ゲーム画面について直接取得であれば設定不要で使うことができます。  

以下はお好みで設定してください。

- **1. sdvx_helper portalの設定(推奨)**
- 2. OBS WebSocketの設定
  - 直接取得だとPCが重くなる方
  - 配信画面を自動制御したい方

## 1. sdvx_helper portalの設定(推奨)
必須ではないですが設定することをおすすめします。  

ポータルサイトからスコアを確認したり、ライバルの登録をしたりできます。  
Vaddictで提供される、VF帯ごとの平均スコアをライバル登録することもできます。  

portalの設定をすることで、S難易度及びPUC難易度を表示することもできます。

### 1-1. sdvx_helper portalのアカウントを作成する。
アカウントをお持ちでない場合は、[maya2_SDVX](https://sdvx.maya2silence.com/)のアカウントを作成してください。
sdvx_helper portalへログインできることを確認してください。
https://sh-portal.maya2silence.com/login

### 1-2. アクセストークンを取得する
マイページ -> 設定の変更 と進むと画面上部にトークンが表示されるので、これをコピーします。

<img width="842" alt="image" src="https://github.com/user-attachments/assets/509c5547-872e-4c9e-a367-6290aaef7963" />

### 1-3. sdvx_helper側に設定する
sdvx_helperのメニューバー内`基本設定` -> `Portal連携`と進み、トークンの欄に1-2で取得したトークンを貼り付けてください。  
プレイヤー名の欄に送信時に使う名前を入力してください。(ライバル機能でもこの名前が使われます)

<img width="933" alt="image" src="https://github.com/user-attachments/assets/873bad27-192c-469a-bf1b-5175282c30ec" />

portal側のライバル機能(他ユーザ/段位平均)をお使いの場合、初回設定時には取得されないため、  
必要に応じて基本設定`ライバル登録`タブの`再取得`ボタンをクリックしておいてください。  
(次回起動時には自動で読み込まれます)

# OBS連携設定
## 1. OBS(28以降)でwebsocketが使えるように設定する。
OBSwebsocketについては、インストールされていない場合は[ここ](https://github.com/obsproject/obs-websocket/releases)から最新のalphaってついてないバージョンの(～Windows-Installer.exe)をDLしてインストールしてください。  
OBSのメニューバー内ツール→WebSocketサーバ設定で以下のように設定してあればOK。
![image](https://github.com/dj-kata/sdvx_helper/assets/61326119/7b4fd58e-9e0c-4ffc-a875-3ec427312012)

## 2. 必要に応じてキャプチャ方式を変更する
sdvx_helper.exeを実行し、メニューバーから基本設定を開く。  
画面取得をOBSWebSocketとしたい場合は、`キャプチャ設定`タブ内のキャプチャ方式について`OBS WebSocket`を選択し、OKをクリックする。

## 3. WebSocket設定
ファイル->OBS制御設定を選択する。
ポート、パスワードについて1で設定したものを入力する。

再接続をクリックする。

アクション:監視対象ソース指定を選択し、ゲーム画面取り込み用のソース名を選択して`追加`をクリックする。  
現在の監視対象にソース名が表示されればOKです。

OBS接続状態が`未接続`となる場合はこの辺を疑いましょう。  
<img width="1127" alt="image" src="https://github.com/user-attachments/assets/1dd6e62c-ceb0-48c5-9abf-80dbf319de97" />

OKをクリックしてOBS設定画面を閉じます。

## 5. メニューバーからOBS制御設定を開く
## 6. OBS配信や録画で使うシーン名を選択し、ゲーム画面のキャプチャに使うソース名を選択してから、ゲーム画面の横にあるsetを押す。
この設定をやらないとゲーム画面を取得できないので注意。  
![image](https://github.com/dj-kata/sdvx_helper/assets/61326119/7fdd5401-c2cb-4b7a-af04-3bb98f511357)

ちなみに、OBS制御設定画面では各シーン(選曲、プレー中、リザルト)でソースの表示・非表示制御ができます。  

- プレー中のみ手元カメラを表示
- リザルト・選曲画面で別のシーンに移行

みたいなことが簡単にできます。

## 7. OBSに各htmlをドラッグ&ドロップする。
`template\whole_layout_2.html`をOBSへドラッグ&ドロップしてください。
幅1920，高さ1080で合うようになっています。

## OBSへの設定(配信・録画したい方向け)
## sdvx_helper v1からのデータ取り込み(必要な方向け)

