<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [ドメインを取得してみよう](#%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3%E3%82%92%E5%8F%96%E5%BE%97%E3%81%97%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86)
- [ComodoFreeSSLを入れてみよう](#comodofreessl%E3%82%92%E5%85%A5%E3%82%8C%E3%81%A6%E3%81%BF%E3%82%88%E3%81%86)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Let's Encryptを使ってSSL証明書をWebサーバーに設定しよう

Webサーバーとブラウザ間の通信を暗号化するための技術がSSL/TLSという技術になります。

まともなサイトであればユーザーに個人情報を入力させたり機密情報を表示するようなURLは`http://`ではなく、
`https://`で始まるURLになっているはずです。

`https://`で始まるURLへアクセスしている時の通信は
SSLプロトコルを使用しており、通信内容が暗号化されます。

今回は以前作成したWebページにSSLで接続できるようにしてみましょう。

まずはSSL証明書が必要なので取得します。  
今回は無料でSSL証明書が作成可能なLet's Encrypt ( https://letsencrypt.jp/ ) を使用します。

Let's EncryptでのSSL証明書の作成方法は以下が参考になります。  
https://letsencrypt.jp/usage/  

Certbotというソフトをインストールして適宜設定をしていく形になります。
また、SSL証明書の取得に必要なドメインは予め割り当てられているので、そちらを使用して下さい。