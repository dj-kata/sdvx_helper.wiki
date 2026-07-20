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
## whole_layout_1.html
配信画面風オーバーレイ。  
現在の曲、その日のプレーログ、単曲プレーログ、ライバル欄がセットになっている。  

推奨サイズ: 1920x1080  
<img width="1460" alt="image" src="https://github.com/user-attachments/assets/8c4e773e-99d7-4741-a0f3-025e6814814a" />


## whole_layout_2.html
配信画面風オーバーレイ。  
現在の曲、その日のプレーログ、統計情報、単曲プレーログ、ライバル欄がセットになっている。  
`whole_layout_1.html`よりもゲーム画面用の幅が少し大きい。

推奨サイズ: 1920x1080  
<img width="1462" alt="image" src="https://github.com/user-attachments/assets/6251485f-13db-4ee0-be41-3ac3ef973771" />

## 