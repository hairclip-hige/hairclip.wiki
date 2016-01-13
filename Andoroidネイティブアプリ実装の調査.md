調査結果
1. Android SDKが必要
2. Android Studioが統合開発環境

 Android SDKを含む、JDK7以上
  >http://developer.android.com/intl/ja/sdk/index.html
  >他に開発環境があるかは不明
3. 画面情報はxmlで作成
4. 処理はActivityと呼ばれるjavaプログラム
5. カード型のインタフェースの作成方法はGUIモードで作る必要がある
6. Textモードでは、画面部品は、TextView、Button等htmlのform要素

***

以下の点でHigeプロジェクトでの採用は消極的

1. iosへの対応ができない
2. スクリプト言語ではなく、javaでの開発作業となる。

 生産性に影響?
3. GUIモードでのカード型のインタフェースの実現性については、さらなる調査が必要
 >多分実際に作らないとわからない、ハードルが高い
 >逆 htmlでカード型のインタフェースができるのであれば、ハードルはかなり下がる

参考

Qiita記事
Androidのお勉強 第一回 環境構築と画面遷移
http://qiita.com/yu_eguchi/items/b7cf67346c323ffca2c8

***

課題
カード型インタフェースの実装方法

1. html技術で表現できるか
2. 絵として処理するか
