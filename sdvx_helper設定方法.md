# メニュー
- インストール・設定方法(本ページに記載)
- [各種HTMLの設定方法](https://github.com/dj-kata/sdvx_helper/wiki/%E5%90%84%E7%A8%AEHTML%E3%81%AE%E8%A8%AD%E5%AE%9A%E6%96%B9%E6%B3%95)
- [sdvx_helper v1からのデータ移行方法](https://github.com/dj-kata/sdvx_helper/wiki/sdvx_helper-v1%E3%81%8B%E3%82%89%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E5%8F%96%E3%82%8A%E8%BE%BC%E3%81%BF)
- [開発者向け](https://github.com/dj-kata/sdvx_helper/wiki/for-Developer)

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

v1からv2に更新する場合、同じフォルダに上書きしても問題はないですが、  
余計な設定ミスを防ぐためにフォルダを分けておいたほうがいいかもしれません。

デスクトップ等のOneDriveが管理しているフォルダにインストールする場合は、設定ファイルなどがロールバックされる可能性があるため非推奨としています。

自動アップデート機能を搭載しており、更新データがある際は起動時にアップデートが走るようになっています。  

# 初期設定
ゲーム画面について直接取得であれば設定不要で使うことができます。  

以下はお好みで設定してください。

- **1 sdvx_helper portalの設定(推奨)**
- 2 データ保存などの基本設定
- 3 ライバル設定
- 4 OBS WebSocketの設定
  - 直接取得だとPCが重くなる方
  - 配信画面を自動制御したい方
- 5 Discord Webhook設定
  - 自分のDiscordサーバへリザルト画像を自動送信したい方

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
メニューバー内`基本設定` -> `画像保存`タブを開きます。

- `画像保存先`に設定したフォルダ内にリザルト画像が自動保存されます
- 保存形式について、JPGとするとデータサイズが9割ほど削減できます(PNG: 約2MB, JPG: 約300KB)
- 更新条件などはお好みで設定してください

<img width="748" alt="image" src="https://github.com/user-attachments/assets/27edc87f-17d5-40c7-b601-21eb3bcb179a" />

- `リザルト画像の情報部のみ切り出して保存する`にチェックすると、以下のようにトリミングした画像が保存されるようになります。
<img width="1080" alt="sdvx_U N オーエンは彼女なのか？haru_naba Remix_EXH_993_ex5775_EXC-COMP_20260717_220803" src="https://github.com/user-attachments/assets/6eb38ce4-1344-438d-89ff-c6d8371fc4fb" />

## 2.2 CSVデータ出力設定
メニューバー内`基本設定` -> `機能設定`タブを開きます。  
CSV出力先横の`参照`ボタンをクリックし、全自己ベストスコア(CSV形式)の出力先を選択します。  
ここで、**Googleドライブ上のフォルダを指定する**ことで、ライバル機能から利用することができます。

# ライバル設定
sdvx_helperでは、ライバルのスコアを登録して比較する機能も搭載しています。  

登録されたライバルのスコアは、ライバル表示用HTML(template/rival.htmlなど)やスコアビューワから確認できます。
<img width="557" alt="image" src="https://github.com/user-attachments/assets/495dff6e-2f2e-420c-9fde-faffb71853c9" />

以下のライバルを扱うことができます。
- sdvx_helper portal側のライバル機能 (5人まで)
  - portal上のユーザ
  - [VF帯別 仮想プレイヤー](https://vaddict.b35.jp/news/2024/020200.php)
- 本体側のライバル機能 (人数無制限、Googleドライブ上で公開設定が必須)
  - sdvx_helperのCSV形式
  - SOUND VOLTEX AC版の公式CSV

portal側のライバル機能では、5人まで登録することができます。  
sdvx_helper側のライバル機能は人数制限がありませんが、Googleドライブ経由でのアクセスとなるため、  
何かの弾みにファイルが削除された場合などに読めなくなる点に注意してください。

## sdvx_helper portal側のライバル機能
portal上の`マイページ` -> `ライバルの登録・削除`から登録ページを開いて登録してください。
<img width="850" alt="image" src="https://github.com/user-attachments/assets/4bfa4835-c3bd-4a2a-8108-b119e888dfe5" />

アプリ終了時に自動出力されるsdvx_score.csvをGoogleドライブ経由で共有することで、他の人とスコアを共有することができます。  
基本設定のCSV出力先にGoogleドライブ内のフォルダを選択することで、自動更新するようにもできます。

## 本体側のライバル機能
メニューバー内`基本設定` -> `ライバル登録`タブを開きます。

ライバル名とGoogleドライブ上のURLを入力し、`追加`をクリックすることで登録できます。  
ライバル名横のチェックボックスにより、一時的に無効化することもできます。無効化されたライバルはランキングに表示されません。  
<img width="739" alt="image" src="https://github.com/user-attachments/assets/350426f3-a413-4663-b546-a584ac6b8ef8" />

CSVファイルは以下のように共有設定をしておいてください。  

1. PCへGoogleドライブをインストールする
2. ```基本設定```を開き、`機能設定`タブ内CSV出力について、Googleドライブ上のフォルダを選択する
3. (一度アプリを終了するとcsvが保存される)出力されたcsvファイルを右クリックして```Googleドライブで共有```を選択し、一般的なアクセスの部分を**リンクを知っている全員**に変更する。
4. ```リンクをコピー```を押して取得したURLをライバルに教える

2については、以下のようなGoogle Drive上のフォルダを選択してください。  
マイドライブ直下である必要はなく、サブフォルダ内でも大丈夫です。  
<img width="744" alt="image" src="https://github.com/user-attachments/assets/f00e9c17-a75b-4661-8353-cda3aec11f81" />  
![image](https://github.com/dj-kata/sdvx_helper/assets/61326119/7f2acc54-fdc9-4f12-bcb5-d628b4b3f8fd)

3については、以下のようになっていればOKです。  
<img width="507" alt="image" src="https://github.com/user-attachments/assets/4c0b14c2-a058-464b-a89e-e4fabd6ef4d4" />

PCにGoogleドライブをインストールしたくない場合は、csvファイルを自分でGoogleドライブにアップロードしても一応OKです。  

# 4. OBS連携設定
## 4-1. OBS(28以降)でwebsocketが使えるように設定する。
OBSwebsocketについては、インストールされていない場合は[ここ](https://github.com/obsproject/obs-websocket/releases)から最新のalphaってついてないバージョンの(～Windows-Installer.exe)をDLしてインストールしてください。  
OBSのメニューバー内ツール→WebSocketサーバ設定で以下のように設定してあればOK。
![image](https://github.com/dj-kata/sdvx_helper/assets/61326119/7b4fd58e-9e0c-4ffc-a875-3ec427312012)

## 4-2. 必要に応じてキャプチャ方式を変更する
sdvx_helper.exeを実行し、メニューバーから基本設定を開く。  
画面取得をOBSWebSocketとしたい場合は、`キャプチャ設定`タブ内のキャプチャ方式について`OBS WebSocket`を選択し、OKをクリックする。

## 4-3. WebSocket設定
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

## 4-4. (必要に応じて)OBS自動制御設定
OBS制御設定画面では各シーン(選曲、プレー中、リザルト)において、  
シーン切り替えやソースの表示・非表示の制御ができます。  

- プレー中のみ手元カメラを表示
- リザルト・選曲画面で別のシーンに移行

みたいなことが簡単にできます。  
イベントのタイミング及び制御内容を選択して、`追加`をクリックしてください。  
登録済みのものは下部のリストビューに一覧表示されます。  
<img width="889" alt="image" src="https://github.com/user-attachments/assets/8bfc79ab-74a0-4606-9ec0-c63546e8bd41" />

# 5. Discord Webhook設定
Discord連携設定を行うことで、リザルト画像をDiscordの好きなチャンネルに送信することができます。

自分のDiscordサーバに以下のようなプレーログを自動投稿することができます。  
<img width="665" height="772" alt="image" src="https://github.com/user-attachments/assets/5b75813f-8f27-4b0d-b993-57ed57f93273" />

メニューバーの`ファイル` -> `Discord連携設定`から設定できます。  
画面上部のDiscord Webhook URLを入力したうえで、送信条件をお好みで設定してください。  
<img width="555" height="538" alt="image" src="https://github.com/user-attachments/assets/f5e7f854-ead6-437e-ac92-5d69ddeef969" />

ちなみに、WebhookはDiscord上でテキストチャンネルを編集->連携サービス->ウェブフックから作成できます。  
ウェブフックURLをコピーしてsdvx_helperに入力してください。
![image](https://github.com/dj-kata/sdvx_helper/assets/61326119/a9b643e0-0203-4608-982b-0187c4d34c73)

本機能についての主な仕様は以下の通り。
- 通知時の名前は設定画面のプレーヤー名が使われる
- 通知時のアイコンはWebhookで指定したものが使われる
  - 複数人で共有するサーバを登録する場合でも、別々のwebhookを登録しておけばアイコンで区別可能
- Webhook設定は複数登録することが可能

# その他
- `F6`: 現在のゲーム画面のキャプチャを保存
- `F7`: (選曲画面でのみ有効)現在カーソルがある曲について、sdvx_helperに取り込み
- メニューバー内`ツール` -> `スコアビューワ`: スコアビューワを起動

その他の設定については、下記を参照してください。
- [各種HTMLの設定方法](https://github.com/dj-kata/sdvx_helper/wiki/%E5%90%84%E7%A8%AEHTML%E3%81%AE%E8%A8%AD%E5%AE%9A%E6%96%B9%E6%B3%95)
- [sdvx_helper v1からのデータ移行方法](https://github.com/dj-kata/sdvx_helper/wiki/sdvx_helper-v1%E3%81%8B%E3%82%89%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E5%8F%96%E3%82%8A%E8%BE%BC%E3%81%BF)
