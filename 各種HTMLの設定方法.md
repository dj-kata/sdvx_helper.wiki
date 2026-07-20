[説明書top](https://github.com/dj-kata/sdvx_helper/wiki/sdvx_helper%E8%A8%AD%E5%AE%9A%E6%96%B9%E6%B3%95)

主にOBSを使った配信をする人向けに、sdvx_helper内の情報を表示するためのHTMLを提供しています。

**注意**: sdvx_helper v1のHTMLから表示方式が変わっており、**v1のHTMLは使うことができません**。移行された方は新規に設定してください。

各htmlファイルは`template/`フォルダ内にあります。

# HTML設定方法
OBSで表示する場合は、表示したいファイルをOBSへドラッグ&ドロップしてください。

追加されたブラウザソースについて、ダブルクリックすると表示されるダイアログにおいて、  
ソースのサイズを指定することができます(幅、高さの部分)。配信レイアウトに応じて適切に設定してください。
<img width="918" alt="image" src="https://github.com/user-attachments/assets/d3aa79dd-3b2a-4ac3-8817-f2f1db735f3b" />

# 各HTMLについて
## 配信用オーバーレイその1(whole_layout_1.html)
配信画面風オーバーレイ。  
現在の曲、その日のプレーログ、単曲プレーログ、ライバル欄がセットになっている。  

推奨サイズ: 1920x1080  
<img width="1460" alt="image" src="https://github.com/user-attachments/assets/8c4e773e-99d7-4741-a0f3-025e6814814a" />


## 配信用オーバーレイその2(whole_layout_2.html)
配信画面風オーバーレイ。  
現在の曲、その日のプレーログ、統計情報、単曲プレーログ、ライバル欄がセットになっている。  
`whole_layout_1.html`よりもゲーム画面用の幅が少し大きい。

推奨サイズ: 1920x1080  
<img width="1461" alt="image" src="https://github.com/user-attachments/assets/046b6328-9713-44e8-aa33-21bf6060d3dd" />

## 統計情報ビュー(sdvx_stats.html)
VF内訳及びLvごとのスコアやランプの内訳を一覧表示するビュー。  
VF対象曲のアイコンについては、選曲画面やリザルト画面で収集するようになっています。

推奨サイズ: 1700x1300  
<img width="1027" alt="image" src="https://github.com/user-attachments/assets/5b1a853a-25c0-42e5-9d99-f27adad005c4" />

## 曲情報表示ビューv1 (nowplaying_v1.html)
ジャケット画像+文字で表示するレイアウト。  
選曲画面でも更新される。(認識できない場合はスキップ)

推奨サイズ: 800x950  
<img width="295" alt="image" src="https://github.com/user-attachments/assets/9e32710f-94e7-4374-a6da-b56d036043b2" />

## 曲情報表示ビューv2 (nowplaying_v2.html)
ジャケット画像+文字で表示するレイアウト。アーティスト名も含み、よりスリムなレイアウトとしている。  
選曲画面でも更新される。(認識できない場合はスキップ)

推奨サイズ: 1200x300
<img width="1120" alt="image" src="https://github.com/user-attachments/assets/a592795f-057c-4451-8c03-eed9a05ae9e0" />

## (v1相当)曲情報表示ビューold (nowplaying_old.html)
切り出した画像のみのレイアウト。  
v1と同等の機能としているため、**選曲画面では更新されない。**

推奨サイズ: 800x870  
<img width="375" alt="image" src="https://github.com/user-attachments/assets/5856f214-1582-434f-b131-0552b25fe961" />

## 単曲プレーログビュー (history_cursong.html)
その曲のプレーログを表示するためのビュー。  

推奨サイズ: 1920x1080 (高さはお好みで)  
<img width="415" alt="image" src="https://github.com/user-attachments/assets/2a5d3b04-9838-4be9-b012-0cb95aeba084" />

## ライバル欄ビュー (rival.html)
ライバル欄を表示するためのビュー。  

推奨サイズ: 1920x1080 (高さはお好みで)  
<img width="420" alt="image" src="https://github.com/user-attachments/assets/84540b4a-2d5a-4d36-9b15-c8585b7ec18f" />
