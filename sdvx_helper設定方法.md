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
## sdvx_helper portalの設定(推奨)
必須ではないですが設定することをおすすめします。  

ポータルサイトからスコアを確認したり、ライバルの登録をしたりできます。  
Vaddictで提供される、VF帯ごとの平均スコアをライバル登録することもできます。  

portalの設定をすることで、S難易度及びPUC難易度を表示することもできます。


ゲーム画面について直接取得であれば設定不要で使うことができます。  
カクつく場合やOBS自動制御機能を使いたい場合は配信画面を自動制御したい方はOBS連携設定をしてください。  
(WebSocket経由のほうが多少負荷が低いかもです)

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

OBS接続状態が`未接続`となる場合はこの辺を疑いましょう。  
<img width="1127" alt="image" src="https://github.com/user-attachments/assets/1dd6e62c-ceb0-48c5-9abf-80dbf319de97" />

## 4. 設定画面を閉じる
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

