### はじめに
2013年4月、山口情報芸術センター[YCAM]で3DプリンタのMakerbot Replicator2xが導入されました。このドキュメントは、Makerbot Replicator2xの運用に関連するもので、導入マニュアル、トラブルシューティングとTIPS、利用事例などで構成されています。

![](https://github.com/YCAMInterlab/YCAM_WORKSPACE_DOCS/blob/master/images/Replicator2x_KOTOHAJIME/image24.jpg)

免責事項:
このドキュメントは、試行錯誤しながらノウハウを蓄積、共有する事を目的としています。
筆者らは、このドキュメントに掲載した情報の利用によって利用者等に何らかの損害が発生したとしても、かかる損害については一切の責任を負うものではありません。掲載内容に誤りがあった場合も同様です。利用については、いわゆる自己責任でお願いします。


### 全体のながれ
Replicator2xでのプリントは、以下のながれで行います。  
  
  
1.モデルの作成  
2.Replicator2x用ファイルの作成  
3.Replicator2xでの出力  
  


### 1.モデルの作成
何らかのソフトウェアで出力するモデル作成する。
モデルを作成するソフトウェアはstlファイルを作成できるものであれば何でもよい。
無料で使えるものにはAutodesk123D、SketchUP、Blenderなどがある。SketchUpが軽くて簡単。

既存のモデルデータを用いても良い。  
Thingiverse  
http://www.thingiverse.com  


#### (Autodesk123Dの場合)

![](https://github.com/YCAMInterlab/YCAM_WORKSPACE_DOCS/blob/master/images/Replicator2x_KOTOHAJIME/image05.png)   
Autodesk 123Dでモデルを作成。  


![](https://github.com/YCAMInterlab/YCAM_WORKSPACE_DOCS/blob/master/images/Replicator2x_KOTOHAJIME/image00.png)  
stl形式でExportする。形式を選ばなくてもstlファイルが作成される。





#### (SketchUpの場合)

 
![](https://github.com/YCAMInterlab/YCAM_WORKSPACE_DOCS/blob/master/images/Replicator2x_KOTOHAJIME/image13.png)
SketcUpでモデルを作成。


![](https://github.com/YCAMInterlab/YCAM_WORKSPACE_DOCS/blob/master/images/Replicator2x_KOTOHAJIME/image29.png)  

stl形式でExportする。
SketchUpはそのままではstl形式で出力できない。しかし、以下のプラグイン(無料)を用いれば、出力できる。
  
  
SketchUP用のstl書き出しプラグイン
Convert Sketchup SKP files to DXF or STL
http://www.guitar-list.com/download-software/convert-sketchup-skp-files-dxf-or-stl



 

### 2.Replicator2x用ファイルの作成
 
![](https://github.com/YCAMInterlab/YCAM_WORKSPACE_DOCS/blob/master/images/Replicator2x_KOTOHAJIME/image22.png)

stlファイルをMakerwareで読み込む。


stlファイルをMakerwareでうまく読み込めないとき
1.いったんstlファイルをMeshLab(別ソフトウェア)に読み込み、そのままstlファイルを書き出す。
2.書き出したファイルをMakerwareに読み込む。
(いちどMeshLabを通すと、読み込めるようになるらしい。)

 
色はobject(“i”)メニューから修正できる。(左右どちらのExtruderから出力するか、選ぶことができる。それぞれのExtruderに何色のフィラメントが取り付けられているかは、”Settings”から設定できる。)

![](https://github.com/YCAMInterlab/YCAM_WORKSPACE_DOCS/blob/master/images/Replicator2x_KOTOHAJIME/image06.png)
 
![](https://github.com/YCAMInterlab/YCAM_WORKSPACE_DOCS/blob/master/images/Replicator2x_KOTOHAJIME/image12.png)


色を変えたところ。

![](https://github.com/YCAMInterlab/YCAM_WORKSPACE_DOCS/blob/master/images/Replicator2x_KOTOHAJIME/image33.png)   
“Make it”からx3gファイル(replicatorが読み込めるファイル)を作成する。


![](https://github.com/YCAMInterlab/YCAM_WORKSPACE_DOCS/blob/master/images/Replicator2x_KOTOHAJIME/image20.png)
 
QualityとRaft(いかだ状のサポート)、Supportを付けることもできる。
書き出したファイルをSDカードへコピーする。

PCとReplicator2Xをusbケーブルで接続すれば、直接出力することができる。


 

### 3.Replicator2xでの出力
準備(フィラメント取り付け、プレヒート)をすませる。
  
ファイルを書きこんだSDカードをReplicator2xへ取り付ける。
メニューから、build form SD cardを選び、目的のファイルを選べば、出力が始まる。  

![](https://github.com/YCAMInterlab/YCAM_WORKSPACE_DOCS/blob/master/images/Replicator2x_KOTOHAJIME/image01.jpg)    


出力が終わるとプレートが下がる。
出力物を取り外し、その他ゴミをプラットフォームから取り除く。
取りにくい場合は、暫く待って冷やしてから行うと取り外しやすい。



![](https://github.com/YCAMInterlab/YCAM_WORKSPACE_DOCS/blob/master/images/Replicator2x_KOTOHAJIME/image03.jpg) 
サポートを付けたところ
