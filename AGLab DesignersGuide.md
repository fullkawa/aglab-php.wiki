**注）このプロダクトはまだ開発途中です**

こちらはゲームデザイナー向けのドキュメントです。

# オリジナルゲームを作ろう！

## 準備

AGLabを使ってオリジナルゲームを作るためには以下のソフトウェアをインストールする必要があります。

* [Oracle VM VirtualBox](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html)
* [Vagrant](https://www.vagrantup.com/downloads.html)

そして、AGLabをダウンロードし、適当なフォルダに解凍します。
(Windowsの場合)解凍されたフォルダに入っている"start.bat"をダブルクリックすると、AGLabが起動します。初回の起動には数分かかります。黒いウィンドウが消えるまでお待ちください。
※インターネットに接続した状態であることが必要です。

ブラウザ(Internet ExplorerやSafariなど)にて、[http://localhost/](http://localhost/)へアクセスするとAGLabのスタートページが表示されます。

## サンプルゲーム

まずはサンプルで完成形のイメージをつかみましょう。
必要なければ、[制作開始！](#%E5%88%B6%E4%BD%9C%E9%96%8B%E5%A7%8B)まで読み飛ばしても構いません。

*執筆中*

## 制作開始！

*執筆中*

## 自動テストプレイ

1.TestPlayデータを作成する。これで何回のテストプレイを行うか、定義します。

2.プレイデータを作成する。※TODO:バッチによる自動実行
```
vagrant@precise32:/vagrant/app$ php -q Console/cake.php -working /vagrant/app MakePlay
```

3.テストプレイ実行。※TODO:バッチによる自動実行
```
vagrant@precise32:/vagrant/app$ php -q Console/cake.php -working /vagrant/app DoPlay
```
