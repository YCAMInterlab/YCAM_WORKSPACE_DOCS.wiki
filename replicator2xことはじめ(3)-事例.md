[トイレ洗面台のノブの製作]  
[ドアノブベースカバーの製作]  
[iR Servo Remote Control with Arduinoで用いるパーツの制作]  
[Water Guardの製作]  

###[トイレ洗面台のノブの製作]

[概要]
トイレ洗面台のノブを製作した。YCAM内のトイレ洗面台のノブ(計4個)が欠損している。ノブはフランス製で生産が終わっている。以上から3Dプリンタを用いて当該ノブを製作することとした。
  
![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image09.jpg)  

![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image10.jpg)

![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image18.jpg)

![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image21.jpg)

[方法]
![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image32.jpg)
ノブ実物の寸法をノギスで計測し、123Dでモデルを作成した。これをPeplicator2xで出力した。
 

[試作]
試作ver.1
開口部内径を12mmで設計、quality:mid
結果:開口部の径が小さく、洗面台に取り付けできない。

試作ver.2(mid):
開口部内径を13mmで設計、quality:mid
結果:開口部の径は十分。

試作ver.2(high):
開口部内径を13mmで設計、quality:high
結果:設計寸法はver2と同じにも関わらず、内径に差が出た([精度]を参照)。取り付けには問題ない。上部の厚みが足りない。表面の仕上がりに有意な差を確認した。

試作ver.3(high):
開口部内径を13mmで設計、quality:high、上部厚みが足りない問題に対応。
結果:問題なし。これを量産用の型とする。

 
試作品


 
サポート付きで出力したもの。今回はサポートなしで造形に問題なかった。

出力対象は球と円筒を組み合わせただけの非常に単純な立体物だが、実用に耐えうる物を作成する必要があった為、複数の試作が必要となった。


[出力]
試作ver.3(high)を出力した。
 
成果物


![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image30.jpg) 
オリジナルとの比較

完成したデータはThingiverseに保存/公開している。

Nob of Washstand
http://www.thingiverse.com/thing:87655


[精度]

ノブの開口部を図面上は12.0mmとしたところ、出力されたものの実測値は11.0mmだった。
ノブの開口部を図面上は13.0mmとしたところ、出力されたもの(mid)の実測値は12.3mmだった。
ノブの開口部を図面上は13.0mmとしたところ、出力されたもの(high)の実測値は12.5mmだった。同じ試作品で、外形が25mmのところ、実測値は24.5mmだった。

設計寸法よりも小さく出力される傾向にある。quality:highだと、誤差が小さくなると考えられる。


[製作時間]

ノブ quality:mid 19min
ノブ quality:mid with Support 24min
ノブ quality:high 59min

quality:midとhighとで、製作時間に大きな差が出た(約3倍)。


[仕上]
アセトンで磨くとよい。市販の除光液(アセトンを含む)を用いて磨いたところ、凹凸を取り除き、ツヤを出すことができ、十分な結果を得た。今回は素材としてABSを用いたが、PLAに対するこの方法の有効性は不明である。

![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image34.jpg)
![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image07.jpg)


[実装]
![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image08.jpg)
(20130504)
洗面台に取り付けた。接着は混合式接着剤を用いた。栓が稼動し、水張りできるようになった。
  
![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image15.jpg)







 

###[ドアノブベースカバーの製作]

[概要]
インフォメーションスペースのシャッター収納ドアのドアノブを取り外したところ、ベースがむき出しになっている。ベースを取り外した場合、見栄えが良くない。
以上から3Dプリンタを用いて当該ドアノブベースカバーを製作することとした。

![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image26.jpg)
 
シャッター収納ドア

[方法]ドアノブベースの寸法をノギスで計測した。これをもとにカバーを設計し、SketchUpでモデルを作成した。これをPeplicator2xで出力した。

[試作]
本体試作ver.2
ドアノブベースの外径直径が26.3mmである。カバー内径を26.6mmとしたところ、実測値は26.0mmであった。設計値を27.0mmとするのが妥当かと思われる。
  
