
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [PHPとは](#php%E3%81%A8%E3%81%AF)
  - [PHPって何？](#php%E3%81%A3%E3%81%A6%E4%BD%95%EF%BC%9F)
- [PHPで動的なWebページを作成してみよう](#php%E3%81%A7%E5%8B%95%E7%9A%84%E3%81%AAweb%E3%83%9A%E3%83%BC%E3%82%B8%E3%82%92%E4%BD%9C%E6%88%90%E3%81%97%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86)
  - [PHPのインストールと動作確認](#php%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%A8%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D)
  - [PHPとApacheの連携](#php%E3%81%A8apache%E3%81%AE%E9%80%A3%E6%90%BA)
  - [PHPの使い方について](#php%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# PHPとは

LAMPのPです。

## PHPって何？

正式名称: `PHP: Hypertext Preprocessor`です。
`PHP: Hypertext Preprocessor: Hypertext Preprocessor...`と、無限に展開できますが気にしたら負けです。

`Hypertext Preprocessor`を名乗るだけあって、主にHTMLを動的生成するWebアプリケーション用途に重きをおいたスクリプト言語です。

# PHPで動的なWebページを作成してみよう

## PHPのインストールと動作確認

`php54`パッケージをインストールして下さい。

```
yum install php54
```

Apacheの`DirectoryIndex`の設定の先頭に`index.php`を追加しておいてください。
```
DirectoryIndex index.php index.html
```

PHPインストール時に、ApacheのPHP関係のモジュール、設定ファイルが自動的に読み込まれるように設定されるので、
Apacheを再起動してPHPのモジュールを読み込ませます。

```
service httpd restart
```

とりあえず、PHPファイルを作成してみましょう。

```
vim /var/www/html/index.php
---
<?php phpinfo();?>
---
```

それでは、`http://{サーバーのPublicIP}/`にアクセスしてみましょう。
下図のような画面が表示されたら成功です。お疲れ様です。

![phpinfo]()

ちなみに、この[phpinfo](http://php.net/manual/ja/function.phpinfo.php)とは、
PHPの設定状況を出力する関数で、PHPが正しく動いているか確認する手段としてよく利用されます。
なにが書いてあるのかは、難しいのでわからなくて大丈夫です。

## PHPとApacheの連携

現在の状況を概念図に落とすと下図のように表すことができます。

![概念図]()

つまり、Apacheは、Webブラウザから`index.php`をリクエストされた際に、
`index.php`をそのままWebブラウザへ返すのではなく、`index.php`をPHP処理系で実行した結果を返しているのです。

なので、`<?php phpinfo();?>`という文字列自体でなく、`<?php phpinfo();?>`　の処理結果が表示される次第です。

## PHPの使い方について

下記を参考にしてください。

[PHP入門 - 基本構文の解説からデータベースへのアクセス方法まで](http://www.phpbook.jp/tutorial/)
