# メニュー
- インストール・設定方法(本ページに記載)
- [各種HTMLの設定方法](https://github.com/dj-kata/sdvx_helper/wiki/%E5%90%84%E7%A8%AEHTML%E3%81%AE%E8%A8%AD%E5%AE%9A%E6%96%B9%E6%B3%95)
- [sdvx_helper v1からのデータ移行方法](https://github.com/dj-kata/sdvx_helper/wiki/sdvx_helper-v1%E3%81%8B%E3%82%89%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E5%8F%96%E3%82%8A%E8%BE%BC%E3%81%BF)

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
OBSとの通信(デフォルトでtcp4444及びtcp8767)を行うため、ウイルス対策ソフトによってはブロックされる可能性があります。  

# ダウンロードとインストール
[Releaseページ](https://github.com/dj-kata/sdvx_helper/releases)の一番上にあるsdvx_helper.zipをダウンロードし、好きなフォルダ(デスクトップ以外)に解凍してください。  
sdvx_helper.exeをクリックすると実行できます。

デスクトップ等のOneDriveが管理しているフォルダにインストールする場合は、設定ファイルなどがロールバックされる可能性があるため非推奨としています。

自動アップデート機能を搭載しており、更新データがある際は起動時にアップデートが走るようになっています。  

# 初期設定
ゲーム画面について直接取得であれば設定不要で使うことができます。  

以下はお好みで設定してください。

- **1 sdvx_helper portalの設定(推奨)**
- 2 データ保存などの基本設定
- 3 OBS WebSocketの設定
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

# 2. データ保存などの基本設定
## 2.1 リザルト画像関連
- `画像保存先`に設定したフォルダ内にリザルト画像が自動保存されます
- 保存形式について、JPGとするとデータサイズが9割ほど削減できます(PNG: 約2MB, JPG: 約300KB)
- 更新条件などはお好みで設定してください

<img width="748" alt="image" src="https://github.com/user-attachments/assets/27edc87f-17d5-40c7-b601-21eb3bcb179a" />

# 3. OBS連携設定
## 3-1. OBS(28以降)でwebsocketが使えるように設定する。
OBSwebsocketについては、インストールされていない場合は[ここ](https://github.com/obsproject/obs-websocket/releases)から最新のalphaってついてないバージョンの(～Windows-Installer.exe)をDLしてインストールしてください。  
OBSのメニューバー内ツール→WebSocketサーバ設定で以下のように設定してあればOK。
![image](https://github.com/dj-kata/sdvx_helper/assets/61326119/7b4fd58e-9e0c-4ffc-a875-3ec427312012)

## 3-2. 必要に応じてキャプチャ方式を変更する
sdvx_helper.exeを実行し、メニューバーから基本設定を開く。  
画面取得をOBSWebSocketとしたい場合は、`キャプチャ設定`タブ内のキャプチャ方式について`OBS WebSocket`を選択し、OKをクリックする。

## 3-3. WebSocket設定
ファイル->OBS制御設定を選択する。
**ゲーム画面を直接取得としながらOBS自動制御機能のみ使いたい場合**は、`直接取得でもOBS制御を使う`にチェックしてください。  
ポート、パスワードについて1で設定したものを入力する。

画面下部の`再接続`をクリックする。  
(対象シーン、対象ソースにOBS上のものがセットされる)

アクション:`監視対象ソース指定`を選択し、ゲーム画面取り込み用のソース名を選択して`追加`をクリックする。  
<img width="896" alt="image" src="https://github.com/user-attachments/assets/4876d3fb-acec-45dd-8009-cf16d93802c8" />

現在の監視対象にソース名が表示されればOKです。  
<img width="899" alt="image" src="https://github.com/user-attachments/assets/1e0caf92-21a8-4ee8-859d-49141e12f25d" />

OBS接続状態が`未接続`となる場合はこの辺を疑いましょう。  
<img width="1127" alt="image" src="https://github.com/user-attachments/assets/1dd6e62c-ceb0-48c5-9abf-80dbf319de97" />

OKをクリックしてOBS設定画面を閉じます。

## 3-4. (必要に応じて)OBS自動制御設定
OBS制御設定画面では各シーン(選曲、プレー中、リザルト)において、  
シーン切り替えやソースの表示・非表示の制御ができます。  

- プレー中のみ手元カメラを表示
- リザルト・選曲画面で別のシーンに移行

みたいなことが簡単にできます。  
イベントのタイミング及び制御内容を選択して、`追加`をクリックしてください。  
登録済みのものは下部のリストビューに一覧表示されます。  
<img width="889" alt="image" src="https://github.com/user-attachments/assets/8bfc79ab-74a0-4606-9ec0-c63546e8bd41" />