外周部の肉厚を1.7mmとしたところ、分離する部分があった。2.0mm以上とするべきと思われる。

本体試作ver.3
カバー内径を27.0mm、外周部の肉厚を2.0mmとした。

ふた試作ver.1
ふた外径を27.0mmとしたところ、大きすぎて本体に入らなかった。

ふた試作ver.2
ふた外径を26.8mmとした。

 
試作品と完成品
![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image17.jpg)
![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image23.jpg)
![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image31.jpg)

[出力]
本体試作ver.3(mid)とふた試作ver.2を最終稿とし、出力した。
 


完成したデータはThingiverseに保存/公開している。
Door Nob Base Cover
http://www.thingiverse.com/thing:87659


[実装]
![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image36.jpg)
![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image19.jpg)
取り付けた。


 
素材が乳白色であり、壁面が白色である為、若干色の違いを感じる。塗装を検討しても良いだろう。



###[iR Servo Remote Control with Arduinoで用いるパーツの制作]

[概要]
iR Servo Remote Control with Arduinoで用いるパーツを製作する。

プロジェクト概要:
スイッチボックスに納められたトグルスイッチを遠隔操作するシステムを制作する。赤外線リモコンから発信した赤外線をArduinoに接続した赤外線受信モジュールで受信し、信号に応じて、トグルスイッチに接続したサーボモータを動かす。(普通はリレーを制御するシステムを制作するだろうが、もろもろの事情によりこの方式となった。)

サーボモータのマウント、サーボモータとトグルスイッチをつなぐ為のリンク(レバーとのノブエクステンダー)を作成した。
 

[試作]
マウントレイアウト、周辺部材に接触しないレバーの逃がし方等について、複数の試作を行った。
プロトタイプ完成後、耐久試験(on/off:1000回)を行い、問題がないことを確認した。(経年劣化については無視することとした。加水分解に対する耐久性の検討など、今後の課題とする。)
![](x_KOTOHAJIME/image16.png)
![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image11.png)
![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image25.png)


[出力]
Makerbot Replicator2Xにて出力した。
強度を確保する為、maker wareにて以下のパラメータを設定した。

infill: 50%
number of shells: 3

(後に、Leverのみ、部品の肉厚を減らした為、Shells:4に変更した。)

完成したstlファイルはThingiverseに保存/公開している。

iR Servo Remote Control with Arduino
http://www.thingiverse.com/thing:103600


[その他]

他に用いた機材:

ＧＷＳサーボ　Ｓ０３Ｔ／２ＢＢＭＧ／Ｆ（フタバ）
赤外線リモコン受信モジュール　ＰＬ－ＩＲＭ０１０１（３８ｋＨｚ）シールド付


ソースコード:

ソースコード(Arduino)はgithubに保存/公開している。
https://github.com/yosukesakai/iR_Servo_Remote_Control_with_Arduino

コード作成にあたっては以下のウェブサイトを参照した。

Servo library
http://arduino.cc/en/reference/servo

赤外線通信の実験２
http://www.geocities.jp/zattouka/GarageHouse/micon/InfraredCOM/InfraredCOM2.htm






 

###[Water Guardの製作]

[概要]
大雨時に廊下にて水漏れが発生した。滴下箇所が樋の側であった。水漏れを樋に誘導する水除けを製作することとした。

[方法]
滴下箇所の位置と樋の枠の寸法を測定した。これをもとに水除けをを設計しSketchUpでモデルを作成した。これをPeplicator2xで出力した。

[試作]
infill 10%で出力した。
  
[出力]


![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image04.jpg)

![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image28.jpg)

試作品で特に問題なかったので、これをもって完成とした。
完成したデータはThingiverseに保存/公開している。
Water Guard  
http://www.thingiverse.com/thing:115697  



[実装]
![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image02.jpg) 
![](https://raw2.github.com/yosukesakai/YCAM_WORKSPACE_DOCS/master/images/Replicator2x_KOTOHAJIME/image27.jpg)
 
取り付けた。