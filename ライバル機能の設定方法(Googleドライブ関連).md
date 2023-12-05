v.1.0.13でライバル機能を追加しました。  

本アプリにおけるライバル機能の仕様は以下の通り。
- Googleドライブ上に保存したcsvファイルを利用
  - アプリ終了時に自分のプレーデータをGoogleドライブへ自動保存する
  - 設定画面からライバルのcsvファイルのURLを登録する
- 選曲画面やリザルト画面でライバル欄ビュー(out\rival.html)が更新される

![image](https://github.com/dj-kata/sdvx_helper/assets/61326119/9bf84220-a720-4a67-97fb-65c10e2c0c4c)

## 設定方法
以下設定が必須となります。

### 自分のプレーデータの公開設定
1. PCへGoogleドライブをインストールする
2. ファイル -> Googleドライブ設定(ライバル関連)から、Googleドライブ上で自分のcsvファイルを置くフォルダを選択する
3. (一度アプリを終了するとcsvが保存されます)自分のcsvファイルを右クリックして```Googleドライブで共有```を選択し、一般的なアクセスの部分を**リンクを知っている全員**に変更する。
4. ```リンクをコピー```を押して取得したURLをライバルに教える

2については、以下のようにGoogle Drive上のフォルダを選択してください。  
![image](https://github.com/dj-kata/sdvx_helper/assets/61326119/7f2acc54-fdc9-4f12-bcb5-d628b4b3f8fd)

3については、以下のようになっていればOKです。  
![image](https://github.com/dj-kata/sdvx_helper/assets/61326119/d7a195ea-91c9-4bbc-8f03-ae15dd0f555c)

PCにGoogleドライブをインストールしたくない場合は、csvファイルを自分でGoogleドライブにアップロードしても一応OKです。  

### ライバルのプレーデータの登録
1. ファイル -> Googleドライブ設定(ライバル関連)を開く
2. ライバル名の欄に相手の名前を入力する
3. ライバル用URLの欄に相手のcsvファイルの公開URLを入力する
4. 追加ボタンをクリックする

![image](https://github.com/dj-kata/sdvx_helper/assets/61326119/3254aa7c-e5eb-4d1d-8fd1-90c7454a53a8)

公開URLは以下のような形式のものとなります。  
```
https://drive.google.com/open?id=(33文字のハッシュ値)&usp=drive_fs
```

また、2で設定したものがライバル欄に表示する名前となります。  
自分の名前については同設定画面の```自分のプレーヤー名```から設定できます。